---
title: "Hosting SwiftUI"
description: "A SwiftUI view hosted inside an AppKit view controller follows the same contract as any other view — state in, closures out — and still reacts to live changes. This subchapter covers which host to use, the three ways state reaches a hosted SwiftUI view, and the one way it silently goes stale, along with the anti-pattern that usually hides it."
order: 7
subOrder: 2
---

A SwiftUI view in Airframe lives inside an AppKit view controller, which hosts it as a rendering layer. It follows the same contract as an `NSView` component from <a href="/guide/07-1-views">Chapter 7.1</a> — state in, closures out — and a dumb view can still react to live changes. This subchapter covers which host to use, the three supported ways for state to reach the hosted view, and the one way it silently goes stale.

## Choosing the host

```swift
// The whole content is SwiftUI, and the controller has no lifecycle work of its own.
let pane = NSHostingController(rootView: GeneralSettingsScreen())

// AppKit and SwiftUI mix, or the controller has real lifecycle work to do.
override func loadView() {
    hostingView = NSHostingView(rootView: SyncAccountFormView(/* state and closures */))
    view = hostingView
}
```

<div class="rule">
<span class="rule-label">The rule</span>

Use `NSHostingController` when a view controller's entire content is SwiftUI and needs no custom lifecycle logic — it's less code and just works. Use a plain `NSViewController` hosting an `NSHostingView` as a subview whenever AppKit and SwiftUI need to mix, or the controller has real lifecycle work to do: `NSHostingController` creates its view eagerly inside its own `loadView`, so `viewDidLoad` on a subclass can fire earlier than expected. Never rely on it for critical setup.

</div>

The settings window's panes are the first case — <a href="/guide/07-11-settings-window">Chapter 7.11</a>. Every other view controller in this chapter is the second.

## Three ways in

There are three supported ways for state to reach a hosted SwiftUI view. A screen may use more than one: one per piece of state, chosen by who writes it and how large it is — the table of kinds of state in <a href="/guide/07-4-view-state">Chapter 7.4</a>.

<figure class="diagram">
<svg viewBox="0 0 760 300" role="img" aria-label="Three columns, one per way state reaches a hosted SwiftUI view. Left: an @Observable model by reference, for collections and large state. NoteListState, written by its loader, reaches NoteListView as a let property, and the view re-renders whatever body read. Middle: a value the view controller assigns, for small read-only state. The view controller's tracked updater assigns rootView.connection on SyncAccountFormView, which is updated in place rather than rebuilt. Right: an @Observable object the user edits, for two-way state. SyncAccountForm and SyncAccountFormView are joined by a two-way binding, $form.server, through a @Bindable property. The three arrows into the views are drawn in the accent colour. A note along the bottom says that below the root view, subviews take plain values.">
<defs>
<marker id="arrHost" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
<path d="M0,0 L10,5 L0,10 z" fill="var(--accent)"/>
</marker>
</defs>
<text x="130" y="28" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">1 · A model by reference</text>
<text x="130" y="44" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">collections · large state</text>
<text x="380" y="28" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">2 · A value the VC assigns</text>
<text x="380" y="44" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">small · read-only</text>
<text x="630" y="28" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">3 · An object the user edits</text>
<text x="630" y="44" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">two-way</text>
<rect x="30" y="66" width="200" height="52" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="130" y="88" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">NoteListState</text>
<text x="130" y="105" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">@Observable · its loader writes it</text>
<rect x="280" y="66" width="200" height="52" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="380" y="88" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">View controller</text>
<text x="380" y="105" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">tracked updater</text>
<rect x="530" y="66" width="200" height="52" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="630" y="88" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">SyncAccountForm</text>
<text x="630" y="105" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">@Observable · the user writes it</text>
<rect x="30" y="200" width="200" height="52" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="130" y="222" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">NoteListView</text>
<text x="130" y="239" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">re-renders what body read</text>
<rect x="280" y="200" width="200" height="52" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="380" y="222" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">SyncAccountFormView</text>
<text x="380" y="239" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">updated in place, not rebuilt</text>
<rect x="530" y="200" width="200" height="52" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="630" y="222" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">SyncAccountFormView</text>
<text x="630" y="239" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">@Bindable var form</text>
<line x1="130" y1="118" x2="130" y2="198" stroke="var(--accent)" stroke-width="1.8" stroke-dasharray="1 6" stroke-linecap="round" marker-end="url(#arrHost)"/>
<text x="138" y="152" font-family="var(--font-mono)" font-size="10.5">let list</text>
<text x="138" y="168" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">read inside body</text>
<line x1="380" y1="118" x2="380" y2="198" stroke="var(--accent)" stroke-width="1.8" stroke-dasharray="1 6" stroke-linecap="round" marker-end="url(#arrHost)"/>
<text x="388" y="152" font-family="var(--font-mono)" font-size="10.5">rootView.connection = …</text>
<text x="388" y="168" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">var connection</text>
<line x1="630" y1="120" x2="630" y2="198" stroke="var(--accent)" stroke-width="1.8" stroke-dasharray="1 6" stroke-linecap="round" marker-start="url(#arrHost)" marker-end="url(#arrHost)"/>
<text x="638" y="152" font-family="var(--font-mono)" font-size="10.5">$form.server</text>
<text x="638" y="168" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">a binding, both ways</text>
<line x1="30" y1="276" x2="730" y2="276" stroke="currentColor" stroke-width="1.2" stroke-dasharray="4 5" opacity="0.6"/>
<text x="380" y="292" text-anchor="middle" font-family="var(--font-mono)" font-size="10" opacity="0.65">below the root view, subviews take plain values</text>
</svg>
<figcaption>The three ways in. The sync account sheet uses two of them on the same view: the form arrives as a <code>@Bindable</code> object the user edits, and how connecting is going arrives as a value the view controller assigns.</figcaption>
</figure>

### An `@Observable` model by reference — collections and large state

The Observation framework does the work: any `@Observable` property read inside `body` is tracked, so the view re-renders when exactly that state changes, and nothing has to tell it to. `NSHostingView` and `NSHostingController` take part in that tracking, so it holds inside an AppKit view controller.

```swift
struct NoteListView: View {
    let list: NoteListState                  // by reference
    var onDelete: (NoteID) -> Void

    var body: some View {
        List(list.notes) { note in           // read inside body — tracked
            NoteRow(note: note)
        }
    }
}
```

<div class="rule">
<span class="rule-label">The rule</span>

Hand a SwiftUI view the `@Observable` <strong>view state model</strong> — never the controller that writes it, even though the controller is the object you already hold — <strong>by reference</strong>, and read its properties <strong>inside `body`</strong>. Reading it outside `body` and passing the result down detaches it.

</div>

The loader that writes such a model, and why the view never sees past it, is <a href="/guide/07-5-view-state-controllers">Chapter 7.5</a>.

### A value the view controller assigns — small read-only state

For a small `Equatable` value — an activity, a status, a few flags — the view declares a plain `var`, and the view controller assigns it in place on the hosted root view, from a tracked updater:

```swift
struct SyncAccountFormView: View {
    @Bindable var form: SyncAccountForm
    var connection: SyncAccountConnection   // a plain value
    // …
}

// In the view controller's observeState()
observations.track { [weak self] in self?.updateConnection() }

private func updateConnection() {
    hostingView.rootView.connection = connectionController.connection
}
```

SwiftUI treats the assignment as an update of the same view, so focus and field contents survive. The view cannot mutate the value, and a preview passes it directly. This is the same pattern as an AppKit view whose properties the view controller sets, and it is the default for small state; use an `@Observable` model when the state is a collection, is expensive to compare, or has several pieces that change independently.

### An `@Observable` object the user edits — two-way state

Text fields, toggles, pickers and selection bind to an `@Observable` object: `@Bindable var form` and `$form.server`. The user is its writer. When the view controller must react to an edit, it observes the object — `observations.observe({ read }, perform:)` from <a href="/guide/07-8-state-observing">Chapter 7.8</a>; the view does not report edits through closures (<a href="/guide/07-1-views">Chapter 7.1</a>). A reusable control over a stored value brings a component controller, which observes its own model and stores the edit — <a href="/guide/07-7-component-controllers">Chapter 7.7</a>. The one binding that bypasses a screen-owned object is a `Toggle` on a flat settings object, which is its own manager — <a href="/guide/02-4-settings">Chapter 2.4</a>.

### All the ways in, side by side

Each kind of state has one way in, and a screen with several pieces uses several. An AppKit view is in the table for comparison: it is the second row without SwiftUI.

<div class="table-wrap">
<table>
<thead><tr><th>View and state</th><th>How</th></tr></thead>
<tbody>
<tr><td><strong>AppKit view</strong></td><td>The view exposes semantic properties; the view controller sets them from tracked updaters, as <code>updateComponents()</code> does in <a href="/guide/07-3-view-controllers">Chapter 7.3</a>.</td></tr>
<tr><td><strong>SwiftUI view, a small read-only value</strong></td><td>The view declares a plain <code>var</code>; the view controller assigns it in place on the hosted root view from a tracked updater.</td></tr>
<tr><td><strong>SwiftUI view, an observable model</strong></td><td>The view holds the model by reference (<code>let state</code>) and reads it inside <code>body</code>.</td></tr>
<tr><td><strong>SwiftUI view, state the user edits</strong></td><td><code>@Bindable var form</code>, with <code>$form.field</code> bindings.</td></tr>
</tbody>
</table>
</div>

Below the root view, subviews take plain values. Only the root needs the reference or the assigned property.

## The failure mode, and the anti-pattern that hides it

A `let content: SomeStruct` snapshot passed at construction and never assigned again is a detached copy — even if it came off an observable object. Mutating the source later does nothing to it. This is the single most common way a hosted SwiftUI view goes silently stale.

```swift
// Stale: a copy taken once. Nothing ever reaches the view again.
hostingView = NSHostingView(rootView: NoteInfoView(info: NoteInfo(note)))
```

The usual patch is worse than the problem: the view controller rebuilds the whole root view on every change and keeps a `lastValue` guard to avoid redundant rebuilds.

```swift
// The anti-pattern: change detection written by hand, and a view rebuilt instead of updated.
private var lastInfo: NoteInfo?

private func noteDidChange() {
    let info = NoteInfo(note)
    guard info != lastInfo else { return }
    lastInfo = info
    hostingView.rootView = NoteInfoView(info: info)
}
```

Moving the input to an `@Observable` model, or to a value assigned from a tracked updater, deletes all of it.

Assigning one property in place from a tracked updater is <em>not</em> that anti-pattern. Nothing is compared by hand — the updater runs because tracked state changed — and the view is updated, not rebuilt.

<div class="seealso">
<strong>Ahead in this guide</strong>
The view controller that hosts these views, and the tracked updaters that assign their values, is next: <a href="/guide/07-3-view-controllers">Chapter 7.3</a>. Which kind of state a piece of a screen is — and so which way in it takes — is <a href="/guide/07-4-view-state">Chapter 7.4</a>. The activation lifecycle behind <code>observations.track</code> and <code>observations.observe</code> is <a href="/guide/07-8-state-observing">Chapter 7.8</a>.
</div>
