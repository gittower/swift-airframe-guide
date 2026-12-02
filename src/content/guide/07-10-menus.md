---
title: "Menus"
description: "A menu isn't a special case bolted onto the architecture — it's the mutate path wearing an NSMenuItem: the item names an action, the responder chain finds the view controller that handles it, and the view controller hands the gesture to an action controller. This subchapter builds the notebook list's context menu that way — item factories, a menu controller that rebuilds the items on demand, typed data carried on an item, and validation that enables each item with no menu-specific code — and pops up the same real menu from a hosted SwiftUI view."
order: 7
subOrder: 10
---

A menu isn't a special case bolted onto the architecture — it's the mutate path from <a href="/guide/01-getting-started">Chapter 1</a> wearing an `NSMenuItem`: the item names an action, the responder chain finds the view controller that handles it, and the view controller hands the gesture to an action controller. This subchapter builds the notebook list's context menu that way — item factories, a menu controller that rebuilds the items on demand, typed data carried on an item, and validation that enables each item with no menu-specific code — and pops up the same real menu from a hosted SwiftUI view.

## Items come from factories

Menu items are built through static factory methods in an `NSMenuItem` extension, so the same item can be assembled identically wherever it's needed — the context menu, the main menu's Notebook menu, a pop-up button. The selectors they name are declared once, in an `@objc` protocol, so a factory can name an action without knowing which view controller implements it:

```swift
@objc protocol NotebookActions {
    func deleteNotebook(_ sender: Any?)
    func syncNotebook(_ sender: Any?)
}

extension NSMenuItem {
    static func deleteItem(for notebook: Notebook) -> NSMenuItem {
        let item = NSMenuItem(title: "Delete \"\(notebook.title)\"",
                              action: #selector(NotebookActions.deleteNotebook(_:)), keyEquivalent: "")
        item.representedObject = notebook
        return item
    }

    static func syncItem(for notebook: Notebook) -> NSMenuItem {
        let item = NSMenuItem(title: "Sync \"\(notebook.title)\"",
                              action: #selector(NotebookActions.syncNotebook(_:)), keyEquivalent: "")
        item.representedObject = notebook
        return item
    }

    static func notebookItems(for notebook: Notebook) -> [NSMenuItem] {
        [.syncItem(for: notebook), .separator(), .deleteItem(for: notebook)]
    }
}

extension NSMenu {
    static func notebookMenu(for notebook: Notebook) -> NSMenu {
        let menu = NSMenu()
        menu.items = NSMenuItem.notebookItems(for: notebook)
        return menu
    }
}
```

They're named like AppKit's own `NSMenuItem.separator()` — `deleteItem(for:)`, not `makeDeleteItem(for:)` — because a static member declared on the type it returns needs no `make` prefix; a method on another type that creates a menu keeps it, like the menu controller's `makeContextMenu()` below. The same goes for item lists (`NSMenuItem.<description>Items(…)`) and whole menus (`NSMenu.<description>Menu(…)`).

## The menu controller

A dedicated <strong>menu controller</strong> owns a menu's lifecycle. It's a component controller (<a href="/guide/07-7-component-controllers">Chapter 7.7</a>) whose component is a menu: it's the menu's `NSMenuDelegate` and rebuilds the item list on demand, reading whatever state the owning view controller has pushed into it.

```swift
final class NotebookMenuController: NSObject, NSMenuDelegate {
    weak var menu: NSMenu? { didSet { menu?.delegate = self } }

    // Input — pushed in by the owner.
    var selectedNotebook: Notebook?

    func menuNeedsUpdate(_ menu: NSMenu) {
        menu.removeAllItems()
        guard let notebook = selectedNotebook else { return }
        menu.items = NSMenuItem.notebookItems(for: notebook)
    }
}
```

The owning view controller attaches the menu once and keeps the input current:

```swift
final class NotebookListViewController: NSViewController, NSTableViewDelegate {
    private let tableView = NSTableView()
    private let menuController = NotebookMenuController()

    override func loadView() {
        // … assemble the table …
        tableView.menu = NSMenu()
        menuController.menu = tableView.menu
    }

    func tableViewSelectionDidChange(_ notification: Notification) {
        menuController.selectedNotebook = selectedNotebook   // read when the menu next opens
    }
}
```

Because the items are rebuilt in `menuNeedsUpdate(_:)`, the moment the menu opens, a menu controller that only does this observes nothing and needs no `@StateObserving` — <a href="/guide/07-9-choosing-an-observation-tool">Chapter 7.9</a>. When the menu is tied to a pop-up or popover button, the menu controller manages the button and its menu together — the two are one component, as `TagFilterButtonController` in <a href="/guide/07-7-component-controllers">Chapter 7.7</a> shows; once it keeps the button's title or badge current, it observes like any other component controller.

## Wiring menu items to Actions

An item's `action` is a selector, and its `target` is left `nil` on purpose — `nil` dispatches through the responder chain to whichever view controller implements it, which is also exactly what makes <a href="/guide/06-3-action-validation">Chapter 6.3</a>'s automatic validation apply. A menu controller never calls an Action Controller directly; it only builds items and lets the responder chain do the rest. The view controller that implements the selector resolves the data the action needs and calls the action controller's entry for it — <a href="/guide/06-2-action-controllers">Chapter 6.2</a>.

<figure class="diagram">
<svg viewBox="0 0 760 300" role="img" aria-label="The path of a menu item, in two rows. Top row, in accent: the menu item, with target nil, action deleteNotebook(_:) and the notebook as its represented object, is clicked. The action enters the responder chain at the first responder, the NSTableView, and walks up through nextResponder past the views in between to NotebookListViewController, which implements the selector. The view controller calls NotebookActionController's confirmAndDelete(_:), which runs a validated Action that changes the model. Bottom row, before the menu opens: AppKit asks the same view controller's validateMenuItem(_:), which passes the item to NotebookActionSenderValidator, which claims the selector and builds a DeleteNotebookValidator and calls validate(). The boolean result returns to the menu item and enables or disables it.">
<defs>
<marker id="arrMenu" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
<path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
</marker>
<marker id="arrMenuAccent" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
<path d="M0,0 L10,5 L0,10 z" fill="var(--accent)"/>
</marker>
</defs>
<rect x="15" y="40" width="160" height="72" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="95" y="60" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">Menu item</text>
<text x="95" y="77" text-anchor="middle" font-family="var(--font-mono)" font-size="9">target: nil</text>
<text x="95" y="90" text-anchor="middle" font-family="var(--font-mono)" font-size="9">action: deleteNotebook(_:)</text>
<text x="95" y="103" text-anchor="middle" font-family="var(--font-mono)" font-size="9">representedObject: notebook</text>
<rect x="205" y="30" width="220" height="146" rx="8" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="4 5" opacity="0.7"/>
<text x="315" y="48" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">responder chain</text>
<rect x="215" y="60" width="200" height="24" rx="6" fill="none" stroke="currentColor" stroke-width="1.2" opacity="0.85"/>
<text x="315" y="76" text-anchor="middle" font-family="var(--font-mono)" font-size="10">NSTableView · first responder</text>
<rect x="215" y="96" width="200" height="24" rx="6" fill="none" stroke="currentColor" stroke-width="1.2" opacity="0.85"/>
<text x="315" y="112" text-anchor="middle" font-family="var(--font-mono)" font-size="10" opacity="0.7">enclosing views …</text>
<rect x="215" y="134" width="200" height="28" rx="6" fill="none" stroke="var(--accent)" stroke-width="1.6"/>
<text x="315" y="152" text-anchor="middle" font-family="var(--font-mono)" font-size="10">NotebookListViewController</text>
<line x1="315" y1="84" x2="315" y2="94" stroke="var(--accent)" stroke-width="1.5" marker-end="url(#arrMenuAccent)"/>
<line x1="315" y1="120" x2="315" y2="132" stroke="var(--accent)" stroke-width="1.5" marker-end="url(#arrMenuAccent)"/>
<line x1="175" y1="72" x2="213" y2="72" stroke="var(--accent)" stroke-width="1.8" marker-end="url(#arrMenuAccent)"/>
<text x="194" y="64" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" fill="var(--accent)">click</text>
<rect x="455" y="118" width="160" height="60" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="535" y="138" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">Action controller</text>
<text x="535" y="155" text-anchor="middle" font-family="var(--font-mono)" font-size="9">NotebookActionController</text>
<text x="535" y="169" text-anchor="middle" font-family="var(--font-mono)" font-size="9">confirmAndDelete(_:)</text>
<rect x="645" y="118" width="100" height="60" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="695" y="140" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">Action</text>
<text x="695" y="157" text-anchor="middle" font-family="var(--font-mono)" font-size="9">validated · run</text>
<text x="695" y="170" text-anchor="middle" font-family="var(--font-mono)" font-size="9">→ Model</text>
<line x1="415" y1="148" x2="453" y2="148" stroke="var(--accent)" stroke-width="1.8" marker-end="url(#arrMenuAccent)"/>
<line x1="615" y1="148" x2="643" y2="148" stroke="var(--accent)" stroke-width="1.8" marker-end="url(#arrMenuAccent)"/>
<text x="325" y="202" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">before the menu opens: validation</text>
<line x1="315" y1="162" x2="315" y2="230" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrMenu)"/>
<rect x="205" y="232" width="220" height="52" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="315" y="253" text-anchor="middle" font-family="var(--font-mono)" font-size="10.5">validateMenuItem(_:)</text>
<text x="315" y="271" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">on the same view controller</text>
<rect x="445" y="232" width="180" height="52" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="535" y="253" text-anchor="middle" font-family="var(--font-mono)" font-size="9">NotebookActionSenderValidator</text>
<text x="535" y="271" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">claims the selector</text>
<rect x="645" y="232" width="100" height="52" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="695" y="253" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">Validator</text>
<text x="695" y="271" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">validate()</text>
<line x1="425" y1="258" x2="443" y2="258" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrMenu)"/>
<line x1="625" y1="258" x2="643" y2="258" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrMenu)"/>
<polyline points="205,258 95,258 95,114" fill="none" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrMenu)"/>
<text x="150" y="250" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5">enables the item</text>
</svg>
<figcaption>A menu item knows a selector and the data it carries, nothing more. The click walks the responder chain to the view controller that implements the selector, which calls the action controller; the menu controller that built the item is not on the path at all. Before the menu opens, AppKit asks that same view controller whether the item is enabled, and its sender validator answers with the Action's own validator.</figcaption>
</figure>

## Type-safe payloads on menu items

`representedObject` is typed `Any?`, which pushes every consumer toward an unsafe cast unless something narrows it first. A pair of generic accessors solve this once:

```swift
extension NSMenuItem {
    func value<T>(as type: T.Type) -> T? {
        representedObject as? T
    }

    func values<T>(as type: T.Type) -> [T]? {
        if let array = representedObject as? [T] { return array }
        if let single = representedObject as? T { return [single] }
        return nil
    }
}

// Domain-specific — grouped by area, one-liners
extension NSMenuItem {
    var notebookValue: Notebook? { value(as: Notebook.self) }
    var notebooksValue: [Notebook]? { values(as: Notebook.self) }
}
```

An action method never casts `representedObject` directly — it reaches for the typed accessor, with a fallback to the view controller's current selection, so the same method serves both a context menu item that carries data and a toolbar button that doesn't:

```swift
@objc func deleteNotebook(_ sender: Any?) {
    let menuItem = sender as? NSMenuItem
    guard let notebook = menuItem?.notebookValue ?? selectedNotebook else { return }
    // The action controller's entry that asks first: confirms, deletes, presents what went wrong.
    NotebookActionController.shared.confirmAndDelete(notebook)
}
```

## Tying validation into menu item enablement

Because the item's target is `nil`, enabling and disabling it is automatic once <a href="/guide/06-3-action-validation">Chapter 6.3</a>'s sender validator is registered — nothing menu-specific needs to happen beyond that registration. The sender validator reads the same `notebookValue` the action method does, so the item is judged on the notebook it would act on.

## Menus in a hosted SwiftUI view

For menus that don't participate in the responder chain at all — a simple picker with no action validation to speak of — SwiftUI's own `Menu` view is fine as-is:

```swift
Menu {
    ForEach(sortOrders) { order in
        Button(order.title) { onSelectSortOrder(order) }
    }
} label: {
    Image(systemName: "arrow.up.arrow.down")
}
```

Once a menu <em>does</em> need validation, it needs a real `NSMenu`. The menu controller builds it on demand, and the SwiftUI view takes a closure that asks for it — state and closures, like every other view, with no dependency on the controller behind the closure. A closure that is `nil`, as in a preview, renders no menu button:

```swift
extension NotebookMenuController {
    func makeContextMenu() -> NSMenu? {
        selectedNotebook.map { NSMenu.notebookMenu(for: $0) }
    }
}

struct NotebookHeaderView: View {
    var title: String
    var makeMenu: (() -> NSMenu?)?   // nil in previews

    var body: some View {
        HStack {
            Text(title)
            if let makeMenu {
                MenuPopUpButton(makeMenu: makeMenu)
            }
        }
    }
}

// In the view controller:
// NotebookHeaderView(title: notebook.title,
//                    makeMenu: { [menuController] in menuController.makeContextMenu() })
```

The button that pops the menu up is a small `NSViewRepresentable`, written once and reused for every such menu. It asks for the menu at click time, so the menu is always built from current state:

```swift
struct MenuPopUpButton: NSViewRepresentable {
    let makeMenu: () -> NSMenu?

    func makeNSView(context: Context) -> NSButton {
        let button = NSButton()
        button.image = NSImage(systemSymbolName: "chevron.down", accessibilityDescription: "Menu")
        button.isBordered = false
        button.sendAction(on: .leftMouseDown)
        button.target = context.coordinator
        button.action = #selector(Coordinator.showMenu(_:))
        return button
    }

    func updateNSView(_ button: NSButton, context: Context) {
        context.coordinator.makeMenu = makeMenu
    }

    func makeCoordinator() -> Coordinator {
        Coordinator()
    }

    @MainActor
    final class Coordinator: NSObject {
        var makeMenu: (() -> NSMenu?)?

        @objc func showMenu(_ sender: NSButton) {
            guard let menu = makeMenu?() else { return }
            menu.popUp(positioning: nil,
                       at: NSPoint(x: sender.bounds.minX, y: sender.bounds.maxY),
                       in: sender)
        }
    }
}
```

The items it pops up are the same factory items with `nil` targets, so they reach the hosting view controller through the responder chain and are validated exactly like the table's context menu.

<div class="seealso">
<strong>Ahead in this guide</strong>
The settings window — the one the app menu's "Settings…" item opens, and the place every subchapter of this chapter meets — is next: <a href="/guide/07-11-settings-window">Chapter 7.11</a>. Moving between the screens a menu item might navigate to is <a href="/guide/08-navigation">Chapter 8</a>. Testing a validator directly, without building a menu at all, is <a href="/guide/09-6-testing-each-layer">Chapter 9.6</a>.
</div>
