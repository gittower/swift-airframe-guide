---
title: "Screen Examples"
description: "Each controller page works one object on its own. This subchapter puts them together on whole screens in the notebook app: values derived from the model, a long-running operation with progress and cancel, several concerns on one screen, and a parent view controller routing between its children — each saying when it applies, how the types interact, and what gets a test."
order: 7
subOrder: 12
---

The pages before this one each work a single object: the loader and its model in <a href="/guide/07-5-view-state-controllers">Chapter 7.5</a>, the flow controller in <a href="/guide/07-6-flow-controllers">Chapter 7.6</a>, the component controller in <a href="/guide/07-7-component-controllers">Chapter 7.7</a>. This subchapter builds whole screens from them in the notebook app: values derived from the model, a long-running operation with progress and cancel, several concerns on one screen, and a parent view controller routing between its children. Each example names when it applies and when it doesn't, shows the types and how they interact, links to the page that explains each part, and says what gets a test. The rules for which state objects a screen gets are in <a href="/guide/07-4-view-state">Chapter 7.4</a>.

The form with an async submit is worked in full in <a href="/guide/07-6-flow-controllers">Chapter 7.6</a>, and the reusable control with its own controller, the default-notebook picker, in <a href="/guide/07-7-component-controllers">Chapter 7.7</a>.

## Derived values

What the view shows can be computed from the model right now, without `await`: a count, a flag, a title. It changes when the model posts notifications. This is the smallest case with state — one value, held by the view controller as a `@Tracked` property, the kind of state <a href="/guide/07-4-view-state">Chapter 7.4</a> gives to a value only the view controller writes.

Not this example: getting the data needs `await`, or a new request must replace a running one — that is loaded data, a loader and its model from <a href="/guide/07-5-view-state-controllers">Chapter 7.5</a>. And if nothing changes after the view appears, there is no state at all; pass plain values once.

The sidebar footer shows an Archive button while the notebook has archived notes:

```swift
// Everything the view shows, as one value. Its init is the rule.
struct ArchiveSummary: Equatable {
    let archivedCount: Int

    init(archivedCount: Int = 0) {
        self.archivedCount = archivedCount
    }

    @MainActor
    init(notebook: Notebook) {
        archivedCount = Note.archived(in: notebook).count
    }

    var showsArchiveButton: Bool { archivedCount > 0 }
}

struct SidebarFooterView: View {
    var summary: ArchiveSummary
    var onShowArchive: () -> Void

    var body: some View { /* a button, shown while summary.showsArchiveButton */ }
}
```

```swift
@StateObserving
final class SidebarFooterViewController: NSViewController {
    private let notebook: Notebook
    private var hostingView: NSHostingView<SidebarFooterView>!

    @Tracked private var summary = ArchiveSummary()

    override func loadView() {
        hostingView = NSHostingView(rootView: SidebarFooterView(
            summary: summary,
            onShowArchive: { [weak self] in self?.showArchive() }
        ))
        view = hostingView
    }

    func observeState() {
        observations.observe(NotificationCenter.default.publisher(for: .noteDidChange)) { [weak self] _ in
            self?.updateSummary()
        }
        updateSummary()
        observations.track { [weak self] in self?.updateFooter() }
    }

    private func updateSummary() {
        summary = ArchiveSummary(notebook: notebook)
    }

    private func updateFooter() {
        hostingView.rootView.summary = summary
    }
}
```

- <strong>The view controller is the writer</strong>, so the value is a `@Tracked` property on it. There is no controller and no task.
- <strong>Every signal funnels into one method</strong> that recomputes the whole value. The same method seeds it before the updater is registered — the subscribe, seed, track order of <a href="/guide/07-8-state-observing">Chapter 7.8</a>.
- <strong>Noisy signals cost nothing.</strong> `@Tracked` ignores an equal value, so the updater runs only when the summary really changed.
- <strong>The handler changes state; only the tracked updater touches the view.</strong>
- For an AppKit view the updater sets its properties instead: `footerView.archivedCount = summary.archivedCount`.

<strong>Tests.</strong> `ArchiveSummary`: build it from a notebook in a known state and assert its values. Nothing else.

<strong>Variations.</strong> Several sources — two notifications and a setting — each get their own `observe`, all calling `updateSummary()`. A value only the view controller needs, to enable a toolbar item say, has the same shape with the updater setting the toolbar item.

## A long-running operation

The user starts something that takes time, watches it, and can cancel it. The operation belongs to this window: closing the window stops it, and no other part of the app shows it.

Not this example: other surfaces must see or cancel the operation, or it must outlive the window — then the window holds the Action and binds to its status, the second shape in <a href="/guide/07-6-flow-controllers">Chapter 7.6</a>'s <em>Which shape for work in flight</em>. That is not view state. And if the user fills in fields first, it is the form in <a href="/guide/07-6-flow-controllers">Chapter 7.6</a>, which is this example plus an editable form.

Exporting a notebook's notes to a folder. The export is a value, and a flow controller from <a href="/guide/07-6-flow-controllers">Chapter 7.6</a> writes it and keeps the task:

```swift
// How the export is going. A value; every decision is a transition on it.
struct NotebookExport: Equatable {
    enum Activity: Equatable {
        case running(fraction: Double)
        case finished
        case failed(any Error)   // compared by domain and code, as in Chapter 7.6
    }

    private(set) var activity: Activity?

    init(activity: Activity? = nil) {
        self.activity = activity
    }

    var isRunning: Bool {
        if case .running = activity { true } else { false }
    }

    mutating func begin() -> Bool {
        guard !isRunning else { return false }
        activity = .running(fraction: 0)
        return true
    }

    /// Nothing unless running.
    mutating func report(fraction: Double) {
        guard isRunning else { return }
        activity = .running(fraction: fraction)
    }

    /// False after `cancel()` — the caller has no result to hand on.
    mutating func finish() -> Bool {
        guard isRunning else { return false }
        activity = .finished
        return true
    }

    mutating func fail(with error: Error) {
        guard isRunning else { return }
        activity = .failed(error)
    }

    mutating func cancel() {
        guard isRunning else { return }
        activity = nil
    }
}

// Sequences the work and keeps its task; decides nothing; the value's only writer.
@MainActor
final class NotebookExportController {
    @Tracked private(set) var export = NotebookExport()
    private var task: Task<Void, Error>?

    /// The folder the notes were written to, or nil when the export failed or was cancelled.
    func run(_ request: ExportRequest) async -> URL? {
        guard export.begin() else { return nil }
        let task = Task { [weak self] in
            let manager = NoteManager.shared(for: request.notebook)
            for (index, noteID) in request.noteIDs.enumerated() {
                try await manager.export(noteID, to: request.directory)
                self?.export.report(fraction: Double(index + 1) / Double(request.noteIDs.count))
            }
        }
        self.task = task

        let result = await task.result
        guard !task.isCancelled else { return nil }
        switch result {
        case .success:
            return export.finish() ? request.directory : nil
        case .failure(let error):
            export.fail(with: error)
            return nil
        }
    }

    func cancel() {   // stops the work and what the view shows
        task?.cancel()
        task = nil
        export.cancel()
    }
}

struct NotebookExportView: View {
    var export: NotebookExport
    var onStart: () -> Void
    var onCancel: () -> Void

    var body: some View { /* a progress bar while running, a failure message, the two buttons */ }
}
```

```swift
@StateObserving
final class NotebookExportViewController: NSViewController {
    private let request: ExportRequest
    private let exportController = NotebookExportController()
    private var hostingView: NSHostingView<NotebookExportView>!

    override func viewWillAppear() {
        super.viewWillAppear()
        activateObservation()
    }

    override func viewWillDisappear() {
        super.viewWillDisappear()
        deactivateObservation()
        exportController.cancel()   // the operation lives and dies with this window
    }

    func observeState() {
        observations.track { [weak self] in self?.updateExport() }
    }

    private func updateExport() {
        hostingView.rootView.export = exportController.export
    }

    private func start() {
        Task { [weak self, request] in
            if let directory = await self?.exportController.run(request) {
                self?.reveal(directory)
            }
        }
    }

    private func cancelExport() {
        exportController.cancel()
    }
}
```

- <strong>Progress is part of the value.</strong> The controller calls `report(fraction:)` between its steps; the view shows it. That is progress between the steps the controller sequences. Progress from inside one job still travels the way <a href="/guide/05-6-progress-and-activities">Chapter 5.6</a> describes — the job's activity row — and never through a closure handed to the job.
- <strong>The controller keeps the task</strong>, as every flow controller does — <a href="/guide/07-6-flow-controllers">Chapter 7.6</a>. The view controller keeps none: it calls `cancel()` when the user asks and when the view disappears, and that stops the work and the run the view shows.
- <strong>A late answer changes nothing.</strong> The controller drops the answer of a task it cancelled, and every transition checks `isRunning`, so work that finishes after a cancel leaves no error and no result behind.
- <strong>What the view controller acts on is the return value</strong> — the folder to reveal; what the view shows is the value. A cancelled run returns `nil`.
- <strong>Exporting changes nothing in the model</strong>, so this is a plain flow controller, not an action flow controller: its steps are the manager's export function, whose answer is used and then gone.

<strong>Tests.</strong> The transitions of `NotebookExport`, as a plain value, including "nothing after `cancel()`" — <a href="/guide/09-6-testing-each-layer">Chapter 9.6</a> shows them. The controller, the view controller and the view get none.

<strong>Variations.</strong> Steps instead of a fraction are one `Activity` case per step. Output lines that stream in can be an array on the value for a few dozen lines; for a long log, hold an `@Observable` model the view reads by reference. And an operation that changes the model is an action flow controller, which awaits the action controller's `async` function in place of doing the work itself — <a href="/guide/07-6-flow-controllers">Chapter 7.6</a> shows its inside.

## Several concerns on one screen

The screen does more than one of the things the other examples show: it loads data and also runs an operation on it, or loads a list and also holds the user's selection. The temptation is one state object with everything in it. The rule is the one from <a href="/guide/07-4-view-state">Chapter 7.4</a>: one object per writer, none of them knows another, and the view controller routes between them.

The note detail screen gains a Publish button, which uploads the note to a public page. The loaded note keeps its pair from <a href="/guide/07-5-view-state-controllers">Chapter 7.5</a>, `NoteDetailStateController` writing `NoteDetailState`. Publishing changes the note, so it runs through the note action controller, and gets an action flow controller of its own, the shape <a href="/guide/07-6-flow-controllers">Chapter 7.6</a> builds for the sync account form:

```swift
// Written by the flow controller.
struct NotePublication: Equatable {
    private(set) var isRunning = false

    init(isRunning: Bool = false) {
        self.isRunning = isRunning
    }

    mutating func begin() -> Bool {
        guard !isRunning else { return false }
        isRunning = true
        return true
    }

    mutating func end() {
        isRunning = false
    }
}

enum NotePublishResult {
    case published(URL)
    case failed(Error)
    case cancelled
}

@MainActor
final class NotePublishController {
    @Tracked private(set) var publication = NotePublication()
    private var task: Task<URL, Error>?

    func publish(_ noteID: NoteID, in notebook: Notebook) async -> NotePublishResult {
        guard publication.begin() else { return .cancelled }
        let task = Task {
            try await NoteActionController.shared.publish(noteID, in: notebook)
        }
        self.task = task

        let result = await task.result
        guard !task.isCancelled else { return .cancelled }
        publication.end()
        switch result {
        case .success(let url):
            return .published(url)
        case .failure(let error) where error is CancellationError:
            return .cancelled   // cancelled from wherever else the Action shows
        case .failure(let error):
            return .failed(error)
        }
    }

    func cancel() {
        task?.cancel()
        task = nil
        publication.end()
    }
}

struct NoteDetailView: View {
    let state: NoteDetailState          // large, by reference
    var publication: NotePublication    // small, set by the view controller
    var onSave: () -> Void
    var onPublish: () -> Void
    var onCancelPublish: () -> Void

    var body: some View { /* reads state.title, state.body, publication.isRunning */ }
}
```

```swift
@StateObserving
final class NoteDetailViewController: NSViewController {
    private let notebook: Notebook
    private let detail = NoteDetailStateController()
    private let publishController = NotePublishController()
    private var hostingView: NSHostingView<NoteDetailView>!

    var noteID: NoteID? {
        didSet {
            publishController.cancel()   // the run belonged to the note that was showing
            detail.noteID = noteID
        }
    }

    func observeState() {
        observations.observe(NotificationCenter.default.publisher(for: .noteDidChange)) { [weak self] _ in
            self?.detail.reload()
        }
        observations.track { [weak self] in self?.updatePublication() }
    }

    private func updatePublication() {
        hostingView.rootView.publication = publishController.publication
    }

    private func publish() {
        guard let noteID, !detail.state.isLoading else { return }
        Task { [weak self, notebook] in
            switch await self?.publishController.publish(noteID, in: notebook) {
            case .published(let url):
                self?.copyLink(url)
            case .failed(let error):
                self?.presentError(error)
            case .cancelled, nil:
                break
            }
        }
    }

    private func cancelPublishing() {
        publishController.cancel()
    }
}
```

- <strong>Two writers, two objects.</strong> The loader writes the note; the publish controller writes the publication. A single object with `title`, `isLoading` and `isPublishing` would have two writers, and the view controller would be setting flags on a model it does not own.
- <strong>Each reaches the view its own way:</strong> the loaded note by reference, the small publication value by assignment.
- <strong>The view controller routes.</strong> It reads what it needs from the loader's state and passes values to the publish controller as arguments. Neither controller holds the other.
- <strong>Each controller keeps its own task.</strong> The loader keeps its load, the publish controller its run. The view controller keeps none, and stops publishing through the controller's `cancel()`.
- <strong>The reload after publishing arrives the usual way.</strong> Publishing goes through the Action to the manager, the manager posts `.noteDidChange`, and the view controller already reloads the loader on that signal. The flow controller's result is not a second trigger.
- <strong>An input change that affects both</strong> is handled where both are known: the `noteID` setter cancels the publish and hands the identifier to the loader.
- <strong>An error the user must dismiss is the return value</strong>, presented by the view controller with the error's own texts. It is not state.
- <strong>`publish` returns the link</strong> because the link is an answer the caller needs, not just something the operation stored — the one case <a href="/guide/06-2-action-controllers">Chapter 6.2</a> gives an action controller's function a return value.

<strong>Tests.</strong> The loader on its model; the transitions of `NotePublication`. Nothing that sequences or routes.

<strong>Variations.</strong> A loaded list plus the user's selection: the loader writes the list; the selection is an `@Observable` object the view binds to. When a reload removes a selected item, the view controller prunes the selection after the load; the loader does not know the selection. Loaded options plus a form are the same split, with the form as the editable object. And two things that always change together are one concern, not two: keep them in one object with one writer.

## Parent and child view controllers

A parent view controller owns children: a list and a detail, or one of several content views chosen by a mode. Something in one child decides what another shows. Each child is a screen of its own and follows whichever other example fits it; this example is only about what crosses between view controllers.

<figure class="diagram">
<svg viewBox="0 0 760 340" role="img" aria-label="Diagram of a parent view controller routing a selection between its children. At the top, NotesViewController, the parent, holding a Tracked selectedNoteID. Bottom left, NoteListViewController, which reports onSelect(noteID); an accent arrow carries that report up to the parent. From the parent, a second accent arrow sets noteID = selectedNoteID on NoteDetailViewController, bottom right, whose noteID input hands the identifier to its loader. The detail sits in a dashed content slot together with a faded EmptySelectionViewController, shown while nothing is selected; a plain arrow from the parent into the slot is labelled show(…) swaps the child. The list and the detail have no arrow between them.">
<defs>
<marker id="arrParentChild" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
<path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
</marker>
<marker id="arrParentChildAccent" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
<path d="M0,0 L10,5 L0,10 z" fill="var(--accent)"/>
</marker>
</defs>
<rect x="220" y="18" width="320" height="64" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="380" y="44" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">NotesViewController</text>
<text x="380" y="62" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">parent · @Tracked selectedNoteID</text>
<rect x="30" y="180" width="220" height="56" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="140" y="203" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">NoteListViewController</text>
<text x="140" y="221" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">child · reports, writes nothing shared</text>
<rect x="460" y="140" width="280" height="180" rx="10" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="6 5" opacity="0.8"/>
<text x="728" y="157" text-anchor="end" font-family="var(--font-mono)" font-size="10" opacity="0.75">content slot · one child shown</text>
<rect x="480" y="180" width="240" height="56" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="600" y="203" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">NoteDetailViewController</text>
<text x="600" y="221" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">var noteID → its loader</text>
<g opacity="0.6">
<rect x="480" y="252" width="240" height="50" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="600" y="273" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">EmptySelectionViewController</text>
<text x="600" y="290" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">while nothing is selected</text>
</g>
<polyline points="140,178 140,50 218,50" fill="none" stroke="var(--accent)" stroke-width="1.8" marker-end="url(#arrParentChildAccent)"/>
<text x="148" y="120" font-family="var(--font-mono)" font-size="10.5" fill="var(--accent)">onSelect(noteID)</text>
<polyline points="540,50 600,50 600,178" fill="none" stroke="var(--accent)" stroke-width="1.8" marker-end="url(#arrParentChildAccent)"/>
<text x="592" y="120" text-anchor="end" font-family="var(--font-mono)" font-size="10.5" fill="var(--accent)">noteID = selectedNoteID</text>
<polyline points="380,82 380,285 458,285" fill="none" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrParentChild)"/>
<text x="372" y="160" text-anchor="end" font-family="var(--font-mono)" font-size="10.5">show(…) swaps the child</text>
</svg>
<figcaption>The selection goes up and comes back down. The list reports what the user picked to the parent; the parent stores it as its own state, and its tracked updater sets the detail's input and swaps the child in the content slot. The two children never reach each other, and there is no state object they share.</figcaption>
</figure>

```swift
final class NoteListViewController: NSViewController {
    /// Called when the user selects another note.
    var onSelect: ((NoteID?) -> Void)?
}

final class NoteDetailViewController: NSViewController {
    /// Set by the parent. A change reloads.
    var noteID: NoteID? {
        didSet { detail.noteID = noteID }   // forwarded to the loader
    }
}
```

```swift
@StateObserving
final class NotesViewController: NSViewController {
    private let listViewController = NoteListViewController()
    private let detailViewController = NoteDetailViewController()
    private let emptyViewController = EmptySelectionViewController()

    @Tracked private var selectedNoteID: NoteID?

    override func loadView() {
        // …assemble the list and the content slot…
        listViewController.onSelect = { [weak self] in self?.selectedNoteID = $0 }
    }

    func observeState() {
        observations.track { [weak self] in self?.updateDetail() }
    }

    private func updateDetail() {
        detailViewController.noteID = selectedNoteID
        show(selectedNoteID == nil ? emptyViewController : detailViewController)
    }
}
```

- <strong>Children do not share a state object.</strong> The list does not write something the detail reads. The list reports to the parent, and the parent sets the detail's input.
- <strong>A child's input is a plain property.</strong> The child decides what a change means, usually by handing it to its loader.
- <strong>What decides the parent's own layout is the parent's state</strong> — here a `@Tracked` value, with a tracked updater that sets the input and swaps the child. Swapping the child is the controller-level swap from <a href="/guide/07-1-views">Chapter 7.1</a>.
- <strong>A child reports to its parent with a closure or a delegate.</strong> That is a view controller telling its owner what happened; the rule that a <em>view</em> reports only intents is about the view, one level below.
- <strong>Each child activates its own observation</strong> in its own `viewWillAppear`. The parent does not reach into a child's state or controllers.

<strong>Tests.</strong> None for the routing. Each child's loader or values are tested as in its own example.

<strong>Variations.</strong> When the selection lives in a SwiftUI list, the list child holds an `@Observable` selection object the view binds to, observes it, and calls `onSelect`. A mode instead of a selection — notes, tags, trash — has the same shape, with a `@Tracked` mode and an updater that swaps the child. A parent that needs nothing but forwarding, passing a value straight through and always showing the same child, needs no `@Tracked` and no observation; the closure sets the child's input directly. And once what is selected spans more than one value, or has to be restored on relaunch, it becomes the navigation state object of <a href="/guide/08-navigation">Chapter 8</a> — still written only by the parent.

<div class="seealso">
<strong>Ahead in this guide</strong>
Moving between screens, with the parent's selection grown into a navigation state object, is <a href="/guide/08-navigation">Chapter 8</a>. Testing a value's transitions and a loader's output is <a href="/guide/09-6-testing-each-layer">Chapter 9.6</a>.
</div>
