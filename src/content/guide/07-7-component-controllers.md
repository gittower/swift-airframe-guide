---
title: "Component Controllers"
description: "Sometimes the behavior around a single control outgrows the view controller that hosts it: a popup button whose menu is built from current state, or a picker reused on several screens that edits one stored value. This subchapter covers the component controller that takes that behavior, in both of its forms, builds the notebook app's tag filter button and its default-notebook picker end to end, and draws the line where a component controller should become a view controller instead."
order: 7
subOrder: 7
---

Sometimes the behavior around a <em>single</em> component outgrows the view controller hosting it. The component itself must stay dumb — that's the three-layer split of <a href="/guide/07-1-views">Chapter 7.1</a> — but the coordination has to live somewhere, and folding it into each view controller is how a controller quietly picks up a second concern, or how three screens end up repeating the same fill-and-store code. The extraction point is a <strong>component controller</strong>: a plain object, not an `NSViewController`, that owns one component and everything behavioral about it. It is one of the three controllers that write a screen's state, next to the loader of <a href="/guide/07-5-view-state-controllers">Chapter 7.5</a> and the flow controller of <a href="/guide/07-6-flow-controllers">Chapter 7.6</a>.

It comes in two forms:

- <strong>Around an AppKit control</strong> whose interaction has logic of its own: a popup button whose menu is generated from current state, a toolbar item whose badge tracks activity, a segmented control with non-trivial mode logic.
- <strong>Over a stored value</strong>, for a control reused on several screens that edits one stored value: a picker for the default notebook, shown in the settings window and in the first-launch setup sheet.

A control used on one screen that only edits a value needs none: it is part of that screen's form, and the view controller fills and stores it. A flat toggle or text field that maps one-to-one onto a setting binds to it directly — <a href="/guide/07-11-settings-window">Chapter 7.11</a>.

## Around an AppKit control

In the first form the component controller is an `NSObject`. It builds the component (or attaches to an existing one), acts as its target and delegate, holds whatever state the interaction needs, and reports outcomes to its owner through closures — or dispatches nil-targeted actions through the responder chain, picking up <a href="/guide/06-3-action-validation">Chapter 6.3</a>'s validation for free. The note list's tag filter is a popup button whose menu lists the tags of the notebook on screen:

```swift
@StateObserving
final class TagFilterButtonController: NSObject, NSMenuDelegate {
    // The component — built and owned here, placed by the owner.
    let button = NSPopUpButton()

    // Input — pushed in by the owner.
    var notebook: Notebook?

    // Outcomes — reported back.
    var onSelectTag: ((Tag?) -> Void)?

    override init() {
        super.init()
        button.menu = NSMenu()
        button.menu?.delegate = self
    }

    func observeState() {
        // e.g. keep the button's title showing the active filter
    }

    func menuNeedsUpdate(_ menu: NSMenu) {
        menu.removeAllItems()
        let tags = notebook.map { Tag.all(in: $0) } ?? []
        menu.items = NSMenuItem.tagFilterItems(tags: tags) { [weak self] tag in
            self?.onSelectTag?(tag)
        }
    }
}
```

The owning view controller just places the component in its layout, pushes inputs in, and reacts. Its own activation covers the controller, because it lists it as a child — <a href="/guide/07-8-state-observing">Chapter 7.8</a>:

```swift
@StateObserving
final class NoteListHeaderViewController: NSViewController, StateObservingContainer {
    private let titleField = NSTextField(labelWithString: "")
    private let tagFilter = TagFilterButtonController()

    var notebook: Notebook? {
        didSet { tagFilter.notebook = notebook }
    }

    var childStateObservers: [any StateObserving] {
        [tagFilter]
    }

    override func loadView() {
        tagFilter.onSelectTag = { [weak self] tag in self?.showNotes(taggedWith: tag) }
        view = NSStackView(views: [titleField, tagFilter.button])
    }

    func observeState() {
        // the header's own observations
    }
}
```

Note what's absent from the inputs: a manager. A shared instance is never threaded in as a property to push — that's the DI-container shape this app doesn't use, per <a href="/guide/02-5-object-wiring">Chapter 2.5</a>. The controller reads the model's queries directly and would reach for `NoteManager.shared(for: notebook)` wherever it needed a write; only genuinely owner-specific context — here the notebook, or a scoped identifier — is a property to push in.

Exposing the component as a property is one of two integration modes: a `make…()` method or a `let` component covers the common case where the controller creates the control, and an `attach(to:)` method covers a control that already exists — a toolbar item the window hands over, say. Either way the owner decides <em>where</em> the component goes; the component controller decides everything about how it behaves.

Not being an `NSViewController` is the point, not a shortcut. There's no view hierarchy to own and no containment lifecycle to participate in, so an `NSViewController` would be ceremony around an object that is really just coordination.

The most common specialization is the menu controller — a component controller whose component is a menu (or a button-plus-menu pair) — which gets its own treatment in <a href="/guide/07-10-menus">Chapter 7.10</a>.

## Over a stored value

In the second form the component is a SwiftUI view over a read-write `@Observable` model, and the component controller owns that model. Without it, every screen that uses the control repeats the same three things: fill it from the store, notice when the stored value changes, and store what the user picked. With it:

- <strong>It owns the control's read-write model.</strong> It creates the model, fills it from the store, and stores what the user changes. The user stays the model's writer; the controller only brings in what is stored, on activation and when the stored value changed somewhere else.
- <strong>It observes.</strong> In `observeState()` it declares the stored value it mirrors and its own model. It is the one controller that reacts to an edit, because storing the edit is its whole job.
- <strong>It is self-contained.</strong> It knows its model and where that is stored, nothing else. Once it needs another controller's state, or values its owner has to pass in, it is a child view controller.
- <strong>The view takes the model as `@Bindable` and never sees the controller.</strong> Picking a value is a write through the binding, not an intent.

The notebook app asks where new notes go — the default notebook — in the General pane of its settings window, and again in the setup sheet a new user sees on first launch. The control brings its own controller for that. A screen that uses the control creates the controller, passes its model to the view and activates it.

Not this example: the control is used on one screen, or binds one-to-one to a flat setting — then it needs no controller, as above. The options take time to load — then a loader produces them, next to a read-write model for the selection; a component controller keeps no task. And storing the value needs a confirmation, can fail, or takes time — that is a flow, and the view reports an intent to a <a href="/guide/07-6-flow-controllers">flow controller</a>.

<figure class="diagram">
<svg viewBox="0 0 760 380" role="img" aria-label="Diagram of the default-notebook picker's loop. At the top, the owner — the setup sheet or the settings pane — passes the selection model to the NotebookPicker view and activates and deactivates the DefaultNotebookSelectionController below it. The controller sits between the stored value, NoteSettings.defaultNotebookID, and the NotebookSelection model, which is @Observable. When the stored value or the notebooks on offer change anywhere, the controller is notified, and its reload() seeds the model. In accent, the edit's path: the user picks in NotebookPicker, which writes selectedID into the model through its binding; the controller observes selectedID; and save() writes it to the store, skipping a value that is already stored. The picker reads the model to render.">
<defs>
<marker id="arrComp" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
<path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
</marker>
<marker id="arrCompAccent" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
<path d="M0,0 L10,5 L0,10 z" fill="var(--accent)"/>
</marker>
</defs>
<rect x="140" y="20" width="220" height="52" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="250" y="41" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">Owner</text>
<text x="250" y="58" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">setup sheet · settings pane</text>
<rect x="520" y="20" width="190" height="52" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="615" y="41" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">NotebookPicker</text>
<text x="615" y="58" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">@Bindable var selection</text>
<rect x="110" y="160" width="280" height="52" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="250" y="181" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="12.5">DefaultNotebookSelectionController</text>
<text x="250" y="198" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">component controller · @StateObserving</text>
<rect x="520" y="160" width="190" height="52" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="615" y="181" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">NotebookSelection</text>
<text x="615" y="198" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">@Observable model</text>
<rect x="110" y="300" width="280" height="52" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="250" y="321" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">Stored value</text>
<text x="250" y="338" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">NoteSettings.defaultNotebookID</text>
<line x1="360" y1="46" x2="517" y2="46" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrComp)"/>
<text x="439" y="38" text-anchor="middle" font-family="var(--font-mono)" font-size="10.5">passes selection</text>
<line x1="250" y1="72" x2="250" y2="157" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrComp)"/>
<text x="258" y="120" font-family="var(--font-mono)" font-size="10.5">activate · deactivate</text>
<line x1="600" y1="72" x2="600" y2="157" stroke="var(--accent)" stroke-width="1.8" marker-end="url(#arrCompAccent)"/>
<text x="592" y="110" text-anchor="end" font-family="var(--font-mono)" font-size="10.5" fill="var(--accent)">user picks:</text>
<text x="592" y="124" text-anchor="end" font-family="var(--font-mono)" font-size="10.5" fill="var(--accent)">writes selectedID</text>
<line x1="630" y1="160" x2="630" y2="75" stroke="currentColor" stroke-width="1.5" stroke-dasharray="1 6" stroke-linecap="round" marker-end="url(#arrComp)"/>
<text x="638" y="120" font-family="var(--font-mono)" font-size="10.5">renders</text>
<line x1="390" y1="176" x2="517" y2="176" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrComp)"/>
<text x="455" y="168" text-anchor="middle" font-family="var(--font-mono)" font-size="10.5">reload() seeds</text>
<line x1="520" y1="198" x2="393" y2="198" stroke="var(--accent)" stroke-width="1.8" stroke-dasharray="1 6" stroke-linecap="round" marker-end="url(#arrCompAccent)"/>
<text x="455" y="216" text-anchor="middle" font-family="var(--font-mono)" font-size="10.5" fill="var(--accent)">observes selectedID</text>
<line x1="200" y1="212" x2="200" y2="297" stroke="var(--accent)" stroke-width="1.8" marker-end="url(#arrCompAccent)"/>
<text x="192" y="250" text-anchor="end" font-family="var(--font-mono)" font-size="10.5" fill="var(--accent)">save()</text>
<text x="192" y="264" text-anchor="end" font-family="var(--font-mono)" font-size="10" opacity="0.7">skips an unchanged value</text>
<line x1="300" y1="300" x2="300" y2="215" stroke="currentColor" stroke-width="1.5" stroke-dasharray="1 6" stroke-linecap="round" marker-end="url(#arrComp)"/>
<text x="308" y="250" font-family="var(--font-mono)" font-size="10.5">changed anywhere:</text>
<text x="308" y="264" font-family="var(--font-mono)" font-size="10.5">reload()</text>
</svg>
<figcaption>Activation subscribes the controller to the stored value and seeds the model with <code>reload()</code>. The user's pick, in accent, goes from the picker through its binding into <code>NotebookSelection</code>; the controller observes <code>selectedID</code>, and <code>save()</code> writes it to the store. The save changes the setting, which runs <code>reload()</code> again — and because that fills the model with what it already holds, the loop ends there.</figcaption>
</figure>

The model holds what is offered and what is picked, and carries the one rule; the picker takes the model:

```swift
struct NotebookOption: Identifiable, Equatable {
    let id: NotebookID
    let title: String
}

// The user edits it. Its controller fills it.
@Observable @MainActor
final class NotebookSelection {
    private(set) var options: [NotebookOption]
    var selectedID: NotebookID?

    init(options: [NotebookOption] = [], selectedID: NotebookID? = nil) {
        self.options = options
        self.selectedID = options.contains { $0.id == selectedID } ? selectedID : nil
    }

    /// An ID that is not among the options — a notebook deleted since — selects nothing.
    func reset(options: [NotebookOption], selectedID: NotebookID?) {
        self.options = options
        self.selectedID = options.contains { $0.id == selectedID } ? selectedID : nil
    }
}

// Takes the model, never the controller. Works for any stored notebook choice.
struct NotebookPicker: View {
    @Bindable var selection: NotebookSelection

    var body: some View {
        Picker("", selection: $selection.selectedID) {
            ForEach(selection.options) { option in
                Text(option.title).tag(Optional(option.id))
            }
        }
        .labelsHidden()
        .fixedSize()
    }
}
```

The component controller fills the model from the setting and stores the user's pick:

```swift
@StateObserving @MainActor
final class DefaultNotebookSelectionController {
    let selection = NotebookSelection()

    func observeState() {
        // SUBSCRIBE — the stored value, or the notebooks on offer, changed anywhere.
        observations.observe({ NoteSettings.shared.defaultNotebookID }, perform: { [weak self] in
            self?.reload()
        })
        observations.observe(NotificationCenter.default.publisher(for: .notebooksDidChange)) { [weak self] _ in
            self?.reload()
        }
        // SEED
        reload()
        // STORE — what the user picks.
        observations.observe({ [weak self] in self?.selection.selectedID }, perform: { [weak self] in
            self?.save()
        })
    }

    private func reload() {
        selection.reset(
            options: Notebook.all().map { NotebookOption(id: $0.id, title: $0.title) },
            selectedID: NoteSettings.shared.defaultNotebookID
        )
    }

    private func save() {
        guard let selectedID = selection.selectedID,
              selectedID != NoteSettings.shared.defaultNotebookID else {
            return
        }
        NoteSettings.shared.defaultNotebookID = selectedID
    }
}
```

The setup sheet is an AppKit owner. It activates the controller with its view:

```swift
final class WelcomeNotebookViewController: NSViewController {
    private let defaultNotebook = DefaultNotebookSelectionController()

    override func loadView() {
        view = NSHostingView(rootView: WelcomeNotebookView(
            selection: defaultNotebook.selection,
            onContinue: { [weak self] in self?.continueSetup() }
        ))
    }

    override func viewWillAppear() {
        super.viewWillAppear()
        defaultNotebook.activateObservation()
    }

    override func viewWillDisappear() {
        super.viewWillDisappear()
        defaultNotebook.deactivateObservation()
    }
}
```

The settings window's General pane is the other owner, a SwiftUI Screen that keeps the controller in `@State` and activates it in `.onAppear` and `.onDisappear` — <a href="/guide/07-11-settings-window">Chapter 7.11</a> shows it. A view controller that observes state of its own is a `StateObservingContainer` instead, lists the controller in `childStateObservers`, and its own activation pair covers it, as the tag filter's owner does above.

- <strong>The owner does three things:</strong> create the controller, pass `controller.selection` to the view, activate and deactivate it with the view. It writes no code for loading or storing.
- <strong>The view reports no edit.</strong> Picking a notebook is a write to the model through the binding. There is no `onChange` closure and no action. `onContinue` is an intent, and the owner decides what it means.
- <strong>Every activation fills the model again</strong>, so a value that changed while the view was away, or a notebook created in the meantime, shows on return.
- <strong>Subscribe, seed, then observe the model.</strong> `observe({ read }, perform:)` doesn't fire for the value it starts with, so filling the model on activation stores nothing.
- <strong>`save()` skips a value that is already stored.</strong> A reload changes the model, which runs `save()` a turn later; the check ends it there. A save changes the setting, which runs `reload()`; that fills the model with what it already holds, and nothing is notified.
- <strong>The closures that read the model capture `self` weakly.</strong> The model keeps a pending observation until its next change, and the controller owns the model, so a strong `self` there keeps the controller alive after its owner let go of it.
- <strong>It decides nothing.</strong> Which ID selects nothing is the model's rule. The controller reads the store, calls `reset`, and writes the store.
- <strong>It writes the store and nothing else.</strong> A setting is its own manager, and one setting needs no Action. Whatever has to happen because the value changed belongs to the object that owns that effect, which observes the setting.
- A preview needs no controller: `NotebookPicker(selection: NotebookSelection(options: [work, home], selectedID: home.id))`.

<strong>Variations.</strong> A second stored notebook choice — where quick notes from the menu bar go, say — is a second controller over the same model type and the same picker. Two values that are always offered together get one controller with two models, each passed to its own picker. An "Other…" item that opens a panel is an intent the picker reports; the owner presents the panel and writes the result into the model, and the controller stores it like any other pick. A stored value that needs translating — an older format, a value that is no longer offered — is a function on the stored type or a rule on the model, tested there and called from `reload()`. And once the control needs another controller's state, or values its owner has to pass in, it is no longer self-contained: it becomes a child view controller, which coordinates like any other. The settings window gives every section that derives anything this same shape — <a href="/guide/07-11-settings-window">Chapter 7.11</a>.

## What holds for both

- <strong>Its owner activates it with the view.</strong> When it reacts to state it conforms to `StateObserving` — a menu controller that only rebuilds as its menu opens observes nothing and doesn't (<a href="/guide/07-10-menus">Chapter 7.10</a>) — and its owner activates it on the owner's own scope — or lists it in `childStateObservers` and lets a container do it, exactly as <a href="/guide/07-8-state-observing">Chapter 7.8</a> describes. It never activates itself, so it never reacts while its component is off screen.
- <strong>It is never handed to a view.</strong> The owner places the AppKit control it built, or passes the model it fills to the SwiftUI view.
- <strong>It is self-contained.</strong> It knows its component and the store or model behind it, nothing else. Owner-specific context an AppKit control needs — the tag filter's notebook — is a plain input; a stored-value controller takes none. Once either needs another controller's state, it is a child view controller.
- <strong>It keeps no task.</strong> Filling and storing are synchronous. Options that take time to load come from a <a href="/guide/07-5-view-state-controllers">view state controller</a>.
- <strong>It decides nothing, and gets no tests.</strong> A rule about what is offered or selected — which options are offered, what a stored value that is no longer offered selects — goes on the model, or on a model-layer query, and is tested there.

<div class="rule">
<span class="rule-label">The rule</span>

A component controller owns exactly one component and the behavior around it. The moment it starts assembling several components into a layout, it's becoming a view controller; the moment other objects start reading state off it, that state wants to be a view state model with a controller writing it. Both are signs to promote, not to grow.

</div>

## Naming and where it lives

- <strong>A component controller is named for what its control edits or is:</strong> `DefaultNotebookSelectionController` fills a `NotebookSelection` for the default notebook; `TagFilterButtonController` drives the tag filter button. The model is named for what it represents, like any state object in <a href="/guide/07-4-view-state">Chapter 7.4</a>, and the view for the control — `NotebookPicker`, which works for any stored notebook choice.
- <strong>A role word in a name must be true.</strong> A type named `…Controller` coordinates; a type that does the work itself is not named a controller.
- <strong>A component controller that serves several screens lives with the shared UI</strong> its control belongs to, not in any one screen's folder — `UI/Shared/NotebookPicker/`, holding `NotebookSelection.swift` (with `NotebookOption`), `NotebookPicker.swift` and `DefaultNotebookSelectionController.swift`, per <a href="/guide/01-1-project-layout">Chapter 1.1</a>.

## What gets tests

The model's rule gets unit tests, on plain values: a selected ID that is not among the options selects nothing, in `init` and in `reset`. The component controller, the picker and the owners get none — the controller connects a store to a model, and every rule is on the model. The same goes for the AppKit form: what the tag filter offers is a model-layer query, tested there, and the controller around the button is not.

The rest is checked without a test. The picker's previews show each state, built without a controller. That the picker stores the pick, and follows a change made elsewhere, is checked by running the app: pick a notebook in one owner and see it in the other, and change the setting while the picker is on screen and see it follow. <a href="/guide/09-1-which-tests-to-write">Chapter 9.1</a> has the general split.

## Check before you finish

- Is the controller handed to a view, instead of the AppKit control it built or the model it fills?
- Does it activate itself, or does nobody deactivate it?
- Does it read another controller's state, or — over a stored value — take values from its owner?
- Does it decide something that should be a rule on the model or a model-layer query?
- Does it keep a task, or load options that take time?
- Does `save()` skip a value that is already stored, and do the closures that read the model capture `self` weakly?
- Does it assemble more than one component, or do other objects read state off it?

<div class="seealso">
<strong>Ahead in this guide</strong>
The activation lifecycle a component controller runs on, and how a container activates its children, is <a href="/guide/07-8-state-observing">Chapter 7.8</a>. The menu controller, the most common component controller around an AppKit control, is <a href="/guide/07-10-menus">Chapter 7.10</a>. The settings window reuses the default-notebook picker and gives its other sections the same shape: <a href="/guide/07-11-settings-window">Chapter 7.11</a>.
</div>
