---
title: "The View Layer"
description: "Views read from the Model. This chapter covers the read/render side of the architecture: the parts every screen is built from — a view controller, the views it hosts, the state objects between them and the controllers that write that state — how its twelve subchapters divide that up, and the rules that hold across all of them."
order: 7
---

Views read from the Model. This chapter covers the read/render side of the architecture: the parts every screen is built from, and how they fit together. Each part has a subchapter of its own — twelve in all — and this page is the map: one screen drawn with every part in place, which subchapter covers which part, and the rules that hold across all of them.

## A screen's parts

<figure class="diagram">
<svg viewBox="0 0 760 484" role="img" aria-label="Diagram of one screen's parts. At the top, the view controller, which owns everything below it. Below it, a dashed group of state objects, one per writer: a read-only view state model, a read-write model, and a small read-only value. To the right, three controllers, each writing one of them: the view state controller writes the view state model, the component controller writes the read-write model, and the flow controller writes the value. The view controller calls and activates the controllers. On the left, the view reads and binds to the state objects, and sends its intents back up to the view controller through closures, drawn in the accent colour. Below the flow controller sits the action controller, which the flow controller awaits, and below that the Model, which the action controller changes. The view state controller reads the Model through a query, and the Model notifies the view controller when it changes.">
<defs>
<marker id="arrParts" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
<path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
</marker>
<marker id="arrPartsAccent" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
<path d="M0,0 L10,5 L0,10 z" fill="var(--accent)"/>
</marker>
</defs>
<rect x="170" y="18" width="420" height="52" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="380" y="40" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">View controller</text>
<text x="380" y="57" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">owns the rest · observes · coordinates · keeps no task · 7.3</text>
<rect x="262" y="108" width="236" height="202" rx="10" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="6 5" opacity="0.8"/>
<text x="380" y="126" text-anchor="middle" font-family="var(--font-mono)" font-size="10" opacity="0.75">state objects · one per writer · 7.4</text>
<rect x="280" y="138" width="200" height="46" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="380" y="157" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">View state model</text>
<text x="380" y="173" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">@Observable · read-only</text>
<rect x="280" y="196" width="200" height="46" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="380" y="215" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">Read-write model</text>
<text x="380" y="231" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">@Observable · the user edits it</text>
<rect x="280" y="254" width="200" height="46" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="380" y="273" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">Value</text>
<text x="380" y="289" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">@Tracked · small · read-only</text>
<rect x="556" y="138" width="170" height="46" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="641" y="157" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">View state controller</text>
<text x="641" y="173" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">loads · 7.5</text>
<rect x="556" y="196" width="170" height="46" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="641" y="215" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">Component controller</text>
<text x="641" y="231" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">fills and stores · 7.7</text>
<rect x="556" y="254" width="170" height="46" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="641" y="273" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">Flow controller</text>
<text x="641" y="289" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">runs one flow · 7.6</text>
<rect x="50" y="176" width="164" height="60" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="132" y="200" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">View</text>
<text x="132" y="217" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">renders · 7.1 · 7.2</text>
<rect x="556" y="340" width="170" height="46" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="641" y="359" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">Action controller</text>
<text x="641" y="375" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">Chapter 6</text>
<rect x="50" y="420" width="676" height="46" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="388" y="439" text-anchor="middle" font-family="var(--font-display)" font-weight="700" font-size="13">Model</text>
<text x="388" y="455" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5" opacity="0.7">application state · Chapter 5</text>
<line x1="380" y1="70" x2="380" y2="106" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrParts)"/>
<text x="388" y="92" font-family="var(--font-mono)" font-size="10.5">owns</text>
<polyline points="590,44 641,44 641,136" fill="none" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrParts)"/>
<text x="649" y="100" font-family="var(--font-mono)" font-size="10.5">calls · activates</text>
<line x1="556" y1="161" x2="482" y2="161" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrParts)"/>
<line x1="556" y1="219" x2="482" y2="219" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrParts)"/>
<line x1="556" y1="277" x2="482" y2="277" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrParts)"/>
<text x="519" y="154" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5">writes</text>
<text x="519" y="212" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5">writes</text>
<text x="519" y="270" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5">writes</text>
<line x1="260" y1="206" x2="216" y2="206" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrParts)"/>
<text x="238" y="198" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5">reads</text>
<text x="238" y="224" text-anchor="middle" font-family="var(--font-mono)" font-size="9.5">binds</text>
<line x1="190" y1="174" x2="190" y2="72" stroke="var(--accent)" stroke-width="1.8" stroke-dasharray="1 6" stroke-linecap="round" marker-end="url(#arrPartsAccent)"/>
<text x="182" y="118" text-anchor="end" font-family="var(--font-mono)" font-size="10.5" fill="var(--accent)">intents</text>
<text x="182" y="134" text-anchor="end" font-family="var(--font-mono)" font-size="9.5" fill="var(--accent)">closures</text>
<line x1="641" y1="300" x2="641" y2="338" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrParts)"/>
<text x="649" y="324" font-family="var(--font-mono)" font-size="10.5">await</text>
<line x1="641" y1="386" x2="641" y2="418" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrParts)"/>
<text x="637" y="406" text-anchor="end" font-family="var(--font-mono)" font-size="10.5">runs the Action</text>
<polyline points="728,443 742,443 742,161 728,161" fill="none" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrParts)"/>
<text x="752" y="300" transform="rotate(-90 752 300)" text-anchor="middle" font-family="var(--font-mono)" font-size="10.5">query</text>
<polyline points="48,443 30,443 30,44 168,44" fill="none" stroke="currentColor" stroke-width="1.5" stroke-dasharray="4 4" marker-end="url(#arrParts)"/>
<text x="22" y="300" transform="rotate(-90 22 300)" text-anchor="middle" font-family="var(--font-mono)" font-size="10.5">notifies</text>
</svg>
<figcaption>One screen with every part in place. The view controller owns the view, the state objects and the controllers that write them; each state object has exactly one writer. The view reads state and sends intents back up through closures. A change to the model goes down through an action controller, and the model's notification comes back to the view controller, which reloads whatever depends on it. (A component controller is the one exception: it watches its stored value itself.)</figcaption>
</figure>

Not every screen has every part. A screen that shows a few values derived from the model has only a view controller, a view and one `@Tracked` value; a settings section that binds straight to a settings object has no controller at all. What the picture fixes is where each part sits when a screen does need it, and which way information moves between them.

## How the subchapters fit together

<strong>The view.</strong> <a href="/guide/07-1-views">Chapter 7.1, Views</a> covers what a view is: state and closures in, intents out, and how views compose and are named. <a href="/guide/07-2-hosting-swiftui">Chapter 7.2, Hosting SwiftUI</a> covers a SwiftUI view inside AppKit: the three ways state reaches it, and the one way it silently goes stale.

<strong>The view controller.</strong> <a href="/guide/07-3-view-controllers">Chapter 7.3, View Controllers</a> covers the object that assembles a screen and coordinates it — its four jobs, and when a piece of UI earns a view controller of its own.

<strong>State and the controllers that write it.</strong> <a href="/guide/07-4-view-state">Chapter 7.4, View State</a> is the entry point for structuring a screen: one state object per writer, which kind each one is, and which shape fits which screen. Each kind of controller then has its own subchapter: the loader and its `@Observable` model in <a href="/guide/07-5-view-state-controllers">Chapter 7.5, View State Controllers</a>; a flow the user started, with progress and cancel, in <a href="/guide/07-6-flow-controllers">Chapter 7.6, Flow Controllers</a>; a reusable control and the behavior around it in <a href="/guide/07-7-component-controllers">Chapter 7.7, Component Controllers</a>.

<strong>Observation.</strong> <a href="/guide/07-8-state-observing">Chapter 7.8, State Observing</a> covers the activation lifecycle behind `observeState()` — subscribe, seed and track in one method. <a href="/guide/07-9-choosing-an-observation-tool">Chapter 7.9, Choosing an Observation Tool</a> covers which of `@StateObserving`, `@Tracked` and `@Observable` a type needs.

<strong>Putting it together.</strong> <a href="/guide/07-10-menus">Chapter 7.10, Menus</a> treats a menu as a view component wired to Actions. <a href="/guide/07-11-settings-window">Chapter 7.11, The Settings Window</a> builds the first complete window most apps add after the main one. <a href="/guide/07-12-screen-examples">Chapter 7.12, Screen Examples</a> builds whole screens that combine the parts above.

Read 7.1 to 7.4 in order. After that, read the controller subchapters as a screen calls for them, and keep 7.8 at hand: every view controller in this chapter uses it.

## The rules that hold across all twelve

<div class="rule">
<span class="rule-label">The rule</span>

Rendering is always a pure function of current state. Nothing outside a tracked updater calls it directly — an external event only ever updates the state that updater reads, and `observations.track` re-runs it because the state changed, not because something told it to. A menu's items follow the same discipline: they read whatever state the owning controller pushed into them, and never reach past it to decide anything themselves.

</div>

<div class="rule">
<span class="rule-label">The rule</span>

A view receives exactly two things: state and closures for its intents. State is a model it reads by reference, a value the view controller sets on it, or an object the user edits through bindings. Never the controller that writes that state, never a manager, never an Action. A view emits an intent and reacts to state — it never handles the action itself, and it never reports an edit through a closure. That is what lets a preview or a test construct the state directly, including one the app only reaches mid-operation, without a controller in sight. It is the first thing to check on any view, and the most important. <a href="/guide/07-1-views">Chapter 7.1</a> covers the contract in full, with its two exceptions.

</div>

<div class="rule">
<span class="rule-label">The rule</span>

Whoever runs work keeps its task and offers the cancel: a loader for its reload, a flow controller for its flow. A view controller keeps no task — it starts a flow in a task it forgets and stops it through the flow controller's `cancel()`.

</div>

<div class="rule">
<span class="rule-label">The rule</span>

A change to the model goes through its action controller. A flow that changes the model runs through its action controller's `async` function; no controller in this layer builds an Action or calls a manager to change something. <a href="/guide/06-2-action-controllers">Chapter 6.2</a> covers the action controller's side.

</div>
