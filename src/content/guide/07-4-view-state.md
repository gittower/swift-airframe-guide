---
title: "View State"
description: "A screen has no single view state object. It has one object per writer: what the user edits, what a loader loads, how a running flow is going, what the view controller derives. This subchapter is where structuring a screen starts — which state objects it needs, what kind each one is, which of the three controllers writes it, and which shape the whole screen takes."
order: 7
subOrder: 4
---

A screen has no single view state object. It has one object per writer: what the user edits, what a loader loads, how a running flow is going, what the view controller derives. This subchapter is where structuring a screen starts — which state objects it needs, what kind each one is, which controller writes it, and which shape the whole screen takes. Each of the three controllers has a subchapter of its own: the view state controller in <a href="/guide/07-5-view-state-controllers">Chapter 7.5</a>, the flow controller in <a href="/guide/07-6-flow-controllers">Chapter 7.6</a>, and the component controller in <a href="/guide/07-7-component-controllers">Chapter 7.7</a>.

## What never changes

Every screen has the same three parts, whatever it does:

- <strong>The view controller coordinates.</strong> It owns the state and the controllers, decides when things load or run, receives what the user wants, and presents alerts and sheets. It is the only part that knows all the others — <a href="/guide/07-3-view-controllers">Chapter 7.3</a>.
- <strong>The view renders and reports.</strong> It receives state and closures, nothing else — <a href="/guide/07-1-views">Chapter 7.1</a>.
- <strong>State sits between them.</strong> How many objects it is, and what they are called, depends on the screen.

This subchapter is about the third part.

## One object per writer

The sheet that connects a sync account shows the idea at its smallest. The user fills in a server and a token. Once they press Connect, a flow controller runs the connection and records how it is going. That is two writers, so the sheet has two state objects, and the view takes one of each:

```swift
// The user writes it, through bindings.
private let form = SyncAccountForm()
// Writes `connection`: how connecting is going.
private let connectionController = SyncAccountConnectionController()

// In loadView():
SyncAccountFormView(
    form: form,                                    // edited
    connection: connectionController.connection,   // read
    onSubmit: { [weak self] in self?.submit() },
    onCancel: { [weak self] in self?.cancel() }
)
```

One object holding `server`, `token` and `isConnecting` would have two writers: the view would edit an object the flow controller also writes, and nothing in the types would say who may change what. The whole sheet is built in <a href="/guide/07-6-flow-controllers">Chapter 7.6</a>.

Every screen follows the same pattern, with as many objects as it has writers:

<figure class="diagram">
<svg viewBox="0 0 760 316" role="img" aria-label="Five writers across the top: the user through bindings, a loader, a flow controller, a component controller, and the view controller itself. Each has one accent arrow down to the one state object it writes: the user writes SyncAccountForm, a read-write model; the loader writes NoteDetailState, a read-only model; the flow controller writes SyncAccountConnection, a tracked value; the component controller fills NotebookSelection, a read-write model; the view controller writes ArchiveSummary, a tracked value. From every state object a plain arrow leads down to the view, which reads them all and holds no controller.">
<defs>
<marker id="arrV4" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
<path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
</marker>
<marker id="arrAccentV4" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
<path d="M0,0 L10,5 L0,10 z" fill="var(--accent)"/>
</marker>
</defs>
<rect x="10" y="20" width="140" height="50" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="80" y="41" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="12">The user</text>
<text x="80" y="58" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">through bindings</text>
<rect x="160" y="20" width="140" height="50" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="230" y="41" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="12">Loader</text>
<text x="230" y="58" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">view state controller</text>
<rect x="310" y="20" width="140" height="50" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="380" y="41" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="12">Flow controller</text>
<text x="380" y="58" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">runs one flow</text>
<rect x="460" y="20" width="140" height="50" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="530" y="41" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="12">Component controller</text>
<text x="530" y="58" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">one reusable control</text>
<rect x="610" y="20" width="140" height="50" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="680" y="41" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="12">View controller</text>
<text x="680" y="58" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">derives a value</text>
<line x1="80" y1="72" x2="80" y2="124" stroke="var(--accent)" stroke-width="1.8" marker-end="url(#arrAccentV4)"/>
<text x="86" y="102" font-family="var(--font-mono)" font-size="10" fill="var(--accent)">writes</text>
<line x1="230" y1="72" x2="230" y2="124" stroke="var(--accent)" stroke-width="1.8" marker-end="url(#arrAccentV4)"/>
<text x="236" y="102" font-family="var(--font-mono)" font-size="10" fill="var(--accent)">writes</text>
<line x1="380" y1="72" x2="380" y2="124" stroke="var(--accent)" stroke-width="1.8" marker-end="url(#arrAccentV4)"/>
<text x="386" y="102" font-family="var(--font-mono)" font-size="10" fill="var(--accent)">writes</text>
<line x1="530" y1="72" x2="530" y2="124" stroke="var(--accent)" stroke-width="1.8" marker-end="url(#arrAccentV4)"/>
<text x="536" y="102" font-family="var(--font-mono)" font-size="10" fill="var(--accent)">fills</text>
<line x1="680" y1="72" x2="680" y2="124" stroke="var(--accent)" stroke-width="1.8" marker-end="url(#arrAccentV4)"/>
<text x="686" y="102" font-family="var(--font-mono)" font-size="10" fill="var(--accent)">writes</text>
<rect x="10" y="128" width="140" height="52" rx="8" fill="none" stroke="currentColor" stroke-width="1.2" opacity="0.85"/>
<text x="80" y="150" text-anchor="middle" font-family="var(--font-mono)" font-size="10">SyncAccountForm</text>
<text x="80" y="167" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">read-write model</text>
<rect x="160" y="128" width="140" height="52" rx="8" fill="none" stroke="currentColor" stroke-width="1.2" opacity="0.85"/>
<text x="230" y="150" text-anchor="middle" font-family="var(--font-mono)" font-size="10">NoteDetailState</text>
<text x="230" y="167" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">read-only model</text>
<rect x="310" y="128" width="140" height="52" rx="8" fill="none" stroke="currentColor" stroke-width="1.2" opacity="0.85"/>
<text x="380" y="150" text-anchor="middle" font-family="var(--font-mono)" font-size="10">SyncAccountConnection</text>
<text x="380" y="167" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">@Tracked value</text>
<rect x="460" y="128" width="140" height="52" rx="8" fill="none" stroke="currentColor" stroke-width="1.2" opacity="0.85"/>
<text x="530" y="150" text-anchor="middle" font-family="var(--font-mono)" font-size="10">NotebookSelection</text>
<text x="530" y="167" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">read-write model</text>
<rect x="610" y="128" width="140" height="52" rx="8" fill="none" stroke="currentColor" stroke-width="1.2" opacity="0.85"/>
<text x="680" y="150" text-anchor="middle" font-family="var(--font-mono)" font-size="10">ArchiveSummary</text>
<text x="680" y="167" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">@Tracked value</text>
<line x1="80" y1="182" x2="80" y2="242" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrV4)"/>
<text x="86" y="216" font-family="var(--font-mono)" font-size="10.5">reads</text>
<line x1="230" y1="182" x2="230" y2="242" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrV4)"/>
<line x1="380" y1="182" x2="380" y2="242" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrV4)"/>
<line x1="530" y1="182" x2="530" y2="242" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrV4)"/>
<line x1="680" y1="182" x2="680" y2="242" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrV4)"/>
<rect x="10" y="246" width="740" height="52" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="380" y="268" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">The view</text>
<text x="380" y="285" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">takes each object it shows, plus closures for its intents — never a controller</text>
</svg>
<figcaption>One writer, one object. The names are examples from this chapter, taken from different screens; a real screen has only the writers it needs. A component controller fills its read-write model from where the value is stored, and the user edits it from there. No object holds another — where two meet, the view controller routes between them.</figcaption>
</figure>

Structuring a screen's state is seven decisions, in this order:

1. <strong>Does anything change after the view appears?</strong> If not, there is no state object. The view controller passes plain values to the view once.
2. <strong>List what the view needs, and for each piece name who writes it.</strong> The writer is the user (through the view), a controller that loads or runs something, or the view controller itself.
3. <strong>Give each writer its own object.</strong> Don't merge pieces with different writers into one object so the view gets a single parameter, and don't let one state object hold a reference to another. Pieces with the same writer that change together stay together.
4. <strong>Choose the kind of each piece</strong> from <em>Kinds of state</em>, below.
5. <strong>Choose the controller, if a piece needs one</strong>, from <em>Which controller writes it</em>, below.
6. <strong>Decide what the view reports back:</strong> closures for what the user wants done, bindings for what the user edits — <a href="/guide/07-1-views">Chapter 7.1</a>.
7. <strong>Find the screen's shape</strong> in <em>Which shape for which screen</em>, at the end of this subchapter, and follow that example.

<div class="rule">
<span class="rule-label">The rule</span>

One object per writer. A state object never has two writers and never holds a reference to another state object; where two of them have to meet, the view controller routes between them.

</div>

## Kinds of state

A state object the view gets is a <strong>view state model</strong>. It is <strong>read-write</strong> when the user edits it and <strong>read-only</strong> when the view only shows it; who writes it decides which.

<div class="table-wrap">
<table>
<thead><tr><th>Kind</th><th>Who writes it</th><th>What holds it</th><th>How it reaches the view</th></tr></thead>
<tbody>
<tr><td><strong>Fixed input</strong></td><td>Nobody, after creation</td><td>A plain <code>let</code> on the view controller or the view</td><td>Passed once.</td></tr>
<tr><td><strong>Read-write: state the user edits</strong> — text, toggles, pickers, selection, a draft</td><td>The user, through the view. A component controller that owns it fills it from the store</td><td>An <code>@Observable</code> class that carries its own rules: is it complete, is it valid, what does it produce</td><td>By reference; <code>@Bindable</code> in SwiftUI.</td></tr>
<tr><td><strong>Read-only, small</strong> — an activity, a status, a few flags</td><td>One controller, or the view controller</td><td>A value type that carries its own rules, held by its writer as a <code>@Tracked private(set)</code> property</td><td>The view controller sets it on the view from a tracked updater.</td></tr>
<tr><td><strong>Read-only, large</strong> — collections, loaded documents, several pieces that change independently</td><td>One view state controller</td><td>An <code>@Observable</code> class with <code>fileprivate(set)</code> setters, in the controller's file</td><td>SwiftUI: by reference, read in <code>body</code>. AppKit: tracked updaters set view properties.</td></tr>
</tbody>
</table>
</div>

The last column is worked through for SwiftUI, including the one way a hosted view silently goes stale, in <a href="/guide/07-2-hosting-swiftui">Chapter 7.2</a>. Two properties hold for every row:

- <strong>The view cannot change what it only reads.</strong> A value type set on the view is read-only by nature. An `@Observable` model protects itself with `fileprivate(set)`. A struct held as `private(set)` on its writer cannot be mutated by anyone else, because a mutating call needs the setter.
- <strong>State is creatable in any state without its writer.</strong> A preview or a test constructs it directly. If a preview needs a controller, the view is holding the wrong object.

State holds semantic values — enums, counts, model values — never display strings, images or colors. A sync status is `.syncing` or `.conflict(count: 3)`, never the string "3 conflicting notes" that a view renders from it. That boundary keeps state testable by asserting cases, not strings, and lets two views present the same state differently. A failure is held as the app's error it arrived as, `any Error`: the error carries its own texts, and the view shows them — <a href="/guide/05-11-errors">Chapter 5.11</a>.

A read-write model may shape its own content for display — a sorted list of its items, whether it can be saved. That is still the model's own rule. A controller is needed only when producing the state takes work, such as loading, or when a reusable control stores its own edits.

<strong>Small or large?</strong> Set values on the view by default. Pass an `@Observable` model by reference when the state is a collection the view lists, when it is large enough that comparing it on every change is wasteful, or when several pieces change independently and each should re-render only what reads it.

## Which controller writes it

A controller exists when a piece of state needs work to produce it, or when a reusable control needs its edits stored. There are three kinds, each a role of its own in <a href="/guide/03-the-controller-layer">Chapter 3</a> and a subchapter of its own here. None is ever handed to the view; the view gets the view state model the controller writes.

<div class="table-wrap">
<table>
<thead><tr><th></th><th>View state controller — often named a loader</th><th>Flow controller</th><th>Component controller</th></tr></thead>
<tbody>
<tr><td><strong>Does</strong></td><td>Reads from the model layer and shapes the result into view state models for one presentation</td><td>Runs one flow the user started, through its steps — an action controller's operation, a network call, an external tool, several awaits</td><td>Owns the read-write model of one reusable control: fills it from where the value is stored, and stores what the user changes</td></tr>
<tr><td><strong>Writes</strong></td><td>A read-only <code>@Observable</code> model, or a tracked value if small</td><td>A value type with the steps as mutating transitions</td><td>A read-write <code>@Observable</code> model the view binds to</td></tr>
<tr><td><strong>Runs when</strong></td><td>The view controller calls <code>reload()</code>, because an input or the model changed</td><td>The view controller calls its one <code>async</code> method, because the user asked</td><td>The stored value changes, or the user edits the model; it observes both itself</td></tr>
<tr><td><strong>Example</strong></td><td><code>NoteDetailStateController</code> writing <code>NoteDetailState</code></td><td><code>SyncAccountConnectionController</code> writing <code>SyncAccountConnection</code></td><td><code>DefaultNotebookSelectionController</code> filling <code>NotebookSelection</code></td></tr>
<tr><td><strong>Covered in</strong></td><td><a href="/guide/07-5-view-state-controllers">Chapter 7.5</a></td><td><a href="/guide/07-6-flow-controllers">Chapter 7.6</a></td><td><a href="/guide/07-7-component-controllers">Chapter 7.7</a></td></tr>
</tbody>
</table>
</div>

<strong>When there is no controller.</strong> State whose writer is the view controller itself is fine when nothing is loaded or run to fill it — a `@Tracked` value it derives from the model, like `ArchiveSummary` in <a href="/guide/07-12-screen-examples">Chapter 7.12</a>, or the navigation state in <a href="/guide/08-navigation">Chapter 8</a>. The moment loading or sequencing appears, the writer becomes a controller.

## Naming state objects, and where they live

- <strong>Name each object for what it represents.</strong> `SyncAccountForm` for what the user fills in, `SyncAccountConnection` for how connecting is going, `NotebookExport` for how an export is going. `<Screen>State`, written by `<Screen>StateController` — `NoteDetailState` and `NoteDetailStateController` — is the fallback when nothing more specific fits, not a required suffix.
- <strong>A role word in a name must be true.</strong> `…FlowController` is a flow controller, `…ActionController` an action controller, `…Loader` and `…StateController` a view state controller. A type that does the work itself is not named a controller.
- <strong>State has results, never inputs.</strong> A selected note, a scoped identifier — inputs are plain properties on the controller that writes the state, set by its owner — <a href="/guide/07-5-view-state-controllers">Chapter 7.5</a>.
- <strong>One object per concern, one writer per object.</strong> A view controller may own several loaders and flow controllers for independent concerns, route its signals to them, and read all their state in its updaters. Concerns that cascade — one input invalidating another's data — belong with the same writer. Pieces with different writers never do.
- <strong>A screen's state lives next to the screen.</strong> A loader and its model share one file, `UI/Screens/NoteDetail/NoteDetailStateController.swift`, per <a href="/guide/01-1-project-layout">Chapter 1.1</a>; that shared file is what lets `fileprivate(set)` make the loader the only writer. A component controller and its model serve several screens, so they live with the shared UI their control belongs to, not in any one screen's folder — <a href="/guide/07-7-component-controllers">Chapter 7.7</a>.

## Which shape for which screen

<div class="table-wrap">
<table>
<thead><tr><th>The screen</th><th>Shape</th><th>Worked example</th></tr></thead>
<tbody>
<tr><td>Fixed inputs, nothing changes</td><td>No state object</td><td>—</td></tr>
<tr><td>Shows values derived from the model, recomputed on notifications, nothing async</td><td>A value with an <code>init</code> from the model, <code>@Tracked</code> on the view controller</td><td><a href="/guide/07-12-screen-examples">Chapter 7.12</a>, <em>Derived values</em></td></tr>
<tr><td>Shows loaded data, reloaded when inputs or the model change</td><td>View state controller and its model</td><td><a href="/guide/07-5-view-state-controllers">Chapter 7.5</a>, the note detail screen</td></tr>
<tr><td>The user fills in fields and submits; submitting is async and can fail</td><td>Read-write form, flow controller, value for the activity</td><td><a href="/guide/07-6-flow-controllers">Chapter 7.6</a>, the sync account form</td></tr>
<tr><td>A long-running operation with progress and cancel, no fields</td><td>Flow controller and its value</td><td><a href="/guide/07-12-screen-examples">Chapter 7.12</a>, <em>A long-running operation</em></td></tr>
<tr><td>A loaded list the user also selects from or adds to</td><td>View state controller with its read-only model for the list; a read-write model for the selection and the input. Two writers, two objects</td><td><a href="/guide/07-12-screen-examples">Chapter 7.12</a>, <em>Several concerns on one screen</em></td></tr>
<tr><td>The user edits a draft of a stored record, saved or discarded as one</td><td>Read-write model over the draft; saving is an Action that commits it</td><td><a href="/guide/05-10-core-data-models">Chapter 5.10</a>, the editing scratchpad</td></tr>
<tr><td>A control that edits one stored value and is used on several screens</td><td>Read-write model, its view, a component controller</td><td><a href="/guide/07-7-component-controllers">Chapter 7.7</a>, the default-notebook picker</td></tr>
<tr><td>Several of the above on one screen</td><td>One object per writer; the view controller routes</td><td><a href="/guide/07-12-screen-examples">Chapter 7.12</a>, <em>Several concerns on one screen</em></td></tr>
<tr><td>A parent picks a child or passes a selection down</td><td>Plain inputs on the child view controller</td><td><a href="/guide/07-12-screen-examples">Chapter 7.12</a>, <em>Parent and child view controllers</em></td></tr>
</tbody>
</table>
</div>

## What gets tests, and what checks the rest

Every part of a screen is checked, each in its own way:

<div class="table-wrap">
<table>
<thead><tr><th>Part</th><th>Checked by</th></tr></thead>
<tbody>
<tr><td>Value types with rules and transitions; a read-write model's rules — is it complete, what does it produce; view state controllers; helpers extracted from any other part</td><td>Unit tests</td></tr>
<tr><td>How the view renders each state</td><td>Previews, looked at by the developer</td></tr>
<tr><td>The view controller, flow controllers, component controllers, focus and keyboard, the real service behind a flow</td><td>Running the flow by hand</td></tr>
</tbody>
</table>
</div>

If something untested contains a decision, the design is wrong, not the test coverage: move the decision into a value. A controller that is hard to test because it talks to a network or an external process must not contain decisions either. Move each one into the value it writes — is this a failure the user can answer? does this result belong to the expected account? — and let the controller only call them in order.

<strong>Previews show every state.</strong> A view gets one preview per state that looks different, and the list comes from the state the view takes, not from memory: each case of an activity — idle, running, failed; each failure the view words differently; a form empty and complete, so every button is seen disabled and enabled; each optional intent present and absent; content at its extremes where the layout depends on it — an empty list, a very long title. Previews only protect when someone looks at them, so look through a view's previews again whenever the view or its state changes, and give a new case its preview in the same change.

<strong>Running the flow checks the wiring</strong> that neither tests nor previews reach: each intent arrives at the right method, state finds its way back into the view, and the flow moves on, closes or stops when it should. Walk the happy path to its end, cancel while the work runs, and produce one failure. What a run covers in full, and the sync account sheet checked all three ways, are in <a href="/guide/09-1-which-tests-to-write">Chapter 9.1</a>; both kinds of unit test are in <a href="/guide/09-6-testing-each-layer">Chapter 9.6</a>.

## Check before you finish

- Does the view take anything other than state and closures?
- Does any state object hold a reference to another, or have two writers?
- Can every preview be written without a controller?
- Does every state that looks different have a preview?
- Does the view have a closure that reports a change instead of an intent?
- Does anything untested decide something?

Each controller has checks of its own, in <a href="/guide/07-5-view-state-controllers">Chapter 7.5</a>, <a href="/guide/07-6-flow-controllers">Chapter 7.6</a> and <a href="/guide/07-7-component-controllers">Chapter 7.7</a>.

<div class="seealso">
<strong>Ahead in this guide</strong>
The loader and the <code>@Observable</code> model it writes, the most common shape, are next: <a href="/guide/07-5-view-state-controllers">Chapter 7.5</a>. A flow the user starts, with its cancel and its outcome, is <a href="/guide/07-6-flow-controllers">Chapter 7.6</a>; a reusable control that stores its own edits is <a href="/guide/07-7-component-controllers">Chapter 7.7</a>. The activation lifecycle behind the view controller's <code>observeState()</code> is <a href="/guide/07-8-state-observing">Chapter 7.8</a>. The other shapes, each built end to end, are <a href="/guide/07-12-screen-examples">Chapter 7.12</a>. Where a failure the view shows comes from, and the texts it carries, is <a href="/guide/05-11-errors">Chapter 5.11</a>.
</div>
