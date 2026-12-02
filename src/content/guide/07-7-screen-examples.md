---
title: "Screen Examples"
description: "Chapter 7.2 holds the rules for structuring a screen's state and works the most common shape, loaded data, in full. This subchapter builds the other six in the notebook app: values derived from the model, a form with an async submit, a long-running operation with progress and cancel, several concerns on one screen, a reusable control with its own controller, and a parent view controller routing between its children."
order: 7
subOrder: 7
---

<a href="/guide/07-2-view-state">Chapter 7.2</a> holds the rules for structuring a screen's state and works the most common shape, loaded data, in full. This subchapter builds the other six in the notebook app: values derived from the model, a form with an async submit, a long-running operation with progress and cancel, several concerns on one screen, a reusable control with its own controller, and a parent view controller routing between its children. Each example names when it applies and when it doesn't, shows the types and how they interact, and says what gets a test.

## Derived values

What the view shows can be computed from the model right now, without `await`: a count, a flag, a title. It changes when the model posts notifications. This is the smallest case with state — one value, held by the view controller.

Not this example: getting the data needs `await`, or a new request must replace a running one — that is loaded data, <a href="/guide/07-2-view-state">Chapter 7.2</a>. And if nothing changes after the view appears, there is no state at all; pass plain values once.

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
- <strong>Every signal funnels into one method</strong> that recomputes the whole value. The same method seeds it before the updater is registered — the subscribe, seed, track order of <a href="/guide/07-4-state-observing">Chapter 7.4</a>.
- <strong>Noisy signals cost nothing.</strong> `@Tracked` ignores an equal value, so the updater runs only when the summary really changed.
- <strong>The handler changes state; only the tracked updater touches the view.</strong>
- For an AppKit view the updater sets its properties instead: `footerView.archivedCount = summary.archivedCount`.

<strong>Tests.</strong> `ArchiveSummary`: build it from a notebook in a known state and assert its values. Nothing else.

<strong>Variations.</strong> Several sources — two notifications and a setting — each get their own `observe`, all calling `updateSummary()`. A value only the view controller needs, to enable a toolbar item say, has the same shape with the updater setting the toolbar item.

## A form with an async submit

The user edits fields and presses a button; the screen then does something that takes time. Meanwhile the fields are locked and progress shows. Afterwards the window closes or an error shows.

Not this example: the screen only shows data — loaded data, <a href="/guide/07-2-view-state">Chapter 7.2</a>. Submitting is instant and cannot fail — no controller and no activity; the view controller acts on `onSubmit` directly. The edits must commit or roll back as one unit against a persistent store — that is an editing scratchpad on the model's side, <a href="/guide/05-10-core-data-models">Chapter 5.10</a>.

The sheet that connects a sync account has two writers, so it has two state objects. Submitting changes the model — it stores the account — so the controller behind it is an <strong>action flow controller</strong>: the operation itself is the sync action controller's `async` function, and the flow controller only runs it for this sheet. The user writes the form:

```swift
// The user edits it.
@Observable @MainActor
final class SyncAccountForm {
    var server = ""
    var token = ""

    var isComplete: Bool { !server.isEmpty && !token.isEmpty }

    func credentials() -> SyncCredentials {
        SyncCredentials(server: server.trimmingCharacters(in: .whitespaces), token: token)
    }
}
```

The flow controller writes how connecting is going — a value, with every decision a transition on it:

```swift
// The view only reads it.
struct SyncAccountConnection: Equatable {
    enum Activity: Equatable {
        case connecting
        case failed(any Error)   // the app's error, as it arrived

        // Two failures are the same when their domain and code are.
        static func == (lhs: Activity, rhs: Activity) -> Bool {
            switch (lhs, rhs) {
            case (.connecting, .connecting):
                true
            case let (.failed(lhs), .failed(rhs)):
                (lhs as NSError).domain == (rhs as NSError).domain && (lhs as NSError).code == (rhs as NSError).code
            default:
                false
            }
        }
    }

    private(set) var activity: Activity?

    init(activity: Activity? = nil) {
        self.activity = activity
    }

    var isRunning: Bool {
        if case .connecting = activity { true } else { false }
    }

    var failure: (any Error)? {
        if case .failed(let error) = activity { error } else { nil }
    }

    /// Starts a run. False while one runs — a second submit is refused.
    mutating func begin() -> Bool {
        guard !isRunning else { return false }
        activity = .connecting
        return true
    }

    mutating func finish() {
        guard isRunning else { return }
        activity = nil
    }

    /// Records a failure. Nothing after `cancel()`, and a cancellation is no failure.
    mutating func fail(with error: Error) {
        guard isRunning else { return }
        activity = error is CancellationError ? nil : .failed(error)
    }

    mutating func cancel() {
        guard isRunning else { return }
        activity = nil
    }

    /// Clears a failure; a running connection is left alone.
    mutating func reset() {
        guard !isRunning else { return }
        activity = nil
    }
}

// Runs the operation for this sheet, keeps its task, and is the value's only writer.
// Decides nothing.
@MainActor
final class SyncAccountConnectionController {
    @Tracked private(set) var connection: SyncAccountConnection

    func connect(with credentials: SyncCredentials) async -> Bool
    func cancel()   // stops the work and what the view shows
    func reset()
}
```

The failure is held as the error it arrived as, `any Error`. It is the app's own error — a `SyncError`, mapped where the server's answer entered the model layer — and it carries its own texts. The value doesn't map it again or turn it into a failure type of its own; `Error` isn't `Equatable`, so the activity compares two failures by domain and code. <a href="/guide/05-11-errors">Chapter 5.11</a> covers where that mapping happens and what the texts are.

The view takes one of each — the form to edit, the value to read — and two intents:

```swift
struct SyncAccountFormView: View {
    @Bindable var form: SyncAccountForm             // edited
    var connection: SyncAccountConnection           // read
    var onSubmit: () -> Void
    var onCancel: () -> Void

    private var canSubmit: Bool {
        form.isComplete && !connection.isRunning
    }

    var body: some View { /* fields bound to $form, disabled while connection.isRunning; inlineMessage under them */ }

    // The two failures the sheet expects get its own wording, by code; the rest
    // show the error's description. Nothing here maps the error again.
    func inlineMessage(for error: any Error) -> String {
        switch (error as? SyncError)?.code {
        case .unauthorized:
            "The server didn’t accept the token. Check that it’s still valid."
        case .noConnection:
            "The server can’t be reached. Check the address and your connection."
        default:
            error.localizedDescription
        }
    }
}
```

The view controller owns both and moves values between them. It keeps no task:

```swift
@StateObserving
final class SyncAccountViewController: NSViewController {
    private let form = SyncAccountForm()
    private let connectionController = SyncAccountConnectionController()
    private var hostingView: NSHostingView<SyncAccountFormView>!

    override func loadView() {
        hostingView = NSHostingView(rootView: SyncAccountFormView(
            form: form,
            connection: connectionController.connection,
            onSubmit: { [weak self] in self?.submit() },
            onCancel: { [weak self] in self?.cancel() }
        ))
        view = hostingView
    }

    func observeState() {
        // REACT — an edit to the server makes a shown failure stale.
        observations.observe({ [weak self] in self?.form.server }, perform: { [weak self] in
            self?.connectionController.reset()
        })
        // RENDER — assign the value in place on the hosted view.
        observations.track { [weak self] in self?.updateConnection() }
    }

    private func updateConnection() {
        hostingView.rootView.connection = connectionController.connection
    }

    private func submit() {
        let credentials = form.credentials()
        Task { [weak self] in
            if await self?.connectionController.connect(with: credentials) == true {
                self?.close()
            }
        }
    }

    private func cancel() {
        if connectionController.connection.isRunning {
            connectionController.cancel()
        } else {
            close()
        }
    }
}
```

- <strong>Two writers, two objects.</strong> The user writes the form; the controller writes the connection. Neither knows the other.
- <strong>`@Bindable` for what the user edits, a plain `var` for what the view only reads.</strong> The view controller sets the value on the root view from a tracked updater.
- <strong>Only the controller can change the connection:</strong> the transitions are `mutating` and the property is `private(set)`. The view controller calls `cancel()` and `reset()` on the controller.
- <strong>`canSubmit` needs both objects and is only for display</strong>, so it is a private computed property on the view.
- <strong>The view words the failure by its code</strong> where the sheet has something better to say inline, and shows the error's own description for the rest. Switching on `SyncError.code` is reading the error, not mapping it.
- <strong>Closures are intents.</strong> A changed field is not reported; the view controller observes the form and calls `reset()`.
- <strong>One Cancel intent</strong>, interpreted by the view controller: stop the running work, or close.
- <strong>Two routes for the result.</strong> Progress and failure go into the value the view shows; what the view controller acts on is the return value. The connected account is in the model, so nothing else is handed back.
- <strong>The view controller keeps no task.</strong> It starts `connect(with:)` in a task it forgets and stops the flow through `cancel()` alone. A cancelled run returns `false`, so the task has nothing left to do.
- A preview needs no controller: `SyncAccountFormView(form: SyncAccountForm(), connection: .init(activity: .connecting), onSubmit: {}, onCancel: {})`.

### Inside the action flow controller

```swift
@MainActor
final class SyncAccountConnectionController {
    @Tracked private(set) var connection = SyncAccountConnection()
    private var task: Task<Void, Error>?

    /// True once the account is connected and stored; false when connecting
    /// failed or was cancelled.
    func connect(with credentials: SyncCredentials) async -> Bool {
        guard connection.begin() else { return false }
        let task = Task {
            try await SyncActionController.shared.connect(with: credentials)
        }
        self.task = task

        let result = await task.result
        guard !task.isCancelled else { return false }
        switch result {
        case .success:
            connection.finish()
            return true
        case .failure(let error):
            connection.fail(with: error)
            return false
        }
    }

    func cancel() {
        task?.cancel()
        task = nil
        connection.cancel()
    }

    func reset() {
        connection.reset()
    }
}
```

- <strong>One call changes the model:</strong> the action controller's `async` function from <a href="/guide/06-2-action-controllers">Chapter 6.2</a>. The flow controller builds no Action and calls no manager; verifying the credentials and storing the account are the Action's steps.
- <strong>`cancel()` reaches the Action through the task.</strong> Cancelling the task cancels the awaited function, which cancels the Action it dispatched — and the cancellation reaches the manager call the Action is awaiting, <a href="/guide/05-9-cancellation">Chapter 5.9</a>.
- <strong>The answer of a cancelled run is dropped</strong> by the check on its own task. By then the value may show a newer run, which that answer must not end.
- <strong>Everything it decides is a transition</strong> on `SyncAccountConnection`: whether a run may begin, and whether an answer still counts. What went wrong is not decided here: the error arrives already mapped into `SyncError`, and the value holds it as it is.

<strong>Tests.</strong> The transitions of `SyncAccountConnection` and the form's rules, as plain values. The controller, the view controller, the view and `canSubmit` get none. The Action behind `SyncActionController.connect(with:)` has its own tests, and how the server's errors map into `SyncError` is tested once, on the error type, not per screen.

<strong>Variations.</strong> A follow-up question — trust this certificate? — makes `connect(with:)` return an enum instead of a `Bool`, with a case the view controller answers by presenting an alert and running again. Several steps become one `Activity` case per step the view shows, and a transition that moves on. A form that edits something stored keeps the original as a `let` next to the edited copy. And a submit that changes nothing in the model — can this server be reached? — is a plain flow controller: it awaits the manager's function in place of the action controller's, and may hand the answer back as its return value; everything else stays.

## A long-running operation

The user starts something that takes time, watches it, and can cancel it. The operation belongs to this window: closing the window stops it, and no other part of the app shows it.

Not this example: other surfaces must see or cancel the operation, or it must outlive the window — then the window holds the Action and binds to its status, the second shape in <a href="/guide/07-2-view-state">Chapter 7.2</a>'s <em>Which shape for work in flight</em>. That is not view state. And if the user fills in fields first, it is the form above, which is this example plus an editable form.

Exporting a notebook's notes to a folder:

```swift
// How the export is going. A value; every decision is a transition on it.
struct NotebookExport: Equatable {
    enum Activity: Equatable {
        case running(fraction: Double)
        case finished
        case failed(any Error)   // compared by domain and code, as in the form above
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
- <strong>The controller keeps the task.</strong> The view controller keeps none: it calls `cancel()` when the user asks and when the view disappears, and that stops the work and the run the view shows.
- <strong>A late answer changes nothing.</strong> The controller drops the answer of a task it cancelled, and every transition checks `isRunning`, so work that finishes after a cancel leaves no error and no result behind.
- <strong>What the view controller acts on is the return value</strong> — the folder to reveal; what the view shows is the value. A cancelled run returns `nil`.
- <strong>Exporting changes nothing in the model</strong>, so this is a plain flow controller: its steps are the manager's export function, whose answer is used and then gone.

<strong>Tests.</strong> The transitions of `NotebookExport`, as a plain value, including "nothing after `cancel()`" — <a href="/guide/09-6-testing-each-layer">Chapter 9.6</a> shows them. The controller, the view controller and the view get none.

<strong>Variations.</strong> Steps instead of a fraction are one `Activity` case per step. Output lines that stream in can be an array on the value for a few dozen lines; for a long log, hold an `@Observable` model the view reads by reference. And an operation that changes the model is an action flow controller, which awaits the action controller's `async` function in place of doing the work itself — the form above shows its inside.

## Several concerns on one screen

The screen does more than one of the things the other examples show: it loads data and also runs an operation on it, or loads a list and also holds the user's selection. The temptation is one state object with everything in it. The rule is the one from <a href="/guide/07-2-view-state">Chapter 7.2</a>: one object per writer, none of them knows another, and the view controller routes between them.

The note detail screen from Chapter 7.2 gains a Publish button, which uploads the note to a public page. The loaded note keeps its pair, `NoteDetailStateController` writing `NoteDetailState`. Publishing changes the note, so it runs through the note action controller, and gets an action flow controller of its own:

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

## A reusable control with its own controller

The same control, editing the same stored value, appears on several screens. The notebook app asks where new notes go — the default notebook — in the General pane of its settings window, and again in the setup sheet a new user sees on first launch. Every screen would otherwise repeat the same three things: fill the picker from the store, notice when the stored value changes, and store what the user picked.

The control brings its own controller for that, a <strong>component controller</strong>. A screen that uses the control creates the controller, passes its model to the view and activates it.

Not this example: the control is used on one screen — then it is part of that screen's form, and the view controller fills and stores it, as in the form above. A flat toggle or text field that maps one-to-one onto a setting binds to it directly — <a href="/guide/07-6-settings-window">Chapter 7.6</a>. The options take time to load — then a loader produces them, next to a read-write model for the selection. And storing the value needs a confirmation, can fail, or takes time — that is a flow, and the view reports an intent.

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

The settings window's General pane is the other owner, a SwiftUI Screen that keeps the controller in `@State` and activates it in `.onAppear` and `.onDisappear` — <a href="/guide/07-6-settings-window">Chapter 7.6</a> shows it. A view controller that observes state of its own is a `StateObservingContainer` instead, lists the controller in `childStateObservers`, and its own activation pair covers it — <a href="/guide/07-4-state-observing">Chapter 7.4</a>.

- <strong>The owner does three things:</strong> create the controller, pass `controller.selection` to the view, activate and deactivate it with the view. It writes no code for loading or storing.
- <strong>The view reports no edit.</strong> Picking a notebook is a write to the model through the binding. There is no `onChange` closure and no action. `onContinue` is an intent, and the owner decides what it means.
- <strong>The controller never reacts while its view is off screen.</strong> Its owner decides when it observes; it never activates itself.
- <strong>Every activation fills the model again</strong>, so a value that changed while the view was away, or a notebook created in the meantime, shows on return.
- <strong>Subscribe, seed, then observe the model.</strong> `observe({ read }, perform:)` doesn't fire for the value it starts with, so filling the model on activation stores nothing.
- <strong>`save()` skips a value that is already stored.</strong> A reload changes the model, which runs `save()` a turn later; the check ends it there. A save changes the setting, which runs `reload()`; that fills the model with what it already holds, and nothing is notified.
- <strong>The closures that read the model capture `self` weakly.</strong> The model keeps a pending observation until its next change, and the controller owns the model, so a strong `self` there keeps the controller alive after its owner let go of it.
- <strong>It decides nothing.</strong> Which ID selects nothing is the model's rule. The controller reads the store, calls `reset`, and writes the store.
- <strong>It writes the store and nothing else.</strong> A setting is its own manager, and one setting needs no Action. Whatever has to happen because the value changed belongs to the object that owns that effect, which observes the setting.
- A preview needs no controller: `NotebookPicker(selection: NotebookSelection(options: [work, home], selectedID: home.id))`.

<strong>Tests.</strong> The model's rule, on plain values: a selected ID that is not among the options selects nothing, in `init` and in `reset`. The controller, the picker and the owners get none; that the picker stores the pick, and follows a change made elsewhere, is checked by running the app.

<strong>Variations.</strong> A second stored notebook choice — where quick notes from the menu bar go, say — is a second controller over the same model type and the same picker. Two values that are always offered together get one controller with two models, each passed to its own picker. An "Other…" item that opens a panel is an intent the picker reports; the owner presents the panel and writes the result into the model, and the controller stores it like any other pick. A stored value that needs translating — an older format, a value that is no longer offered — is a function on the stored type or a rule on the model, tested there and called from `reload()`. And once the control needs another controller's state, or values its owner has to pass in, it is no longer self-contained: it becomes a child view controller, which coordinates like any other.

## Parent and child view controllers

A parent view controller owns children: a list and a detail, or one of several content views chosen by a mode. Something in one child decides what another shows. Each child is a screen of its own and follows whichever other example fits it; this example is only about what crosses between view controllers.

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
