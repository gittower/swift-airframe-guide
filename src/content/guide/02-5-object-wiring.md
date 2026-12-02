---
title: "Object Wiring"
description: "Airframe has no dependency-injection container — and, outside a handful of external boundaries, no dependency injection at all. This subchapter covers the three ways an object gets its collaborators instead, why a shared instance is not a singleton, and when a seam is actually worth its indirection."
order: 2
subOrder: 5
---

Airframe has no dependency-injection container — and, outside a handful of external boundaries, no dependency injection at all. This subchapter covers the three ways an object gets its collaborators instead, why a shared instance is not a singleton, and when a seam is actually worth its indirection.

## Why there's no injection

That's a position, not an omission. An injected dependency is a seam: a point where behavior can vary. A seam earns its indirection when something real varies — a second storage backend that actually ships, a policy shared across subsystems, an external boundary like the network or the clock that a test can't control directly. Most dependencies never vary. Their protocol would mirror its single implementation one-to-one, every caller would thread them through constructors, and ownership — who builds this, who keeps it alive — would blur into whoever happened to wire the graph.

<div class="rule">
<span class="rule-label">The rule</span>

Inject only what varies in production. A dependency whose only second implementation is a test mock isn't a real variation point — it's an internal detail wearing a protocol, and the mock proves the mock. Start concrete; add a seam when a second real implementation arrives, not in case one might. Tests get their seams at the external boundaries instead — the HTTP layer, the store underneath — which is <a href="/guide/09-1-which-tests-to-write">Chapter 9.1</a>'s subject.

</div>

Instead, every object gets its collaborators one of three ways, and the choice is mechanical once you know which case you're in.

## Own it, build it

If a collaborator dies with its owner and nothing else needs the same instance, just construct it. Don't thread a protocol through the initializer for something that has exactly one implementation and one caller.

```swift
@MainActor
final class NotebookListStateController {
    private let formatter = RelativeDateFormatter()   // owned outright
}
```

## Shared, because it's genuinely shared

Serial queues, caches, and process-level resources are shared by construction — every caller wants the same instance, so reach for it directly rather than passing it around.

```swift
final class SyncQueue: OperationQueue {
    static let sharedInstance = SyncQueue()
}

// call site
SyncQueue.sharedInstance.addOperation(uploadOperation)
```

### A shared instance is not a singleton

"Shared" here means what it means throughout Cocoa — `UserDefaults.standard`, `FileManager.default`, `NotificationCenter.default`. The accessor names the one instance that matters at runtime; it doesn't seal the type. `UserDefaults(suiteName:)` sits right next to `.standard`, and a test that needs a scratch instance constructs one. That still-callable initializer is the built-in test seam — the reason none of these types ever needs to be injected — and it's the pattern to follow for shared types where an independent instance is coherent: a queue, a store, a formatter get `static let shared` <em>and</em> an ordinary initializer.

The exception is deliberate, not accidental: a manager has no `shared` of its own and no initializer anyone outside calls, because a second instance wouldn't be a test convenience — it would be a second write funnel, and the one-funnel guarantee is the manager's entire point. Its domain's environment builds it (<a href="/guide/05-2-the-environment">Chapter 5.2</a>) — a root object no caller ever sees — and a test, living inside the same package, gets one by constructing its own environment over the test's own store, never through the production registry (<a href="/guide/09-6-testing-each-layer">Chapter 9.6</a>). Both shapes are the same decision read off the type's semantics: keep the initializer callable when a second instance is valid, and when a second instance is a bug, move the seam to the owner.

## Configurable shared instance — the config is the global

Some shared instances can't be built from nothing — they need a URL, a machine identity, product metadata known only at launch. The tempting shape is a root "service" object built at launch, holding the config and every component of the subsystem behind it. Resist it: make the <em>config itself</em> the configured global, and let each component be its own flat shared instance that reads it.

```swift
public struct SyncConfig: Sendable {
    // base URL, account identity, local sync directory …

    @MainActor public private(set) static var shared: SyncConfig!

    /// Call once at launch, from an app initializer, before anything reads the stack.
    @MainActor public static func configure(_ config: SyncConfig) {
        shared = config
    }
}

@MainActor
public final class SyncStore {
    public static let shared = SyncStore()       // pure model — data only, not @Observable
}

@MainActor
public final class SyncManager {
    public static let shared = SyncManager()     // heavy mutator — reads SyncConfig.shared
}
```

The details that make this shape work:

- <strong>One config value, not a pile of injected dependencies.</strong> `SyncConfig` is a plain `Sendable` struct of values. When the subsystem lives in a package, the config can also carry closures for the questions only the host app can answer — an optional closure doubling as "capability absent" — so the package reads no other globals and hard-codes no paths, without needing a protocol to stay decoupled.
- <strong>`configure` runs once, from an initializer</strong> — phase 1 of <a href="/guide/02-2-startup">Startup</a>, before anything downstream can read the stack.
- <strong>`configure` only installs the config; a first load is an explicit call.</strong> Keep every shared instance's `init` free of side effects. A reader that goes to `SyncStore.shared` never creates `SyncManager`, so a load of the saved session hidden in the manager's `init` may simply not have run, and the reader sees an empty store. When the stack needs a first load at launch, the initializer that calls `configure` calls it right after, by name — `SyncManager.shared.loadSavedSession()` in <a href="/guide/02-2-startup">Startup</a>.
- <strong>`shared` is force-unwrapped on purpose.</strong> If sync is essential to the app, reaching it before `configure` ran is a launch-ordering bug. It should crash loudly in development, not limp along silently. Reach for an optional only when "not configured yet" is a real, handleable state — not a bug you want surfaced immediately.
- <strong>No forwarding root object.</strong> A `SyncService.current` that merely holds `config`, `store`, and `manager` and forwards to them adds a layer without adding behavior — `SyncService.current.store` and `SyncStore.shared` both reach a global either way, so keep the flat, ergonomic accessor and drop the wrapper. Every component that would have hung off the root becomes its own shared instance reading the config directly. (The app delegate is the same trap with a platform face — see <a href="/guide/02-1-app-delegate">The App Delegate</a>.) The environment in the next section is not this shape: it earns its place by <em>owning</em> resources — a runner, a store — that several managers genuinely share. A root that owns nothing is a wrapper; a root that owns the domain's shared resources is an environment.
- <strong>Split by weight.</strong> The heavy mutator (`SyncManager` — network client, persistence, background work) and the pure model (`SyncStore` — data only) stay separate shared instances. Read-only consumers go to the store and never touch the manager. Neither is `@Observable` — see <a href="/guide/05-1-the-model">Chapter 5.1</a>; the manager posts a notification after a write, and whatever view needs to react builds its own display object from it.
- <strong>Derived globals stay computed, not configured.</strong> Anything fully derivable from the config — a path layout built from the configured sync directory, say — is a computed property or factory over `SyncConfig.shared`. One configured global per module; everything else follows from it.

## The environment: when a domain shares resources

A domain whose managers share resources — a runner that orders their work, a store they write into — has one root object that owns them: its <strong>environment</strong>. It exists once per app when those resources are app-wide, and once per <em>key</em> when they aren't — per notebook, per document, per account. The flat surface survives, keyed: `NoteManager.shared(for: notebook)`. Behind that accessor sits one `NotebookEnvironment` per notebook whose internal `init` is the single place that notebook's graph is decided — which managers share the runner, where the store writes — and whose registry lives in an extension production reaches and tests never do. The environment provides and never performs; it builds its managers and keeps them, and they reach the runner through it. It hands jobs nothing: a job carries its intent, including the notebook it works on, and reaches the client, the storage and the store it needs from that intent itself. <a href="/guide/05-2-the-environment">Chapter 5.2</a> builds it in full. App-wide pieces — the config, app-wide services, the activity store — stay plain shared statics; only the genuinely per-key components go through the environment.
