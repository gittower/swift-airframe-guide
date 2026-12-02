---
title: "View State Controllers"
description: "Most screens show data loaded from the model and reload it when something changes. A view state controller — usually called a loader — does the loading and writes the result into an @Observable view state model the view renders. This subchapter builds the pair for the note detail screen, shows why it is two objects with one writer, and settles who observes: the view controller, never the loader."
order: 7
subOrder: 5
---

Most screens show data loaded from the model and reload it when an input or the model changes. The controller that does the loading is a <strong>view state controller</strong>, usually named a loader: it reads from the model layer, shapes the result for one presentation, and writes it into an `@Observable` view state model that the view renders. It is the writer of the read-only model from <a href="/guide/07-4-view-state">Chapter 7.4</a>, and the one controller on a screen that gets unit tests.

## The pair in code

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

That is the whole read path. A signal reaches the view controller, the view controller calls `reload()`, the loader writes the model, and whatever reads the model re-renders:

<figure class="diagram">
<svg viewBox="0 0 760 330" role="img" aria-label="The read path of the note detail screen. The model layer posts noteDidChange to the view controller, whose observeState handles it. The view controller calls reload on the loader, NoteDetailStateController. An accent arrow marks the loader writing the @Observable NoteDetailState, the only edge that writes it. The view reads NoteDetailState and re-renders. A faint dashed line from the model layer to the loader is crossed out and labelled no subscription: the loader subscribes to nothing.">
<defs>
<marker id="arrV5" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
<path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
</marker>
<marker id="arrAccentV5" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
<path d="M0,0 L10,5 L0,10 z" fill="var(--accent)"/>
</marker>
</defs>
<rect x="20" y="20" width="190" height="56" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="115" y="43" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">Model layer</text>
<text x="115" y="61" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">posts .noteDidChange</text>
<line x1="212" y1="48" x2="266" y2="48" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrV5)"/>
<text x="239" y="40" text-anchor="middle" font-family="var(--font-mono)" font-size="10.5">notifies</text>
<rect x="270" y="20" width="200" height="56" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="370" y="43" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">View controller</text>
<text x="370" y="61" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">observeState()</text>
<line x1="370" y1="78" x2="370" y2="146" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrV5)"/>
<text x="378" y="116" font-family="var(--font-mono)" font-size="10.5">reload()</text>
<rect x="270" y="150" width="200" height="56" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="370" y="173" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">Loader</text>
<text x="370" y="191" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">NoteDetailStateController</text>
<text x="370" y="226" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">subscribes to nothing</text>
<line x1="472" y1="178" x2="546" y2="178" stroke="var(--accent)" stroke-width="1.8" marker-end="url(#arrAccentV5)"/>
<text x="509" y="170" text-anchor="middle" font-family="var(--font-mono)" font-size="10.5" fill="var(--accent)">writes</text>
<text x="509" y="196" text-anchor="middle" font-family="var(--font-mono)" font-size="9" fill="var(--accent)">only writer</text>
<rect x="550" y="150" width="190" height="56" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="645" y="173" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">View state model</text>
<text x="645" y="191" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">@Observable NoteDetailState</text>
<line x1="645" y1="208" x2="645" y2="258" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrV5)"/>
<text x="653" y="238" font-family="var(--font-mono)" font-size="10.5">reads</text>
<rect x="550" y="262" width="190" height="56" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="645" y="285" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">View</text>
<text x="645" y="303" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">re-renders what it read</text>
<line x1="115" y1="78" x2="266" y2="178" stroke="currentColor" stroke-width="1.2" stroke-dasharray="4 4" opacity="0.45"/>
<line x1="184" y1="118" x2="196" y2="130" stroke="currentColor" stroke-width="1.5" opacity="0.7"/>
<line x1="196" y1="118" x2="184" y2="130" stroke="currentColor" stroke-width="1.5" opacity="0.7"/>
<text x="176" y="152" text-anchor="end" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">no subscription</text>
</svg>
<figcaption>The view controller decides <em>when</em> the detail is stale and calls <code>reload()</code>; the loader decides what loading means and is the only writer of the model; the view reads the model and re-renders. Nothing runs from the model layer to the loader directly.</figcaption>
</figure>

The two consumption mechanisms in the view controller — `observations.track` to render, `observations.observe` to react — are <a href="/guide/07-8-state-observing">Chapter 7.8</a>. What this example settles is where they live: both of them on the view controller, none on the loader.

## How a loader runs

- <strong>`reload()` is the only trigger.</strong> The view controller calls it when the screen appears, when an input changes, and when a signal says the model changed.
- <strong>A new reload replaces the running one.</strong> `reload()` cancels the previous task and starts a new one, so a reload for a newly selected note supersedes the one in flight, and two signals arriving together cost one load. That is the latest-wins strategy of <a href="/guide/05-8-execution-strategies">Chapter 5.8</a>.
- <strong>The loader keeps its task.</strong> The view controller keeps none: it calls `cancel()` when nobody is looking — <a href="/guide/05-9-cancellation">Chapter 5.9</a>.
- <strong>`load()` is one load.</strong> `reload()` runs it in a task; a test awaits it directly.
- <strong>The result is written into the state.</strong> Nothing is returned to the view controller. When the state is small — a status, a few flags — the loader holds a value as a `@Tracked private(set)` property instead of an `@Observable` model, and the view controller sets it on the view from a tracked updater.
- <strong>Inputs live on the loader.</strong> A selected note, a scoped identifier — the owner sets a plain property, and its `didSet` reloads. The state never has inputs; it has results.

## Why two objects

One object that both loads and gets rendered ends up in the view's hands, because it is the only `@Observable` thing around. Three things then go wrong:

- <strong>The view can reach past its contract.</strong> `reload()`, `cancel()`, a manager read through the controller — each one accidental call away, and the dumb-view rule becomes a convention instead of a type.
- <strong>Previews need a live controller</strong>, with live collaborators behind it. There is no dummy object.
- <strong>Mid-operation states become unreachable.</strong> `isLoading`, an operation in flight, a failure — none can be shown or tested without running the operation.

With the split, a preview or a test constructs the model directly in any state, and the controller is tested on the model it produces.

## One writer, any state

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

A loader never subscribes and never observes. It has no `observeState()` and no activation lifecycle; it has `reload()`, and its owner calls it. Every signal that makes the screen stale — the note changing in the model, the window becoming main — is declared in the view controller's `observeState()`, and the handler is one line that reloads the loader concerned.

The alternative is tempting, because a loader knows what it loaded and so seems the natural place to watch for it changing. It costs three things:

- <strong>Two inventories instead of one.</strong> A loader is Foundation-only, so it cannot see the window becoming main. The view controller has to observe that and call `reload()` regardless — and once it does, "what makes this screen reload?" is answered in two files if the loader subscribes as well.
- <strong>No one to route.</strong> A view controller with several loaders needs to say which signal reloads which of them. Loaders that subscribe for themselves each reload on their own, and the owner can neither group them nor leave one out.
- <strong>A lifecycle with nothing behind it.</strong> A loader that observes has to be activated, deactivated, and listed as its owner's child, for subscriptions that all end in `reload()`. One that doesn't is tested by setting its input, awaiting `load()`, and asserting on `state`.

What stays on the loader is everything that isn't observation: its inputs, whose `didSet` reloads because the owner assigned a property, and the task it loads in, which a newer `reload()` cancels.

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

A view state controller loads; it never observes. No `observeState()`, no `@StateObserving`, no subscription of any kind. The view controller owns every observation that makes the screen stale and calls `reload()`. A flow controller follows the same rule (<a href="/guide/07-6-flow-controllers">Chapter 7.6</a>); the one controller that observes is a component controller, and only the stored value it mirrors and the model it owns (<a href="/guide/07-7-component-controllers">Chapter 7.7</a>).

</div>

## Rules that need two objects

One object per writer means some rules span two of them — the loaded note and how publishing it is going, or a form and how submitting it is going. Where such a rule lives depends on what it is for:

- <strong>For display</strong> — is the button enabled? — it is a private computed property on the view that reads both:

  ```swift
  private var canSubmit: Bool {
      form.isComplete && !connection.isRunning
  }
  ```

- <strong>With real logic worth testing</strong>, it is a function on one of the objects that takes the other's value as an argument.
- <strong>Moving values between objects</strong> is the view controller's job. It reads from one and passes the values as arguments to the other. A view state controller or a flow controller receives what it needs per call; it does not hold the form. A component controller holds the one model it created, and no other.
- <strong>Only the writer mutates.</strong> The view controller does not call transitions on a controller's state. It calls the controller — `cancel()`, `reset()` — and the names say what the view controller wants, not which transition that is.

## Naming, and where it lives

- <strong>Name the loader for what it loads.</strong> A `*Loader` is a controller whose whole job is loading. `<Screen>StateController` writing `<Screen>State` — `NoteDetailStateController` and `NoteDetailState` — is the fallback when nothing more specific fits. Either name says it is a view state controller, so a type named that way must be one — <a href="/guide/07-4-view-state">Chapter 7.4</a>.
- <strong>One file, next to the screen.</strong> `UI/Screens/NoteDetail/NoteDetailStateController.swift` declares both types, per <a href="/guide/01-1-project-layout">Chapter 1.1</a>. A loader is Foundation-only, so it stays testable without a window; it lives in the app target rather than a package because it belongs to exactly one screen.
- <strong>One pair per concern.</strong> A view controller may own several pairs, as the note list does. Concerns that cascade — one input invalidating another's data — belong in the same pair.

## What gets tested

The loader is tested on the model it writes: set its inputs, await `load()`, and assert on `state` — the shaped output, never the loading mechanics.

```swift
@MainActor @Suite("NoteDetailStateController", .inMemoryStore)
struct NoteDetailStateControllerTests {
    @Test func testLoad_ShowsTheNote() async throws {
        let notebook = try Notebook._create { n in n.createNote(titled: "Groceries") }
        let note = try #require(Note.all(in: notebook).first)
        let controller = NoteDetailStateController()

        controller.noteID = note.id
        await controller.load()

        #expect(controller.state.title == "Groceries")
        #expect(!controller.state.isLoading)
    }
}
```

The model is the second seam: how the view renders a state the app only reaches mid-operation is checked by constructing the model directly, as the previews above do. The view controller that observes and calls `reload()` gets no test; running the screen checks that wiring. <a href="/guide/09-6-testing-each-layer">Chapter 9.6</a> covers loader tests in more depth.

## Check before you finish

- Does the loader subscribe to or observe anything?
- Does the view get the loader, or anything other than the model it writes?
- Can the model be constructed in every state without the loader?
- Can anything but the loader assign to the model after construction?
- Does the view controller keep a task of its own for loading, instead of calling `reload()` and `cancel()`?

<div class="seealso">
<strong>Ahead in this guide</strong>
A flow the user starts, which keeps its task, offers a cancel and returns an outcome, is <a href="/guide/07-6-flow-controllers">Chapter 7.6</a>. The activation lifecycle behind <code>observeState()</code> and the tracked updaters is <a href="/guide/07-8-state-observing">Chapter 7.8</a>. A screen that loads data and also runs an operation on it is <a href="/guide/07-12-screen-examples">Chapter 7.12</a>, <em>Several concerns on one screen</em>.
</div>
