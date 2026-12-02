---
title: "Background Controllers"
description: "Not every write in this guide happens because a user asked for it. This chapter covers the background controller — the long-lived controller that keeps the app current with no gesture behind it at all: periodic refreshes, reactions to system events, state derived continuously from the Model — and the rule that keeps the work it triggers out of the controller itself."
order: 4
---

Not every write in this guide happens because a user asked for it. This chapter covers the background controller — the long-lived controller that keeps the app current with no gesture behind it at all: periodic refreshes, reactions to system events, state derived continuously from the Model — and the rule that keeps the work it triggers out of the controller itself.

## What a background controller is

A background controller is the first concrete instance of the controller paradigm introduced in <a href="/guide/03-the-controller-layer">Chapter 3</a>: it bridges app events and timers to the work that should follow, knowing when to act without doing the work itself.

Some work isn't triggered by a gesture at all — a periodic refresh, a reaction to the system waking from sleep, a value derived continuously from the Model. That's a background controller: a long-lived, app- or document-lifetime controller that never renders UI and is never invoked as part of a user gesture. It sits <em>above</em> the Foundation/AppKit boundary from <a href="/guide/01-getting-started">Chapter 1</a>, next to the Action Controller: the system events it reacts to — sleep and wake, activation — are AppKit's to post, and subscribing to them is the one AppKit dependency it is allowed. What it dispatches into is not.

```swift
protocol BackgroundController: AnyObject {
    func startRunningInBackground()
    func stopRunningInBackground()
}
```

The protocol is a classification and a start/stop contract, nothing more — a class is named for what it does, never `Controller`. Conforming controllers start in phase 4 of launch — see <a href="/guide/02-2-startup">Chapter 2.2</a> — never earlier: initializers must stay fast, and a controller may assume the subsystems below it are already configured.

Reach for one when work has no gesture behind it: refreshing data on an interval, reacting to system events that can happen at any time, maintaining state derived from model changes, cleaning up stale data periodically, recording events for telemetry. And know the three cases that look like one but aren't: a one-shot user-initiated operation is an Action — <a href="/guide/06-1-actions">Chapter 6.1</a>; work that needs progress reporting and user cancellation is a long-running Action — the Action <em>is</em> the live operation, per that same subchapter; window-scoped state belongs to a view state model written by a view state controller — <a href="/guide/07-5-view-state-controllers">Chapter 7.5</a>.

<div class="table-wrap">
<table>
<thead><tr><th>Name</th><th>Driving signal</th><th>Does</th></tr></thead>
<tbody>
<tr><td class="pill">*Updater</td><td>Timer</td><td>Periodically refreshes data into local state.</td></tr>
<tr><td class="pill">*Refresher</td><td>Timer</td><td>Periodically renews something that expires.</td></tr>
<tr><td class="pill">*Watchdog</td><td>Timer</td><td>Checks for stalled or bad state and corrects it.</td></tr>
<tr><td class="pill">*Pruner</td><td>Timer</td><td>Periodically removes what nothing needs any more.</td></tr>
<tr><td class="pill">*Tracker</td><td>Event</td><td>Records observed events for later use.</td></tr>
<tr><td class="pill">*Projector</td><td>Event</td><td>Derives and publishes state from observed model changes.</td></tr>
</tbody>
</table>
</div>

These are names that have fit the roles they describe — examples, not a list to pick from. Name a background controller after what it does, in a word a reader understands at the call site without opening the class; a new role gets a new word rather than the nearest one from the table. Two things do hold. The generic `*BackgroundController` or `*EventController` form is reserved for when no specific word fits. And some words say nothing about the role, or the wrong thing: `*Observer` and `*Listener` (every subscription is an observer), `*Handler` (implies one-shot dispatch, not ongoing work), `*Manager` (reserved for the Model layer's stateful types), `*Worker` (says the object does the work, which is exactly what it doesn't). A hybrid — a timer that also adjusts its cadence on events — is named for the primary signal, the one that defines its purpose.

Here's a timer-driven one in full. `StaleActivityPruner` clears finished rows out of the app's activity store — <a href="/guide/05-6-progress-and-activities">Chapter 5.6</a> — once they are a day old, and shows every lifecycle rule in one place:

```swift
// NotebookApp/BackgroundControllers/StaleActivityPruner.swift — the timer and one call. Untested.
final class StaleActivityPruner: BackgroundController {
    private var timer: Timer?
    private var cancellables = Set<AnyCancellable>()

    func startRunningInBackground() {
        startTimer()

        // Pause on sleep, resume on wake — otherwise the app keeps waking
        // the machine for a cleanup nobody is awake to benefit from.
        NSWorkspace.shared.notificationCenter
            .publisher(for: NSWorkspace.willSleepNotification)
            .sink { [weak self] _ in self?.timer?.invalidate() }
            .store(in: &cancellables)

        NSWorkspace.shared.notificationCenter
            .publisher(for: NSWorkspace.didWakeNotification)
            .sink { [weak self] _ in self?.startTimer() }
            .store(in: &cancellables)
    }

    func stopRunningInBackground() {
        timer?.invalidate()
        timer = nil
        cancellables.removeAll()
    }

    deinit {
        timer?.invalidate()
    }

    private func startTimer() {
        timer?.invalidate()
        timer = Timer.scheduledTimer(withTimeInterval: 60 * 30, repeats: true) { [weak self] _ in
            self?.prune()
        }
    }

    private func prune() {
        // The work: a model function, tested in NotebookCore.
        ActivityStore.shared.removeFinished(olderThan: .seconds(24 * 60 * 60))
    }
}
```

The lifecycle rules the example encodes:

- <strong>Subscribe and start timers in `startRunningInBackground()`, never in `init`.</strong> The instance may be created during app setup, but nothing may fire before phase 4 — creation and starting are separate on purpose.
- <strong>A scheduled repeating `Timer` lives until it's invalidated.</strong> The run loop holds it strongly, so without an explicit `invalidate()` it keeps firing forever — and with the target/selector API it would additionally retain its target. The `weak self` in the block keeps the timer from pinning the controller; invalidation in stop <em>and</em> `deinit` keeps an orphaned timer from firing into nothing.
- <strong>Cancellables empty in stop.</strong> Block-based `NotificationCenter` observers added without Combine additionally need their token held and `removeObserver` called — they don't clean themselves up.
- <strong>A running round is cancelled in stop.</strong> The pruner's call returns at once, so it has none; a controller that awaits its call keeps that call's task, shown below.

## The work goes elsewhere

Look at what `prune()` actually does: one call, nothing else. That is not an accident of the example — it is the rule. <strong>A background controller only forwards and coordinates; it never performs the task itself.</strong> It steers its signal — starts, pauses and invalidates the timer, subscribes and unsubscribes — and when the signal fires it makes one call. The work behind that call is one of two things:

- <strong>An operation</strong>, reached through its Action Controller's `async` function — the same one a view's flow controller awaits — so the operation runs with all its follow-up work whoever started it. The controller builds and dispatches no Action itself: an operation that changes the model goes through its Action Controller, whoever starts it, per <a href="/guide/03-the-controller-layer">Chapter 3</a>.
- <strong>A model or manager function</strong>, when the work is not an operation: housekeeping, a reload, computing the state a projector publishes, recording an event. The function may enqueue a job — <a href="/guide/05-4-jobs">Chapter 5.4</a>.

Which of the two is the test from <a href="/guide/06-1-actions">Chapter 6.1</a>, read as <strong>would this be an Action if a user had started it?</strong> Work that takes time, can fail in a way worth seeing, or that the user would want to see tracked or be able to cancel is an operation. Work the user never perceives is a model function; as an Action it would only fill the activity list with rows nobody asked for.

<div class="table-wrap">
<table>
<thead><tr><th>When the signal fires</th><th>The controller calls</th><th>Why</th></tr></thead>
<tbody>
<tr><td>Sync every notebook, every half hour and when the network comes back</td><td>The Action Controller's function</td><td>A network operation that can fail, and its result shows on every notebook's sync badge</td></tr>
<tr><td>Renew the sync account's sign-in token before it expires</td><td>The Action Controller's function</td><td>The same operation the user starts from the sync account window, with the same follow-up work</td></tr>
<tr><td>Empty the trash of notes deleted a month ago, once a day</td><td>The Action Controller's function, awaited</td><td>It deletes many notes, and the controller needs to know when it ended to plan the next run</td></tr>
<tr><td>Clear finished activity rows a day old, every half hour</td><td>A manager function</td><td>Housekeeping the user never perceives</td></tr>
<tr><td>Recompute tag usage counts when notes change</td><td>A model function, whose result it publishes</td><td>Deriving state is reading, and it runs on every change</td></tr>
<tr><td>Record a telemetry event</td><td>A tracker in the model layer</td><td>Nothing to fail, cancel or show, and it fires constantly</td></tr>
</tbody>
</table>
</div>

Either way, the work is tested where it lives — `removeFinished(olderThan:)` in the model package per <a href="/guide/09-6-testing-each-layer">Chapter 9.6</a>, the sync in its Action and manager. The controller is not tested at all, per <a href="/guide/09-1-which-tests-to-write">Chapter 9.1</a>: there is no decision in it that can regress on its own, and a test of it would either restate the wiring or become an integration test of everything it touches.

A controller whose work is an operation looks the same as the pruner, with the Action Controller's function as its one call. <strong>A controller that awaits its call keeps the task of that round</strong> — the third rule in <a href="/guide/03-the-controller-layer">Chapter 3</a>, whoever runs work keeps its task. A signal that comes while a round runs is skipped, because the running round already does what the new one would, and stopping the controller cancels it:

```swift
// NotebookApp/BackgroundControllers/NotebookSyncUpdater.swift — the round's task, nothing more
private var round: Task<Void, Never>?

private func syncAll() {
    guard round == nil else {
        return
    }
    round = Task {
        defer { round = nil }
        try? await SyncActionController.shared.syncAllNotebooks()
    }
}

func stopRunningInBackground() {
    timer?.invalidate()
    timer = nil
    cancellables.removeAll()
    round?.cancel()
}
```

`syncAllNotebooks()` is an operation no gesture starts directly, so on the Action Controller it exists only as the `async` function — <a href="/guide/06-2-action-controllers">Chapter 6.2</a>. The `try?` is deliberate: the function presents nothing, and a background controller shows its failure not at all. The Action it ran is in the activity list with its error, and the next round tries again.

Here is the pruner doing the task itself — the shape to avoid:

```swift
// Avoid — finding and deleting the stale rows lives in the controller, where nothing can test it
private func prune() {
    let cutoff = Date.now.addingTimeInterval(-24 * 60 * 60)
    let stale = ActivityStore.shared.activities.filter { $0.isFinished && ($0.endDate ?? .now) < cutoff }
    for activity in stale {
        ActivityStore.shared.remove(activity)
    }
}
```

So the tell is simple. If a background controller's body holds anything beyond that one call — finding what to act on, a filter, a computation, a decision beyond "fire now", a delete or a save — that is a collaborator waiting to be extracted into the model or Action layer. Controllers are not tested, so logic left in one is logic with no test. A background controller that would need its own test is a sign the split is wrong.

All of them live in one root folder of the app target, `BackgroundControllers/`, for the same reason Action Controllers do: they are a coordination kind above the boundary, and the folder doubles as the complete list of what phase 4 starts. The collaborators live in their own domain — never in that folder, and never the other way round: a controller inside the model package is either model-layer work that should be a manager function, or a controller that belongs upstairs. <a href="/guide/01-1-project-layout">Chapter 1.1</a> has the tree.

An event-driven controller is the same skeleton with a subscription in place of the timer: a `TagUsageProjector` subscribes to the note-changed notification and calls the one function that recomputes tag usage counts and publishes the result. Which brings up the one design decision every background controller makes — <strong>where its output goes</strong>. Pick exactly one channel per piece of state:

<div class="table-wrap">
<table>
<thead><tr><th>Channel</th><th>When</th></tr></thead>
<tbody>
<tr><td>An <code>@Observable</code> property on the controller</td><td>Views and view controllers consume it by tracking — <a href="/guide/07-8-state-observing">Chapter 7.8</a>.</td></tr>
<tr><td>A posted notification</td><td>Broad fan-out to consumers that don't hold a reference.</td></tr>
<tr><td>A write into a manager</td><td>The controller's whole job is refreshing data the manager already owns.</td></tr>
</tbody>
</table>
</div>

Publishing the same state through two channels means consumers never know which one to trust — one place to look, always.

<div class="rule">
<span class="rule-label">The rule</span>

A background controller may read from managers and trigger reloads on them, and it may update its own published state — delivered on the main thread, even if its work runs elsewhere. It must never render UI, never contain the work itself — when its signal fires it makes one call, to an Action Controller's `async` function when the work is an operation and to a model or manager function otherwise, tested where it lives — never build or dispatch an Action itself, never be invoked as part of a user gesture, and never be created per-window — that's a job for view state, not a background controller.

</div>

<div class="seealso">
<strong>Ahead in this guide</strong>
The Model layer these controllers read from and write into — the write funnel every manager enforces — is next: <a href="/guide/05-model-layer">Chapter 5, The Model Layer</a>.
</div>
