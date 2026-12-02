---
title: "Testing Each Layer"
description: "Each layer of the architecture has a way it gets exercised. This closing subchapter works through the notebook app layer by layer — a manager through its public method with the network stubbed underneath, a multi-step Action, a validator, a View State Controller, the values behind flow and component controllers, async and error paths, and background jobs with progress — with the in-memory store and the temporary directory that make the real collaborators cheap."
order: 9
subOrder: 6
---

Each layer of the architecture has a way it gets exercised. This closing subchapter works through the notebook app layer by layer — a manager through its public method with the network stubbed underneath, a multi-step Action, a validator, a View State Controller, the values behind flow and component controllers, async and error paths, and background jobs with progress — with the in-memory store and the temporary directory that make the real collaborators cheap.

Every example follows the layer table from <a href="/guide/09-1-which-tests-to-write">Chapter 9.1</a>, builds its state in the test per <a href="/guide/09-5-inside-a-test-class">Chapter 9.5</a>, and applies the traits from that subchapter for the wiring it needs — `.inMemoryStore` for a fresh database, `.isolatedDefaults`, `.stubbedNetwork` for the HTTP stub — and nothing else.

## Models and managers

Test the manager's public interface, never the job it enqueues or the store underneath. The test owns its graph: it constructs a private `NotebookEnvironment` from <a href="/guide/05-2-the-environment">Chapter 5.2</a> over the test's own notebook — the environment is internal to the package, and the test target is inside it — so nothing touches the production registry, and the only double is at the HTTP boundary: a `URLProtocol` stub registered on the session the sync configuration hands every `SyncClient`, given a payload in the server's wire shape.

```swift
@MainActor @Suite("NoteManager.pull", .inMemoryStore, .stubbedNetwork)
struct NoteManagerPullTests {
    @Test func testPull_MergesRemoteNotes() async throws {
        let notebook = try Notebook._create { n in n.setTitle("Journal") }
        stub(.get, "/notebooks/\(notebook.id)/notes") { _ in
            .json(SyncPayloads.notes([
                SyncPayloads.note(id: NoteID(), title: "Monday"),
                SyncPayloads.note(id: NoteID(), title: "Tuesday")
            ]))
        }

        let environment = NotebookEnvironment(notebook: notebook)

        try await environment.noteManager.pull()

        let titles = Note.all(in: notebook).map(\.title)
        #expect(titles == ["Monday", "Tuesday"])
    }
}
```

The test calls the environment's internal initializer directly, and there's nothing to hand it. The environment owns only its runner and the store; the jobs reach their own clients from their intent, so the stub the `.stubbedNetwork` trait registered on the sync configuration's session is what `PullNotesJob` meets when it builds its `SyncClient` inside `perform`. No factory wraps the construction — it would only forward one argument.

Everything between the stub and the assertion runs for real: the environment builds its runner, `PullNotesJob` performs on it and builds its `SyncClient`, the client builds the request and decodes the response, the job merges and announces in `finalize`, the store writes to the in-memory database, and the model's query reads it back. A test that needs the sibling manager reaches `environment.tagManager` from the graph it already holds, rather than building a second one. Because the database merges background saves onto the main context automatically, the query sees the merged notes without a manual refresh — the same guarantee <a href="/guide/05-model-layer">Chapter 5</a> describes at runtime.

```swift
// ✅ Test the interface
try await environment.noteManager.pull()

// ❌ Don't test the job directly
let job = PullNotesJob(notebookID: notebook.id)
```

Model behavior that lives in the database itself — cascades, relationships, validation — is tested the same way, through the model's API against the in-memory stack:

```swift
@Test func testDeleteNotebook_CascadesToNotes() async throws {
    let notebook = try Notebook._create { n in n.createNote(titled: "A") }
    let note = try #require(Note.all(in: notebook).first)

    try await NotebookManager.shared.delete(notebook.id)

    #expect(Notebook.notebook(id: notebook.id) == nil)
    #expect(Note.note(id: note.id) == nil)
}

@Test func testAddNote_LinksBothSides() throws {
    let notebook = try Notebook._create { n in n.createNote(titled: "A") }
    let note = try #require(Note.all(in: notebook).first)

    #expect(notebook.noteCount == 1)
    #expect(note.notebook == notebook)
}
```

Prefer a test without a built notebook when the logic allows it. A value factory (`Note._note(...)`) is enough for a pure query or a formatter; the builder costs a store write per step.

## Actions

Only Actions that add meaningful logic beyond a single manager call get a test, and the test dispatches the Action itself and awaits the handle `dispatch(_:)` returns — never the action controller whose `async` function wraps it. The handle says when the Action ended; its `status` says how. `MoveNoteAction` from <a href="/guide/06-1-actions">Chapter 6.1</a> unlinks and relinks in sequence, so it earns one:

```swift
@MainActor @Suite("MoveNoteAction", .inMemoryStore)
struct MoveNoteActionTests {
    @Test func testExecute_NoteEndsUpInDestination() async throws {
        let source = try Notebook._create { n in n.createNote(titled: "Draft") }
        let destination = try Notebook._create { n in n.setTitle("Published") }
        let note = try #require(Note.all(in: source).first)

        let action = MoveNoteAction(noteID: note.id, from: source, to: destination)
        await ActionManager.shared.dispatch(action).value

        #expect(action.status == .succeeded)
        #expect(Note.note(id: note.id, in: source) == nil)
        #expect(Note.note(id: note.id, in: destination) != nil)
    }
}
```

A `DeleteTagAction` that forwards one call to `TagManager.shared(for:).delete(_:)` gets no test; the manager's test already proves the deletion. An Action reaches its managers through `shared(for:)` exactly as in production, so its test does go through the registry — over the test's own notebooks, which the in-memory database makes fresh each time.

## Validators

A validator is a Foundation type that answers one question from state it's handed, so it's constructed and asked directly — no menu, no window, no Action:

```swift
@MainActor @Suite("DeleteNotebookValidator", .inMemoryStore)
struct DeleteNotebookValidatorTests {
    @Test func testValidate_ActiveNotebook() throws {
        let notebook = try Notebook._threeNotes()

        #expect(DeleteNotebookValidator(notebook: notebook).validate())
    }

    @Test func testValidate_NotebookIsSyncing() throws {
        let notebook = try Notebook._create { n in
            n.createNote(titled: "A")
            n.markSyncPending()
        }

        #expect(!DeleteNotebookValidator(notebook: notebook).validate())
    }
}
```

A validator with two checks whose order matters — "is syncing" before "is the last notebook", say, because the error the user sees depends on which fires — gets both orders tested, per rule 8 in <a href="/guide/09-1-which-tests-to-write">Chapter 9.1</a>.

## View State Controllers

The one testable controller kind. Load it, wait for it, and assert on the shaped output — how many items, in what order, grouped how, which ones filtered out. Never on the internal loading mechanics. The output is the view state model the controller writes, so the assertion reads `controller.state`. That model is a second seam: a test of how a view renders one particular state — loading, failed — constructs the model directly, the way a preview does in <a href="/guide/07-5-view-state-controllers">Chapter 7.5</a>, and never runs the controller.

```swift
@MainActor @Suite("NoteListStateController", .inMemoryStore)
struct NoteListStateControllerTests {
    /// Pinned notes sort first regardless of edit date; the rest are most-recently-edited first.
    @Test func testLoad_PinnedNotesFirst() async throws {
        let notebook = try Notebook._create { n in
            n.createNote(titled: "Old", editedAt: .distantPast)
            n.createNote(titled: "Pinned", editedAt: .distantPast)
            n.createNote(titled: "New", editedAt: .now)
            n.pin("Pinned")
        }
        let controller = NoteListStateController(notebookID: notebook.id)

        await controller.load()

        #expect(controller.state.items.map(\.title) == ["Pinned", "New", "Old"])
    }
}
```

## Flow controllers and component controllers

Neither gets a test of its own. A flow controller from <a href="/guide/07-6-flow-controllers">Chapter 7.6</a> runs one user-started flow and keeps its task, but it decides nothing: every decision it relies on is a transition on the value it writes. The value is what's tested — a plain struct, no trait, no controller, no `await`. Cover the transitions a flow predictably gets wrong: a second start while one runs is refused, an answer that arrives after a cancel leaves no error and no result behind, and a cancellation is not a failure. `NotebookExport` from <a href="/guide/07-12-screen-examples">Chapter 7.12</a>:

```swift
@Suite("NotebookExport")
struct NotebookExportTests {
    /// A second start is refused while an export runs.
    @Test func testBegin_WhileRunning() {
        var export = NotebookExport()
        #expect(export.begin())

        #expect(!export.begin())
    }

    /// An error arriving after the user cancelled leaves nothing behind.
    @Test func testFail_AfterCancel() {
        var export = NotebookExport()
        #expect(export.begin())
        export.cancel()

        export.fail(with: CancellationError())

        #expect(export.activity == nil)
    }
}
```

The same goes for what the user edits. A component controller — the one behind a reusable control that edits one stored value, from <a href="/guide/07-7-component-controllers">Chapter 7.7</a> — only subscribes, seeds and saves; the read-write model it fills is tested on its rules, the way a form object's rules — is it complete, what does it produce — are asserted on the object directly. If a flow controller, a component controller or a view controller turns out to hold a decision no test reaches, the fix is to move the decision into a value, not to test the controller.

What none of these tests reach — how a view renders each state, and whether the wiring holds — is checked by previews and by running the flow by hand, <a href="/guide/09-1-which-tests-to-write">Chapter 9.1</a>.

## Async, errors and cancellation

Prefer `async` test methods over expectation-based bridging; the test awaits the manager the way any caller would. `#expect(throws:)` takes an `async` expression, so a thrown error is asserted the same way whether the call is synchronous or not. It returns the error, and the test checks its code — the domain's error type is a struct with a code, not an `Equatable` enum (<a href="/guide/05-11-errors">Chapter 5.11</a>):

```swift
@Test func testArchive_LastActiveNotebook() async throws {
    let notebook = try Notebook._threeNotes()

    let error = await #expect(throws: NotebookError.self) {
        try await NotebookManager.shared.archive(notebook.id)
    }
    #expect(error?.code == .lastActiveNotebook)
}
```

A manager throws its domain's app error, mapped once in the model layer — <a href="/guide/05-11-errors">Chapter 5.11</a>. That mapping is tested once, on the error type itself: `SyncErrorMappingTests` builds `SyncClientError` values, hands each to `SyncError`'s mapping initializer, and checks the code it becomes — it never runs a job. What a job's `finalize` records after a failure is tested on the model method it calls, from a `SyncError(.noConnection)` built directly. Above it, nothing maps again, so nothing above it is tested on error mapping — one manager test pins that the mapped error reaches the caller (<a href="/guide/09-5-inside-a-test-class">Chapter 9.5</a>), and a failure that's hard to produce by hand is covered by the mapping test and the preview that shows it.

Where cancellation matters, assert the terminal persisted and published state — not merely that an error was thrown. Cancellation may arrive after a durable write, so the expected outcome can be an accurately settled partial result rather than an untouched store; <a href="/guide/05-9-cancellation">Chapter 5.9</a> defines that contract.

A precondition that the setup actually produced the intended state goes in a plain `assert`, so a broken factory fails loudly before the assertion under test can pass for the wrong reason:

```swift
let notebook = try Notebook._threeNotes()
assert(Note.all(in: notebook).count == 3)
```

## Jobs and progress

Exercise real jobs through the manager entry point, with temporary storage and a narrow double at the external process or network boundary. Use a deliberate gate in the double to hold one operation while submitting the next; never a timing assertion built on `sleep`. Test the application's group declarations from <a href="/guide/05-5-runners-and-scheduling">Chapter 5.5</a> and the behavior that results:

- Queue a rename behind a note update, then verify both changes survive. This catches a job capturing its editable baseline too early.
- Export while a save is pending and verify the export sees the completed save.
- Request a pull while one is queued behind a held job, then verify one fetch serves both callers and the notebook shows one activity row for it — one run, one start and one end. Queue a save behind the pull and request again, then verify a second fetch runs after the save.
- Cancel one of two callers sharing a queued pull. Verify that caller throws `CancellationError` only once the run has ended, and the other caller still gets the result.
- Delete a note during ongoing work, then submit a delayed edit. Verify the edit reports the missing note and cannot recreate it.
- Emit progress and then fail or cancel. Verify the run's activity row went through its accepted progress before its final state, and a late callback cannot revive it.
- Cancel a job while it is still queued. Verify it leaves no activity row — a run that never started gets no events — and that its `finalize` still ran once with the cancellation.
- Fail persistence after a successful download. Verify the activity row reports failure and no change announcement is published. If an earlier step already saved data, verify that committed change is published accurately.
- Start a second draft while one is running. Verify the first run's row settles before the second run's row starts, and a cancelled request leaves its row cancelled rather than generating.

For a worker-only test, build the job from its intent and call `job.perform()` — there is nothing else to hand it. A progress-reporting job gets that overload with reporting disabled, and it runs neither `finalize` nor `handle`. To test run events and persistence together, go through the manager entry point, or call `job.execute()` directly, and assert on the rows the job's `handle` wrote: `ActivityStore.shared.activities(in: notebook.id)`, scoped by the test's own fresh notebook so rows from other tests never interfere. Assert the row's final state, its accumulated text and the meaningful event order rather than an exact number of UI updates, since pending text deltas may be coalesced.

The coalescing rule is a small, directly testable value operation, and so is the job's mapping from what it reports to what its row shows, `activityProgress(for:)`:

```swift
// DraftSummaryJob.Progress is Equatable in this example.
#expect(DraftSummaryJob.coalesceProgress(.text("Hello"), .text(" world")) == .text("Hello world"))
#expect(DraftSummaryJob.coalesceProgress(.text("Hello"), .stage("Saving")) == nil)
#expect(DraftSummaryJob.coalesceProgress(.stage("Summarising"), .text("Hello")) == nil)
```

## Temporary directories

A test that touches the file system — an export, an import, a notebook bundle — gets a unique temporary directory from a `Support/` helper, never a hardcoded `/tmp` path. Cleanup belongs in the helper that created the directory — it removes the directory when the closure returns, also when it throws — so the test body shows one line and no `setUp`/`tearDown` pair is needed:

```swift
@Test func testExport_WritesOneFilePerNote() async throws {
    let notebook = try Notebook._threeNotes()

    try await withTemporaryDirectory { directory in
        try await ExportManager.shared.export(notebook.id, to: directory)

        let files = try FileManager.default.contentsOfDirectory(atPath: directory.path)
        #expect(files.filter { $0.hasSuffix(".md") }.count == 3)
    }
}
```

<div class="seealso">
<strong>End of the architecture</strong>
That closes the architecture. What the framework ships of it as a Swift package — the products, how a target imports them, where they sit in the tree — is <a href="/guide/10-the-airframe-package">Chapter 10</a>. <a href="/">Back to the overview</a> for the full map.
</div>
