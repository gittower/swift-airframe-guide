---
title: "Actions"
description: "The Action is the unit of user intent — a live operation with its own lifecycle, progress, and cancellation. This subchapter covers what an Action carries, who runs it, when a gesture earns one instead of a plain manager call, and the line between an Action and a manager function it calls into."
order: 6
subOrder: 1
---

The Action is the unit of user intent — a live operation with its own lifecycle, progress, and cancellation. This subchapter covers what an Action carries, who runs it, when a gesture earns one instead of a plain manager call, and the line between an Action and a manager function it calls into.

## An Action is the thing in flight

An Action is `@Observable` and `@MainActor`, and it carries its own lifecycle — `title`, `scope`, `status`, and the `error` it failed with. The Action represents the live user operation: there is no separate "activity" type shadowing it. A manager job may also update shared activity state for a notebook, as shown in <a href="/guide/05-6-progress-and-activities">Chapter 5.6</a>; that state lets multiple views observe progress without taking over execution or cancellation from the Action.

```swift
@Observable @MainActor
class Action: Identifiable {
    let id = UUID()
    let initiator: ActionInitiator   // .user or .background
    let title: String
    let scope: ActionScope
    let startedAt = Date.now

    private(set) var status: ActionStatus = .ready
    private(set) var error: (any Error)?
    private(set) var isCancellationRequested = false

    /// Subclasses override. Call `Task.checkCancellation()` at
    /// checkpoints and report progress via `updateProgress(_:)`.
    func execute() async throws {
        preconditionFailure("Subclasses must override execute()")
    }

    func updateProgress(_ value: Double) { … }
}

enum ActionStatus: Equatable {
    case ready
    case running(progress: Double)   // .nan = indeterminate
    case succeeded
    case failed
    case cancelled

    /// Whether the run has ended, whichever way.
    var isFinished: Bool { … }
}
```

A subclass takes what the work needs as `init` parameters, sets `title` and `scope` there, and overrides `execute()`. `initiator` says who started it: `.user` for a menu item, a button or a keyboard shortcut, `.background` for the app itself — a timer, a watcher, work started at launch.

Because state and only state needs to be reactive — not the imperative `execute()` — `@Observable` is the cheapest way to let several independent UI surfaces (a progress window, an activity list, a status badge) bind to the same live value without any subscription ceremony.

This is the same narrow exception <a href="/guide/05-1-the-model">Chapter 5.1</a> makes for settings and app state, for the same reason: an Action is never constructed or written to off the main actor, so `@Observable`'s guarantees are true of it and not just declared. Every model-layer type that has background work behind it — which is most of them, even the ones marked `@MainActor` — doesn't get the same pass, because that background work is exactly what `@Observable` can't honestly track.

### One run, run by the Action Manager

An Action is one run, and it does not run itself. It holds no task and has no `cancel()`: the `ActionManager` owns the task that runs `execute()`, and cancelling goes through the manager.

```swift
@Observable @MainActor
final class ActionManager {
    static let shared = ActionManager()

    /// The Actions running now, in the order they were dispatched.
    private(set) var activeActions: [Action] = []
    /// The Actions that have ended, oldest first, up to a limit.
    private(set) var recentActions: [Action] = []

    /// Registers and starts `action`. Awaiting the returned task says *when*
    /// it ended; the Action's `status` and `error` say *how*.
    @discardableResult
    func dispatch(_ action: Action) -> Task<Void, Never> { … }

    /// Records the request on the Action and cancels its task.
    func cancel(_ action: Action) { … }
}
```

The manager drives the status from the task it owns:

- `.ready` becomes `.running(progress: .nan)` when `dispatch(_:)` starts the Action, and `updateProgress(_:)` keeps it there with a value.
- `execute()` returns: `.succeeded`.
- `execute()` throws `CancellationError` — typically from `Task.checkCancellation()` or a cancelled `sleep` — `.cancelled`, and `error` stays `nil`.
- `execute()` throws anything else: `.failed`, with the error in `action.error`.

The status says how the run ended; the error is not part of it. `action.error` is `nil` unless the status is `.failed`. Cancellation is cooperative: `isCancellationRequested` says a cancel was asked for, and an Action whose `execute()` returns anyway has still succeeded. <strong>A cancelled run must end with `CancellationError`.</strong> An Action that ends with an error of its own for "cancelled" — a sync client's cancelled case, say — is recorded as `.failed`; the conversion belongs as low as possible, in the manager or the client — <a href="/guide/05-9-cancellation">Chapter 5.9</a>.

The error an Action fails with is the app's error already. The manager it calls has mapped whatever went wrong below it into the domain's error — <a href="/guide/05-11-errors">Chapter 5.11</a> — and the Action lets it through unchanged, `CancellationError` included. It never maps, wraps or classifies an error itself.

`activeActions` is `@Observable`, so an activity list, a status badge, or a sidebar panel renders straight from it, and each Action's own `status` updates the row bound to it. An Action moves to `recentActions` when it ends. `ActionManager.shared` is reached directly, never injected — it is the one source of truth for what is in flight.

### Conflicts are declared, not checked ad hoc

Each Action declares a `scope`, and `dispatch(_:)` enforces conflicts from it centrally — a scope tied to one document blocks another Action with the same scope; scopes tied to different documents never block each other; some scopes never block anything. That single declaration replaces scattered "is something already running?" checks sprinkled through validators and controllers.

## Does this gesture need an Action?

The Action layer has real overhead — registration, conflict checks, a place to render progress. That cost is worth paying for something the user perceives as <em>an operation</em>; it's friction for an instant, local edit. The deciding question isn't "does this write persistent state?" — it's whether the user experiences it as something they're waiting for, tracking, or might want to undo.

<div class="table-wrap">
<table>
<thead><tr><th>Gesture</th><th>Direct call or Action?</th><th>Why</th></tr></thead>
<tbody>
<tr><td>Toggle a note's pinned flag</td><td><span class="pill">Direct call</span></td><td>Instant, local, no failure mode the user needs to see or act on.</td></tr>
<tr><td>Reorder notebooks in the sidebar</td><td><span class="pill">Direct call</span></td><td>Sub-100ms, no cross-flow coordination, nothing worth showing in an activity list.</td></tr>
<tr><td>Sync a notebook</td><td><span class="pill">Action</span></td><td>Runs over the network, can fail in ways the user must see, has identity — the user thinks "I synced this."</td></tr>
<tr><td>Delete a notebook</td><td><span class="pill">Action</span></td><td>Can cascade (unsynced notes, shared collaborators), benefits from undo, worth tracking if slow.</td></tr>
</tbody>
</table>
</div>

One grey zone is worth naming: a gesture that's a trivial local edit today can pick up a networked failure surface later — a note edit that starts syncing to a shared notebook, say. Promote it to an Action when the <em>durability of its failure modes</em> changes, whether or not its perceived latency does. Duration alone doesn't move the needle; what can now go wrong does.

The same test decides work that no gesture starts, read as "would this be an Action if a user had started it?" A sync the timer kicks off every half hour is; pruning finished activity rows, deriving tag counts or recording a telemetry event is not. <a href="/guide/04-background-controllers">Chapter 4</a> applies it.

## Manager function or Action?

A second, related line runs between the Model layer's manager functions and the Action layer sitting above them. The test is one question:

<div class="rule">
<span class="rule-label">The test</span>

<strong>Would two different Actions reasonably call this from inside their own `execute()`?</strong> If yes, it's a manager function — an atomic, reusable domain operation, even if it makes several calls under the hood. If no — if this is specifically the choreography of one particular user intent — it's an Action.

</div>

"Atomic" here is about conceptual unity, not call count. Syncing a notebook makes several network calls but is one cohesive operation — a manager function. Moving a note between notebooks also makes several calls, but it's specifically the sequence of unlinking, relinking, and re-indexing that one gesture needs — an Action.

```swift
final class MoveNoteAction: Action {
    let noteID: NoteID
    let source: Notebook
    let destination: Notebook

    override func execute() async throws {
        updateProgress(0.2)
        let note = try await NoteManager.shared(for: source).unlink(noteID)
        updateProgress(0.6)
        try await NoteManager.shared(for: destination).link(note)
        updateProgress(1.0)
    }
}
```

No composite "activity" type wraps the two manager calls. Cancelling the Action's task cascades into whichever `await` is currently in flight, and progress reports through the same `status` every other Action uses. The two calls live here and not inside a `NoteManager.move` because managers never call each other — <a href="/guide/05-3-the-manager">Chapter 5.3</a>'s rule. The choreography of a move is this Action's to show, and the two notebooks' managers run on two different environments' queues.

An Action carries no `result` either. What it produced is stored by the manager it called, and whoever needs it reads it there once the status is `.succeeded` — the same way a run with no Action around it, started by a background controller, leaves its result.

### Smell checks

- A manager function that posts a user-visible notification or registers undo has drifted into Action territory — post the notification and register undo in the Action, after the manager call returns.
- An Action that issues raw I/O instead of calling a manager function has drifted the other way — push that work down.
- An Action that bypasses its manager to read or write state directly breaks the single-funnel rule from <a href="/guide/05-model-layer">Chapter 5</a>. Go through the manager, always.
- A manager calling another manager has taken over an Action's job. Lift the sequence into the Action that needs it; if two managers keep needing the same step, that step is a job both can enqueue.
- A manager growing `isSyncRunning`-style in-flight flags is duplicating what the Action layer already knows — `ActionManager.activeActions` lists what is running. Track in-flight state on a manager only when a consumer that isn't an Action genuinely needs to query it; parallel bookkeeping drifts.
- An Action that calls back up into an Action Controller has inverted the dependency. Actions are Foundation-only and sit below controllers; a follow-on gesture — create a note, then open it — is composed in the Action Controller after the first operation returns.

## Showing an Action while it runs

A view that shows an operation while it runs takes one of two shapes, and the operation's lifetime decides which:

- <strong>The operation lives and dies with the view</strong> — a form's submit, one step of a setup window. The view controller holds a flow controller, which awaits the Action Controller's `async` function, keeps the state the view shows, and offers `cancel()`. Closing the view stops the operation, and no other surface shows it. That is <a href="/guide/07-6-flow-controllers">Chapter 7.6</a>.
- <strong>The operation outlives the view, or other surfaces show or cancel it</strong> — a sync that keeps going with its window closed, an import the activity list shows. The view holds the Action it was given and binds to its `status`: the result-window pattern in <a href="/guide/06-2-action-controllers">Chapter 6.2</a>.

Neither shape asks `ActionManager` which Action is "its" one. The first awaits the function it called; the second holds the Action it was handed.

<div class="seealso">
<strong>Ahead in this guide</strong>
Action Controllers — the entry point to a domain's operations and windows, and the only thing that dispatches an Action — are next: <a href="/guide/06-2-action-controllers">Chapter 6.2, Action Controllers</a>.
</div>
