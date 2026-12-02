---
title: "The Settings Window"
description: "The settings window is the first complete window most apps build after the main one, and it exercises the whole view layer at once: an app-level window controller, an AppKit tab controller with toolbar tabs, SwiftUI panes hosted as ordinary content views, and the settings objects from Chapter 2.4 behind them. This subchapter builds the notebook app's settings window end to end — window, tabs, panes, sections, and the two-column form they share."
order: 7
subOrder: 11
---

The settings window is the first complete window most apps build after the main one, and it exercises the whole view layer at once: an app-level window controller, an AppKit tab controller with toolbar tabs, SwiftUI panes hosted as ordinary content views, and the settings objects from <a href="/guide/02-4-settings">Chapter 2.4</a> behind them. This subchapter builds the notebook app's settings window end to end — window, tabs, panes, sections, and the two-column form they share. It assumes the view contract from <a href="/guide/07-1-views">Chapter 7.1</a>, the kinds of state from <a href="/guide/07-4-view-state">Chapter 7.4</a>, and the component controller from <a href="/guide/07-7-component-controllers">Chapter 7.7</a>; none of them is re-explained here.

## The shape

The window is the System Settings shape: a row of toolbar tabs, one pane per tab, the window titled after the selected pane. Nothing about it is custom — AppKit's `NSTabViewController` in its toolbar style produces exactly that window, manages the toolbar and the title, and hosts each pane as a plain child view controller. Every pane is SwiftUI, hosted once in an `NSHostingController` and never re-hosted. Inside a pane, the content is a stack of independent <em>sections</em>, each rendering one group of related settings.

<figure class="diagram">
<svg viewBox="0 0 760 590" role="img" aria-label="Diagram of the settings window's structure. At the top left, the Settings menu item or a deep link calls show(tab) on SettingsWindowController, an NSWindowController reached through a shared instance. Its contentViewController is SettingsTabViewController, an NSTabViewController in toolbar style, drawn with two toolbar tabs, General and Appearance; it holds one tab per pane and titles the window. An accent arrow from the General tab leads down into a dashed container labelled NSHostingController with a preferredContentSize of 680 by 400. Inside it, GeneralSettingsScreen, the SwiftUI Screen that owns one controller per section, has arrows to three objects: EditorSectionView, which has no model and no controller; SyncSectionView, which receives sync.schedule; and SyncSectionController, a component controller from Chapter 7.7 that the Screen keeps in State and activates. SyncSectionView binds to the SyncSchedule model, which SyncSectionController fills and observes. Below the container, outside it, the settings objects: EditorSectionView binds straight to EditorSettings through Binding get and set, and SyncSectionController reloads from and saves to SyncSettings. Both settings objects are UserDefault-backed, from Chapter 2.4.">
<defs>
<marker id="arrSettings" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
<path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
</marker>
<marker id="arrSettingsAccent" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
<path d="M0,0 L10,5 L0,10 z" fill="var(--accent)"/>
</marker>
</defs>
<rect x="20" y="18" width="170" height="52" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="105" y="40" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">Settings… item</text>
<text x="105" y="57" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">or a deep link</text>
<rect x="260" y="18" width="240" height="52" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="380" y="40" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">SettingsWindowController</text>
<text x="380" y="57" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">NSWindowController · shared</text>
<line x1="190" y1="44" x2="258" y2="44" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrSettings)"/>
<text x="224" y="36" text-anchor="middle" font-family="var(--font-mono)" font-size="10">show(tab)</text>
<line x1="380" y1="70" x2="380" y2="108" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrSettings)"/>
<text x="388" y="94" font-family="var(--font-mono)" font-size="10.5">contentViewController</text>
<rect x="200" y="110" width="360" height="82" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="380" y="132" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">SettingsTabViewController</text>
<text x="380" y="148" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">NSTabViewController · toolbar style</text>
<rect x="293" y="158" width="72" height="22" rx="6" fill="none" stroke="var(--accent)" stroke-width="1.4"/>
<text x="329" y="173" text-anchor="middle" font-family="var(--font-mono)" font-size="10" fill="var(--accent)">General</text>
<rect x="377" y="158" width="90" height="22" rx="6" fill="none" stroke="currentColor" stroke-width="1.2" opacity="0.85"/>
<text x="422" y="173" text-anchor="middle" font-family="var(--font-mono)" font-size="10">Appearance</text>
<text x="572" y="146" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">one tab per pane</text>
<text x="572" y="162" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">titles the window</text>
<line x1="329" y1="180" x2="329" y2="226" stroke="var(--accent)" stroke-width="1.8" marker-end="url(#arrSettingsAccent)"/>
<text x="337" y="212" font-family="var(--font-mono)" font-size="10" fill="var(--accent)">hosts the pane, once</text>
<rect x="30" y="228" width="700" height="262" rx="10" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="6 5" opacity="0.8"/>
<text x="718" y="245" text-anchor="end" font-family="var(--font-mono)" font-size="10" opacity="0.75">NSHostingController · preferredContentSize 680 × 400</text>
<rect x="230" y="256" width="300" height="50" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="380" y="277" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">GeneralSettingsScreen</text>
<text x="380" y="294" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">SwiftUI Screen · owns a controller per section</text>
<rect x="50" y="350" width="190" height="48" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="145" y="370" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">EditorSectionView</text>
<text x="145" y="387" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">no model, no controller</text>
<rect x="285" y="350" width="190" height="48" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="380" y="370" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">SyncSectionView</text>
<text x="380" y="387" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">@Bindable schedule</text>
<rect x="520" y="350" width="190" height="48" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="615" y="370" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">SyncSectionController</text>
<text x="615" y="387" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">component controller · 7.7</text>
<polyline points="290,306 290,326 145,326 145,348" fill="none" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrSettings)"/>
<line x1="380" y1="306" x2="380" y2="348" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrSettings)"/>
<text x="372" y="338" text-anchor="end" font-family="var(--font-mono)" font-size="10">sync.schedule</text>
<polyline points="470,306 470,326 615,326 615,348" fill="none" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrSettings)"/>
<text x="542" y="320" text-anchor="middle" font-family="var(--font-mono)" font-size="10">@State · activates</text>
<rect x="400" y="430" width="160" height="46" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="480" y="450" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">SyncSchedule</text>
<text x="480" y="466" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">@Observable · read-write</text>
<line x1="430" y1="400" x2="430" y2="428" stroke="currentColor" stroke-width="1.5" marker-start="url(#arrSettings)" marker-end="url(#arrSettings)"/>
<text x="422" y="418" text-anchor="end" font-family="var(--font-mono)" font-size="10">binds</text>
<line x1="540" y1="400" x2="540" y2="428" stroke="currentColor" stroke-width="1.5" marker-start="url(#arrSettings)" marker-end="url(#arrSettings)"/>
<text x="532" y="418" text-anchor="end" font-family="var(--font-mono)" font-size="10">fills · observes</text>
<rect x="50" y="520" width="190" height="48" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="145" y="540" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">EditorSettings</text>
<text x="145" y="557" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">@UserDefault · Chapter 2.4</text>
<rect x="520" y="520" width="190" height="48" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="615" y="540" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">SyncSettings</text>
<text x="615" y="557" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">@UserDefault · Chapter 2.4</text>
<line x1="145" y1="400" x2="145" y2="518" stroke="currentColor" stroke-width="1.5" marker-start="url(#arrSettings)" marker-end="url(#arrSettings)"/>
<text x="153" y="460" font-family="var(--font-mono)" font-size="10">Binding(get:set:)</text>
<line x1="650" y1="400" x2="650" y2="518" stroke="currentColor" stroke-width="1.5" marker-start="url(#arrSettings)" marker-end="url(#arrSettings)"/>
<text x="642" y="460" text-anchor="end" font-family="var(--font-mono)" font-size="10">reload · save</text>
</svg>
<figcaption>One window controller, one tab controller, and one <code>NSHostingController</code> per tab, each hosting its pane's Screen once. The Screen owns its sections' controllers; the sections show the two shapes a section takes. The Editor section binds straight to its settings object. The Sync section edits a read-write model that a component controller fills from the settings object and stores back. The New Notes section, left out here, takes the second shape with the default-notebook picker from <a href="/guide/07-7-component-controllers">Chapter 7.7</a>, and the Appearance pane is hosted the same way.</figcaption>
</figure>

<div class="table-wrap">
<table>
<thead><tr><th>Object</th><th>Kind</th><th>Does</th></tr></thead>
<tbody>
<tr><td><strong>SettingsWindowController</strong></td><td><code>NSWindowController</code>, shared</td><td>Owns the one settings window. Shows it, optionally on a given tab.</td></tr>
<tr><td><strong>SettingsTabViewController</strong></td><td><code>NSTabViewController</code>, toolbar style</td><td>One tab per pane. Hosts each pane's SwiftUI Screen, holds every pane to one size.</td></tr>
<tr><td><strong>&lt;Pane&gt;SettingsScreen</strong></td><td>SwiftUI <code>Screen</code></td><td>The pane's root. Owns one controller per section, passes each controller's model to its section view, and activates the controllers while the pane is on screen. Plays the view-controller role for the pane.</td></tr>
<tr><td><strong>&lt;Section&gt;SectionView</strong></td><td>SwiftUI <code>View</code></td><td>Renders one section from its read-write model and binds its controls to it. Previewable with a model built from literals.</td></tr>
<tr><td><strong>The section's model</strong>, e.g. <code>SyncSchedule</code></td><td><code>@MainActor @Observable</code> class</td><td>What the section offers and what the user chose, with the rules that tie the two together.</td></tr>
<tr><td><strong>&lt;Section&gt;SectionController</strong></td><td><code>@StateObserving @MainActor</code> class — a <a href="/guide/07-7-component-controllers">component controller</a></td><td>Owns the section's model, fills it from the settings object, and stores what the user changes. Keeps no other state.</td></tr>
<tr><td><strong>Settings objects</strong></td><td><code>@MainActor</code> class on <code>@UserDefault</code>, from <a href="/guide/02-4-settings">2.4</a></td><td>The model. The only thing any section controller writes.</td></tr>
</tbody>
</table>
</div>

The notebook app's window has two panes. <strong>General</strong> holds an Editor section (font size, line numbers — the `EditorSettings` object from Chapter 2.4), a New Notes section (the notebook new notes go into), and a Sync section (whether to sync automatically, and how often). <strong>Appearance</strong> holds a single section choosing between automatic, light and dark. Two panes, four sections, and every shape a section can take.

## The window and its tabs

One window, reached through a shared instance like every other app-level object in <a href="/guide/02-5-object-wiring">Chapter 2.5</a>. The app menu's "Settings…" item is a nil-targeted `showSettings:` action; the app delegate answers it the way <a href="/guide/02-1-app-delegate">Chapter 2.1</a> answers everything — by forwarding to the object that owns the domain, never by owning the window itself:

```swift
// AppDelegate
@objc func showSettings(_ sender: Any?) {
    SettingsWindowController.shared.show(sender: sender)
}
```

```swift
// UI/Screens/Settings/SettingsWindowController.swift

@MainActor
final class SettingsWindowController: NSWindowController {
    static let shared = SettingsWindowController()

    private let tabs: SettingsTabViewController

    private init() {
        let tabs = SettingsTabViewController()
        self.tabs = tabs

        let window = NSWindow(contentViewController: tabs)
        window.styleMask = [.titled, .closable]
        window.toolbarStyle = .preference
        // Size before centring. Until the first layout pass the window still has
        // NSTabViewController's default 500×500 content size, so centring first would
        // centre the wrong rectangle and leave the window visibly off once it resizes.
        window.setContentSize(SettingsTabViewController.contentSize)
        window.center()

        super.init(window: window)
    }

    required init?(coder: NSCoder) { fatalError("init(coder:) has not been implemented") }

    /// Shows the window, switched to `tab` — the one entry point for a menu item,
    /// a "Configure sync…" button, or a URL.
    func show(_ tab: SettingsTab = .general, sender: Any? = nil) {
        tabs.select(tab)
        showWindow(sender)
    }
}
```

`show(_:sender:)` is the deep link. Every place in the app that wants to open settings on a particular pane — a "Configure sync…" button beside a disabled sync badge, a navigation URL from <a href="/guide/08-navigation">Chapter 8</a> — calls this one method with a `SettingsTab` case, and never reaches into the tab controller.

The tab controller adds one tab per pane, hosts each pane's Screen, and holds every pane to one size:

```swift
// UI/Screens/Settings/SettingsTabViewController.swift

enum SettingsTab: String, CaseIterable {
    case general, appearance

    var label: String {
        switch self {
        case .general: "General"
        case .appearance: "Appearance"
        }
    }

    var symbolName: String {
        switch self {
        case .general: "gearshape"
        case .appearance: "paintbrush"
        }
    }
}

@MainActor
final class SettingsTabViewController: NSTabViewController {

    /// Every pane is held to this size, and so is the window. Fixed rather than derived
    /// from each pane's content, so the window doesn't jump as the user switches tabs.
    /// A pane shorter than this simply leaves the remaining height unused.
    static let contentSize = NSSize(width: 680, height: 400)

    init() {
        super.init(nibName: nil, bundle: nil)
        tabStyle = .toolbar
        addPane(.general, content: GeneralSettingsScreen())
        addPane(.appearance, content: AppearanceSettingsScreen())
    }

    required init?(coder: NSCoder) { fatalError("init(coder:) has not been implemented") }

    func select(_ tab: SettingsTab) {
        guard let index = tabViewItems.firstIndex(where: { $0.identifier as? String == tab.rawValue }) else { return }
        selectedTabViewItemIndex = index
    }

    private func addPane<Content: View>(_ tab: SettingsTab, content: Content) {
        // Top-aligned in the fixed box, so a pane with less content than the window is
        // tall stops at its natural height instead of stretching to the bottom.
        let pane = content.frame(
            width: Self.contentSize.width,
            height: Self.contentSize.height,
            alignment: .top
        )
        let host = NSHostingController(rootView: pane)
        // NSTabViewController sizes the window from each pane's preferredContentSize and
        // consults nothing else — not the fitting size, not the intrinsic content size.
        // Without this the window keeps the tab controller's own 500×500 default.
        host.preferredContentSize = Self.contentSize

        let item = NSTabViewItem(viewController: host)
        item.identifier = tab.rawValue
        item.label = tab.label
        item.image = NSImage(systemSymbolName: tab.symbolName, accessibilityDescription: tab.label)
        addTabViewItem(item)
    }
}
```

`NSHostingController` is the right host here by <a href="/guide/07-1-views">Chapter 7.1</a>'s rule: a pane's entire content is SwiftUI and the controller has no lifecycle work of its own, so there's nothing for a custom `NSViewController` to do. The tab controller does the rest — it builds the toolbar from the tab items, switches panes, and retitles the window after the selected pane's label, which is why the window is titled "General", not "Settings", exactly as System Settings is.

Two sizing facts cost most first implementations an afternoon, and both are in the comments above. `preferredContentSize` is the <em>only</em> size the tab controller reads from a pane, so a hosted SwiftUI view's fitting size is ignored no matter how carefully it's framed. And the window has to be sized before it's centred, because until the first layout pass it's still the tab controller's default size. Holding every pane to one fixed size is the simple choice and the one made here. The alternative — a different `preferredContentSize` per pane, with the tab controller resizing the window on every switch — is what System Settings does, and works, at the cost of a visible relayout unless the transition is animated by hand.

## A pane is a Screen of sections

A pane's root is a SwiftUI <strong>Screen</strong> in <a href="/guide/07-1-views">Chapter 7.1</a>'s naming: it owns the controllers, hands each view its model, and receives intents — the view-controller role, in the only place this guide lets SwiftUI play it, because a pane has no AppKit chrome of its own to coordinate. The Screen is a thin composition root and nothing else:

```swift
// UI/Screens/Settings/General/GeneralSettingsScreen.swift

/// The root of the General pane. Owns one controller per section, hands each section
/// view the model its controller fills, and activates the controllers while the pane
/// is on screen. Sections stay self-contained; this Screen is the only place they're wired.
struct GeneralSettingsScreen: View {
    @State private var defaultNotebook = DefaultNotebookSelectionController()
    @State private var sync = SyncSectionController()

    var body: some View {
        VStack(spacing: 0) {
            EditorSectionView()
            Divider()
                .padding(.horizontal, 20)
            NewNotesSectionView(selection: defaultNotebook.selection)
            Divider()
                .padding(.horizontal, 20)
            SyncSectionView(schedule: sync.schedule)
        }
        .onAppear {
            defaultNotebook.activateObservation()
            sync.activateObservation()
        }
        .onDisappear {
            defaultNotebook.deactivateObservation()
            sync.deactivateObservation()
        }
    }
}
```

The Screen does three things per section that has a controller: it creates the controller, passes the controller's model to the section view, and activates the controller while the pane is on screen. It writes no code for loading or storing a setting. While a controller is active, a change to its setting — from this section, another window, a script — refills the model, and the view re-renders because it reads the model. A pane that is not on screen observes nothing; its controllers fill their models again when it appears. As the pane grows it gains one section view and, where needed, one controller each, and the Screen stays a list.

Three sections, wired three ways. The Editor section binds straight to its settings object. The New Notes section is the reusable default-notebook picker from <a href="/guide/07-7-component-controllers">Chapter 7.7</a>, dropped into the form — its controller is the same `DefaultNotebookSelectionController` the first-launch setup sheet owns, and the Screen above is the picker's second owner:

```swift
// UI/Screens/Settings/General/NewNotesSectionView.swift

struct NewNotesSectionView: View {
    @Bindable var selection: NotebookSelection

    var body: some View {
        SettingsForm {
            SettingsRow(label: "New notes go to") {
                NotebookPicker(selection: selection)
            }
        }
    }
}
```

The Sync section is used only here, but derives what it offers from its settings, so it gets a model and a controller of its own. The next sections take the first and the last in turn.

## A section that binds directly

The Editor section is the `EditorSettings` object from <a href="/guide/02-4-settings">Chapter 2.4</a>, edited in place. Every control maps one-to-one onto a property of the settings object; nothing is derived, filtered, or validated; writing the property <em>is</em> the whole effect. That is the one exception <a href="/guide/07-1-views">Chapter 7.1</a> grants to the state-and-closures rule — a flat settings object is its own manager, so there is no controller to go around — and the section reads the shared settings object and binds to it:

```swift
// UI/Screens/Settings/General/EditorSectionView.swift

struct EditorSectionView: View {
    var body: some View {
        SettingsForm {
            SettingsRow(label: "Font size") {
                Stepper("\(EditorSettings.shared.fontSize) pt", value: fontSize, in: 10...24)
            }
            SettingsRow {
                Toggle("Show line numbers", isOn: showLineNumbers)
            }
        }
    }

    private var fontSize: Binding<Int> {
        Binding(get: { EditorSettings.shared.fontSize }, set: { EditorSettings.shared.fontSize = $0 })
    }

    private var showLineNumbers: Binding<Bool> {
        Binding(get: { EditorSettings.shared.showLineNumbers }, set: { EditorSettings.shared.showLineNumbers = $0 })
    }
}
```

Reactivity is free: the properties are read inside `body`, each `@UserDefault` property registers that read with Observation, and a change from anywhere — this window, a menu item, a script — re-renders the section. It is also as far as this shape goes. The moment a section needs to do anything but read and write flat values, it graduates.

## A section with a controller

The Sync section has one wrinkle: the interval picker is only meaningful while automatic sync is on. That's a value <em>derived</em> from a setting, not a setting — and per <a href="/guide/05-7-model-shapes">Chapter 5.7</a>, the moment a screen derives, combines, or filters what a settings object holds, it has graduated to needing its own display object like everything else. A section that also validates a selection, computes the list of options offered, or triggers an effect beyond the write itself graduates for the same reason.

The section becomes three types: a read-write model that holds what the section offers and what the user chose, the controller that connects it to the settings object, and the view. The controller is a component controller from <a href="/guide/07-7-component-controllers">Chapter 7.7</a> — the same shape as the default-notebook picker's, in front of a section instead of a reusable control.

```swift
// UI/Screens/Settings/General/SyncSchedule.swift

/// What the Sync section offers and what the user chose. Constructable in any
/// state — no settings object needed.
@Observable @MainActor
final class SyncSchedule {
    var syncsAutomatically: Bool
    var interval: SyncInterval
    let intervals = SyncInterval.allCases

    /// The interval only means something while automatic sync is on.
    var canEditInterval: Bool { syncsAutomatically }

    init(syncsAutomatically: Bool = false, interval: SyncInterval = .fifteenMinutes) {
        self.syncsAutomatically = syncsAutomatically
        self.interval = interval
    }

    func reset(syncsAutomatically: Bool, interval: SyncInterval) {
        self.syncsAutomatically = syncsAutomatically
        self.interval = interval
    }
}
```

```swift
// UI/Screens/Settings/General/SyncSectionController.swift

/// Fills the section's model from the settings object and stores what the user changes.
/// Reaches the shared settings object directly, like any controller in Chapter 2.5 —
/// nothing is injected.
@StateObserving @MainActor
final class SyncSectionController {
    let schedule = SyncSchedule()

    func observeState() {
        // SUBSCRIBE — either setting changed, from anywhere.
        observations.observe({ SyncSettings.shared.syncsAutomatically }, perform: { [weak self] in
            self?.reload()
        })
        observations.observe({ SyncSettings.shared.interval }, perform: { [weak self] in
            self?.reload()
        })
        // SEED
        reload()
        // STORE — what the user changes.
        observations.observe({ [weak self] in self?.schedule.syncsAutomatically }, perform: { [weak self] in
            self?.save()
        })
        observations.observe({ [weak self] in self?.schedule.interval }, perform: { [weak self] in
            self?.save()
        })
    }

    private func reload() {
        schedule.reset(
            syncsAutomatically: SyncSettings.shared.syncsAutomatically,
            interval: SyncSettings.shared.interval
        )
    }

    private func save() {
        let settings = SyncSettings.shared
        if schedule.syncsAutomatically != settings.syncsAutomatically {
            settings.syncsAutomatically = schedule.syncsAutomatically
        }
        if schedule.interval != settings.interval {
            settings.interval = schedule.interval
        }
    }
}
```

It is the picker's controller over a different store, and every detail carries over unchanged: subscribe, seed, then observe the model; `save()` skips a value that is already stored; the closures that read the model capture `self` weakly. <a href="/guide/07-7-component-controllers">Chapter 7.7</a> gives the reason for each.

The controller is not `@Observable`, keeps no copy of a setting besides the model the view edits, and is never handed to the view. It decides nothing: when the interval can be edited is the model's rule, and so is anything else about what the section offers or selects. There is nothing to load asynchronously, so it carries no `Task`. A section whose options take time to load — a list fetched from the sync server, say — gets a loader for them next to it, and the Screen passes the loaded options and the model to the view as two objects.

```swift
// UI/Screens/Settings/General/SyncSectionView.swift

/// The Sync section: the automatic-sync toggle and the interval picker. Owns nothing,
/// so every state is one model away in a preview.
struct SyncSectionView: View {
    @Bindable var schedule: SyncSchedule

    var body: some View {
        SettingsForm {
            SettingsRow {
                Toggle("Sync automatically", isOn: $schedule.syncsAutomatically)
            }
            SettingsRow(label: "Every") {
                Picker("", selection: $schedule.interval) {
                    ForEach(schedule.intervals, id: \.self) { interval in
                        Text(title(for: interval)).tag(interval)
                    }
                }
                .labelsHidden()
                .fixedSize()
                .disabled(!schedule.canEditInterval)
            }
        }
    }

    // Presentation — the interval → string mapping lives here, nowhere else.
    private func title(for interval: SyncInterval) -> String {
        switch interval {
        case .fiveMinutes: "5 minutes"
        case .fifteenMinutes: "15 minutes"
        case .hourly: "Hour"
        }
    }
}

#Preview("Automatic sync on") {
    SyncSectionView(schedule: SyncSchedule(syncsAutomatically: true, interval: .fifteenMinutes))
        .frame(width: 680)
}

#Preview("Automatic sync off") {
    SyncSectionView(schedule: SyncSchedule(syncsAutomatically: false, interval: .fifteenMinutes))
        .frame(width: 680)
}
```

The view reports no edit. Flipping the toggle or picking an interval is a write to the model through a binding, and the controller stores it: an edit is not an intent, <a href="/guide/07-1-views">Chapter 7.1</a>. A section with a button that asks for something to be done — "Sync Now" — reports that through a closure, and the Screen decides what it means.

<div class="rule">
<span class="rule-label">The rule</span>

A section binds straight to a settings object only when every control is a flat property of it and writing the property is the whole effect. The moment a control's state is <em>derived</em> from a setting, a selection needs validating or falling back, the options offered are computed, or the write has to trigger something beyond itself, the section gets a read-write model and a component controller — and the view goes back to taking state and closures, and nothing else. In practice a pane with more than one flat toggle already reads better with the controller shape, because every section then has the same interface.

</div>

## A section whose write has an effect

The Appearance pane's one section chooses between automatic, light and dark. Selecting a mode has to change the whole app's appearance — and that effect does <em>not</em> belong in the section controller. The controller writes the setting, full stop:

```swift
// UI/Screens/Settings/Appearance/AppearanceSectionController.swift

@Observable @MainActor
final class AppearanceChoice {
    let modes = AppearanceMode.allCases
    var selected: AppearanceMode

    init(selected: AppearanceMode = .automatic) {
        self.selected = selected
    }
}

@StateObserving @MainActor
final class AppearanceSectionController {
    let choice = AppearanceChoice()

    func observeState() {
        observations.observe({ AppearanceSettings.shared.mode }, perform: { [weak self] in
            self?.reload()
        })
        reload()
        observations.observe({ [weak self] in self?.choice.selected }, perform: { [weak self] in
            self?.save()
        })
    }

    private func reload() {
        choice.selected = AppearanceSettings.shared.mode
    }

    private func save() {
        guard choice.selected != AppearanceSettings.shared.mode else { return }
        AppearanceSettings.shared.mode = choice.selected
    }
}
```

Applying the mode to `NSApp.appearance` is work with no gesture behind it — it has to happen at launch, when the setting changes from this window, and when it changes from anywhere else — which makes it a background controller from <a href="/guide/04-background-controllers">Chapter 4</a>, started in the launch phase, tracking the setting the same way a view controller tracks its state:

```swift
// BackgroundControllers/AppearanceApplier.swift

@MainActor @StateObserving
final class AppearanceApplier: BackgroundController {
    func startRunningInBackground() { activateObservation() }
    func stopRunningInBackground() { deactivateObservation() }

    func observeState() {
        observations.track {
            NSApp.appearance = Self.appearance(for: AppearanceSettings.shared.mode)
        }
    }

    private static func appearance(for mode: AppearanceMode) -> NSAppearance? {
        switch mode {
        case .automatic: nil
        case .light: NSAppearance(named: .aqua)
        case .dark: NSAppearance(named: .darkAqua)
        }
    }
}
```

The settings object is the funnel, and everything that cares about the value reacts to the settings object — never to the section controller that happened to write it. That is the same single-writer, many-readers shape as every manager in <a href="/guide/05-model-layer">Chapter 5</a>; the section controller is one writer among several possible ones, not the owner of what happens next.

## The form

Every section renders through the same two-column form: a right-aligned label column and a control column, split 38/62, labels ending in a colon, each label lined up on the first text baseline of the control column so a label sits level with the first of several stacked checkboxes. It's the classic Mac preferences layout, and since SwiftUI's `Form` sizes its columns to content rather than proportionally, it's a small custom `Layout` — the one piece of this subchapter worth lifting verbatim:

```swift
// UI/Screens/Settings/SettingsForm.swift

/// The default layout for a settings section: right-aligned labels, controls beside them.
///
///     SettingsForm {
///         SettingsRow(label: "Every") { Picker(…) }
///         SettingsRow { Toggle(…) }        // labelless: a column of checkboxes needs none
///     }
struct SettingsForm<Content: View>: View {
    private let content: Content

    init(@ViewBuilder content: () -> Content) {
        self.content = content()
    }

    var body: some View {
        VStack(alignment: .leading, spacing: 12) {
            content
        }
        .padding(20)
        .frame(maxWidth: .infinity, alignment: .top)
    }
}

/// How a row's label lines up with its control.
enum SettingsRowAlignment: Equatable {
    /// The label's baseline meets the first text baseline in the control column. Right for
    /// rows of text-bearing controls — pickers, checkboxes — which is most of them.
    case firstBaseline
    /// The label's top meets the control's top, dropped by `padding`. Right for rows whose
    /// control leads with artwork rather than text — baseline alignment would hunt for the
    /// first text in the column and drag the label down to a caption underneath.
    case top(padding: CGFloat)

    static var top: SettingsRowAlignment { .top(padding: 0) }
}

/// One row: an optional label in the 38% column, a control in the 62% column.
struct SettingsRow<Control: View>: View {
    private let label: String?
    private let alignment: SettingsRowAlignment
    private let control: Control

    init(label: String, alignment: SettingsRowAlignment = .firstBaseline, @ViewBuilder control: () -> Control) {
        self.label = label
        self.alignment = alignment
        self.control = control()
    }

    /// A row without a label. The control still takes the control column, so it stays
    /// aligned with the labelled rows around it.
    init(alignment: SettingsRowAlignment = .firstBaseline, @ViewBuilder control: () -> Control) {
        self.label = nil
        self.alignment = alignment
        self.control = control()
    }

    var body: some View {
        ProportionalColumns(labelFraction: 0.38, alignment: alignment) {
            if let label {
                Text("\(label):")
                    .frame(maxWidth: .infinity, alignment: .trailing)
            } else {
                Color.clear.frame(width: 0, height: 0)
            }
            control
                .frame(maxWidth: .infinity, alignment: .leading)
        }
    }
}

/// Two columns split by a fixed fraction, independent of what's in them — a `Grid`
/// would size its columns to content. Exactly two subviews: the label, then the control.
private struct ProportionalColumns: Layout {
    let labelFraction: CGFloat
    let alignment: SettingsRowAlignment
    private let spacing: CGFloat = 10

    func sizeThatFits(proposal: ProposedViewSize, subviews: Subviews, cache: inout ()) -> CGSize {
        // Falling back to the columns' own ideal width is what lets a form size itself
        // to its content when nothing proposes a width.
        let width = proposal.width ?? idealWidth(for: subviews)
        let placements = placements(for: subviews, widths: columnWidths(for: width), height: proposal.height)
        let height = placements.map { $0.offset + $0.height }.max() ?? 0
        return CGSize(width: width, height: height)
    }

    func placeSubviews(in bounds: CGRect, proposal: ProposedViewSize, subviews: Subviews, cache: inout ()) {
        guard subviews.count == 2 else { return }
        let widths = columnWidths(for: bounds.width)
        let placements = placements(for: subviews, widths: widths, height: bounds.height)
        var x = bounds.minX
        for (index, subview) in subviews.enumerated() {
            subview.place(
                at: CGPoint(x: x, y: bounds.minY + placements[index].offset),
                anchor: .topLeading,
                proposal: .init(width: widths[index], height: bounds.height)
            )
            x += widths[index] + spacing
        }
    }

    /// The narrowest total width at which neither column has to compress.
    private func idealWidth(for subviews: Subviews) -> CGFloat {
        guard subviews.count == 2 else { return 0 }
        let labelIdeal = subviews[0].sizeThatFits(.unspecified).width / labelFraction
        let controlIdeal = subviews[1].sizeThatFits(.unspecified).width / (1 - labelFraction)
        return max(labelIdeal, controlIdeal) + spacing
    }

    /// Offsets each column down so the row's alignment lines up. For `.firstBaseline`,
    /// each column drops until its first text baseline meets the lowest one across the
    /// row. For `.top`, only the label moves, and only by the padding the row asked for.
    private func placements(for subviews: Subviews, widths: [CGFloat], height: CGFloat?) -> [(offset: CGFloat, height: CGFloat)] {
        let dimensions = zip(subviews, widths).map { subview, width in
            subview.dimensions(in: .init(width: width, height: height))
        }
        switch alignment {
        case .top(let padding):
            return dimensions.enumerated().map { index, dimension in
                (offset: index == 0 ? padding : 0, height: dimension.height)
            }
        case .firstBaseline:
            let baselines = dimensions.map { $0[.firstTextBaseline] }
            let lowest = baselines.max() ?? 0
            return zip(dimensions, baselines).map { dimension, baseline in
                (offset: lowest - baseline, height: dimension.height)
            }
        }
    }

    private func columnWidths(for totalWidth: CGFloat) -> [CGFloat] {
        let available = max(0, totalWidth - spacing)
        let labelWidth = available * labelFraction
        return [labelWidth, available - labelWidth]
    }
}
```

The `.top(padding:)` alignment exists for the Appearance section: its control is a row of swatches captioned underneath, and first-baseline alignment would find that caption and drag the "Appearance:" label down to it. A few points of top padding puts the label level with the swatches' optical centre instead. Everything else in the window is text-first and uses the default.

## Where it lives, and how it's tested

The settings <em>objects</em> are model — `App/Settings/` in <a href="/guide/01-1-project-layout">Chapter 1.1</a>'s tree, next to the app environment they belong to. Everything in this subchapter is one screen, and lives with it — except the default-notebook picker, which serves several screens and lives with the shared UI:

```
UI/Screens/Settings/
├── SettingsWindowController.swift
├── SettingsTabViewController.swift      SettingsTab
├── SettingsForm.swift                   SettingsForm, SettingsRow, SettingsRowAlignment
├── General/
│   ├── GeneralSettingsScreen.swift
│   ├── EditorSectionView.swift
│   ├── NewNotesSectionView.swift
│   ├── SyncSchedule.swift
│   ├── SyncSectionController.swift
│   └── SyncSectionView.swift
└── Appearance/
    ├── AppearanceSettingsScreen.swift
    ├── AppearanceSectionController.swift   AppearanceChoice, AppearanceSectionController
    └── AppearanceSectionView.swift

UI/Shared/NotebookPicker/
├── NotebookSelection.swift              NotebookOption, NotebookSelection
├── NotebookPicker.swift
└── DefaultNotebookSelectionController.swift
```

Naming follows what the user sees: the pane is named after its tab, the section after its heading, and a section's controller and view share the section's name with a `Controller` or `View` suffix — never `Settings`, which is the model's word. `SyncSettings` is the object in `App/Settings/`; `SyncSection…` is the UI that edits it. The section's read-write model is named for what it represents — `SyncSchedule`, `AppearanceChoice` — like any other state object in <a href="/guide/07-4-view-state">Chapter 7.4</a>. A control that is also used outside the settings window is named for what it edits and lives with the shared UI, not in the pane's folder.

Testing splits the same way. The settings objects are tested as models — <a href="/guide/09-6-testing-each-layer">Chapter 9.6</a> — against the isolated `UserDefaults` suite that <a href="/guide/09-5-inside-a-test-class">Chapter 9.5</a>'s `.isolatedDefaults` trait installs. A section's model is tested on the rules it carries, constructed directly — `SyncSchedule(syncsAutomatically: false)` can't edit its interval; a model that only holds values has no rules and gets no test. A section controller is not tested: it connects the settings object to the model and decides nothing. The views are covered by their previews, one per state, and are not unit-tested; the window and tab controllers are wiring, and aren't either. That a section stores what the user picks, and follows a change made elsewhere, is checked by hand in the running app.

<div class="seealso">
<strong>Ahead in this guide</strong>
Opening the window on a given pane from a URL is one use of the navigation stack in <a href="/guide/08-navigation">Chapter 8</a>. Testing the settings objects and section models built here is <a href="/guide/09-6-testing-each-layer">Chapter 9.6</a>. Whole screens built from the same parts — derived values, a long-running operation, several concerns on one screen, a parent routing between its children — are next: <a href="/guide/07-12-screen-examples">Chapter 7.12</a>.
</div>
