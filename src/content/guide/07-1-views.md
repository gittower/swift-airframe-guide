---
title: "Views"
description: "SwiftUI renders. AppKit controls. A view draws the state it is given and reports what the user wants through closures, and nothing else. This subchapter covers that contract — what a view receives, what it reports back, and what it never does — and how views compose and swap, where their layout and styling live, and how Screens, Pages and Views are named."
order: 7
subOrder: 1
---

A view is the part of a screen that draws. It is given state, renders it, and reports what the user wants through closures; where the state came from and what happens to an intent are someone else's business. This subchapter covers that contract and how views are put together. How a SwiftUI view is hosted inside AppKit, and the three ways state reaches it there, is <a href="/guide/07-2-hosting-swiftui">Chapter 7.2</a>.

## SwiftUI renders, AppKit controls

A SwiftUI view in Airframe is deliberately dumb: given state, it draws it and emits intents through closures, and nothing else. Window and tab structure, the responder chain, drag and drop, toolbar items, notification subscriptions, and navigation all stay in an AppKit view controller. SwiftUI is hosted <em>inside</em> that controller as a rendering layer, not the other way around.

An `NSView` component follows the same contract, and everything in this subchapter applies to both. A view is one of a screen's parts, and it knows none of the others except the state it is handed. The view controller that assembles views and coordinates them is <a href="/guide/07-3-view-controllers">Chapter 7.3</a>; the state objects between the two, and the controllers that write them, start at <a href="/guide/07-4-view-state">Chapter 7.4</a>. When the behavior around one component outgrows its view controller, a component controller takes it over — <a href="/guide/07-7-component-controllers">Chapter 7.7</a>.

## A view's interface

A view's interface has two halves and a private middle: semantic data in, intents out, and the mapping from one to pixels kept inside. It knows nothing about where its data came from or what happens after an intent leaves.

```swift
final class SyncStatusView: NSView {
    // Data interface — public, semantic
    var status: SyncState.Status = .idle {
        didSet { guard status != oldValue else { return }; apply() }
    }

    // Action interface — public
    var onRetry: (() -> Void)?

    // Presentation mapping — private
    private func apply() {
        label.stringValue = title(for: status)   // status → string happens here, nowhere else
        spinner.isHidden = status != .syncing
    }
}
```

A SwiftUI view has the same shape. The sync account sheet's view takes the form the user fills in, a value describing how connecting is going, and two intents:

```swift
struct SyncAccountFormView: View {
    @Bindable var form: SyncAccountForm             // edited by the user
    var connection: SyncAccountConnection           // read
    var onSubmit: () -> Void
    var onCancel: () -> Void

    var body: some View { /* … */ }
}
```

Nothing in either signature is a controller, a manager or an Action, so a preview builds the view in any state it likes: `SyncAccountFormView(form: SyncAccountForm(), connection: .init(activity: .connecting), onSubmit: {}, onCancel: {})`. The whole sheet, with the flow controller that writes `connection`, is built in <a href="/guide/07-6-flow-controllers">Chapter 7.6</a>.

## What the view reports back

A view has two ways to tell the rest of the screen something, and they are not interchangeable.

<figure class="diagram">
<svg viewBox="0 0 760 270" role="img" aria-label="Diagram of what a view reports back. In the middle, SyncAccountFormView. Above it, the view controller. An accent-coloured arrow labelled onSubmit and onCancel runs from the view up to the view controller: an intent is a closure. On the right, the read-only SyncAccountConnection value, which the view only reads. Below left, the read-write SyncAccountForm model, connected to the view by a two-way binding labelled form.server: an edit is a write through the binding, not a closure. A dashed line from the view controller down to the form is labelled observes, then reset(): when the view controller must react to an edit, it observes the model.">
<defs>
<marker id="arrReports" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
<path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
</marker>
<marker id="arrReportsAccent" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
<path d="M0,0 L10,5 L0,10 z" fill="var(--accent)"/>
</marker>
</defs>
<rect x="270" y="18" width="220" height="52" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="380" y="40" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">View controller</text>
<text x="380" y="57" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">decides what an intent means</text>
<rect x="270" y="120" width="220" height="52" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="380" y="142" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">SyncAccountFormView</text>
<text x="380" y="159" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">state in · intents out</text>
<rect x="560" y="120" width="180" height="52" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="650" y="142" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">SyncAccountConnection</text>
<text x="650" y="159" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">read-only value</text>
<rect x="40" y="200" width="190" height="52" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="135" y="222" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">SyncAccountForm</text>
<text x="135" y="239" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">read-write · the user writes it</text>
<line x1="380" y1="118" x2="380" y2="72" stroke="var(--accent)" stroke-width="1.8" stroke-dasharray="1 6" stroke-linecap="round" marker-end="url(#arrReportsAccent)"/>
<text x="388" y="92" font-family="var(--font-mono)" font-size="10.5" fill="var(--accent)">intent · onSubmit · onCancel</text>
<line x1="558" y1="146" x2="492" y2="146" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrReports)"/>
<text x="525" y="138" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5">reads</text>
<polyline points="320,174 320,226 232,226" fill="none" stroke="currentColor" stroke-width="1.5" marker-start="url(#arrReports)" marker-end="url(#arrReports)"/>
<text x="328" y="206" font-family="var(--font-mono)" font-size="10.5">edit · $form.server</text>
<polyline points="268,44 135,44 135,198" fill="none" stroke="currentColor" stroke-width="1.5" stroke-dasharray="4 4" marker-end="url(#arrReports)"/>
<text x="143" y="112" font-family="var(--font-mono)" font-size="10.5">observes</text>
<text x="143" y="128" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">→ reset()</text>
</svg>
<figcaption>Two ways out of a view. An intent is a closure the view controller receives and interprets. An edit is a write through a binding into the read-write model, and the view reports nothing about it; when the view controller has to react to an edit, it observes the model it already holds.</figcaption>
</figure>

- <strong>A closure is an intent</strong> — something the user wants done: `onSubmit`, `onCancel`, `onDelete`. The view controller decides what it means. One Cancel button is one `onCancel`; whether that stops running work or closes the window is decided by the view controller from state.
- <strong>An edit is not an intent.</strong> The user changing a field, a toggle or a selection is a write to the editable state object. The view has no `onSomethingChanged` closure and no `.onChange` that calls out.
- <strong>When the view controller must react to an edit</strong>, it observes the state it already holds and calls a method named for what should happen:

```swift
observations.observe({ [weak self] in self?.form.server }, perform: { [weak self] in
    self?.connectionController.reset()   // a failure shown for the old server no longer applies
})
```

A component controller does the same for the model it owns: it observes the model and stores the edit — <a href="/guide/07-7-component-controllers">Chapter 7.7</a>. How `observations.observe` fits into a view controller's `observeState()` is <a href="/guide/07-8-state-observing">Chapter 7.8</a>.

<div class="rule">
<span class="rule-label">The rule</span>

A view takes exactly two things: state and closures for its intents. State is a model the view reads, a value the view controller sets on it, or an object the user edits through bindings. Never the controller that writes it, never a manager, never an Action. A view emits an intent and reacts to state — it does not handle the action itself; the view controller receives the intent and dispatches it. The only exceptions have no coordination in them at all: a static info sheet, or a `Toggle` bound straight to a flat settings object as `EditorSectionView` does in <a href="/guide/02-4-settings">Chapter 2.4</a>, where the settings object is its own manager and there is no controller to go around — and <a href="/guide/07-11-settings-window">Chapter 7.11</a> marks exactly where that exception ends. This is the single most important thing to check on any view: does it take anything other than state and closures?

</div>

## Composing and swapping without the parent knowing internals

Both a view and its owning controller swap subviews, but for different reasons, and mixing them up is the most common way this pattern erodes.

<div class="table-wrap">
<table>
<thead><tr><th>Question</th><th>Who swaps</th></tr></thead>
<tbody>
<tr><td>Same data interface, different visual state (loading vs. loaded)?</td><td>The view — toggle internally, the parent's contract never changes.</td></tr>
<tr><td>Different data, different interactions, a different component entirely?</td><td>The controller — this is a coordination decision, not a presentation one.</td></tr>
</tbody>
</table>
</div>

Rule of thumb: if the controller would have to change what properties it sets or what closures it wires, it's a controller-level swap. If the public interface stays identical, the view handles it alone.

## Layout and styling as local concerns

Constraints are built where the view is built — a component's own `loadSubviews()`, a controller's own `loadView()` — never through a shared layout helper that hides what `NSLayoutConstraint` is actually doing. Colors, images, and fonts follow the same instinct: define them as close to their one usage as possible, using the platform's own type-safe asset accessors directly. Promote something to a shared extension only once a second, unrelated view genuinely needs the same value — a global styles singleton accumulates exactly the stale, nobody-owns-this cruft that scoping avoids.

## Naming: Screen, Page, View

A <strong>Screen</strong> (or the AppKit view controller playing that role) owns the screen's state and whatever controllers write it, hands the state down, and wires up loading; a <strong>Page</strong> is one step within a Screen's multi-step flow; a <strong>View</strong> is pure rendering, previewable in every state because it depends on nothing but the state handed to it. In SwiftUI composition, reach for a <strong>ViewModifier</strong> to restyle an existing view, a <strong>ViewBuilder container</strong> for a reusable layout shape with swappable content, and a <strong>custom View struct</strong> for a complete, semantically named component — and avoid `@ViewBuilder` computed properties entirely; they recompute on every render, can't hold state, and are a strong signal the content wants to be its own View struct instead.

<div class="seealso">
<strong>Ahead in this guide</strong>
How a SwiftUI view is hosted inside an AppKit view controller, and the three ways state reaches it, is next: <a href="/guide/07-2-hosting-swiftui">Chapter 7.2</a>. The view controller that assembles views and coordinates them is <a href="/guide/07-3-view-controllers">Chapter 7.3</a>; the state a view is given, and the controllers that write it, start at <a href="/guide/07-4-view-state">Chapter 7.4</a>. Menus — themselves just view components wired to Actions — are <a href="/guide/07-10-menus">Chapter 7.10</a>. Moving between screens without one view holding a reference to another is <a href="/guide/08-navigation">Chapter 8</a>.
</div>
