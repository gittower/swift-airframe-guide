---
title: "Execution Strategies"
description: "The runner solves ordering. It does not decide what correct means when the same operation is triggered twice before the first finishes — that is a separate choice, made per call site. This subchapter covers the four strategies with a notebook example for each: cancel-and-replace for a search field, serial for every save, coalesce for a pull two callers want at once, and the gate for an operation that must not run twice."
order: 5
subOrder: 8
---

The runner solves ordering. It does not decide what correct means when the same operation is triggered twice before the first finishes — that is a separate choice, made per call site. This subchapter covers the four strategies with a notebook example for each: cancel-and-replace for a search field, serial for every save, coalesce for a pull two callers want at once, and the gate for an operation that must not run twice.

## The problem is the `await`

<a href="/guide/01-getting-started">Chapter 1</a> left one hazard open. `@MainActor` is the lock, but a method that reads state, awaits, and writes state has let go of the lock in the middle: another call to the same method can run while the first is suspended, and both will write. "It works in tests but occasionally fails in production" is the classic symptom of a method like that with no strategy chosen. Four strategies cover every case, and the right one depends on what the second call <em>means</em>.

## Cancel-and-replace

Only the latest call matters. Cancel the previous execution, and make sure a superseded result can never land.

```swift
// UI/Screens/Search/NoteSearchController.swift — a view state controller, Chapter 7.5
@MainActor
final class NoteSearchController {
    let notebook: Notebook
    let state = NoteSearchState()
    private var runningTask: Task<Void, Error>?

    init(notebook: Notebook) { self.notebook = notebook }

    func search(query: String) {
        runningTask?.cancel()
        runningTask = Task {
            let found = try await NoteManager.shared(for: notebook).search(query)
            try Task.checkCancellation()   // a newer search may have superseded us
            state.results = found
        }
    }
}
```

The `checkCancellation` immediately before the write is the critical line. If a newer `search` has already cancelled this task, it throws instead of overwriting the replacement's results with stale ones. `NoteDetailStateController.reload()` in <a href="/guide/07-5-view-state-controllers">Chapter 7.5</a> is the same strategy with a different payload — a reload for a newly selected note supersedes the one in flight.

<strong>Use when</strong> the latest request invalidates the previous ones: search-as-you-type, loading data for a newly selected item, refreshing a view. It is the default strategy for a view state controller. Its analogs elsewhere are SwiftUI's `.task(id:)` and Combine's `switchToLatest`.

## Serial

Every call carries real work that must not be lost. The second call waits for the first to finish; nothing is dropped and order is preserved.

Inside a manager this strategy is never hand-rolled — the environment's runner from <a href="/guide/05-5-runners-and-scheduling">Chapter 5.5</a> <em>is</em> the serial strategy, applied to every job on the notebook. The editor's autosave is the everyday case: each save must land, in the order the edits were made.

```swift
// NotebookCore/Notes/Jobs/SaveNoteJob.swift
struct SaveNoteJob: NoteJob {
    let notebookID: NotebookID
    let noteID: NoteID
    let body: String                       // the text as the editor had it when it asked — intent

    var groups: Set<NoteJobGroup> { [.note(noteID)] }
    let access: TaskAccessMode = .write

    nonisolated func perform() async throws -> Note {
        // The baseline, read after the previous save finished.
        guard var note = try await NoteStorage.shared.note(id: noteID, in: notebookID) else {
            throw NoteError.notFound
        }
        note.body = body
        note.modifiedAt = .now
        return note
    }

    @MainActor
    func finalize(_ result: Result<Note, Error>) async throws {
        try await NoteStore.shared(for: notebookID).merge([result.get()])
        Notebook.notesDidChange(in: notebookID)
    }
}

// In NoteManager:
func save(noteID: NoteID, body: String) async throws {
    _ = try await enqueue(SaveNoteJob(notebookID: environment.notebook.id, noteID: noteID, body: body))
}
```

Two saves of the same note queue; a save of a different note runs alongside. The detail that makes serial correct is <em>when the baseline is read</em>: the read runs inside `perform`, after the previous job has finished, so the second save sees the state the first one left. A snapshot taken at submission would capture stale state and the first save's title change would vanish.

If you ever need the strategy outside a manager, this is what the runner does for you, reduced to one property:

```swift
private var previous: Task<Void, Never>?

func enqueue(_ work: @escaping @Sendable () async -> Void) {
    let predecessor = previous
    previous = Task {
        _ = await predecessor?.value     // wait for the previous call to finish
        await work()                     // and only now read the state it left behind
    }
}
```

<strong>Use when</strong> every request must complete: saves, sequential mutations, anything where order matters. <strong>Default when unsure</strong> — no work is lost and nothing fails silently.

## Coalesce

The same reload is asked for twice before the first has started. The second request attaches to the queued one instead of adding a job that would fetch the same thing again.

A pull is the notebook app's case: `SyncUpdater`, a timer-driven background controller from <a href="/guide/04-background-controllers">Chapter 4</a>, pulls every notebook on an interval, and the user can press Sync Now at any moment. With a serial runner alone, the second pull would queue and run a redundant fetch the instant the first finished. The runner's coalescing key from <a href="/guide/05-5-runners-and-scheduling">Chapter 5.5</a> shares the queued one, and `pull()` stays one line:

```swift
// PullNotesJob is already Hashable (Chapter 5.4): its only stored property is its intent, so equality is synthesised.

// In NoteManager — replaces the pull() from Chapter 5.3. The manager holds no in-flight state.
func pull() async throws {
    let job = PullNotesJob(notebookID: environment.notebook.id)
    _ = try await enqueue(job, coalescing: job)
}
```

The job is its own key: `PullNotesJob(notebookID:)` equals every other pull of the same notebook, and a `force` flag on the job would keep a forced pull from joining an unforced one. A pull whose run is visible gets its run ID from the runner, once per run, so every caller that shares the run sees one activity row with one start and one end — the ID never goes on the job (<a href="/guide/05-6-progress-and-activities">Chapter 5.6</a>).

<strong>What a caller is promised.</strong> When `pull()` returns, the model reflects the sync service as of no earlier than the moment `pull()` was called, and every job enqueued before that call has run. FIFO gives the second half for free. Coalescing may only share work that still satisfies both halves, and three rules protect that:

1. <strong>Never share a running job.</strong> It may have read the source before the request arrived.
1. <strong>Share a queued job only while nothing that can change state sits behind it.</strong> The serial runner spends the key on any later enqueue; the grouped runner only on a later writer whose groups overlap. The next request with that key gets a fresh job at the tail.
1. <strong>Never drop or reorder.</strong> Earlier jobs keep their position and their callers. Coalescing only decides whether a <em>new</em> request gets its own job or attaches to the queued one. An earlier pull is not redundant because a later one exists — a save queued between them may depend on it having landed.

Worked through for the serial runner, with a new pull request arriving in each row (<code>R</code> a pull, <code>W</code> a save, <code>*</code> running):

<div class="table-wrap">
<table>
<thead><tr><th>Queue</th><th>Result</th><th>Why</th></tr></thead>
<tbody>
<tr><td><code>R*</code></td><td>new R</td><td>running is never shared</td></tr>
<tr><td><code>R* R</code></td><td>attach to the queued R</td><td>nothing changed behind it</td></tr>
<tr><td><code>R* R W</code></td><td>new R after W</td><td>W spent the queued R's key</td></tr>
<tr><td><code>W*</code> then R, R</td><td>one R; the second attaches</td><td>the first R is waiting with nothing behind it</td></tr>
<tr><td><code>R W R W</code> then R</td><td>new R</td><td>every R sits before a W</td></tr>
<tr><td><code>R(a) R(b)</code> then R(a)</td><td>new R(a)</td><td>serial counts R(b) as a writer; the grouped runner attaches, because <code>.note(b)</code> does not overlap <code>.note(a)</code></td></tr>
<tr><td><code>R export</code> then R</td><td>new R</td><td>serial counts the export as a writer; the grouped runner attaches, because an export reads</td></tr>
<tr><td>queued R fails</td><td>every attached caller gets the error</td><td>the same outcome as if each had run</td></tr>
</tbody>
</table>
</div>

The conservative serial rows cost at most one redundant pull. A missed pull would be a bug, so the serial runner stays coarse and the grouped runner gets its precision from the groups it already has.

<strong>Cancellation.</strong> `enqueue(_:coalescing:)` does not forward one caller's cancellation, on purpose. Cancelling one caller must not cancel work another caller is waiting on, so a caller cancelled while it shares a run throws `CancellationError` once the run has ended, and the other callers keep the output. The run itself is cancelled only through the runner, which ends it for every caller. A pull runs to completion once started — it is a mutation that must land, exactly the category <a href="/guide/05-9-cancellation">Chapter 5.9</a> says is not worth cancelling.

<strong>Sharing a running job</strong> — a private `inFlightTask` handle on the manager that later callers join whether or not the job has started — is the form this replaces. Don't use it. It answers a Sync Now pressed mid-pull with data fetched before the change the user is waiting for, and it is in-flight state on the manager, which <a href="/guide/05-3-the-manager">Chapter 5.3</a> says not to keep. The runner never shares a running job, and where freshness within the call's duration does not matter, a queued run is almost always there to share anyway.

<strong>Use when</strong> the result is the same regardless of who triggered the request: idempotent refreshes that several paths can request at once — a timer and a gesture, two windows opening on the same notebook, a launch-time reload of everything overlapping a gesture.

## Gate

A second call is genuinely invalid while the first runs. Reject it with an error, so the caller knows and can decide what to do.

```swift
// NotebookCore/Sync/SyncManager.swift — app-wide, Chapter 2.5
@MainActor
public final class SyncManager {
    public static let shared = SyncManager()
    private var isSigningIn = false

    public func signIn(with credentials: Credentials) async throws {
        guard !isSigningIn else { throw SyncError(.signInAlreadyInProgress) }
        isSigningIn = true
        defer { isSigningIn = false }

        let session = try await mappingErrors { try await client.signIn(credentials) }   // network; the funnel is Chapter 5.11's
        SyncStore.shared.applySession(session)                    // back on the main actor
        SyncStore.statusDidChange()
    }
}
```

Signing in twice concurrently is not two pieces of work to order; it is a mistake, and the sign-in sheet's action controller should hear about it rather than have a second sign-in silently queue behind the first. The gate must throw. A gate that swallows the second call turns a user's click into nothing with no explanation.

<strong>Use sparingly.</strong> Before reaching for a gate, ask whether serial is what you actually want: if the second call represents legitimate work that should eventually complete, enqueue it, don't reject it. A gate is for operations that are non-repeatable while running — sign-in, a one-time migration, an upgrade.

## Choosing a strategy

<div class="table-wrap">
<table>
<thead><tr><th>Situation</th><th>Strategy</th><th>Why</th></tr></thead>
<tbody>
<tr><td>Only the latest result matters</td><td><strong>Cancel-and-replace</strong></td><td>Previous work is obsolete; a stale result must not land</td></tr>
<tr><td>Every request must complete</td><td><strong>Serial</strong> — <em>default when unsure</em></td><td>No work lost, order preserved</td></tr>
<tr><td>Same reload, several triggers</td><td><strong>Coalesce</strong></td><td>One queued job serves every caller that asked before it started</td></tr>
<tr><td>A concurrent call is an error</td><td><strong>Gate</strong></td><td>The caller must know it was rejected</td></tr>
<tr><td>Independent operations, no shared state</td><td>None</td><td>A direct <code>await</code> is fine</td></tr>
</tbody>
</table>
</div>

The strategy is chosen per call site, not per type, and the layers have defaults. A view state controller cancels and replaces, because its job is to show the current selection. A manager is serial, because the runner makes it so for free. Coalescing appears where a timer and a gesture can fire the same reload, and lives in the runner's key rather than on the manager. The gate appears rarely, and always throws.

<div class="rule">
<span class="rule-label">The rule</span>

Every method that reads state, suspends, and writes state has chosen a strategy, and the choice is visible in the code: a stored task that gets cancelled, a job on the runner, a coalescing key, or a guard that throws. A method with none of those is a re-entrancy bug waiting for production traffic.

</div>

<div class="seealso">
<strong>Ahead in this chapter</strong>
Each strategy meets cancellation differently — and a cancelled operation is not a rolled-back one. Both, with how cancellation flows from a caller's task through `enqueue` into a job and out to an external process, are next: <a href="/guide/05-9-cancellation">Chapter 5.9, Cancellation</a>.
</div>
