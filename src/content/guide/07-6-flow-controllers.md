---
title: "Flow Controllers"
description: "A form's submit, a step in a setup sheet, an export the user can cancel: work the user starts on one screen and watches while it runs belongs to a flow controller. This subchapter covers what a flow controller does and what stays the view controller's, the task it keeps and the cancel it offers, when an operation belongs to a flow controller rather than to an Action the view binds to, and builds the sync account sheet end to end, the action flow controller inside it included."
order: 7
subOrder: 6
---

A flow controller runs one flow the user started on a screen — connecting an account, publishing a note, exporting a notebook — and keeps the state the view shows while it runs. It is one of the three controllers that write a screen's state, next to the view state controller of <a href="/guide/07-5-view-state-controllers">Chapter 7.5</a> and the component controller of <a href="/guide/07-7-component-controllers">Chapter 7.7</a>; <a href="/guide/07-4-view-state">Chapter 7.4</a> shows how a screen's state divides between them.

## What a flow controller does

A flow controller manages one flow for its view controller: it calls what the flow needs, can cancel it, takes the result, and hands it on as state for the view. It gives the view controller three things:

- <strong>The state of the flow</strong> — its value, which says whether the flow runs, how far it is, and how it failed.
- <strong>The outcome</strong> — the return value of its method.
- <strong>A way to stop it</strong> — `cancel()`, which cancels the task the controller keeps, with it whatever the flow awaits, and ends the run in the value.

The steps are whatever the flow needs: an action controller's `async` function, a manager function whose answer is used and then gone, an external tool. One rule is fixed: <strong>a step that changes the model is an action controller's `async` function</strong> — <a href="/guide/06-2-action-controllers">Chapter 6.2</a>. A flow controller never builds an Action, dispatches one, or calls a manager to change something. A flow controller whose flow is an action controller's is called an <strong>action flow controller</strong>; the name is for the common case, and the rules are the same.

<div class="table-wrap">
<table>
<thead><tr><th>Flow</th><th>What the flow controller calls</th></tr></thead>
<tbody>
<tr><td>Connecting a sync account from the account form</td><td>The sync action controller's function for connecting — an action flow controller</td></tr>
<tr><td>Publishing the note on screen</td><td>The note action controller's function for publishing, which hands back the public link</td></tr>
<tr><td>Checking whether a sync server can be reached</td><td>A manager function whose answer is used and then gone</td></tr>
<tr><td>Exporting a notebook to a folder</td><td>The manager's export, once per note, reporting progress between them</td></tr>
<tr><td>Converting a note with an external tool and waiting for it</td><td>The tool</td></tr>
</tbody>
</table>
</div>

It reacts to a result by recording it, in its value and in what its method returns. What follows from the result — closing the window, moving to the next step, asking the user something — is the view controller's. A type that does one run of work and returns the result — an OAuth exchange that opens the browser, waits for the redirect and trades the code — is not a flow controller. It keeps no state for a view; it is a step a flow controller awaits.

## Its method, its task and its value

A flow controller has one `async` method per flow, and its shape is the same every time:

- <strong>The view controller starts it</strong> when the user asks, in a task it does not keep. It stops the flow through `cancel()` alone.
- <strong>The flow controller keeps the task.</strong> The method runs the work in a task the controller holds, and `cancel()` cancels that task. This is the view layer's rule that whoever runs work keeps its task — <a href="/guide/07-the-view-layer">Chapter 7</a>; the view controller keeps none.
- <strong>A second run is refused while one runs.</strong> The value decides that, in the transition that begins a run.
- <strong>Its state is a value type</strong> with the steps as `mutating` transitions, held as `@Tracked private(set)`. The view controller watches it; the flow controller watches nothing — <a href="/guide/07-8-state-observing">Chapter 7.8</a>.
- <strong>The result goes two ways.</strong> What the view shows goes into the value; what the view controller must act on is the return value. A cancelled run returns like one that did not succeed.

## When the work belongs to the view

A view that shows an operation while it runs uses one of two shapes, chosen by whose lifetime the operation has:

- <strong>The operation lives and dies with the view</strong> — a form's submit, a step in a setup sheet. The view controller holds a flow controller, which awaits the action controller's `async` function, keeps the state the view shows and offers `cancel()`. Closing the view stops the operation, and no other surface shows it.
- <strong>The operation outlives the view, or other surfaces show or cancel it</strong> — a sync that keeps running with its window closed, an import the sidebar shows. The view holds the Action and binds to its `status` — <a href="/guide/06-1-actions">Chapter 6.1</a>, with the running Action listed among the activities of <a href="/guide/05-6-progress-and-activities">Chapter 5.6</a>. That is not view state, and there is no flow controller.

Neither shape asks the action manager for "its" action. The first awaits the function it called; the second holds the Action it was given.

## Example: a form with an async submit

The user edits fields and presses a button; the screen then does something that takes time. Meanwhile the fields are locked and progress shows. Afterwards the window closes or an error shows.

Not this example: the screen only shows data — loaded data, <a href="/guide/07-5-view-state-controllers">Chapter 7.5</a>. Submitting is instant and cannot fail — no controller and no activity; the view controller acts on `onSubmit` directly. The edits must commit or roll back as one unit against a persistent store — that is an editing scratchpad on the model's side, <a href="/guide/05-10-core-data-models">Chapter 5.10</a>. And a long-running operation with progress and no fields is the same flow controller without the form — <a href="/guide/07-12-screen-examples">Chapter 7.12</a> builds one.

The sheet that connects a sync account has two writers, so it has two state objects. Submitting changes the model — it stores the account — so the controller behind it is an <strong>action flow controller</strong>: the operation itself is the sync action controller's `async` function, and the flow controller only runs it for this sheet. Here is one run, and one cancel, before the code:

<figure class="diagram">
<svg viewBox="0 0 760 560" role="img" aria-label="Sequence diagram of the sync account sheet with four lifelines: the view controller SyncAccountViewController, the flow controller SyncAccountConnectionController, the action controller SyncActionController, and the ConnectSyncAccountAction. The view reports onSubmit to the view controller, which calls connect(with:) on the flow controller in a task it forgets. The connection value moves from idle to connecting. In accent, the flow controller calls the action controller's connect(with:) in a task it keeps, shown as an accent bar on its lifeline for as long as the run lasts. The action controller dispatches the Action; when the Action ends, the action controller returns or throws, the value moves from connecting to finished or failed, and the flow controller returns true or false to the view controller, which closes the sheet on true. Below a divider, the cancel path: the view reports onCancel, the view controller calls cancel() on the flow controller, the flow controller cancels its kept task in accent, which cancels the action controller's function and with it the Action, and the value moves from connecting back to idle.">
<defs>
<marker id="arrFlowCtl" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
<path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
</marker>
<marker id="arrFlowCtlAccent" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
<path d="M0,0 L10,5 L0,10 z" fill="var(--accent)"/>
</marker>
</defs>
<rect x="30" y="20" width="160" height="46" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="110" y="40" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">View controller</text>
<text x="110" y="56" text-anchor="middle" font-family="var(--font-mono)" font-size="9" opacity="0.7">SyncAccountViewController</text>
<rect x="205" y="20" width="190" height="46" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="300" y="40" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">Flow controller</text>
<text x="300" y="56" text-anchor="middle" font-family="var(--font-mono)" font-size="9" opacity="0.7">SyncAccountConnectionController</text>
<rect x="410" y="20" width="140" height="46" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="480" y="40" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">Action controller</text>
<text x="480" y="56" text-anchor="middle" font-family="var(--font-mono)" font-size="9" opacity="0.7">SyncActionController</text>
<rect x="565" y="20" width="170" height="46" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="650" y="40" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">Action</text>
<text x="650" y="56" text-anchor="middle" font-family="var(--font-mono)" font-size="9" opacity="0.7">ConnectSyncAccountAction</text>
<line x1="110" y1="66" x2="110" y2="545" stroke="currentColor" stroke-width="1" stroke-dasharray="3 4" opacity="0.45"/>
<line x1="300" y1="66" x2="300" y2="545" stroke="currentColor" stroke-width="1" stroke-dasharray="3 4" opacity="0.45"/>
<line x1="480" y1="66" x2="480" y2="545" stroke="currentColor" stroke-width="1" stroke-dasharray="3 4" opacity="0.45"/>
<line x1="650" y1="66" x2="650" y2="545" stroke="currentColor" stroke-width="1" stroke-dasharray="3 4" opacity="0.45"/>
<circle cx="12" cy="100" r="3" fill="currentColor"/>
<line x1="12" y1="100" x2="107" y2="100" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrFlowCtl)"/>
<text x="18" y="93" font-family="var(--font-mono)" font-size="10.5">onSubmit</text>
<line x1="110" y1="140" x2="292" y2="140" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrFlowCtl)"/>
<text x="205" y="119" text-anchor="middle" font-family="var(--font-mono)" font-size="10" opacity="0.7">in a task it forgets</text>
<text x="205" y="133" text-anchor="middle" font-family="var(--font-mono)" font-size="10.5">connect(with:)</text>
<text x="292" y="172" text-anchor="end" font-family="var(--font-mono)" font-size="9.5" opacity="0.8">connection: idle → connecting</text>
<rect x="295" y="198" width="10" height="114" rx="2" fill="none" stroke="var(--accent)" stroke-width="1.8"/>
<line x1="305" y1="210" x2="477" y2="210" stroke="var(--accent)" stroke-width="1.8" marker-end="url(#arrFlowCtlAccent)"/>
<text x="390" y="189" text-anchor="middle" font-family="var(--font-mono)" font-size="10" fill="var(--accent)">in a task it keeps</text>
<text x="390" y="203" text-anchor="middle" font-family="var(--font-mono)" font-size="10.5">connect(with:)</text>
<line x1="480" y1="240" x2="647" y2="240" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrFlowCtl)"/>
<text x="565" y="233" text-anchor="middle" font-family="var(--font-mono)" font-size="10.5">dispatches</text>
<line x1="650" y1="276" x2="483" y2="276" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5 4" marker-end="url(#arrFlowCtl)"/>
<text x="565" y="269" text-anchor="middle" font-family="var(--font-mono)" font-size="10.5">ends</text>
<line x1="480" y1="306" x2="308" y2="306" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5 4" marker-end="url(#arrFlowCtl)"/>
<text x="390" y="299" text-anchor="middle" font-family="var(--font-mono)" font-size="10.5">returns or throws</text>
<text x="290" y="334" text-anchor="end" font-family="var(--font-mono)" font-size="9.5" opacity="0.8">connection: connecting</text>
<text x="290" y="347" text-anchor="end" font-family="var(--font-mono)" font-size="9.5" opacity="0.8">→ finished · failed</text>
<line x1="295" y1="372" x2="113" y2="372" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5 4" marker-end="url(#arrFlowCtl)"/>
<text x="205" y="365" text-anchor="middle" font-family="var(--font-mono)" font-size="10.5">returns true · false</text>
<text x="118" y="394" font-family="var(--font-mono)" font-size="10" opacity="0.7">on true, closes the sheet</text>
<line x1="10" y1="418" x2="750" y2="418" stroke="currentColor" stroke-width="1.2" stroke-dasharray="4 5" opacity="0.5"/>
<text x="390" y="411" text-anchor="middle" font-family="var(--font-mono)" font-size="10" opacity="0.65">or, while it connects</text>
<circle cx="12" cy="448" r="3" fill="currentColor"/>
<line x1="12" y1="448" x2="107" y2="448" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrFlowCtl)"/>
<text x="18" y="441" font-family="var(--font-mono)" font-size="10.5">onCancel</text>
<line x1="110" y1="476" x2="297" y2="476" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrFlowCtl)"/>
<text x="205" y="469" text-anchor="middle" font-family="var(--font-mono)" font-size="10.5">cancel()</text>
<line x1="300" y1="502" x2="477" y2="502" stroke="var(--accent)" stroke-width="1.8" marker-end="url(#arrFlowCtlAccent)"/>
<text x="390" y="495" text-anchor="middle" font-family="var(--font-mono)" font-size="10.5" fill="var(--accent)">task.cancel()</text>
<line x1="480" y1="528" x2="647" y2="528" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrFlowCtl)"/>
<text x="565" y="521" text-anchor="middle" font-family="var(--font-mono)" font-size="10.5">cancels</text>
<text x="292" y="522" text-anchor="end" font-family="var(--font-mono)" font-size="9.5" opacity="0.8">connection: connecting → idle</text>
</svg>
<figcaption>The view controller starts <code>connect(with:)</code> in a task it forgets and acts only on what the method returns. The task that matters, in accent, is the one the flow controller keeps around the action controller's call: <code>cancel()</code> cancels it, and the cancellation reaches the Action. Every change to what the view shows is a transition on the <code>SyncAccountConnection</code> value.</figcaption>
</figure>

The user writes the form:

```swift
// The user edits it.
@Observable @MainActor
final class SyncAccountForm {
    var server = ""
    var token = ""

    var isComplete: Bool { !server.isEmpty && !token.isEmpty }

    func credentials() -> SyncCredentials {
        SyncCredentials(server: server.trimmingCharacters(in: .whitespaces), token: token)
    }
}
```

The flow controller writes how connecting is going — a value, with every decision a transition on it:

```swift
// The view only reads it.
struct SyncAccountConnection: Equatable {
    enum Activity: Equatable {
        case connecting
        case failed(any Error)   // the app's error, as it arrived

        // Two failures are the same when their domain and code are.
        static func == (lhs: Activity, rhs: Activity) -> Bool {
            switch (lhs, rhs) {
            case (.connecting, .connecting):
                true
            case let (.failed(lhs), .failed(rhs)):
                (lhs as NSError).domain == (rhs as NSError).domain && (lhs as NSError).code == (rhs as NSError).code
            default:
                false
            }
        }
    }

    private(set) var activity: Activity?

    init(activity: Activity? = nil) {
        self.activity = activity
    }

    var isRunning: Bool {
        if case .connecting = activity { true } else { false }
    }

    var failure: (any Error)? {
        if case .failed(let error) = activity { error } else { nil }
    }

    /// Starts a run. False while one runs — a second submit is refused.
    mutating func begin() -> Bool {
        guard !isRunning else { return false }
        activity = .connecting
        return true
    }

    mutating func finish() {
        guard isRunning else { return }
        activity = nil
    }

    /// Records a failure. Nothing after `cancel()`, and a cancellation is no failure.
    mutating func fail(with error: Error) {
        guard isRunning else { return }
        activity = error is CancellationError ? nil : .failed(error)
    }

    mutating func cancel() {
        guard isRunning else { return }
        activity = nil
    }

    /// Clears a failure; a running connection is left alone.
    mutating func reset() {
        guard !isRunning else { return }
        activity = nil
    }
}

// Runs the operation for this sheet, keeps its task, and is the value's only writer.
// Decides nothing.
@MainActor
final class SyncAccountConnectionController {
    @Tracked private(set) var connection: SyncAccountConnection

    func connect(with credentials: SyncCredentials) async -> Bool
    func cancel()   // stops the work and what the view shows
    func reset()
}
```

The failure is held as the error it arrived as, `any Error`. It is the app's own error — a `SyncError`, mapped where the server's answer entered the model layer — and it carries its own texts. The value doesn't map it again or turn it into a failure type of its own; `Error` isn't `Equatable`, so the activity compares two failures by domain and code. <a href="/guide/05-11-errors">Chapter 5.11</a> covers where that mapping happens and what the texts are.

The view takes one of each — the form to edit, the value to read — and two intents:

```swift
struct SyncAccountFormView: View {
    @Bindable var form: SyncAccountForm             // edited
    var connection: SyncAccountConnection           // read
    var onSubmit: () -> Void
    var onCancel: () -> Void

    private var canSubmit: Bool {
        form.isComplete && !connection.isRunning
    }

    var body: some View { /* fields bound to $form, disabled while connection.isRunning; inlineMessage under them */ }

    // The two failures the sheet expects get its own wording, by code; the rest
    // show the error's description. Nothing here maps the error again.
    func inlineMessage(for error: any Error) -> String {
        switch (error as? SyncError)?.code {
        case .unauthorized:
            "The server didn’t accept the token. Check that it’s still valid."
        case .noConnection:
            "The server can’t be reached. Check the address and your connection."
        default:
            error.localizedDescription
        }
    }
}
```

The view controller owns both and moves values between them. It keeps no task:

```swift
@StateObserving
final class SyncAccountViewController: NSViewController {
    private let form = SyncAccountForm()
    private let connectionController = SyncAccountConnectionController()
    private var hostingView: NSHostingView<SyncAccountFormView>!

    override func loadView() {
        hostingView = NSHostingView(rootView: SyncAccountFormView(
            form: form,
            connection: connectionController.connection,
            onSubmit: { [weak self] in self?.submit() },
            onCancel: { [weak self] in self?.cancel() }
        ))
        view = hostingView
    }

    func observeState() {
        // REACT — an edit to the server makes a shown failure stale.
        observations.observe({ [weak self] in self?.form.server }, perform: { [weak self] in
            self?.connectionController.reset()
        })
        // RENDER — assign the value in place on the hosted view.
        observations.track { [weak self] in self?.updateConnection() }
    }

    private func updateConnection() {
        hostingView.rootView.connection = connectionController.connection
    }

    private func submit() {
        let credentials = form.credentials()
        Task { [weak self] in
            if await self?.connectionController.connect(with: credentials) == true {
                self?.close()
            }
        }
    }

    private func cancel() {
        if connectionController.connection.isRunning {
            connectionController.cancel()
        } else {
            close()
        }
    }
}
```

- <strong>Two writers, two objects.</strong> The user writes the form; the controller writes the connection. Neither knows the other.
- <strong>`@Bindable` for what the user edits, a plain `var` for what the view only reads.</strong> The view controller sets the value on the root view from a tracked updater — <a href="/guide/07-2-hosting-swiftui">Chapter 7.2</a>.
- <strong>Only the controller can change the connection:</strong> the transitions are `mutating` and the property is `private(set)`. The view controller calls `cancel()` and `reset()` on the controller, never a transition on the value.
- <strong>The flow controller gets what it needs per call.</strong> The view controller reads the credentials from the form and passes them to `connect(with:)`; the flow controller never holds the form — <a href="/guide/07-5-view-state-controllers">Chapter 7.5</a> has the rules that span two objects.
- <strong>`canSubmit` needs both objects and is only for display</strong>, so it is a private computed property on the view.
- <strong>The view words the failure by its code</strong> where the sheet has something better to say inline, and shows the error's own description for the rest. Switching on `SyncError.code` is reading the error, not mapping it.
- <strong>Closures are intents.</strong> A changed field is not reported; the view controller observes the form and calls `reset()`.
- <strong>One Cancel intent</strong>, interpreted by the view controller: stop the running work, or close.
- <strong>Two routes for the result.</strong> Progress and failure go into the value the view shows; what the view controller acts on is the return value. The connected account is in the model, so nothing else is handed back.
- <strong>The view controller keeps no task.</strong> It starts `connect(with:)` in a task it forgets and stops the flow through `cancel()` alone. A cancelled run returns `false`, so the task has nothing left to do.
- A preview needs no controller: `SyncAccountFormView(form: SyncAccountForm(), connection: .init(activity: .connecting), onSubmit: {}, onCancel: {})`.

### Inside the action flow controller

```swift
@MainActor
final class SyncAccountConnectionController {
    @Tracked private(set) var connection = SyncAccountConnection()
    private var task: Task<Void, Error>?

    /// True once the account is connected and stored; false when connecting
    /// failed or was cancelled.
    func connect(with credentials: SyncCredentials) async -> Bool {
        guard connection.begin() else { return false }
        let task = Task {
            try await SyncActionController.shared.connect(with: credentials)
        }
        self.task = task

        let result = await task.result
        guard !task.isCancelled else { return false }
        switch result {
        case .success:
            connection.finish()
            return true
        case .failure(let error):
            connection.fail(with: error)
            return false
        }
    }

    func cancel() {
        task?.cancel()
        task = nil
        connection.cancel()
    }

    func reset() {
        connection.reset()
    }
}
```

- <strong>One call changes the model:</strong> the action controller's `async` function from <a href="/guide/06-2-action-controllers">Chapter 6.2</a>. The flow controller builds no Action and calls no manager; verifying the credentials and storing the account are the Action's steps.
- <strong>`cancel()` reaches the Action through the task.</strong> Cancelling the task cancels the awaited function, which cancels the Action it dispatched — and the cancellation reaches the manager call the Action is awaiting, <a href="/guide/05-9-cancellation">Chapter 5.9</a>.
- <strong>The answer of a cancelled run is dropped</strong> by the check on its own task. By then the value may show a newer run, which that answer must not end.
- <strong>Everything it decides is a transition</strong> on `SyncAccountConnection`: whether a run may begin, and whether an answer still counts. What went wrong is not decided here: the error arrives already mapped into `SyncError`, and the value holds it as it is.

<strong>Variations.</strong> A follow-up question — trust this certificate? — makes `connect(with:)` return an enum instead of a `Bool`, with a case the view controller answers by presenting an alert and running again. Several steps become one `Activity` case per step the view shows, and a transition that moves on. A form that edits something stored keeps the original as a `let` next to the edited copy. And a submit that changes nothing in the model — can this server be reached? — is a plain flow controller: it awaits the manager's function in place of the action controller's, and may hand the answer back as its return value; everything else stays.

## The rules

The example shows every rule a flow controller follows. Stated once, for any flow:

- <strong>A step that changes the model is an action controller's `async` function.</strong> The flow controller never builds an Action, dispatches one, or calls a manager to change something — <a href="/guide/03-the-controller-layer">Chapter 3</a>'s rule that an operation goes through its action controller, whoever starts it.
- <strong>It decides nothing.</strong> Every decision is a transition on its value or a function on a model type, and those are tested. A controller that is hard to test because it talks to a network or an external process must not contain decisions: move each one — is this a failure the user can answer? does this result belong to the expected account? — into the value it writes, and let the controller only call them in order.
- <strong>It holds a failure as the error it received:</strong> the app's error, mapped where it entered the model layer. Neither the flow controller nor its value maps it again or turns it into a type of its own — <a href="/guide/05-11-errors">Chapter 5.11</a>.
- <strong>It observes nothing.</strong> No `observeState()`, no `@StateObserving`, no subscription. The view controller observes whatever makes the screen stale and calls the flow controller — <a href="/guide/07-5-view-state-controllers">Chapter 7.5</a>, <em>Who observes</em>.
- <strong>It sits above the Foundation/AppKit line</strong>, because it may call an action controller. The value it writes is Foundation-only.

<div class="rule">
<span class="rule-label">The rule</span>

A flow controller runs one flow for one view: it awaits the steps, keeps the task, offers `cancel()`, and records the run in a value whose transitions are every decision. A step that changes the model is an action controller's `async` function. The view controller starts the flow in a task it forgets, stops it only through `cancel()`, and acts on what the method returns, never on state it reads after the `await`.

</div>

## Naming and where it lives

- <strong>The value is named for what it represents:</strong> `SyncAccountConnection` for how connecting is going, `NotebookExport` for how an export is going. The form beside it is named the same way: `SyncAccountForm` for what the user fills in.
- <strong>The controller is named for the value it writes</strong> — `SyncAccountConnectionController` writes `SyncAccountConnection`, `NotebookExportController` writes `NotebookExport`.
- <strong>A role word in a name must be true.</strong> A `…FlowController` is a flow controller. A type that does the work itself — one run that returns a result — is not named a controller.
- <strong>One flow controller per concern.</strong> A view controller may own several flow controllers and loaders for independent concerns, route its signals to them, and read all their state in its updaters — <a href="/guide/07-12-screen-examples">Chapter 7.12</a>, <em>Several concerns on one screen</em>.
- <strong>One file each, next to the screen.</strong> A flow controller serves exactly one screen, so it and its value live in that screen's folder under `UI/Screens/`, per <a href="/guide/01-1-project-layout">Chapter 1.1</a>.

## What gets tests

The value's transitions get unit tests, as a plain value: no controller, no `await`. Cover what a flow predictably gets wrong — a second run is refused, an answer after a cancel leaves no error, a cancellation is not a failure. <a href="/guide/09-6-testing-each-layer">Chapter 9.6</a> shows the tests. The flow controller gets none: it only sequences, and every decision it relies on is a transition it calls.

For the sync account sheet that is:

- <strong>Unit tests</strong> for the transitions of `SyncAccountConnection` and the form's rules, as plain values. The flow controller, the view controller, the view and `canSubmit` get none. The Action behind `SyncActionController.connect(with:)` has its own tests, and how the server's errors map into `SyncError` is tested once, on the error type, not per screen.
- <strong>Previews</strong> of the form empty and complete, connecting, and failed — one per failure the view words differently.
- <strong>By hand</strong>, connecting an account through to the closed sheet, cancelling while it connects, and connecting with the network off. A server error that is hard to produce by hand is covered by the test of how `SyncError` maps it and the preview that shows it.

<a href="/guide/09-1-which-tests-to-write">Chapter 9.1</a> has the general split between unit tests, previews and running the flow.

## Check before you finish

- Does the view controller keep the task of a flow, or cancel anything but the flow's controller?
- Does the view controller read state after an `await` to learn how a flow ended, instead of using its return value?
- Does the view controller call a transition on the value, instead of `cancel()` or `reset()` on the controller?
- Does a flow controller build an Action or call a manager to change the model, instead of awaiting an action controller?
- Does a flow controller or its value map an error, or define a failure type of its own, instead of holding the app's error as it came?
- Does a flow controller observe anything, or hold the form instead of receiving what it needs per call?
- Is a second run refused while one runs, and does a cancelled run's answer leave the value alone?
- Does the flow controller decide anything that isn't a transition on its value?

<div class="seealso">
<strong>Ahead in this guide</strong>
The other controller that writes view state for a reusable control, and observes for itself, is the component controller: <a href="/guide/07-7-component-controllers">Chapter 7.7</a>. A long-running export with progress and cancel, and a publish flow next to a loaded note, are built in <a href="/guide/07-12-screen-examples">Chapter 7.12</a>. The action controller's <code>async</code> function the flow awaits is <a href="/guide/06-2-action-controllers">Chapter 6.2</a>, and how cancellation reaches the manager is <a href="/guide/05-9-cancellation">Chapter 5.9</a>.
</div>
