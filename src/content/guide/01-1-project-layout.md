---
title: "Project Layout"
description: "The four layers become folders. This subchapter covers the shape of an Airframe project on disk — which layers are Swift packages, the six roots of the app target and the one question each answers, the rules for deciding where a file goes, and when a self-contained feature may keep its own model and views together in one folder."
order: 1
subOrder: 1
---

The four layers become folders. This subchapter covers the shape of an Airframe project on disk — which layers are Swift packages, the six roots of the app target and the one question each answers, the rules for deciding where a file goes, and when a self-contained feature may keep its own model and views together in one folder.

## The tree mirrors the layers

The layout is the layer diagram from <a href="/guide/01-getting-started">Chapter 1</a> turned into directories, and two decisions give it its shape.

<strong>The Foundation/AppKit boundary is a package boundary.</strong> The Model layer and the Actions layer are local Swift packages — `NotebookCore` and `NotebookActions` — committed with the app, never versioned, never published. A package cannot import the app, so the compiler, not a code review, keeps AppKit out of the two layers that must never see it. Everything above the line stays in the app target. The one Foundation-only kind that stays in the app target is the view state controller, because it belongs to exactly one screen and lives next to it; its tests run from the app test target's mirror.

<strong>At the root, directory means layer; below the root, directory means domain.</strong> The app target has six roots, and each answers one question about the code inside it. Inside a root, folders are named after what they are about — `Notes/`, `Sync/`, `NoteList/` — never after a pattern. There is no `Library/`, `Utilities/`, `Helpers/` or `Common/` anywhere in the app target. Generic code goes to a package, where the compiler physically prevents app types from leaking in; everything that fails that test has a domain.

## The target tree

Here is the notebook app on disk, every type the chapters define placed where it belongs, with the chapter that introduces each one:

```
NotebookApp/
├── Packages/                        local-only Swift packages: in-repo, committed with the app
│   ├── TestSupport/                 StubURLProtocol, temp directories                       9.4
│   ├── NotebookSync/                SyncClient — the library below the model                5
│   ├── MarkdownImport/              another library below the model
│   ├── NotebookExport/              ExportProcess — the converter an export shells out to       5.9
│   ├── NotebookCore/                THE MODEL LAYER                                          5
│   │   ├── Sources/NotebookCore/
│   │   │   ├── Environment/         NotebookEnvironment, NotebookEnvironment+Shared, NotebookManaging   5.2, 5.3
│   │   │   ├── Notes/               Note, NoteManager, NoteStore, Note+Queries, NoteJob, NoteJobGroup   5.1–5.5
│   │   │   │   └── Jobs/            PullNotesJob, RenameNoteJob, SaveNoteJob, DeleteNoteJob, ExportNotebookJob, DraftSummaryJob   5.4–5.8
│   │   │   ├── Notebooks/           Notebook, NotebookManager, NotebookStore, ExportManager
│   │   │   ├── Tags/                Tag, TagIndex, Tag+Queries, TagManager, LoadTagIndexJob  5.7
│   │   │   ├── Suggestions/         Suggestion, SuggestionStore, Suggestion+Queries, SuggestionManager, PersistSuggestionJob, ProposeSuggestionsJob   5.7
│   │   │   ├── Templates/           NoteTemplate, TemplateStore, NoteTemplate+Queries, TemplateManager   5.7
│   │   │   ├── Activities/          ActivityStore, Activity, ActivityDescribing              5.6
│   │   │   ├── Sync/                SyncManager, SyncStore, SyncConfig, SyncState, SyncError   2.5, 5, 5.11
│   │   │   └── Persistence/         PersistentStack, NSManagedObjectContext+Stack — opened by PersistenceInitializer   5.10
│   │   └── Tests/NotebookCoreTests/ NotebookCore/ mirror + Factories/ + Support/            9.3
│   └── NotebookActions/             ACTIONS AND VALIDATORS, depends on NotebookCore          6.1, 6.3
│       ├── Sources/NotebookActions/
│       │   ├── Action, ActionStatus, ActionManager, ActionValidator
│       │   ├── Notes/               MoveNoteAction, DeleteNoteAction
│       │   ├── Notebooks/           CreateNotebookAction, RenameNotebookAction, DeleteNotebookValidator, …
│       │   ├── Sync/                SyncNotebookAction, ConnectSyncAccountAction, DisconnectSyncAccountAction   6.2
│       │   └── Tags/                DeleteTagAction
│       └── Tests/NotebookActionsTests/
│
├── NotebookApp/                     app target — six roots, one question each
│   ├── App/                         "What is the program?"                                  2
│   │   ├── Application/             AppDelegate                                             2.1
│   │   ├── Init/                    AppInitializing and the initializer chain               2.2
│   │   ├── Startup/                 AppController, AppStatus, StartupController             2.2
│   │   ├── WindowRestoration/       WindowRestorationController, RestoredWindow             2.3
│   │   ├── Settings/                EditorSettings, NoteSettings, SyncSettings, AppearanceSettings   2.4
│   │   ├── Updates/                 what UpdatesInitializer configures
│   │   └── Runtime/                 the BackgroundController protocol, AppState                4, 5.7
│   ├── ActionControllers/           "How does a gesture become an operation?"               6.2
│   │   ├── Notes/                   NoteActionController
│   │   ├── Notebooks/               NotebookActionController
│   │   └── Sync/                    SyncActionController                                    6.2
│   ├── BackgroundControllers/       "What keeps the app current with no gesture behind it?" 4
│   │                                StaleActivityPruner, NotebookSyncUpdater, TagUsageProjector, AppearanceApplier
│   ├── Integrations/                "What does the app bridge to outward?"
│   │                                the user's tools and OS surfaces — a URL scheme handler feeding Chapter 8 would be the first occupant
│   ├── UI/                          "What does the user see?" — and the controllers that serve one screen or component   7
│   │   ├── ActionSenderValidation/  ActionSenderValidator, NotebookActionSenderValidator    6.3
│   │   ├── Menus/                   NotebookMenuController, NSMenuItem+Values               7.10
│   │   ├── Navigation/              NotebookNavigationState                                 8
│   │   ├── Screens/                 one folder per screen; the read path lives WITH its screen
│   │   │   ├── Workspace/           WorkspaceViewController                                 8
│   │   │   ├── Sidebar/             NotebookSidebarViewController, NotebookSidebarController, NotebookListStateController + NotebookListState   7.8
│   │   │   ├── NoteList/            NoteListViewController, NoteListStateController + NoteListState, NoteListView, NoteRowState   7.5, 7.8
│   │   │   ├── NoteDetail/          NoteDetailViewController, NoteDetailStateController + NoteDetailState, NoteEditorView, TagFilterButtonController   7.5, 7.7
│   │   │   ├── Search/              NoteSearchController                                    5.8
│   │   │   ├── WelcomeNotebook/     WelcomeNotebookViewController, WelcomeNotebookView — first-launch setup sheet   7.7
│   │   │   └── Settings/            SettingsWindowController, SettingsTabViewController, SettingsForm; General/ and Appearance/ panes — a Screen, and per section a model, its component controller and a view   7.11
│   │   ├── Shared/                  SyncStatusView, SyncStatusViewController, UnsyncedBadgeView; NotebookPicker/ — NotebookPicker, NotebookSelection, DefaultNotebookSelectionController   7.1, 7.7
│   │   └── Support/                 view styles, input validators, display formatters
│   └── Resources/
│
└── NotebookAppTests/                mirror of the app target                                9.3
    ├── NotebookApp/UI/Screens/NoteList/   NoteListStateControllerTests
    └── Factories/  Resources/  Support/  Live/  Performance/
```

A few placements are worth spelling out, because each is a rule in miniature:

- <strong>The sync stack splits across three levels.</strong> `SyncClient` builds requests and decodes payloads and knows nothing above itself, so it is a library below the model. `SyncManager`, `SyncStore` and the jobs are the model. The badge and the status view are UI. That is the same shape as any API or command-line wrapper under a domain manager under a screen.
- <strong>Jobs live next to the manager that enqueues them,</strong> with their result contexts, not in a `Jobs/` folder at the package root.
- <strong>Validators live with the Actions they guard,</strong> in the Actions package. The action sender validators are AppKit and stay in `UI/`.
- <strong>`NoteSearchController` is a view state controller</strong> that happens to demonstrate cancel-and-replace in <a href="/guide/05-8-execution-strategies">Chapter 5.8</a>, so it goes with its screen.
- <strong>A state controller and its model share a file.</strong> `NoteDetailStateController.swift` declares both `NoteDetailStateController` and `NoteDetailState`, so `fileprivate(set)` makes the controller the model's only writer — <a href="/guide/07-5-view-state-controllers">Chapter 7.5</a>. The file is named for the controller; the model is what the screen's views receive.
- <strong>`SyncStatusViewController` is in `Shared/`</strong> because <a href="/guide/07-3-view-controllers">Chapter 7.3</a> embeds it in other screens; it is a component, not a screen.
- <strong>`BackgroundControllers/` has no test mirror.</strong> The work each controller calls is an Action Controller's operation or a manager function, tested with the Action and the manager.

## Why the roots look like this

<strong>`ActionControllers/` and `BackgroundControllers/` are root-level because they are layers.</strong> They are the two coordination kinds above the boundary that belong to no screen — the entry point to a domain's operations from <a href="/guide/06-2-action-controllers">Chapter 6.2</a>, and the no-gesture object from <a href="/guide/04-background-controllers">Chapter 4</a>. The controllers that serve one screen or one view component live with it in `UI/`: the view state controller, which is Foundation-only, and the flow controller and the component controller, which sit above the boundary — the roles in <a href="/guide/03-the-controller-layer">Chapter 3</a>. `BackgroundControllers/` has a second job the layer diagram doesn't show: it is the complete list of what phase 4 of launch starts, in one place.

<strong>`App/` is <a href="/guide/02-the-app-environment">Chapter 2</a> made into a folder.</strong> The delegate, the initializer chain, the startup gates, restoration, settings — plus the product concerns that talk to <em>your own</em> infrastructure: the update feed, the crash reporter, analytics. Talking to a server does not make something an integration.

<strong>`Integrations/` is the outward bridges.</strong> The litmus test: the app launches and works without it, and unplugging it disconnects a feature, not the product. Who is on the other end decides where it goes. The user's environment or an OS surface — their external editor, Spotlight, notification center, Shortcuts — is an integration. Your own product infrastructure is `App/`.

<strong>`UI/` holds everything that renders, and everything that shapes state for rendering.</strong> Views, view controllers, the view state models they show and the controllers that serve them — view state controllers, flow controllers, component controllers — menus, navigation state, drag and drop. `Screens/` is one folder per screen, with every controller that serves only that screen. `Shared/` is the reusable visual components — base dialogs, badges, chips, a picker used on several screens together with its model and its component controller. `Support/` is the logic-heavy helpers that serve the UI without being visual: styles, input validators, display formatters.

## Deciding where a file goes

<div class="table-wrap">
<table>
<thead><tr><th>Question</th><th>Answer</th></tr></thead>
<tbody>
<tr><td><strong>Core or Actions?</strong></td><td>Defines entities, stores, managers, jobs or queries &rarr; <code>NotebookCore</code>. Performs one user-triggered operation with a lifecycle, or validates whether one may run &rarr; <code>NotebookActions</code>. The manager-function-versus-Action test in <a href="/guide/06-1-actions">Chapter 6.1</a> decides between them.</td></tr>
<tr><td><strong>App or Integrations?</strong></td><td>Who is on the other end? The user's environment or an OS surface &rarr; <code>Integrations/</code>. Your own product infrastructure &rarr; <code>App/</code>. "Talks to something outside the process" is not the test — half of <code>App/</code> talks to servers.</td></tr>
<tr><td><strong>App or UI?</strong></td><td>Infrastructure the app needs that isn't visual &rarr; <code>App/</code>. Contains a view, a view controller, or a controller that serves one of them — view state controller, flow controller, component controller &rarr; <code>UI/</code>.</td></tr>
<tr><td><strong>Is it a background controller?</strong></td><td>The controller itself &rarr; <code>BackgroundControllers/</code>. Anything inside it worth testing is a collaborator waiting to be extracted &rarr; its domain, in Core, <code>Integrations/</code> or <code>App/</code>. If the controller would need a test, the split is wrong.</td></tr>
<tr><td><strong>Screens, Shared or Support?</strong></td><td>Specific to one screen &rarr; <code>UI/Screens/&lt;Screen&gt;/</code>. A reusable visual component &rarr; <code>UI/Shared/</code>, together with its model and its component controller when it has them. A logic-heavy helper that serves the UI but isn't visual &rarr; <code>UI/Support/</code>.</td></tr>
<tr><td><strong>Split by layer or bundle into one folder?</strong></td><td>Split by layer is the default. Bundle into a feature folder only when the component passes the three criteria below.</td></tr>
<tr><td><strong>Package or app target?</strong></td><td>The library test: could this file move to a package without dragging an app type with it? Yes &rarr; a package. No &rarr; it isn't library code; it has a domain, find it. The app target deliberately has nowhere generic to put things.</td></tr>
</tbody>
</table>
</div>

The cost of sorting by layer at the root is that one capability is found in several places — notes have a folder under Actions, under ActionControllers and under Screens. Two things keep that navigable. Use the <strong>same domain folder name under every root</strong>, so the reader who knows one location can guess the others. And let a component that is genuinely self-contained stay together, under the rule below.

## Features: when a component keeps its own model

Some components are isolated enough that splitting them by layer only scatters them. A <strong>feature</strong> is a folder that owns everything one capability needs — its model, its controllers, its validators, its menus and its views — arranged by layer inside the folder. The term is <em>feature</em>, not <em>component</em>, because <a href="/guide/07-1-views">Chapter 7.1</a> already uses "view component" for an `NSView` piece.

### When to bundle

Bundle a component into one feature folder only when all three hold:

1. <strong>Complete.</strong> It owns one capability end to end, and its parts only make sense together: the controller, the responder actions it answers, their validator and the menu that offers them serve nothing else.
2. <strong>Not core.</strong> It depends only downward — system frameworks, packages, and the app's runtime infrastructure such as logging and user defaults — and on no other app-target folder. Nothing in `NotebookCore` or `NotebookActions` names any of its types; the compiler enforces that half for free while the folder lives in the app target.
3. <strong>Plain-value interface.</strong> Callers hand it plain values or package types — file URLs, application names, identifiers — never types declared elsewhere in the app target.

The short test: <strong>if this became a package tomorrow, would this folder be the package?</strong> Read the folder's imports to answer it. A component that passes is reusable by construction, and the folder is the package it gets promoted to.

<strong>One capability per folder, not one mechanism.</strong> Two capabilities that share a system API or a menu are two folders. Opening a note in the user's external editor and revealing a notebook's folder in Finder both go through `NSWorkspace`, but they differ in target applications, setting and bundled resources, so they are `Integrations/ExternalEditor/` and `Integrations/RevealInFinder/`, not one folder.

<strong>Don't bundle</strong> when a part is used on its own by unrelated code — it is its own concern and goes to its own domain; a file-icon cache that both views and the model use is not part of opening notes in an external editor — or when the component needs model types beyond plain values. Then it is split by layer under each root, with one component name, the way sync is below.

### Rules for a feature folder

1. <strong>One facade file.</strong> Every type that code outside the folder may name is declared in a single file, `<Feature>/<Feature>.swift`: the entry controller, the plain value types its API takes, and the pieces a host plugs in — the responder action protocol the feature's actions belong to, the action sender validator the host registers, and the menu builder other menus embed. Nothing else in the folder is referenced from outside it: no manager, store, state object, view, internal validator or notification name.
2. <strong>The removal test.</strong> Delete the folder and the facade's call sites. The app compiles and every other feature works.
3. <strong>Layered inside.</strong> Vertical means co-located, not unlayered. Model files are Foundation-only, views render state and emit intents, controllers decide when and never how. A feature may own a background controller, an action controller, even an Action if only the feature dispatches it. Its model and validators are tested; its controllers and views are not. The feature is the four-layer architecture at small scale, with a wall around it.

"Its own model" means private state, not a second source of truth. The feature's model is what nothing outside it reads. It may read the app's Model layer downward, through `NoteManager.shared(for:)` like any other code. It may never hold state that another feature displays, because the only way that state could get out is through a channel the facade rule forbids. State that two features need is app model and belongs in Core.

A feature lives under the root whose question it answers — `App/Telemetry/`, `UI/Screens/QuickOpen/`, `Integrations/ExternalEditor/`. There is deliberately no `Features/` root: vertical is a property a folder earns, not a place it goes to. The folder is flat until it needs layers, and then its subfolders are the layer names:

```
QuickOpen/
  QuickOpen.swift             facade: QuickOpenController, the value types its API takes, the pieces a host plugs in
  Model/                      QuickOpenItem, QuickOpenIndex, the item loaders — Foundation-only
  Validators/
  Controllers/                action, background and view state controllers
  Views/                      window controller, view controller, views
```

<strong>When the facade breaks, never widen it beyond the plug-in pieces.</strong> The moment a second place needs a type from inside the folder, there are exactly two outcomes. If the type is a plain value that belongs to the boundary — an event enum, an identifier — it moves into the facade file. If it is something other code computes with, it sinks to Core or Actions and the rest of the feature stays vertical. The finished shape of that split is one component name across both trees: `NotebookCore/Sync/` holding the model, `UI/Shared/` holding the badge.

<strong>Promotion.</strong> When a feature earns its own test target, or a second target such as a command-line helper needs it, it becomes a local package. Then the compiler runs the facade rule instead of a script: `internal` is the default, and only the facade file is `public`.

The facade rule is a lint, not a convention. For every folder containing a `<Folder>.swift`, list the types it declares, grep for them outside the folder, and fail on any hit not declared in the facade file. A second check reads each feature folder's imports and fails on any type from another app-target folder — only system frameworks, packages and runtime infrastructure may appear. Those checks are a few lines of script, and they are what keeps a feature folder from turning into the junk drawer the layout has no other place for.

## Two starting points

<strong>A new app</strong> creates `NotebookCore` as an empty local package before any production code exists. The scaffold costs nothing, the dependency direction is executable immediately, and the boundary is cheapest to hold before anything has crossed it. Create `NotebookActions` when the first Action appears, not before: an app whose writes are all instant, local and without a failure mode the user can act on — the case <a href="/guide/06-1-actions">Chapter 6.1</a> says needs no Action — would carry an empty package for nothing. Put the package tests on the CI path the same day; adding a package product to the app does not make its tests run.

<strong>An existing app</strong> keeps the same tree with `Model/` and `Actions/` as folders at the app-target root in place of the two packages, guarded by a lint rule that forbids `import AppKit`, `import Cocoa` and `import SwiftUI` under those paths. Then it migrates one dependency-closed vertical slice at a time — a leaf model cluster plus its tests into `NotebookCore`, then the Action and validator that use it into `NotebookActions` — making `public` only the API current callers consume. Never a big-bang move. Never `public` on everything to get a package compiling. Never a change to concurrency or persistence behavior in the same commit as a module move. A grep for app-target types referenced under `Model/` and `Actions/` lists every component whose model must sink first.

## Beyond the app target

<strong>Libraries below the model may be remote.</strong> `NotebookSync` or `MarkdownImport` could as well be pinned packages from their own repositories, with a gitignored override slot for tandem development. `NotebookCore` and `NotebookActions` are always local: they are an enforced module boundary for this app, not a library anyone else consumes.

<strong>Airframe is the one dependency on both sides of the boundary.</strong> The framework (<a href="/guide/10-the-airframe-package">Chapter 10</a>) is a pinned remote dependency carved into products along the same Foundation/AppKit line this layout is built on. `NotebookCore` and `NotebookActions` import the individual Foundation-only products they need — `AirframeActions` for the Action and validator bases, `AirframeFoundation` for the shared helpers and the job machinery: the two runners, `BackgroundJob`, `ProgressReportingJob` and the enqueuing protocols managers adopt — and the app target imports the `Airframe` umbrella, which re-exports everything. A Foundation-only product never links AppKit, so the compiler holds the line through the framework the same way it holds it through your own packages. The framework is also why there is no `FoundationExtensions`, `StateObserving`, concurrency or observation package of your own under `Packages/`: Airframe ships that generic code, and what remains there is either a library below the model or domain code.

<strong>Sibling targets sit beside the app target.</strong> A command-line helper embedded in the bundle, a dock tile plug-in, a Quick Look extension each get their own folder at the repository root, with their own test target laid out per <a href="/guide/09-3-suite-layout-and-test-kinds">Chapter 9.3</a>. Code compiled into two targets is a local package, never a folder added to both.

<div class="rule">
<span class="rule-label">The rule</span>

At the root, a folder is a layer; below it, a folder is a domain. The Model and Actions layers are packages so the compiler holds the Foundation/AppKit line. Nothing in the app target is generic — it either passes the library test and moves to a package, or it has a domain. A component may keep its model and views together only when it is complete, not core and reached through plain values — and then only behind a single facade file that the removal test proves is the whole of its surface.

</div>

<div class="seealso">
<strong>Ahead in this guide</strong>
The test target that mirrors this tree — one folder per source folder, one file per source file — is <a href="/guide/09-3-suite-layout-and-test-kinds">Chapter 9.3</a>. The two root folders that hold coordination code are <a href="/guide/04-background-controllers">Chapter 4</a> and <a href="/guide/06-2-action-controllers">Chapter 6.2</a>; the packages at the bottom are where <a href="/guide/05-model-layer">Chapter 5</a> and <a href="/guide/06-1-actions">Chapter 6.1</a> live.
</div>
