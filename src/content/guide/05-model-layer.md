---
title: "The Model Layer"
description: "The Model is the source of truth, and it stays trustworthy because of one rule applied without exception: every mutation, from every source, funnels through a single manager. This chapter shows how the pieces that make that funnel work fit together — the model and its queries, the environment that owns a domain's shared resources, the manager, the jobs it enqueues, the runner that orders them and the activity store their runs report to — then eleven subchapters go deeper on each, ending with what happens when it fails."
order: 5
---

The Model is the source of truth, and it stays trustworthy because of one rule applied without exception: every mutation, from every source, funnels through a single manager. This chapter shows how the pieces that make that funnel work fit together — the model and its queries, the environment that owns a domain's shared resources, the manager, the jobs it enqueues, the runner that orders them and the activity store their runs report to — then eleven subchapters go deeper on each, ending with what happens when it fails.

## The underlying principle

Views read from the Model. They never write to it directly — every write, whether it originates from a button click, a background sync or an automated pipeline, converges on the same manager before it touches state. That convergence is what makes the rest of the architecture possible: it does not matter <em>where</em> a change came from, because ordering, validation, persistence and notification all have exactly one place to live; and views can stay naive, reading current state and reacting to a change signal without reasoning about who else might be writing.

The funnel says who decides, not who holds every line. The manager — or the job it dispatches — owns the unit of work: what is added, removed or updated, the one save, the one notification. The model owns how its own state changes, in mutating methods the manager composes, which never save and never post. <a href="/guide/05-1-the-model">Chapter 5.1</a> draws that line.

Everything else in this chapter is machinery in service of that one sentence. A notebook's model layer is six kinds of object, and each one exists to keep the funnel narrow while letting real work — network, disk, an assistant — happen off the main thread without ever letting that work touch state directly.

## The pieces, and who owns what

<figure class="diagram">
<svg viewBox="0 0 760 500" role="img" aria-label="Diagram of a notebook's model layer. At the top, two callers: an Action or Background Controller on the mutate path, and a View State Controller on the read path. Below the first caller, a dashed container labelled NotebookEnvironment, one per notebook, holds four boxes: NoteManager and TagManager in the first row, the Runner and NoteStore in the second. The Action awaits a manager method; both managers enqueue onto the runner. Below the environment, outside it, a PullNotesJob box carrying only its intent, and beside it the app-wide ActivityStore. The runner runs the job; the job's handle writes its run into the ActivityStore, and its finalize merges, saves and announces into the Model box at the bottom. The View State Controller reads the Model directly through a query, bypassing the environment, and an accent-coloured arrow from the Model back up to the View State Controller is labelled notifies.">
<defs>
<marker id="arrPieces" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
<path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
</marker>
<marker id="arrPiecesAccent" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
<path d="M0,0 L10,5 L0,10 z" fill="var(--accent)"/>
</marker>
</defs>
<rect x="35" y="18" width="240" height="52" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="155" y="40" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">Action · Background Controller</text>
<text x="155" y="57" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">mutate path · Chapters 4 and 6</text>
<rect x="440" y="18" width="240" height="52" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="560" y="40" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">View State Controller</text>
<text x="560" y="57" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">read path · Chapter 7.5</text>
<rect x="50" y="104" width="420" height="190" rx="10" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="6 5" opacity="0.8"/>
<text x="458" y="121" text-anchor="end" font-family="var(--font-mono)" font-size="10" opacity="0.75">NotebookEnvironment · one per notebook</text>
<rect x="70" y="134" width="170" height="46" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="155" y="153" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">NoteManager</text>
<text x="155" y="169" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">public async surface</text>
<rect x="280" y="134" width="170" height="46" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="365" y="153" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">TagManager</text>
<text x="365" y="169" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">same runner</text>
<rect x="70" y="214" width="170" height="46" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="155" y="233" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">Runner</text>
<text x="155" y="249" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">orders conflicting jobs</text>
<rect x="280" y="214" width="170" height="46" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="365" y="233" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">NoteStore</text>
<text x="365" y="249" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">the notebook's main-actor store</text>
<text x="175" y="284" font-family="var(--font-mono)" font-size="10" opacity="0.65">init(notebook:) · hands jobs nothing</text>
<rect x="70" y="330" width="170" height="52" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="155" y="351" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">PullNotesJob</text>
<text x="155" y="368" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">intent only · reaches the rest</text>
<rect x="280" y="330" width="170" height="52" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="365" y="351" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">ActivityStore</text>
<text x="365" y="368" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">app-wide · @Observable</text>
<rect x="50" y="428" width="630" height="54" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="365" y="450" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="15">Model</text>
<text x="365" y="468" text-anchor="middle" font-family="var(--font-mono)" font-size="10.5" opacity="0.7">Notebook · Note · NoteStore · NoteStorage · Note+Queries · source of truth, not @Observable</text>
<line x1="155" y1="70" x2="155" y2="132" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrPieces)"/>
<text x="163" y="98" font-family="var(--font-mono)" font-size="10.5">await pull()</text>
<line x1="155" y1="180" x2="155" y2="212" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrPieces)"/>
<text x="147" y="200" text-anchor="end" font-family="var(--font-mono)" font-size="10.5">enqueue(job)</text>
<polyline points="365,180 365,196 190,196 190,212" fill="none" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrPieces)"/>
<line x1="155" y1="260" x2="155" y2="328" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrPieces)"/>
<text x="147" y="314" text-anchor="end" font-family="var(--font-mono)" font-size="10.5">runs it</text>
<line x1="240" y1="356" x2="278" y2="356" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrPieces)"/>
<text x="259" y="348" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5">handle</text>
<line x1="155" y1="382" x2="155" y2="426" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrPieces)"/>
<text x="163" y="408" font-family="var(--font-mono)" font-size="10.5">finalize · merge · save · announce</text>
<line x1="560" y1="70" x2="560" y2="426" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrPieces)"/>
<text x="568" y="238" font-family="var(--font-mono)" font-size="10.5">Note.all(in: notebook)</text>
<text x="568" y="254" font-family="var(--font-mono)" font-size="10.5" opacity="0.7">a query, never the manager</text>
<path d="M680,455 C736,455 736,44 680,44" fill="none" stroke="var(--accent)" stroke-width="1.8" stroke-dasharray="1 6" stroke-linecap="round" marker-end="url(#arrPiecesAccent)"/>
<text x="748" y="249" transform="rotate(-90 748 249)" text-anchor="middle" font-family="var(--font-mono)" font-size="10.5" fill="var(--accent)">notifies</text>
</svg>
<figcaption>Everything a notebook's managers share lives in one environment: the runner that orders their work and the store they write into. Callers on the mutate path reach a manager; the manager hands the runner a job that carries nothing but its intent, and the job reaches the client and storage it needs itself. While it runs, its <code>handle</code> reports the run to the app-wide activity store; when it ends, its <code>finalize</code> writes into the Model and announces the change. Callers on the read path never enter the environment at all — they query the Model directly, and the Model tells them when to look again.</figcaption>
</figure>

Each piece has one job, and one subchapter:

- <strong>The model</strong> — `Note`, the `NoteStore` behind it, the queries in front of it. Plain data that is read through static queries and never written by anyone but the manager's jobs. It signals change with a notification, announced by the model that owns the change, not by being `@Observable`. <a href="/guide/05-1-the-model">Chapter 5.1</a>.
- <strong>The environment</strong> — `NotebookEnvironment`, one per notebook. It owns the runner and the store, builds the managers and keeps them, and hands jobs nothing. It provides and never performs, and nothing outside the model package ever names it: callers see only `NoteManager.shared(for:)`. <a href="/guide/05-2-the-environment">Chapter 5.2</a>.
- <strong>The manager</strong> — `NoteManager`, `TagManager`. The entry point for one group of operations: every public method is plain `async`, and every one is a single line that enqueues a job through the framework's enqueuing protocol and awaits it. It owns nothing but its environment, hands its jobs nothing but intent, and never calls another manager. <a href="/guide/05-3-the-manager">Chapter 5.3</a>.
- <strong>Jobs</strong> — `PullNotesJob`, `RenameNoteJob`. One struct per operation, its intent frozen at submission: the notebook's ID and what the caller asked for, nothing else. It reaches its client, its storage and its store itself, where each hop is visible — `perform` off the main actor, `finalize` on it. The job settles its own result. <a href="/guide/05-4-jobs">Chapter 5.4</a>.
- <strong>The runner</strong> — `SerialTaskRunner`, or `GroupedTaskRunner` once reads should overlap. It closes the gap `@MainActor` leaves open across an `await`: a job's whole lifecycle, handlers included, finishes before a conflicting job starts. <a href="/guide/05-5-runners-and-scheduling">Chapter 5.5</a>.
- <strong>The activity store</strong> — `ActivityStore.shared`, one for the app. A row per run, keyed by the run's ID and written only from a job's main-actor `handle` as the runner delivers the run's start, progress and end — `@Observable` for that reason, read by whichever screens care. <a href="/guide/05-6-progress-and-activities">Chapter 5.6</a>.

## Who calls a manager

Everything that calls into the model layer sits above it, and the callers on the mutate path come in two kinds:

- <strong>An Action, through its action controller</strong>, for a write that has identity: it can fail in a way the user must act on, takes long enough to watch, or is worth tracking. The action controller offers the operation as an `async throws` function, and whoever starts the write goes through that function — a user's gesture, a sheet's flow controller running an operation that lives and dies with the sheet, a background controller on a timer. None of them builds the Action or calls the manager for that write itself. Whether the operation is contained in one window or visible everywhere decides who owns its lifetime, not whether it is an Action. <a href="/guide/06-actions-and-controllers">Chapter 6</a>.
- <strong>A direct call</strong>, for a write without identity: instant, local, nothing the user could act on if it failed — toggling a note's pinned flag, a reusable control storing the one setting it edits through its component controller (<a href="/guide/07-7-component-controllers">Chapter 7.7</a>).

Callers on the read path never call a manager for state; they query the model. And whatever a manager throws is already the domain's own error, mapped once below the manager's surface, which every caller above passes on unchanged — <a href="/guide/05-11-errors">Chapter 5.11</a>.

## One write, end to end

<figure class="diagram">
<svg viewBox="0 0 760 420" role="img" aria-label="Sequence diagram of one pull. Two lanes separated by a dashed actor boundary: the main actor above, the cooperative thread pool below. Step 1, a caller awaits pull(). Step 2, NoteManager enqueues a PullNotesJob carrying the notebook's ID, adding it to the runner before it suspends. Step 3, below the boundary, the runner waits its turn. Step 4, the job's perform builds its own client and fetches. Step 5, back above the boundary, the job's handle receives the run's start and progress in order and writes the run's row in the activity store, which any screen observes. Step 6, finalize merges, saves and announces the change, and the run's end reaches handle after it; step 7, Presentation re-reads the model through a query. A return arrow shows pull() returning to the caller only after the run has ended.">
<defs>
<marker id="arrFlow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
<path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
</marker>
<marker id="arrFlowAccent" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
<path d="M0,0 L10,5 L0,10 z" fill="var(--accent)"/>
</marker>
</defs>
<text x="16" y="120" transform="rotate(-90 16 120)" text-anchor="middle" font-family="var(--font-mono)" font-size="10" opacity="0.65">MAIN ACTOR</text>
<text x="16" y="330" transform="rotate(-90 16 330)" text-anchor="middle" font-family="var(--font-mono)" font-size="10" opacity="0.65">THREAD POOL</text>
<line x1="34" y1="225" x2="750" y2="225" stroke="currentColor" stroke-width="1.2" stroke-dasharray="4 5" opacity="0.6"/>
<text x="40" y="218" font-family="var(--font-mono)" font-size="10" opacity="0.65">the await is the boundary</text>
<rect x="34" y="40" width="120" height="50" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="94" y="61" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">1 · Caller</text>
<text x="94" y="78" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">await pull()</text>
<rect x="180" y="40" width="150" height="50" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="255" y="61" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">2 · NoteManager</text>
<text x="255" y="78" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">enqueue(PullNotesJob)</text>
<rect x="390" y="40" width="160" height="50" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="470" y="61" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">ActivityStore row</text>
<text x="470" y="78" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">any screen observes it</text>
<rect x="580" y="40" width="160" height="50" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="660" y="61" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">7 · Presentation</text>
<text x="660" y="78" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">re-reads Note.all(in:)</text>
<rect x="390" y="140" width="160" height="50" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="470" y="161" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">5 · handle</text>
<text x="470" y="178" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">started · progress · ended</text>
<rect x="580" y="140" width="160" height="50" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="660" y="161" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">6 · finalize</text>
<text x="660" y="178" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">merge · save · announce</text>
<rect x="180" y="280" width="150" height="50" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="255" y="301" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">3 · Runner</text>
<text x="255" y="318" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">waits its turn</text>
<rect x="390" y="280" width="160" height="50" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="470" y="301" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">4 · perform()</text>
<text x="470" y="318" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">builds its client · fetches</text>
<line x1="154" y1="65" x2="178" y2="65" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrFlow)"/>
<line x1="255" y1="90" x2="255" y2="278" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrFlow)"/>
<text x="263" y="118" font-family="var(--font-mono)" font-size="10.5">added before it suspends</text>
<text x="263" y="206" font-family="var(--font-mono)" font-size="10.5">the caller awaits the run</text>
<line x1="330" y1="305" x2="388" y2="305" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrFlow)"/>
<text x="359" y="298" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5">its turn</text>
<line x1="470" y1="280" x2="470" y2="192" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrFlow)"/>
<text x="478" y="240" font-family="var(--font-mono)" font-size="10.5">progress · in order</text>
<line x1="470" y1="140" x2="470" y2="92" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrFlow)"/>
<text x="478" y="120" font-family="var(--font-mono)" font-size="10.5">by run ID</text>
<polyline points="550,305 660,305 660,192" fill="none" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrFlow)"/>
<text x="668" y="250" font-family="var(--font-mono)" font-size="10.5">result</text>
<line x1="580" y1="176" x2="552" y2="176" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrFlow)"/>
<text x="566" y="206" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5">then ended</text>
<line x1="660" y1="140" x2="660" y2="92" stroke="var(--accent)" stroke-width="1.8" stroke-dasharray="1 6" stroke-linecap="round" marker-end="url(#arrFlowAccent)"/>
<text x="652" y="120" text-anchor="end" font-family="var(--font-mono)" font-size="10.5" fill="var(--accent)">notesDidChange</text>
<path d="M740,165 L752,165 L752,22 L94,22 L94,38" fill="none" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrFlow)"/>
<text x="423" y="16" text-anchor="middle" font-family="var(--font-mono)" font-size="10.5">pull() returns only after the run has ended</text>
</svg>
<figcaption>One pull, start to finish. The caller's <code>await</code> is the only thing waiting; the queue underneath is invisible from outside the manager. The job carries the notebook's ID and nothing else, builds its client on the thread pool, and every event of its run — start, progress, end — comes back to the main actor through its <code>handle</code>, keyed by a run ID the runner creates. The store's merge and the announcement happen in <code>finalize</code> — before the runner lets the next conflicting job start, and before the caller's call returns.</figcaption>
</figure>

What happens, step by step, when a caller does `try await NoteManager.shared(for: notebook).pull()`:

1. `shared(for:)` finds the notebook's environment in the registry, or builds it on first use, and returns its manager.
1. `pull` builds a `PullNotesJob` carrying the notebook's ID and hands it to the framework's `enqueue`, which adds it to the runner before its first suspension and then awaits it, forwarding the caller's cancellation to it. The caller's own `await` is the one thing waiting.
1. The runner schedules the job behind whatever else is already queued for this notebook, so a pull and a save on the same notebook never interleave.
1. When the job's turn comes, the runner announces the run — `.started`, with a fresh run ID, delivered to the job's `handle` on the main actor — and then calls `perform` on the cooperative thread pool. `perform` builds its sync client from the app-wide configuration, fetches, and returns its result. It holds nothing but its intent, so it cannot reach the store, an activity or a manager without an explicit `await` that a reviewer would see.
1. Each progress event the worker reported reaches `handle` on the main actor, in order, and lands in the run's row in the activity store, which any screen may be observing.
1. `finalize` runs on the main actor: it merges the notes through `NoteStore.shared(for: notebookID)`, the database's own change tracking merges that save onto the main context, and the job announces the change — only after the save succeeded. Then `.ended` reaches `handle` with the caller's result, and the row settles.
1. Presentation, still on the read path from <a href="/guide/01-getting-started">Chapter 1</a>, re-reads through `Note.all(in:)` without knowing a sync ever happened. The runner releases the job, the next conflicting job may start, and `pull()` returns.

## Choosing a shape

Not every piece of state needs all of that. The notebook's `Note` does, because something outside the app owns it. Most of the other state in a real app is lighter, and <a href="/guide/05-7-model-shapes">Chapter 5.7</a> works each shape through with a liftable example:

<div class="table-wrap">
<table>
<thead><tr><th>Shape</th><th>Example</th><th>Needs</th></tr></thead>
<tbody>
<tr><td><strong>Synced, database-backed</strong></td><td><code>Note</code></td><td>Everything in 5.2–5.6</td></tr>
<tr><td><strong>Persisted, main-thread only</strong></td><td><code>NoteTemplate</code></td><td>A store and a synchronous manager — no job, no runner</td></tr>
<tr><td><strong>File-backed, mixed writers</strong></td><td><code>Suggestion</code></td><td>The environment's runner for its persist and pipeline jobs</td></tr>
<tr><td><strong>In-memory, replaced wholesale</strong></td><td><code>TagIndex</code></td><td>One load job and one apply method</td></tr>
<tr><td><strong>Preference-backed settings</strong></td><td><code>EditorSettings</code></td><td>Nothing — the object is its own manager</td></tr>
<tr><td><strong>In-memory app state</strong></td><td><code>AppState</code></td><td>Nothing — the object is its own manager</td></tr>
</tbody>
</table>
</div>

## The shape of the chapter

The first six subchapters build the heavy shape one object at a time, in the order the diagram above reads. <a href="/guide/05-1-the-model">The Model</a> covers plain data, the store behind it, the queries in front of it, who may write it, mutating methods that never save, which statics a model may carry, value versus reference entities, and the six cases for signalling change. <a href="/guide/05-2-the-environment">The Environment</a> covers the root object that owns a notebook's runner and store, hands its jobs nothing and is seen by no caller, its registry, and how a test builds one of its own. <a href="/guide/05-3-the-manager">The Manager</a> covers the one shape every public method takes, the framework protocol that supplies the plumbing under it, and the rule that managers never call each other. <a href="/guide/05-4-jobs">Jobs</a> covers the job struct, why it stores only its intent and reaches everything else itself, a complete job, and the three things a job can do with its result. <a href="/guide/05-5-runners-and-scheduling">Runners and Scheduling</a> covers the serial runner's API and why it is a struct, the grouped runner, the groups and access a job declares, coalescing a reload that is already queued, and deleting something with work in flight. <a href="/guide/05-6-progress-and-activities">Progress and Activities</a> covers the run events the runner delivers to a job, typed progress and streaming output, the app's activity store, and giving one screen its progress without a callback.

The next three apply all of it. <a href="/guide/05-7-model-shapes">Model Shapes</a> is the catalog above, with code for every row. <a href="/guide/05-8-execution-strategies">Execution Strategies</a> covers what "correct" means when the same operation fires twice — cancel-and-replace, serial, coalesce, gate — each worked through in the notebook app. <a href="/guide/05-9-cancellation">Cancellation</a> covers the caller's task as the one handle, what a cancelled job may leave behind, the three scopes, external processes, and how cancellation meets each strategy.

The last two cover what the earlier ones leave open. <a href="/guide/05-10-core-data-models">Core Data Models</a> names the database, and covers the two database-backed shapes when the database is Core Data: the stack and its two contexts, the entity as the model, queries on the main context, crossing into background work by object ID, where the save goes, the one static that may save, normalisation and validation, and testing on the in-memory stack. <a href="/guide/05-11-errors">Errors</a> covers what a failure looks like on its way out of the layer: one error type per domain, shaped as a struct with a code, mapped once where a library's error becomes the domain's, with texts the user can read and details kept apart, and what each place above shows of it.

## The rules that hold across all eleven

<div class="rule">
<span class="rule-label">The rules</span>

<strong>One funnel.</strong> Every mutation, from every source, goes through the model's one manager. Reads never do — they query the model directly, and the model signals change with a notification after the write lands. A model is tracked directly only when nothing ever touches it off the main actor: settings, through their <code>@UserDefault</code> properties, and app state and the app's activity store, which are <code>@Observable</code>.

<strong>Entered on the main actor, confined off it.</strong> The model layer is always entered on the main actor. A job's stored properties are its intent, <code>Sendable</code> and frozen at submission, and it reaches everything else itself, naming each hop where it happens. Its <code>perform</code> runs off the main actor; its <code>finalize</code> and <code>handle</code> run on it and are the only places a result is applied, published, recorded or reported. Workers never reach back into a manager, an activity or a view.

<strong>One shape at the boundary.</strong> A manager's public methods are plain <code>async</code>, never a returned <code>Task</code>, and reach the runner only through the framework's <code>enqueue</code>. A manager owns nothing but its environment, hands jobs nothing but intent, never calls another manager, and never does anything with a job's result. The environment provides and never performs, and is invisible to every caller of the layer.

<strong>One mapping for errors.</strong> A library's error becomes the domain's error once, in the job's <code>perform</code> or the manager function that called the library, and <code>CancellationError</code> passes through unchanged. A manager throws nothing else, and nothing above it maps again.

</div>

<div class="seealso">
<strong>Ahead in this chapter</strong>
Start with what is being protected: <a href="/guide/05-1-the-model">Chapter 5.1, The Model</a>. What actually calls into a manager — and how a write earns the overhead of a full Action — is <a href="/guide/06-actions-and-controllers">Chapter 6</a>, after this one.
</div>
