---
title: "Actions and Controllers"
description: "Not every write deserves ceremony. This chapter introduces the coordination layer that sits between a user's gesture and the Model layer's write funnel — the Action and the Action Controller — and lays out how the two relate before three subchapters go deeper on each."
order: 6
---

Not every write deserves ceremony. This chapter introduces the coordination layer that sits between a user's gesture and the Model layer's write funnel — the Action and the Action Controller — and lays out how the two relate before three subchapters go deeper on each.

## The shape of the layer

An Action represents one live user operation — it's `@Observable`, carries its own lifecycle (`title`, `status`, progress, the `error` it failed with), and is run by the `ActionManager`, which owns its task and is where it gets cancelled. <a href="/guide/06-1-actions">Actions</a> covers the type itself, when a gesture earns one instead of a plain manager call, the line between an Action and the manager function it calls into, and the two ways a view shows an Action while it runs.

An Action Controller is the entry point to its domain's operations and windows. Every operation it offers exists as an `async throws` function that takes ready input, returns when the operation has ended and throws its failure; the entries a menu item or a button calls — one that fires the operation off, one that asks the user first — are built on top of it. <a href="/guide/06-2-action-controllers">Action Controllers</a> covers the four kinds of functions it offers and the window that shows an Action while it runs.

Three callers reach that `async` function, and the choice between them is about who owns the operation's lifetime, not about whether it is an Action. A gesture reaches it through an entry. A view whose operation lives and dies with it — a form's submit with progress and cancel — reaches it through a flow controller, <a href="/guide/07-6-flow-controllers">Chapter 7.6</a>. A background controller reaches it when its timer fires and the work is an operation — <a href="/guide/04-background-controllers">Chapter 4</a>. None of them builds or dispatches the Action itself.

Before an Action is allowed to run, something has to answer a separate question: can it run right now, given the current state? <a href="/guide/06-3-action-validation">Action Validation</a> covers the two-layer validator system that answers that, and wires the answer into menus, toolbars, and the responder chain without ever asking a view to decide.

## The rule that holds across all three

<div class="rule">
<span class="rule-label">The rule</span>

Everything below an Action Controller's dispatch point is Foundation-only, per the boundary in <a href="/guide/01-getting-started">Chapter 1</a>. An operation that changes the model goes through its Action Controller, whoever starts it. An Action never bypasses its manager to read or write state directly, and an error passes up through Actions and Action Controllers unchanged — it was mapped once, in the Model layer, per <a href="/guide/05-11-errors">Chapter 5.11</a>. The coordination layer only ever <em>decides</em> and <em>dispatches</em> — the Model layer is still the only place a write actually happens.

</div>
