---
title: "Action Controllers"
description: "An Action Controller is the entry point to its domain's operations and windows — the one place a gesture, a view's flow controller, or a background controller goes to run an operation. This subchapter covers the four kinds of functions it offers, the async function every operation exists as, and where an operation's result ends up once it finishes."
order: 6
subOrder: 2
---

An Action Controller is the entry point to its domain's operations and windows — the one place a gesture, a view's flow controller, or a background controller goes to run an operation. This subchapter covers the four kinds of functions it offers, the async function every operation exists as, and where an operation's result ends up once it finishes.

## The entry point to a domain

An Action Controller sits above the Foundation/AppKit boundary from <a href="/guide/01-getting-started">Chapter 1</a>, because it presents dialogs and opens windows. It collects input, builds an Action from it, and dispatches it through `ActionManager.shared` — <a href="/guide/06-1-actions">Chapter 6.1</a>. Everything downstream of that dispatch is Foundation-only again. It also opens the windows that belong to its domain, so that every place that shows such a window — a menu item, a toolbar button, a URL the app was asked to open — calls one function.

Whoever starts an operation that changes the model goes through this one object: a menu item, a view's flow controller, a background controller. That is the second of the rules across the roles in <a href="/guide/03-the-controller-layer">Chapter 3</a>, and it is why the controller offers each operation in a shape every one of those callers can use.

## Four kinds of functions

<div class="table-wrap">
<table>
<thead><tr><th>Kind</th><th>What it does</th><th>Returns</th><th>Who handles the outcome</th></tr></thead>
<tbody>
<tr><td><strong>Show a window</strong></td><td>Opens a window of the domain, or brings the open one to the front. Runs no operation.</td><td>At once</td><td>There is no outcome. The window runs its operations itself, through flow controllers.</td></tr>
<tr><td><strong><code>async</code> function</strong></td><td>Runs one operation. Takes its input ready, as parameters, and shows no dialog.</td><td>When the operation and its follow-up work are done. Throws the failure, and <code>CancellationError</code> for a cancelled run.</td><td>The caller: a view's flow controller, a background controller, any other <code>async</code> caller. Cancelling the calling task cancels the operation.</td></tr>
<tr><td><strong>Fire-and-forget entry</strong></td><td>Starts an operation for a gesture that needs no further input — a menu item, a toolbar button. Calls the <code>async</code> function in a task it does not keep.</td><td>At once</td><td>The Action Controller, which presents the error. Whatever shows the Action cancels it with <code>ActionManager.shared.cancel(_:)</code>.</td></tr>
<tr><td><strong>Entry that asks first</strong></td><td>Asks the user to confirm or fill in details, in a dialog or a sheet, then starts the operation with that input like a fire-and-forget entry.</td><td>At once</td><td>As for the fire-and-forget entry.</td></tr>
</tbody>
</table>
</div>

<strong>Every operation exists as the `async` function; the two entries are built on top of it.</strong> An operation no gesture starts directly — one only a background controller runs — has only the `async` function. Showing a window is not an operation: there is no Action and nothing to await, and it lives here only so that one function decides what happens when the window is already open.

One distinction trips people up. <strong>A dialog that stays open while the work runs is a window, not an entry that asks first.</strong> An entry that asks first closes its dialog and then starts the operation: New Notebook asks for a name, the sheet closes, and the Action runs and shows wherever Actions show. A form that stays open to show progress and offer Cancel — connecting a sync account, say — is opened by the window function, and the form runs the operation through a flow controller that awaits the `async` function. Both can end in the same `async` function; one operation can be reached both ways.

## The async function and the entries on top

```swift
// NotebookApp/ActionControllers/Sync/SyncActionController.swift
@MainActor
final class SyncActionController {
    static let shared = SyncActionController()

    // MARK: - Windows

    /// Shows the sync account window, or brings the open one to the front.
    @objc func showSyncAccount(_ sender: Any?) {
        SyncAccountWindowController.shared.showWindow(sender)
    }

    // MARK: - Entries

    /// Fire-and-forget entry: syncs the notebook and shows what went wrong.
    func startSync(of notebook: Notebook) {
        Task {
            do {
                try await sync(notebook)
            } catch {
                present(error)
            }
        }
    }

    /// Entry that asks first: confirms, then disconnects and shows what went wrong.
    @objc func disconnectAccount(_ sender: Any?) {
        Task {
            guard await confirmDisconnect() else {
                return
            }
            do {
                try await disconnectAccount()
            } catch {
                present(error)
            }
        }
    }

    // MARK: - Operations

    /// Syncs `notebook` and returns once its notes are stored.
    func sync(_ notebook: Notebook) async throws {
        try await perform(SyncNotebookAction(notebook: notebook))
    }

    /// Connects the sync account and returns once it is stored.
    func connect(with credentials: SyncCredentials) async throws {
        try await perform(ConnectSyncAccountAction(credentials: credentials))
    }

    /// Disconnects the sync account and returns once its local state is cleared.
    func disconnectAccount() async throws {
        try await perform(DisconnectSyncAccountAction())
    }

    /// Runs `action` and returns when it has ended. Cancelling the calling task cancels the Action.
    private func perform(_ action: Action) async throws {
        let execution = ActionManager.shared.dispatch(action)
        await withTaskCancellationHandler {
            await execution.value
        } onCancel: {
            Task { @MainActor in ActionManager.shared.cancel(action) }
        }
        if action.status == .cancelled {
            throw CancellationError()
        }
        if let error = action.error {
            throw error
        }
    }

    /// Presents what went wrong. A cancelled run shows nothing.
    private func present(_ error: Error) {
        guard !(error is CancellationError) else {
            return
        }
        NSApp.presentError(error)
    }
}
```

What the shape guarantees:

- <strong>The `async` function is the operation.</strong> An entry only adds collecting the input and presenting the error, so the two cannot drift apart.
- <strong>It says how the operation ended by returning or throwing</strong>, a cancelled one with `CancellationError`. What the operation stored is in the model and is not handed back. It returns a value only when the answer is not model state — the token a sign-in produced, the addresses a server accepted.
- <strong>It throws the error the Action ended with, unchanged.</strong> That error is the app's error already, mapped once in the model layer — <a href="/guide/05-11-errors">Chapter 5.11</a> — so the Action Controller doesn't map, wrap or classify it. A function that calls a manager directly, with no Action, passes the manager's error on the same way.
- <strong>It presents nothing.</strong> Its caller shows the failure its own way: a flow controller in the state its view reads, an entry in an alert, a background controller not at all.
- <strong>Follow-up work that belongs to the operation runs in it</strong>, after the Action has ended. The function runs to its end even when its task was cancelled, which makes it the place to bring the model back in line after a cancelled run whose outcome is uncertain — a push the sync server may already have accepted.
- <strong>Not every `async` function dispatches an Action.</strong> Work that passes the test in <a href="/guide/06-1-actions">Chapter 6.1</a> runs as an Action; a small local write calls the manager; a step on the platform, such as opening the browser and waiting for its redirect, is done by the function itself. In each case the function only sequences, and what it calls is tested.
- <strong>It is the manager's shape one layer up.</strong> `dispatch(_:)` hands back a `Task`, the way a runner's `run` does; the public surface on top of it is plain `async`, and the caller's task is the one cancel handle — the same rule <a href="/guide/05-9-cancellation">Chapter 5.9</a> sets for a manager's public methods, with `withTaskCancellationHandler` as the bridge.

A follow-on gesture is composed here too. When creating a note should open it, the entry awaits the create operation and then opens the note — never the Action, which is Foundation-only and never calls back up into an Action Controller.

## A window that shows the Action

The second shape from <a href="/guide/06-1-actions">Chapter 6.1</a> — an operation that outlives its view — opens its window before the Action has finished:

1. The Action Controller dispatches the Action and opens the result window at once, with a loading view controller as its content.
1. The loading view controller renders `action.status` into its view's state — a progress bar, a spinner, a Cancel button that calls `ActionManager.shared.cancel(_:)` with the Action.
1. The window controller observes `action.status`, re-arming on each change, per <a href="/guide/07-8-state-observing">Chapter 7.8</a>.
1. On `.succeeded`, it fetches the result from the domain manager, builds view state from it, and swaps the content in.
1. On `.failed` or `.cancelled`, the loading view stays: its label becomes the terminal message, the error's own text when it failed, and Cancel becomes Close.

Results live on the manager, not on the Action — the Action stays focused on lifecycle, and a background-triggered run of the same work, with no Action around it at all, produces and caches a result the same way. That background-triggered case is exactly what a background controller does — see <a href="/guide/04-background-controllers">Chapter 4</a>. A decision the user makes in the result window goes through the manager too, which stores it on the entity and posts its notification, so every window showing the same notebook re-reads the same answer.

<div class="seealso">
<strong>Ahead in this guide</strong>
Validators — the precondition checks a view controller uses to enable or disable the menu items and buttons that reach these entries — get their own subchapter next: <a href="/guide/06-3-action-validation">Chapter 6.3, Action Validation</a>. The flow controller that awaits the <code>async</code> function for a view is <a href="/guide/07-6-flow-controllers">Chapter 7.6</a>; the jobs and the runner used throughout Actions are covered properly in <a href="/guide/05-4-jobs">Chapter 5.4</a> and <a href="/guide/05-5-runners-and-scheduling">Chapter 5.5</a>.
</div>
