---
title: "Choosing an Observation Tool"
description: "Three tools take part in observation — `@StateObserving`, `@Tracked` and `@Observable` — and each one in the wrong place costs something: an activation lifecycle with nothing behind it, a controller a view can reach, a large value compared on every write. This subchapter settles which type gets which with one question, whether the object is watched or watches, shows the answers on one screen of the notebook app, and lists when each tool fits, the combinations that occur, and the signs that one is misplaced."
order: 7
subOrder: 9
---

Three tools take part in observation — `@StateObserving`, `@Tracked` and `@Observable` — and each one in the wrong place costs something: an activation lifecycle with nothing behind it, a controller a view can reach, a large value compared on every write. This subchapter settles which type gets which with one question, whether the object is watched or watches, shows the answers on one screen of the notebook app, and lists when each tool fits, the combinations that occur, and the signs that one is misplaced. How the tools work — activation, subscribe-seed-track, what `@Tracked` does on assignment — is <a href="/guide/07-8-state-observing">Chapter 7.8</a>.

## Watched, or watching?

Three tools, one question decides between them: <strong>is this object watched, or does it watch?</strong>

- <strong>Watched</strong> — others need to know when its state changes. It gets `@Tracked` on a property, or `@Observable` on the class.
- <strong>Watches</strong> — it reacts to changes or renders them. It gets `@StateObserving`.

The two are independent. A flow controller is watched and watches nothing. A view controller usually watches, and is watched only when it holds a `@Tracked` value of its own.

<figure class="diagram">
<svg viewBox="0 0 760 345" role="img" aria-label="A two-by-two grid. Columns answer whether an object watches: no, or yes, which gets @StateObserving. Rows answer whether it is watched: yes, which gets @Tracked or @Observable, or no. Watched but watching nothing: NoteDetailState, a loader's model, @Observable; NotePublishController, a flow controller with a @Tracked private(set) value; SyncAccountForm, an editable form, @Observable. Watched and watching: UnsyncedBadgeView, which renders its own @Tracked data; SidebarFooterViewController, which renders its own @Tracked summary. Neither: NoteDetailStateController, a loader watched only through its model; NoteDetailView, a SwiftUI view whose body tracks what it reads; NoteManager and Note, the model layer, which posts notifications. Watching but not watched: NoteDetailViewController, which reacts to a notification and renders a tracked value; DefaultNotebookSelectionController, a component controller; NotebookSidebarController, a container that arms its children. The tool names on the axes are drawn in accent.">
<text x="460" y="24" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">Does it watch?</text>
<text x="320" y="48" text-anchor="middle" font-family="var(--font-mono)" font-size="10.5" opacity="0.7">no</text>
<text x="607" y="48" text-anchor="middle" font-family="var(--font-mono)" font-size="10.5"><tspan opacity="0.7">yes · </tspan><tspan fill="var(--accent)">@StateObserving</tspan></text>
<text x="90" y="24" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">Is it watched?</text>
<text x="90" y="112" text-anchor="middle" font-family="var(--font-mono)" font-size="10.5" opacity="0.7">yes</text>
<text x="90" y="130" text-anchor="middle" font-family="var(--font-mono)" font-size="10.5" fill="var(--accent)">@Tracked</text>
<text x="90" y="146" text-anchor="middle" font-family="var(--font-mono)" font-size="10.5" fill="var(--accent)">or @Observable</text>
<text x="90" y="273" text-anchor="middle" font-family="var(--font-mono)" font-size="10.5" opacity="0.7">no</text>
<rect x="180" y="60" width="280" height="134" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<rect x="470" y="60" width="275" height="134" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<rect x="180" y="204" width="280" height="130" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<rect x="470" y="204" width="275" height="130" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="196" y="84" font-family="var(--font-mono)" font-size="10.5">NoteDetailState</text>
<text x="196" y="99" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">a loader's model · @Observable</text>
<text x="196" y="124" font-family="var(--font-mono)" font-size="10.5">NotePublishController</text>
<text x="196" y="139" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">flow controller · @Tracked private(set)</text>
<text x="196" y="164" font-family="var(--font-mono)" font-size="10.5">SyncAccountForm</text>
<text x="196" y="179" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">editable form · @Observable</text>
<text x="486" y="84" font-family="var(--font-mono)" font-size="10.5">UnsyncedBadgeView</text>
<text x="486" y="99" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">renders its own @Tracked data</text>
<text x="486" y="124" font-family="var(--font-mono)" font-size="10.5">SidebarFooterViewController</text>
<text x="486" y="139" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">renders its own @Tracked summary</text>
<text x="196" y="228" font-family="var(--font-mono)" font-size="10.5">NoteDetailStateController</text>
<text x="196" y="243" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">loader · watched through its model</text>
<text x="196" y="266" font-family="var(--font-mono)" font-size="10.5">NoteDetailView</text>
<text x="196" y="281" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">SwiftUI view · body tracks what it reads</text>
<text x="196" y="304" font-family="var(--font-mono)" font-size="10.5">NoteManager, Note</text>
<text x="196" y="319" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">model layer · posts notifications</text>
<text x="486" y="228" font-family="var(--font-mono)" font-size="10.5">NoteDetailViewController</text>
<text x="486" y="243" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">reacts · renders a tracked value</text>
<text x="486" y="266" font-family="var(--font-mono)" font-size="10.5">DefaultNotebookSelectionController</text>
<text x="486" y="281" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">component controller</text>
<text x="486" y="304" font-family="var(--font-mono)" font-size="10.5">NotebookSidebarController</text>
<text x="486" y="319" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">container · arms its children</text>
</svg>
<figcaption>The two questions are independent, so every quadrant has members. An object gets the tool for each "yes" it answers — <code>@Tracked</code> or <code>@Observable</code> for being watched, <code>@StateObserving</code> for watching — and one in the bottom-left quadrant gets none of them.</figcaption>
</figure>

What each tool does, and where it goes:

<div class="table-wrap">
<table>
<thead><tr><th></th><th>Makes</th><th>Goes on</th></tr></thead>
<tbody>
<tr><td><code>@Tracked</code></td><td>One property observable</td><td>A property of a plain class</td></tr>
<tr><td><code>@Observable</code></td><td>Every stored property of a class observable</td><td>A class whose purpose is to be state</td></tr>
<tr><td><code>@StateObserving</code></td><td>A class able to observe: <code>observations</code>, <code>observeState()</code>, activation</td><td>The class that reacts or renders</td></tr>
</tbody>
</table>
</div>

## Example: one screen, every answer

The note detail screen shows a loaded note and has a Publish button — <a href="/guide/07-12-screen-examples">Chapter 7.12</a> builds it in full as <em>Several concerns on one screen</em>. Stripped down to the declarations, its types cover every answer to the question:

```swift
// Watched, watches nothing — a class whose job is to be state.
// The SwiftUI view reads it by reference.
@Observable @MainActor
final class NoteDetailState {
    fileprivate(set) var title = ""
    fileprivate(set) var body = ""
    fileprivate(set) var isLoading = false
}

// Neither — the loader is watched only through its model, and observes nothing.
// Its view controller decides when to call reload().
@MainActor
final class NoteDetailStateController {
    let state = NoteDetailState()
    func reload() { /* … */ }
}

// A plain struct — not observable itself. Its holder makes it observable.
struct NotePublication: Equatable {
    private(set) var isRunning = false
}

// Watched, watches nothing — one small value on its only writer.
@MainActor
final class NotePublishController {
    @Tracked private(set) var publication = NotePublication()
    func publish(_ noteID: NoteID, in notebook: Notebook) async -> NotePublishResult { /* … */ }
}

// Neither — a SwiftUI view. body tracks whatever it reads.
struct NoteDetailView: View {
    let state: NoteDetailState          // large, by reference
    var publication: NotePublication    // small, assigned by the view controller
    var body: some View { /* … */ }
}

// Watches — it reacts to a notification and renders a tracked value.
@StateObserving
final class NoteDetailViewController: NSViewController {
    private let detail = NoteDetailStateController()
    private let publishController = NotePublishController()
    private var hostingView: NSHostingView<NoteDetailView>!

    func observeState() {
        observations.observe(NotificationCenter.default.publisher(for: .noteDidChange)) { [weak self] _ in
            self?.detail.reload()
        }
        observations.track { [weak self] in self?.updatePublication() }
    }

    private func updatePublication() {
        hostingView.rootView.publication = publishController.publication
    }
}
```

One more type takes part without appearing: `NoteManager` posts `.noteDidChange` when a note changes, and gets none of the three. Each choice has a reason. The note is several fields a view lists by reference, so it is an `@Observable` model. The publication is one small value with one writer, so it is `@Tracked` on that writer. The view controller is the only class here that reacts or renders, so it is the only `@StateObserving` one. The loader, the view and the manager get nothing, and nothing about the screen is missing for it.

## When each one fits, and when it doesn't

### `@StateObserving`

`@StateObserving` goes on a class that does at least one of three things: renders state into views it owns — an AppKit view's properties, or a value assigned to a hosted SwiftUI root view; reacts to a notification or publisher; or reacts to a change of observable state, such as an edit the user made in a bound form. That is typically a view controller, an AppKit view that renders itself, a controller for a toolbar item or a sidebar section, or a component controller — <a href="/guide/07-7-component-controllers">Chapter 7.7</a>. A component controller is activated by its owner on the owner's scope, never by itself. Leave it off when:

- <strong>The class is only watched.</strong> Loaders, flow controllers and state objects never get it. A loader does not subscribe to what makes its data stale; its view controller does and calls `reload()` — <a href="/guide/07-5-view-state-controllers">Chapter 7.5</a>.
- <strong>The view controller has nothing to react to.</strong> It hosts a SwiftUI view, hands it an `@Observable` object, and receives intents through closures. SwiftUI tracks the object itself; `@StateObserving` with an empty `observeState()` is noise.
- <strong>The type is a SwiftUI view.</strong> `body`, `.onChange` and `.task` are its tools.
- <strong>The class is in the model layer.</strong> Managers and domain models signal with notifications and observe nothing this way.
- <strong>A simple AppKit view has properties its owner sets one by one</strong> and reads no other state. A `didSet { apply() }` is enough.

### `@Tracked`

`@Tracked` fits when all of these hold: the value lives on a controller or a view controller, and that class is its only writer; something observes it — a tracked updater renders it, or `observe({ read }, perform:)` reacts to it; the type is `Equatable`; and it is small enough that comparing it on every assignment is cheap. Typical are a view controller's derived summary, a flow controller's value, and a flag or mode that decides what a view controller shows. Make it `private(set)` when another object reads it and `private` when only its owner does — with a struct and mutating transitions, `private(set)` is what stops everyone else from changing it. Leave it off when:

- <strong>Nothing observes the value.</strong> Then it is a plain property. Inputs from a parent are usually plain properties with a `didSet`.
- <strong>The class is `@Observable`.</strong> That macro cannot rewrite a wrapped property; an `@Observable` class keeps plain stored properties.
- <strong>SwiftUI must bind to it.</strong> Bindings need an `@Observable` object and `@Bindable`.
- <strong>The value is a large collection or a loaded document</strong>, or several pieces that change independently, or it loads asynchronously or cascades. Each assignment compares the whole value and re-runs every updater that read it. Use an `@Observable` model written by a loader — <a href="/guide/07-5-view-state-controllers">Chapter 7.5</a>.
- <strong>The state is a domain model, a store or a manager's own state.</strong> Those are never observation-tracked; they post notifications.

### `@Observable`

`@Observable` makes a class whose job is to be state: state the user edits in a SwiftUI view, taken as `@Bindable` — including the read-write model a component controller fills — or a loader's model, with `fileprivate(set)` setters and the loader in the same file. Leave it off:

- <strong>A controller.</strong> A controller is never handed to a view. If one of its values must be observed, that value is `@Tracked`.
- <strong>Domain models, stores, managers</strong> — the exceptions being the flat main-actor settings and app-state objects of <a href="/guide/05-1-the-model">Chapter 5.1</a> — and `NSManagedObject` subclasses, whose accessors the macro cannot rewrite.
- <strong>Small read-only state</strong> that fits a value type. A struct with its rules, held as `@Tracked private(set)` by its writer, is simpler and cannot be mutated by anyone else.

## The combinations that occur

<div class="table-wrap">
<table>
<thead><tr><th>Class</th><th>Gets</th><th>Why</th></tr></thead>
<tbody>
<tr><td>View controller that sets values on its views or reacts to notifications</td><td><code>@StateObserving</code>; <code>@Tracked</code> for values of its own</td><td>It watches, and may hold state it renders.</td></tr>
<tr><td>View controller that only hands an <code>@Observable</code> to SwiftUI and receives intents</td><td>Nothing</td><td>SwiftUI does the tracking.</td></tr>
<tr><td>Loader</td><td>Nothing on the class; its model is <code>@Observable</code></td><td>It is watched through its model.</td></tr>
<tr><td>Flow controller</td><td><code>@Tracked private(set)</code> on its value</td><td>It is watched; it watches nothing.</td></tr>
<tr><td>Component controller</td><td><code>@StateObserving</code>; its model is <code>@Observable</code></td><td>It watches the store it mirrors and the model it owns.</td></tr>
<tr><td>Editable form</td><td><code>@Observable</code></td><td>SwiftUI binds to it.</td></tr>
<tr><td>Read-only value — an activity, a summary</td><td>Nothing; it is a struct</td><td>Its holder makes it observable.</td></tr>
<tr><td>AppKit view that renders itself from several properties</td><td><code>@StateObserving</code>; <code>@Tracked</code> on its data properties</td><td>It watches its own data and coalesces updates.</td></tr>
<tr><td>SwiftUI view</td><td>Nothing</td><td><code>body</code> tracks what it reads.</td></tr>
<tr><td>Manager, domain model</td><td>Nothing</td><td>Notifications.</td></tr>
</tbody>
</table>
</div>

## Signs that one is misplaced

- `@StateObserving` on a class whose `observeState()` is empty or only forwards to another object.
- `@StateObserving` on a loader or a flow controller.
- A component controller that activates itself, or that nobody deactivates.
- `@Tracked` on a property nobody reads inside a `track` or `observe`.
- `@Tracked` inside an `@Observable` class.
- An `@Observable` controller passed to a view.
- A notification handler that sets a label or reloads a table directly, with no tracked updater in between — <a href="/guide/07-8-state-observing">Chapter 7.8</a> shows the fix.
- An observation created outside `observeState()`.

The second sign is the most common one, because a loader knows what it loaded and so seems the natural place to watch for it changing. The fix moves the subscription to the view controller, which already watches, and takes the tool off the loader:

```swift
// Misplaced — the loader subscribes for itself, and now needs activating.
@StateObserving
final class NoteDetailStateController {
    func observeState() {
        observations.observe(NotificationCenter.default.publisher(for: .noteDidChange)) { [weak self] _ in
            self?.reload()
        }
    }
}

// In place — no @StateObserving on the loader; the view controller's
// observeState() routes the signal to it.
observations.observe(NotificationCenter.default.publisher(for: .noteDidChange)) { [weak self] _ in
    self?.detail.reload()
}
```

<div class="seealso">
<strong>Ahead in this guide</strong>
Menus — view components wired to Actions, whose menu controllers rebuild on demand — are next: <a href="/guide/07-10-menus">Chapter 7.10</a>. The settings window, where a section binds straight to an <code>@Observable</code> settings object or gets a component controller of its own, is <a href="/guide/07-11-settings-window">Chapter 7.11</a>.
</div>
