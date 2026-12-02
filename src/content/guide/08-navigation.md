---
title: "Navigation"
description: "Every chapter so far has been about one screen. This one is about the seam between screens — and why that seam is a view state model owned by a parent, never a view holding a reference to another view."
order: 8
---

Every chapter so far has been about one screen. This one is about the seam between screens — and why that seam is a view state model owned by a parent, never a view holding a reference to another view.

## Moving between screens without views reaching into each other

The anti-pattern is a sidebar view controller that holds a direct reference to the detail view controller next to it, and pushes data in whenever the selection changes. It works, right up until a third surface needs the same selection, or the detail pane needs to be shown in a second window — at which point every view that reached into another view has to be found and rewired.

The pattern instead is the same one from <a href="/guide/05-1-the-model">Chapter 5.1</a>'s signalling table — view/window-owned state: a parent view controller owns a small `@Observable` navigation state describing what's selected and what's showing. Children never see each other — they read plain input properties set by the parent, and own whatever loading state they need themselves.

```swift
@Observable @MainActor
final class NotebookNavigationState {
    var selectedNotebookID: NotebookID?
    var selectedNoteID: NoteID?
}
```

A navigation state object is a view state model whose writer is the parent view controller. There's no view state controller in front of it because nothing is loaded to fill it — the parent sets it from a child's closure, and children receive what they need from it as plain inputs. Children never share it: the sidebar doesn't write something the detail reads. One child reports to the parent, and the parent sets the other's input.

It doesn't have to be an object, either. A parent routing on a single value — one selection, or a mode that picks which child shows — holds it as a `@Tracked` property and nothing more, which is the <em>Parent and child view controllers</em> example in <a href="/guide/07-12-screen-examples">Chapter 7.12</a>. The object earns its place once the selection is several values that belong together, as here, or has to be restored on relaunch.

```swift
@StateObserving
final class WorkspaceViewController: NSViewController {
    let navigation = NotebookNavigationState()
    private let sidebar = NotebookSidebarViewController()
    private let detail = NoteDetailViewController()

    override func loadView() {
        sidebar.onSelect = { [weak self] id in self?.navigation.selectedNotebookID = id }
        // …assemble sidebar + detail into the view hierarchy…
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
        observations.track { [weak self] in self?.pushSelection() }
    }

    private func pushSelection() {
        detail.notebookID = navigation.selectedNotebookID   // parent pushes the input down
    }
}
```

The sidebar never calls into the detail controller. It fires a closure; the parent updates its navigation state; the tracked updater above — the render mechanism covered in <a href="/guide/07-8-state-observing">Chapter 7.8</a> — pushes the new input into the detail controller, which reacts to its own `notebookID` changing exactly the way any input property does.

## Where navigation sits relative to controllers and actions

Navigation state is consumed no differently from any other state in this guide — render it in a tracked updater, react to input changes via `observations.observe`. Swapping in the right child view controller for the current selection is the controller-level swap from <a href="/guide/07-1-views">Chapter 7.1</a>, not a special navigation mechanism. Changing the selection can follow an operation — selecting the notebook `CreateNotebookAction` just created is follow-up work the action controller's `async` function does once the Action has ended (<a href="/guide/06-2-action-controllers">Chapter 6.2</a>), since an Action never reaches into the UI — but the navigation state itself is not an Action and has no lifecycle of its own; it's ordinary scoped state, owned by whichever controller is the parent for this part of the screen.

<div class="rule">
<span class="rule-label">The rule</span>

Navigation state lives on the parent that routes between children — never inside one of the children it routes between, and never in the Model layer. The Model doesn't know what's currently selected on screen; that's presentation state, not domain state, even though an identifier stored in it (a `NotebookID`) points at something the Model owns.

</div>

## Restoring navigation on relaunch

Because the navigation state stores identifiers and not the objects themselves, restoring it after a relaunch is cheap: persist the selected ID — via window restoration's `NSCoder`, or a settings value from <a href="/guide/02-4-settings">Chapter 2.4</a> for something lighter-weight than a whole window — and re-resolve it against whatever the Model layer has actually loaded once startup reaches phase 4. Restoring a stored <em>object</em> instead of an identifier is the mistake to avoid: it risks resurrecting a stale snapshot instead of asking the Model what's true now.

<div class="seealso">
<strong>Ahead in this guide</strong>
Testing a navigation state object — a plain <code>@Observable</code> class with no AppKit dependency — follows the same rules as testing any other view state model; see <a href="/guide/09-6-testing-each-layer">Chapter 9.6</a>.
</div>
