---
title: "View Controllers"
description: "A view controller puts a screen together and runs it. It does four jobs — assemble, wire, map, and coordinate — always through the same override point, loadView(). This subchapter covers how a programmatic view controller is structured, built around a sync status view controller, and when a piece of UI has earned one of its own rather than staying embedded in its parent's."
order: 7
subOrder: 3
---

A view controller puts a screen together and runs it: it builds the views, owns the state they show and the controllers that write it, and decides what each intent means. It does that in four jobs — assemble, wire, map, and coordinate — always through the same override point, `loadView()`. This subchapter covers how a programmatic view controller is structured, and when a piece of UI has earned a view controller of its own rather than staying embedded in its parent's. It composes the view components from <a href="/guide/07-1-views">Chapter 7.1</a> and doesn't re-explain them.

## The four jobs

<div class="table-wrap">
<table>
<thead><tr><th>Job</th><th>Where</th><th>Does</th></tr></thead>
<tbody>
<tr><td><strong>Assemble</strong></td><td><code>loadView()</code></td><td>Create the root view and every top-level component, and lay them out.</td></tr>
<tr><td><strong>Wire</strong></td><td><code>loadView()</code>, <code>observeState()</code></td><td>Connect action closures and targets where a component is built; declare every subscription the controller reacts to.</td></tr>
<tr><td><strong>Map</strong></td><td>A tracked updater</td><td>Push current state into each component — one line per component, nothing more.</td></tr>
<tr><td><strong>Coordinate</strong></td><td>Action handlers</td><td>Receive intents and hand off to whatever should happen next — trigger a load, start a flow controller in a task it doesn't keep, call an action controller — and move values between the screen's state objects, which never know each other. The view controller keeps no task: whoever runs work keeps it and offers the cancel.</td></tr>
</tbody>
</table>
</div>

<figure class="diagram">
<svg viewBox="0 0 760 366" role="img" aria-label="Diagram of the four jobs inside SyncStatusViewController, drawn as a dashed container holding four boxes. Assemble, in loadView(), creates and lays out the components on the right: statusView and syncNowButton. Model signals, notifications on the left, feed Wire, in the closures and observeState(), which bridges them into state. An accent path runs from Wire to Map, updateComponents(), and from Map into the components, setting one property on each. The components send intents, onRetry and the button's target-action, back to Coordinate, syncNow(), which hands the gesture down to SyncActionController's startSync(of:), below the container.">
<defs>
<marker id="arrJobs" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
<path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
</marker>
<marker id="arrJobsAccent" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
<path d="M0,0 L10,5 L0,10 z" fill="var(--accent)"/>
</marker>
</defs>
<rect x="170" y="14" width="396" height="258" rx="10" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="6 5" opacity="0.8"/>
<text x="266" y="222" text-anchor="middle" font-family="var(--font-mono)" font-size="10" opacity="0.75">SyncStatusViewController</text>
<text x="266" y="238" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.6">keeps no task</text>
<rect x="186" y="34" width="160" height="50" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="266" y="55" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">Assemble</text>
<text x="266" y="72" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">loadView()</text>
<rect x="186" y="110" width="160" height="50" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="266" y="131" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">Wire</text>
<text x="266" y="148" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">closures · observeState()</text>
<rect x="390" y="110" width="160" height="50" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="470" y="131" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">Map</text>
<text x="470" y="148" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">updateComponents()</text>
<rect x="390" y="200" width="160" height="50" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="470" y="221" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">Coordinate</text>
<text x="470" y="238" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">syncNow()</text>
<rect x="10" y="110" width="128" height="50" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="74" y="131" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">Model signals</text>
<text x="74" y="148" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">notifications</text>
<rect x="600" y="34" width="146" height="150" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="673" y="56" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">Components</text>
<rect x="614" y="70" width="118" height="26" rx="6" fill="none" stroke="currentColor" stroke-width="1.2" opacity="0.85"/>
<text x="673" y="87" text-anchor="middle" font-family="var(--font-mono)" font-size="10">statusView</text>
<rect x="614" y="108" width="118" height="26" rx="6" fill="none" stroke="currentColor" stroke-width="1.2" opacity="0.85"/>
<text x="673" y="125" text-anchor="middle" font-family="var(--font-mono)" font-size="10">syncNowButton</text>
<text x="673" y="164" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">one property each</text>
<rect x="380" y="300" width="180" height="50" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="470" y="321" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">SyncActionController</text>
<text x="470" y="338" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">action controller · Chapter 6</text>
<line x1="346" y1="59" x2="598" y2="59" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrJobs)"/>
<text x="470" y="51" text-anchor="middle" font-family="var(--font-mono)" font-size="10.5">creates · lays out</text>
<line x1="138" y1="135" x2="184" y2="135" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrJobs)"/>
<line x1="346" y1="135" x2="388" y2="135" stroke="var(--accent)" stroke-width="1.8" stroke-dasharray="1 6" stroke-linecap="round" marker-end="url(#arrJobsAccent)"/>
<text x="367" y="127" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" fill="var(--accent)">state</text>
<line x1="550" y1="135" x2="598" y2="135" stroke="var(--accent)" stroke-width="1.8" stroke-dasharray="1 6" stroke-linecap="round" marker-end="url(#arrJobsAccent)"/>
<text x="574" y="127" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" fill="var(--accent)">sets</text>
<polyline points="673,184 673,225 552,225" fill="none" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrJobs)"/>
<text x="681" y="208" font-family="var(--font-mono)" font-size="10.5">intents</text>
<line x1="470" y1="250" x2="470" y2="298" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrJobs)"/>
<text x="478" y="288" font-family="var(--font-mono)" font-size="10.5">startSync(of:)</text>
</svg>
<figcaption>The four jobs in the sync status view controller below. Assemble builds the components once. Wire connects their intents and bridges the model's notifications into state; Map turns that state into one property per component, every time it changes. Coordinate receives the intents and hands them on — here to the action controller.</figcaption>
</figure>

## A view controller in full

Here's a sync-status view controller in full: a banner showing the current sync state, a button to trigger a sync, and a re-check whenever the notebook's sync settings change.

```swift
// MARK: - View Hierarchy
//
// SyncStatusViewController
// └─ root (NSView)
//    ├─ statusView (SyncStatusView)
//    └─ syncNowButton (NSButton)

@StateObserving
final class SyncStatusViewController: NSViewController {
    let notebook: Notebook   // owner-specific context, pushed in at init

    private let statusView = SyncStatusView()
    private let syncNowButton = NSButton(title: "Sync Now", target: nil, action: nil)

    @Tracked private var syncStatus: SyncState.Status = .idle
    @Tracked private var syncIsConfigured = false

    init(notebook: Notebook) {
        self.notebook = notebook
        super.init(nibName: nil, bundle: nil)
    }

    required init?(coder: NSCoder) { fatalError("init(coder:) has not been implemented") }

    // MARK: Assemble + Wire

    override func loadView() {
        let root = NSView()
        root.addSubview(statusView)
        root.addSubview(syncNowButton)
        // …layout constraints…

        statusView.onRetry = { [weak self] in self?.syncNow() }
        syncNowButton.target = self
        syncNowButton.action = #selector(syncNowTapped)

        self.view = root
    }

    override func viewWillAppear() {
        super.viewWillAppear()
        activateObservation()
    }

    override func viewWillDisappear() {
        super.viewWillDisappear()
        deactivateObservation()
    }

    func observeState() {
        // Bridge — SyncStore isn't `@Observable`, so its manager's change
        // notification is the only way to know its status moved.
        observations.observe(NotificationCenter.default.publisher(for: .syncStatusDidChange)) { [weak self] _ in
            self?.recheckSyncStatus()
        }
        recheckSyncStatus()

        // Bridge — whether this notebook has a sync target configured can
        // change independently, from its own notification.
        observations.observe(NotificationCenter.default.publisher(for: .notebookSyncTargetDidChange)) { [weak self] _ in
            self?.recheckSyncConfiguration()
        }
        recheckSyncConfiguration()

        // Track — renders both bridged values; neither component is touched anywhere else.
        observations.track { [weak self] in self?.updateComponents() }
    }

    private func recheckSyncStatus() {
        syncStatus = SyncStore.shared.status
    }

    private func recheckSyncConfiguration() {
        syncIsConfigured = notebook.hasSyncTarget
    }

    // MARK: Map

    private func updateComponents() {
        statusView.status = syncStatus
        syncNowButton.isEnabled = syncIsConfigured && syncStatus != .syncing
    }

    // MARK: Coordinate

    @objc private func syncNowTapped(_ sender: Any?) {
        syncNow()
    }

    private func syncNow() {
        // A gesture that needs no further input: the action controller's
        // fire-and-forget entry runs the operation and presents what went wrong.
        SyncActionController.shared.startSync(of: notebook)
    }
}
```

`statusView` is the exact `SyncStatusView` component from <a href="/guide/07-1-views">Chapter 7.1</a> — this controller doesn't rebuild it, it composes it. Both `SyncStore.shared.status` and the notebook's sync target are plain, non-`@Observable` model state, per <a href="/guide/05-1-the-model">Chapter 5.1</a>'s signalling table — so both need a notification bridged into a `@Tracked` property before a tracked updater can render them. Two independent bridges, one tracked updater: each signal gets exactly the subscription it needs, and `updateComponents()` stays a dumb application of whatever the two bridges most recently decided. The subscribe, seed, track order inside `observeState()` is <a href="/guide/07-8-state-observing">Chapter 7.8</a>.

Here the view controller is the state's writer, so there is no controller behind it — the smallest shape in <a href="/guide/07-4-view-state">Chapter 7.4</a>'s table, values derived synchronously from the model, built out in <a href="/guide/07-12-screen-examples">Chapter 7.12</a>'s <em>Derived values</em>. A screen that loads data, runs a flow, or hosts a reusable control owns the controller that writes that state — <a href="/guide/07-5-view-state-controllers">Chapter 7.5</a>, <a href="/guide/07-6-flow-controllers">Chapter 7.6</a> and <a href="/guide/07-7-component-controllers">Chapter 7.7</a> — and coordinates it the same way. Not every view controller needs even this much: one that hosts a SwiftUI view, hands it an `@Observable` object and receives only intents has nothing to observe, and takes no `@StateObserving` at all.

## Assembling in `loadView()`, mapping one line per component

A programmatic view controller overrides `loadView()` to build a root `NSView`, assemble its components into it, and assign the result to `self.view` — never calling `super.loadView()`, which would try to load a XIB that doesn't exist. The root view is a plain `NSView`, not a custom subclass; anything that needs its own drawing or behavior belongs on one of the components inside it, not on the root.

<div class="rule">
<span class="rule-label">The rule</span>

`loadView()` is the designated override point for building the view hierarchy — never `viewDidLoad()`. AppKit guarantees the hierarchy is complete by the time `viewDidLoad()` runs, so creating views there instead works by accident more than by design, and invites a second, competing place to look for how the controller is put together.

</div>

The controller references its components, never their leaf controls — it never reaches into a banner's internal label or a button's internal image well. Every state-to-view mapping is one line per component, assigning to a property the component exposes; anything more belongs inside the component itself.

## Scoping: when a piece of UI earns its own view controller

The guiding principle is that one view controller covers one logical concern — a self-contained piece of UI you could describe, build, and test in isolation from its siblings. Four questions decide when a piece of UI has outgrown its parent and earned a controller of its own:

<div class="table-wrap">
<table>
<thead><tr><th>Question</th><th>If yes</th></tr></thead>
<tbody>
<tr><td>Does it need its own data source or state?</td><td>Separate view controller, with its own state and whatever controller writes it.</td></tr>
<tr><td>Could it appear in a different context — a different pane, a different window?</td><td>Separate view controller, so it can be reused.</td></tr>
<tr><td>Does it have its own lifecycle needs — appear/disappear timing, its own subscriptions?</td><td>Separate view controller.</td></tr>
<tr><td>Would embedding it make the parent's <code>loadView()</code> or tracked updater span two unrelated concerns?</td><td>Split it out.</td></tr>
</tbody>
</table>
</div>

One case answers yes to the first three and still gets no view controller: a self-contained control that only edits one stored value and is reused on several screens, such as the default-notebook picker. It is a view, a read-write model and a component controller, which its owner activates with the view — <a href="/guide/07-7-component-controllers">Chapter 7.7</a> builds it end to end. It becomes a child view controller once it needs another controller's state or values its owner has to pass in.

Embedding is fine the other way — simple, tightly-coupled elements that serve the very same concern as their parent stay inline: a row of filter buttons inside a bottom bar, a label-plus-icon header, visibility that depends only on a mode the view itself already renders. None of those needs its own lifecycle, its own state, or a life outside the parent that hosts it.

The naming threshold makes the call concrete: if a view controller's purpose fits a single short phrase — "sidebar bottom bar," "sync status banner" — it's scoped right. The moment describing it needs an "and," it's covering two concerns and wants to split.

Take a notebook sidebar with a bottom bar of filter and settings buttons, and a separate area showing live sync activity. That's three sibling view controllers under the sidebar: a content controller for the notebook list itself, plus two accessory controllers — one for the bottom bar, one for the activity area — each independently shown or hidden, each with whatever state it actually needs. Folding the activity area into the bottom-bar controller would coordinate two things that have nothing to do with each other: a `loadView()` that assembles unrelated components, and a tracked updater that renders unrelated state, both because they happened to live in the same corner of the screen.

Scoped controllers never share a state object. A child reports to its parent with a closure or a delegate, and the parent sets a plain input property on the sibling that needs to know; each child activates its own observation and owns its own state, and the parent never reaches into either. <a href="/guide/07-12-screen-examples">Chapter 7.12</a> works that through as its <em>Parent and child view controllers</em> example.

A well-scoped view controller shows up as a focused `loadView()` — one that reads clearly because it only ever had one concern to assemble. Child-view-controller nesting is how scoped controllers compose into a screen, the same containment idea <a href="/guide/07-1-views">Chapter 7.1</a> covers for view components one level down. Separate state objects alone don't call for separate view controllers — a view controller holds one state object per writer, and a form plus a running operation are still one concern. Separate concerns do. The same instinct applies again inside a single controller, to its components: a component whose behavior needs its own state and its own lifecycle is a candidate for a component controller of its own (<a href="/guide/07-7-component-controllers">Chapter 7.7</a>), not a widening of the view controller it's currently attached to.

<div class="seealso">
<strong>Ahead in this guide</strong>
The state a view controller owns — one object per writer, and which kind each one is — is next: <a href="/guide/07-4-view-state">Chapter 7.4, View State</a>. The activation lifecycle behind <code>observeState()</code> and <code>@Tracked</code>, worked through in full, is <a href="/guide/07-8-state-observing">Chapter 7.8, State Observing</a>. Whole screens — a long-running operation, several concerns on one screen, a parent routing between children — are built end to end in <a href="/guide/07-12-screen-examples">Chapter 7.12</a>.
</div>
