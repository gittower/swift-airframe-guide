---
title: "View State"
description: "A screen has no single view state object. It has one object per writer: what the user edits, what a controller loads, how a running operation is going, what the view controller derives. This subchapter is the entry point for structuring a screen — which state objects it needs, what kind each one is, which controller writes it, how it reaches the view and what the view reports back — with the loaded-data pair, the most common shape, worked through in full."
order: 7
subOrder: 2
---

A screen has no single view state object. It has one object per writer: what the user edits, what a controller loads, how a running operation is going, what the view controller derives. This subchapter is the entry point for structuring a screen — which state objects it needs, what kind each one is, which controller writes it, how it reaches the view and what the view reports back — with the loaded-data pair, the most common shape, worked through in full. The other shapes are built end to end in <a href="/guide/07-7-screen-examples">Chapter 7.7</a>.

## What never changes

Every screen has the same three parts, whatever it does:

- <strong>The view controller coordinates.</strong> It owns the state and the controllers, decides when things load or run, receives what the user wants, and presents alerts and sheets. It is the only part that knows all the others.
- <strong>The view renders and reports.</strong> It receives state and closures, nothing else. It never calls a manager, builds an Action, or holds a controller.
- <strong>State sits between them.</strong> How many objects it is, and what they are called, depends on the screen.

Everything below is about the third part.

## One object per writer

Structuring a screen's state is seven decisions, in this order:

1. <strong>Does anything change after the view appears?</strong> If not, there is no state object. The view controller passes plain values to the view once.
2. <strong>List what the view needs, and for each piece name who writes it.</strong> The writer is the user (through the view), a controller that loads or runs something, or the view controller itself.
3. <strong>Give each writer its own object.</strong> Don't merge pieces with different writers into one object so the view gets a single parameter, and don't let one state object hold a reference to another. Pieces with the same writer that change together stay together.
4. <strong>Choose the kind of each piece</strong> from the first table below.
5. <strong>Choose the controller, if a piece needs one</strong>, from the second.
6. <strong>Decide what the view reports back:</strong> closures for what the user wants done, bindings for what the user edits.
7. <strong>Find the screen's shape</strong> in the table at the end of this subchapter and follow that example.

<div class="rule">
<span class="rule-label">The rule</span>

One object per writer. A state object never has two writers and never holds a reference to another state object; where two of them have to meet, the view controller routes between them.

</div>

## Kinds of state

A state object the view gets is a <strong>view state model</strong>. It is <strong>read-write</strong> when the user edits it and <strong>read-only</strong> when the view only shows it; who writes it decides which.

<div class="table-wrap">
<table>
<thead><tr><th>Kind</th><th>Who writes it</th><th>What holds it</th><th>How it reaches the view</th></tr></thead>
<tbody>
<tr><td><strong>Fixed input</strong></td><td>Nobody, after creation</td><td>A plain <code>let</code> on the view controller or the view</td><td>Passed once.</td></tr>
<tr><td><strong>Read-write: state the user edits</strong> — text, toggles, pickers, selection, a draft</td><td>The user, through the view. A component controller that owns it fills it from the store</td><td>An <code>@Observable</code> class that carries its own rules: is it complete, is it valid, what does it produce</td><td>By reference; <code>@Bindable</code> in SwiftUI.</td></tr>
<tr><td><strong>Read-only, small</strong> — an activity, a status, a few flags</td><td>One controller, or the view controller</td><td>A value type that carries its own rules, held by its writer as a <code>@Tracked private(set)</code> property</td><td>The view controller sets it on the view from a tracked updater.</td></tr>
<tr><td><strong>Read-only, large</strong> — collections, loaded documents, several pieces that change independently</td><td>One view state controller</td><td>An <code>@Observable</code> class with <code>fileprivate(set)</code> setters, in the controller's file</td><td>SwiftUI: by reference, read in <code>body</code>. AppKit: tracked updaters set view properties.</td></tr>
</tbody>
</table>
</div>

Two properties hold for every row:

- <strong>The view cannot change what it only reads.</strong> A value type set on the view is read-only by nature. An `@Observable` model protects itself with `fileprivate(set)`. A struct held as `private(set)` on its writer cannot be mutated by anyone else, because a mutating call needs the setter.
- <strong>State is creatable in any state without its writer.</strong> A preview or a test constructs it directly. If a preview needs a controller, the view is holding the wrong object.

State holds semantic values — enums, counts, model values — never display strings, images or colors. A sync status is `.syncing` or `.conflict(count: 3)`, never the string "3 conflicting notes" that a view renders from it. That boundary keeps state testable by asserting cases, not strings, and lets two views present the same state differently. A failure is held as the app's error it arrived as, `any Error`: the error carries its own texts, and the view shows them — <a href="/guide/05-11-errors">Chapter 5.11</a>.

A read-write model may shape its own content for display — a sorted list of its items, whether it can be saved. That is still the model's own rule. A controller is needed only when producing the state takes work, such as loading, or when a reusable control stores its own edits.

<strong>Small or large?</strong> Set values on the view by default. Pass an `@Observable` model by reference when the state is a collection the view lists, when it is large enough that comparing it on every change is wasteful, or when several pieces change independently and each should re-render only what reads it.

## Kinds of controllers

A controller exists when a piece of state needs work to produce it, or when a reusable control needs its edits stored. There are three kinds, each a role of its own in <a href="/guide/03-the-controller-layer">Chapter 3</a>. None is ever handed to the view; the view gets the view state model the controller writes.

<div class="table-wrap">
<table>
<thead><tr><th></th><th>View state controller — often named a loader</th><th>Flow controller</th><th>Component controller</th></tr></thead>
<tbody>
<tr><td><strong>Does</strong></td><td>Reads from the model layer and shapes the result into view state models for one presentation</td><td>Runs one flow the user started, through its steps — an action controller's operation, a network call, an external tool, several awaits</td><td>Owns the read-write model of one reusable control: fills it from where the value is stored, and stores what the user changes</td></tr>
<tr><td><strong>Triggered by</strong></td><td><code>reload()</code>, called by the view controller when an input or the model changed</td><td>One <code>async</code> method, which the view controller starts in a task it does not keep, when the user asks</td><td>Its own observations: the stored value changed, or the user edited the model</td></tr>
<tr><td><strong>Overlapping calls</strong></td><td>A new reload replaces the running one</td><td>A second run is refused while one runs</td><td>Do not apply; filling and storing are synchronous</td></tr>
<tr><td><strong>Keeps the <code>Task</code></strong></td><td>Yes: <code>reload()</code> cancels the previous task and starts a new one</td><td>Yes: the method runs the work in a task the controller keeps, and <code>cancel()</code> cancels it. The view controller keeps no task</td><td>No task. Options that take time to load come from a view state controller</td></tr>
<tr><td><strong>Its state</strong></td><td>An <code>@Observable</code> model, or a tracked value if small</td><td>A value type with the steps as mutating transitions</td><td>A read-write <code>@Observable</code> model the view binds to</td></tr>
<tr><td><strong>Result</strong></td><td>Written into its state</td><td>What the view shows goes into its state; what the view controller must act on is the return value. A cancelled run returns like one that did not succeed</td><td>Written into its model and into the store</td></tr>
<tr><td><strong>Tested</strong></td><td>Yes: set inputs, <code>await load()</code>, assert on the state</td><td>No. It only sequences. Every decision is a transition on its state or a function on a model type, and those are tested</td><td>No. It connects a store to a model. Every rule is on the model, and that is tested</td></tr>
</tbody>
</table>
</div>

A view state controller and a flow controller subscribe to nothing. The view controller observes every signal that makes the screen stale and calls them — <em>Who observes</em>, below. A component controller observes for itself, and its owner activates it with the view.

A controller that is hard to test because it talks to a network or an external process must not contain decisions. Move each decision into the value it writes — is this a failure the user can answer? does this result belong to the expected account? — and let the controller only call them in order.

### What a flow controller does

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

It reacts to a result by recording it, in its value and in what its method returns. What follows from the result — closing the window, moving to the next step, asking the user something — is the view controller's. It records a failure as the error it received: the app's error, mapped where it entered the model layer, which neither the flow controller nor its value maps again or turns into a type of its own. A type that does one run of work and returns the result — an OAuth exchange that opens the browser, waits for the redirect and trades the code — is not a flow controller. It keeps no state for a view; it is a step a flow controller awaits.

A flow controller is not tested, and because it may call an action controller it sits above the Foundation/AppKit line. The value it writes is Foundation-only and tested.

### Which shape for work in flight

A view that shows an operation while it runs uses one of two shapes, chosen by whose lifetime the operation has:

- <strong>The operation lives and dies with the view</strong> — a form's submit, a step in a setup sheet. The view controller holds a flow controller, which awaits the action controller's `async` function, keeps the state the view shows and offers `cancel()`. Closing the view stops the operation, and no other surface shows it.
- <strong>The operation outlives the view, or other surfaces show or cancel it</strong> — a sync that keeps running with its window closed, an import the sidebar shows. The view holds the Action and binds to its `status` — <a href="/guide/06-1-actions">Chapter 6.1</a>, with the running Action listed among the activities of <a href="/guide/05-6-progress-and-activities">Chapter 5.6</a>. That is not view state.

Neither shape asks the action manager for "its" action. The first awaits the function it called; the second holds the Action it was given.

### What a component controller does

A component controller belongs to a control that is used on several screens and edits something stored — a picker for the default notebook, shown in the settings window and in the first-launch setup sheet. Without it, every screen that uses the control repeats the same three things: fill it from the store, notice when the stored value changes, and store what the user picked.

- <strong>It owns the control's read-write model.</strong> It creates the model, fills it from the store, and stores what the user changes. The user stays the model's writer; the controller only brings in what is stored, on activation and when the stored value changed somewhere else.
- <strong>It observes.</strong> In `observeState()` it declares the stored value it mirrors and its own model. It is the one controller that reacts to an edit, because storing the edit is its whole job.
- <strong>Its owner activates it with the view</strong>, and it never activates itself — so it never reacts while its view is off screen.
- <strong>It is self-contained.</strong> It knows its model and where that is stored, nothing else. Once it needs another controller's state, or values its owner has to pass in, it is a child view controller.
- <strong>It decides nothing and gets no tests.</strong> Which options are offered, and what a stored value that is no longer offered selects, are rules on the model.

A control used on one screen needs none: it is part of that screen's form, and the view controller fills and stores it. A flat toggle that maps one-to-one onto a setting binds to it directly. <a href="/guide/07-7-screen-examples">Chapter 7.7</a> builds the default-notebook picker end to end; <a href="/guide/07-1-views">Chapter 7.1</a> covers the other form a component controller takes, around an AppKit control's behavior.

## Loaded data: the pair in code

The common case is one loader, one model, one view, one view controller. The note detail screen shows the shape in full. Both halves share one file, named for the controller:

```swift
// NoteDetailStateController.swift

/// What the view renders. Pure data, constructable in any state.
/// fileprivate(set) makes the controller below its only writer.
@Observable @MainActor
final class NoteDetailState {
    fileprivate(set) var title: String
    fileprivate(set) var body: String
    fileprivate(set) var isLoading: Bool

    init(title: String = "", body: String = "", isLoading: Bool = false) {
        self.title = title
        self.body = body
        self.isLoading = isLoading
    }
}

/// Where the state comes from. Foundation-only, never handed to a view.
/// It observes nothing: its owner decides when to reload, this decides what loading means.
@MainActor
final class NoteDetailStateController {
    let state = NoteDetailState()
    var noteID: NoteID? { didSet { reload() } }   // input, set by the owner
    private var loadTask: Task<Void, Never>?

    func reload() {
        loadTask?.cancel()   // a newer reload supersedes the one in flight
        loadTask = Task { await load() }
    }

    func cancel() {
        loadTask?.cancel()
    }

    // One load. `reload()` runs it in a task; tests await it directly.
    func load() async {
        guard let noteID else { return }
        state.isLoading = true
        defer { state.isLoading = false }
        guard let note = Note.note(id: noteID), !Task.isCancelled else { return }
        state.title = note.title
        state.body = note.body
    }
}
```


The view controller owns the controller, observes on its behalf, and reads the model:

```swift
@StateObserving
final class NoteDetailViewController: NSViewController {
    let detail = NoteDetailStateController()

    override func viewWillAppear() {
        super.viewWillAppear()
        activateObservation()   // arms this controller — `detail` has nothing to arm
        detail.reload()         // initial load, and catch-up after inactivity
    }

    override func viewWillDisappear() {
        super.viewWillDisappear()
        deactivateObservation()
        detail.cancel()         // nobody is looking; a load in flight has no reader
    }

    func observeState() {
        // REACT — every signal that makes the detail stale, model-layer and UI-level alike.
        observations.observe(NotificationCenter.default.publisher(for: .noteDidChange)) { [weak self] _ in
            self?.detail.reload()   // the note changed underneath us
        }
        observations.observe(
            NotificationCenter.default.publisher(for: NSWindow.didBecomeMainNotification, object: view.window)
        ) { [weak self] _ in
            self?.detail.reload()   // it may have changed while another window was main
        }
        // RENDER — a pure function of the model.
        observations.track { [weak self] in self?.updateFields() }
    }

    private func updateFields() {
        titleField.stringValue = detail.state.title
        bodyView.isHidden = detail.state.isLoading
    }
}
```


The two consumption mechanisms in that example — `observations.track` to render, `observations.observe` to react — are <a href="/guide/07-4-state-observing">Chapter 7.4</a>. What the example settles is where they live: both of them on the view controller, none on the state controller.

### Why two objects

One object that both loads and gets rendered ends up in the view's hands, because it is the only `@Observable` thing around. Three things then go wrong:

- <strong>The view can reach past its contract.</strong> `reload()`, `cancel()`, a manager read through the controller — each one accidental call away, and the dumb-view rule becomes a convention instead of a type.
- <strong>Previews need a live controller</strong>, with live collaborators behind it. There is no dummy object.
- <strong>Mid-operation states become unreachable.</strong> `isLoading`, an operation in flight, a failure — none can be shown or tested without running the operation.

With the split, a preview or a test constructs the model directly in any state, and the controller is tested on the model it produces — <a href="/guide/09-6-testing-each-layer">Chapter 9.6</a>.

### One writer, any state

The split only pays off if the view genuinely cannot get at the controller, and if a preview or a test can build the model without one. Both follow from where the two types live. Put them in one file, give the model `fileprivate(set)` setters and a memberwise `init` with defaults. Only the controller — same file — can assign to it after construction; anything else that needs a `NoteDetailState` in a particular state constructs one:

```swift
#Preview("Loading") {
    NoteDetailView(state: NoteDetailState(isLoading: true), onSave: { })
}

#Preview("Loaded") {
    NoteDetailView(state: NoteDetailState(title: "Groceries", body: "Milk, eggs"), onSave: { })
}
```


Two previews, no controller, no manager, no running app. The same construction is how a test checks the view's rendering of a state the app only reaches mid-operation — a spinner, a failure banner — without running the operation.

## Who observes

A view state controller or a flow controller never subscribes and never observes. It has no `observeState()` and no activation lifecycle; a loader has `reload()`, a flow controller has its one `async` method, and its owner calls them. Every signal that makes the screen stale — the note changing in the model, the window becoming main — is declared in the view controller's `observeState()`, and the handler is one line that reloads the controller concerned.

The alternative is tempting, because a loader knows what it loaded and so seems the natural place to watch for it changing. It costs three things:

- <strong>Two inventories instead of one.</strong> A loader is Foundation-only, so it cannot see the window becoming main. The view controller has to observe that and call `reload()` regardless — and once it does, "what makes this screen reload?" is answered in two files if the controller subscribes as well.
- <strong>No one to route.</strong> A view controller with several controllers needs to say which signal reloads which of them. Controllers that subscribe for themselves each reload on their own, and the owner can neither group them nor leave one out.
- <strong>A lifecycle with nothing behind it.</strong> A controller that observes has to be activated, deactivated, and listed as its owner's child, for subscriptions that all end in `reload()`. One that doesn't is tested by setting its input, awaiting `load()`, and asserting on `state` — <a href="/guide/09-6-testing-each-layer">Chapter 9.6</a>.

What stays on the loader is everything that isn't observation: its inputs, whose `didSet` reloads because the owner assigned a property, and the task it loads in, which a newer `reload()` cancels — so two signals arriving together cost one load, not two.

With more than one pair, the view controller's `observeState()` reads as the routing table for the screen. The note list shows its notes and the progress of a sync; each has its own pair, and each signal reloads only what it stales:

```swift
@StateObserving
final class NoteListViewController: NSViewController {
    let list = NoteListStateController()               // writes NoteListState
    let syncProgress = SyncProgressStateController()   // writes SyncProgressState

    func observeState() {
        let center = NotificationCenter.default

        // REACT — each signal reloads the controllers it stales, and only those.
        observations.observe(center.publisher(for: .noteDidChange)) { [weak self] _ in
            self?.list.reload()
        }
        observations.observe(center.publisher(for: .syncStatusDidChange)) { [weak self] _ in
            self?.syncProgress.reload()
        }
        observations.observe(
            center.publisher(for: NSWindow.didBecomeMainNotification, object: view.window)
        ) { [weak self] _ in
            self?.reloadAll()
        }

        // RENDER — one updater per model.
        observations.track { [weak self] in self?.updateTable() }
        observations.track { [weak self] in self?.updateSyncBadge() }
    }

    private func reloadAll() {
        list.reload()
        syncProgress.reload()
    }
}
```


<div class="rule">
<span class="rule-label">The rule</span>

A view state controller loads and a flow controller sequences; neither observes. No `observeState()`, no `@StateObserving`, no subscription of any kind. The view controller owns every observation that makes the screen stale and calls them. The one controller that observes is a component controller, and only the stored value it mirrors and the model it owns.

</div>

## How state reaches the view

Each kind of state has one way in, and a screen with several pieces uses several:

<div class="table-wrap">
<table>
<thead><tr><th>View and state</th><th>How</th></tr></thead>
<tbody>
<tr><td><strong>AppKit view</strong></td><td>The view exposes semantic properties; the view controller sets them from tracked updaters, as <code>updateFields()</code> does above.</td></tr>
<tr><td><strong>SwiftUI view, a small read-only value</strong></td><td>The view declares a plain <code>var</code>; the view controller assigns it in place on the hosted root view from a tracked updater.</td></tr>
<tr><td><strong>SwiftUI view, an observable model</strong></td><td>The view holds the model by reference (<code>let state</code>) and reads it inside <code>body</code>.</td></tr>
<tr><td><strong>SwiftUI view, state the user edits</strong></td><td><code>@Bindable var form</code>, with <code>$form.field</code> bindings.</td></tr>
</tbody>
</table>
</div>

Below the root view, subviews take plain values. Only the root needs the reference or the assigned property. The SwiftUI mechanics behind the middle two rows — why an in-place assignment keeps focus and field contents, and why reading a model outside `body` detaches it — are <a href="/guide/07-1-views">Chapter 7.1</a>.

## What the view reports back

- <strong>A closure is an intent</strong> — something the user wants done: `onSubmit`, `onCancel`, `onDelete`. The view controller decides what it means. One Cancel button is one `onCancel`; whether that stops running work or closes the window is decided by the view controller from state.
- <strong>An edit is not an intent.</strong> The user changing a field, a toggle or a selection is a write to the editable state object. The view has no `onSomethingChanged` closure and no `.onChange` that calls out.
- <strong>When the view controller must react to an edit</strong>, it observes the state it already holds and calls a method named for what should happen:

```swift
observations.observe({ [weak self] in self?.form.server }, perform: { [weak self] in
    self?.connectionController.reset()   // a failure shown for the old server no longer applies
})
```

A component controller does the same for the model it owns: it observes the model and stores the edit.


<div class="rule">
<span class="rule-label">The rule</span>

A view takes exactly two things: state and closures for its intents. State is a model the view reads, a value the view controller sets on it, or an object the user edits through bindings. Never the controller that writes it, never a manager, never an Action. A view emits an intent and reacts to state — it does not handle the action itself; the view controller receives the intent and dispatches it. The only exceptions have no coordination in them at all: a static info sheet, or a `Toggle` bound straight to a flat settings object as `EditorSectionView` does in <a href="/guide/02-4-settings">Chapter 2.4</a>, where the settings object is its own manager and there is no controller to go around — and <a href="/guide/07-6-settings-window">Chapter 7.6</a> marks exactly where that exception ends. This is the single most important thing to check on any view: does it take anything other than state and closures?

</div>

## Rules that need two objects

One object per writer means some rules span two of them. Where such a rule lives depends on what it is for:

- <strong>For display</strong> — is the button enabled? — it is a private computed property on the view that reads both:

  ```swift
  private var canSubmit: Bool {
      form.isComplete && !connection.isRunning
  }
  ```

- <strong>With real logic worth testing</strong>, it is a function on one of the objects that takes the other's value as an argument.
- <strong>Moving values between objects</strong> is the view controller's job. It reads from one and passes the values as arguments to the other. A view state controller or a flow controller receives what it needs per call; it does not hold the form. A component controller holds the one model it created, and no other.
- <strong>Only the writer mutates.</strong> The view controller does not call transitions on a controller's state. It calls the controller — `cancel()`, `reset()` — and the names say what the view controller wants, not which transition that is.

## Naming, inputs, and where it lives

- <strong>Naming.</strong> Name each object for what it represents: `SyncAccountForm` for what the user fills in, `SyncAccountConnection` for how connecting is going, `NotebookExport` for how an export is going, a `*Loader` for a controller whose whole job is loading. `<Screen>StateController` writing `<Screen>State` — `NoteDetailStateController` and `NoteDetailState` — is the fallback when nothing more specific fits, not a required suffix. A component controller is named for what its control edits: `DefaultNotebookSelectionController` fills a `NotebookSelection`.
- <strong>A role word in a name must be true.</strong> `…FlowController` is a flow controller, `…ActionController` an action controller, `…Loader` and `…StateController` a view state controller. A type that does the work itself is not named a controller.
- <strong>Inputs live on the controller.</strong> A selected note, a scoped identifier — the owner sets a plain property, and its `didSet` invalidates and reloads. The state never has inputs; it has results.
- <strong>One object per concern, one writer per object.</strong> A view controller may own several loaders and flow controllers for independent concerns, route its signals to them, and read all their state in its updaters. Concerns that cascade — one input invalidating another's data — belong in the same pair. Pieces with different writers never do.
- <strong>One file, next to the screen.</strong> `UI/Screens/NoteDetail/NoteDetailStateController.swift`, per <a href="/guide/01-1-project-layout">Chapter 1.1</a>. A loader is Foundation-only, so it stays testable without a window; it lives in the app target rather than a package because it belongs to exactly one screen. A component controller serves several screens, so it lives with the shared UI its control belongs to, not in any one screen's folder.
- <strong>When there is no controller.</strong> State whose writer is the view controller itself is fine when nothing is loaded or run to fill it — a `@Tracked` value it derives from the model, or the navigation state in <a href="/guide/08-navigation">Chapter 8</a>. The moment loading or sequencing appears, the writer becomes a controller.

## What gets tests, and what checks the rest

Every part of a screen is checked, each in its own way:

<div class="table-wrap">
<table>
<thead><tr><th>Part</th><th>Checked by</th></tr></thead>
<tbody>
<tr><td>Value types with rules and transitions; a read-write model's rules — is it complete, what does it produce; view state controllers; helpers extracted from any other part</td><td>Unit tests</td></tr>
<tr><td>How the view renders each state</td><td>Previews, looked at by the developer</td></tr>
<tr><td>The view controller, flow controllers, component controllers, focus and keyboard, the real service behind a flow</td><td>Running the flow by hand</td></tr>
</tbody>
</table>
</div>

If something untested contains a decision, the design is wrong, not the test coverage: move the decision into a value. <a href="/guide/09-6-testing-each-layer">Chapter 9.6</a> shows both kinds of unit test.

<strong>Previews show every state.</strong> A view gets one preview per state that looks different, and the list comes from the state the view takes, not from memory: each case of an activity — idle, running, failed; each failure the view words differently; a form empty and complete, so every button is seen disabled and enabled; each optional intent present and absent; content at its extremes where the layout depends on it — an empty list, a very long title. Previews only protect when someone looks at them, so look through a view's previews again whenever the view or its state changes, and give a new case its preview in the same change.

<strong>Running the flow checks the wiring</strong> that neither tests nor previews reach: each intent arrives at the right method; state finds its way back into the view; the flow moves on, closes or stops when it should; Return submits, Escape cancels, Tab moves in order; the real service answers the way the code expects; a reusable control stores what the user picks and follows a change made elsewhere. The run doesn't need to reach every state — the previews have shown them. Walk the happy path to its end, cancel while the work runs and take every other way out while it runs, and produce one failure to see that it shows and that the flow recovers.

For the sync account sheet in <a href="/guide/07-7-screen-examples">Chapter 7.7</a>, that is: unit tests for the form's rules and the connection's transitions — a second run is refused, an answer after a cancel leaves no error, a cancellation is not a failure; previews of the form empty and complete, connecting, and failed; and by hand, connecting an account through to the closed sheet, cancelling while it connects, and connecting with the network off. A server error that is hard to produce by hand is covered by the test of how `SyncError` maps it and the preview that shows it.

## Which shape for which screen

<div class="table-wrap">
<table>
<thead><tr><th>The screen</th><th>Shape</th><th>Worked example</th></tr></thead>
<tbody>
<tr><td>Fixed inputs, nothing changes</td><td>No state object</td><td>—</td></tr>
<tr><td>Shows values derived from the model, recomputed on notifications, nothing async</td><td>A value with an <code>init</code> from the model, <code>@Tracked</code> on the view controller</td><td><a href="/guide/07-7-screen-examples">Chapter 7.7</a>, <em>Derived values</em></td></tr>
<tr><td>Shows loaded data, reloaded when inputs or the model change</td><td>View state controller and its model</td><td>This subchapter, <em>Loaded data</em></td></tr>
<tr><td>The user fills in fields and submits; submitting is async and can fail</td><td>Read-write form, flow controller, value for the activity</td><td><a href="/guide/07-7-screen-examples">Chapter 7.7</a>, <em>A form with an async submit</em></td></tr>
<tr><td>A long-running operation with progress and cancel, no fields</td><td>Flow controller and its value</td><td><a href="/guide/07-7-screen-examples">Chapter 7.7</a>, <em>A long-running operation</em></td></tr>
<tr><td>A loaded list the user also selects from or adds to</td><td>View state controller with its read-only model for the list; a read-write model for the selection and the input. Two writers, two objects</td><td><a href="/guide/07-7-screen-examples">Chapter 7.7</a>, <em>Several concerns on one screen</em></td></tr>
<tr><td>The user edits a draft of a stored record, saved or discarded as one</td><td>Read-write model over the draft; saving is an Action that commits it</td><td><a href="/guide/05-10-core-data-models">Chapter 5.10</a>, the editing scratchpad</td></tr>
<tr><td>A control that edits one stored value and is used on several screens</td><td>Read-write model, its view, a component controller</td><td><a href="/guide/07-7-screen-examples">Chapter 7.7</a>, <em>A reusable control with its own controller</em></td></tr>
<tr><td>Several of the above on one screen</td><td>One object per writer; the view controller routes</td><td><a href="/guide/07-7-screen-examples">Chapter 7.7</a>, <em>Several concerns on one screen</em></td></tr>
<tr><td>A parent picks a child or passes a selection down</td><td>Plain inputs on the child view controller</td><td><a href="/guide/07-7-screen-examples">Chapter 7.7</a>, <em>Parent and child view controllers</em></td></tr>
</tbody>
</table>
</div>

## Check before you finish

- Does the view take anything other than state and closures?
- Does any state object hold a reference to another, or have two writers?
- Can every preview be written without a controller?
- Does every state that looks different have a preview?
- Does the view have a closure that reports a change instead of an intent?
- Does the view controller read state after an `await` to learn how a flow ended, instead of using its return value?
- Does the view controller keep the task of a flow, or cancel anything but the flow's controller?
- Does a flow controller build an Action or call a manager to change the model, instead of awaiting an action controller?
- Does a flow controller or its value map an error, or define a failure type of its own, instead of holding the app's error as it came?
- Does a component controller read another controller's state, take values from its owner, activate itself, or decide something?
- Does anything untested decide something?

<div class="seealso">
<strong>Ahead in this guide</strong>
The view controller that owns the state, assembles the components, and coordinates is next: <a href="/guide/07-3-view-controllers">Chapter 7.3</a>. The activation lifecycle behind the view controller's <code>observeState()</code> — and which of <code>@StateObserving</code>, <code>@Tracked</code> and <code>@Observable</code> goes on which type — is <a href="/guide/07-4-state-observing">Chapter 7.4</a>. The shapes other than loaded data, each built end to end, are <a href="/guide/07-7-screen-examples">Chapter 7.7</a>. Where a failure the view shows comes from, and the texts it carries, is <a href="/guide/05-11-errors">Chapter 5.11</a>. Testing a loader on the model it writes, and a value on its transitions, is <a href="/guide/09-6-testing-each-layer">Chapter 9.6</a>.
</div>
