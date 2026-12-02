---
title: "The Controller Layer"
description: "Controller is one of this guide's most overloaded words — action controllers, background controllers, view state controllers, flow controllers, component controllers, view controllers. This chapter names the paradigm they all share — an object that bridges two layers and coordinates work across that boundary, knowing who and when, never how — and maps every role a type can have, with the four rules that hold across them."
order: 3
---

Controller is one of this guide's most overloaded words — action controllers, background controllers, view state controllers, flow controllers, component controllers, view controllers. This chapter names the paradigm they all share — an object that bridges two layers and coordinates work across that boundary, knowing who and when, never how — and maps every role a type can have, with the four rules that hold across them.

## One paradigm, many boundaries

The word <em>controller</em> shows up at almost every layer boundary in this guide, and that's not six unrelated ideas that happen to share a name — it's one recurring paradigm. There is no single controller layer to point at; there are multiple controller kinds, each sitting at a different seam between two other layers.

## Who and when, never how

A controller's job description has the same shape everywhere it appears: when something happens on one side of a boundary, coordinate the right response on the other side. It knows <em>who</em> should act and <em>when</em> they should act — never <em>how</em> the work itself gets done. The how lives elsewhere: a manager computes and persists domain results, an Action performs the operation, a view renders. A controller holds little state of its own and no domain logic — it's a thin, high-level object that knows both sides of its boundary well enough to connect them, and nothing else. It coordinates; it doesn't compute domain results, and it doesn't render.

## The roles

Every type that coordinates, or that a view shows, has one of these roles. The sentence under "Its job" is the test: a class that does more than its sentence holds a second role, and the second role belongs in another type.

<div class="table-wrap">
<table>
<thead><tr><th>Role</th><th>Its job</th><th>It calls</th><th>Tested</th><th>Covered in</th></tr></thead>
<tbody>
<tr><td><strong>View controller</strong></td><td>Owns its views; passes state in and takes intents out. Part of the View layer.</td><td>View state controllers, flow controllers, action controllers; it activates its component controllers</td><td>No</td><td><a href="/guide/07-3-view-controllers">7.3</a></td></tr>
<tr><td><strong>View state model</strong></td><td>What a view shows or lets the user edit. Read-only: one writer, and the view can't change it. Read-write: the user edits it, and it carries its own rules — is it complete, is it valid, what does it produce.</td><td>Nothing</td><td>Yes, its rules</td><td><a href="/guide/07-4-view-state">7.4</a></td></tr>
<tr><td><strong>View state controller</strong></td><td>Shapes view state models from the model layer when that takes work: loading, aggregating, reloading on a change. Usually called a loader.</td><td>The model, reading only</td><td>Yes</td><td><a href="/guide/07-5-view-state-controllers">7.5</a></td></tr>
<tr><td><strong>Flow controller</strong></td><td>Runs one higher-level flow for its view controller: the steps, the state the view shows, the cancel and the outcome.</td><td>Whatever the flow needs: an action controller, a manager's answer, a helper</td><td>No</td><td><a href="/guide/07-6-flow-controllers">7.6</a></td></tr>
<tr><td><strong>Component controller</strong></td><td>Owns one reusable view component: the behavior around an AppKit control, or the read-write model of a control that edits one stored value — filling it from the store and storing what the user changes.</td><td>The store it mirrors, such as a settings object</td><td>No</td><td><a href="/guide/07-7-component-controllers">7.7</a></td></tr>
<tr><td><strong>Action controller</strong></td><td>The entry point to its domain's operations and windows.</td><td>Actions, managers, windows, dialogs</td><td>No</td><td><a href="/guide/06-2-action-controllers">6.2</a></td></tr>
<tr><td><strong>Background controller</strong></td><td>Waits for a timer or an event and makes one call when it comes.</td><td>An action controller or a model function</td><td>No</td><td><a href="/guide/04-background-controllers">4</a></td></tr>
<tr><td><strong>Action</strong></td><td>One operation with a lifecycle.</td><td>Managers</td><td>Yes</td><td><a href="/guide/06-1-actions">6.1</a></td></tr>
<tr><td><strong>Manager, model function</strong></td><td>The domain's work and state.</td><td>Packages</td><td>Yes</td><td><a href="/guide/05-3-the-manager">5.3</a></td></tr>
</tbody>
</table>
</div>

A menu controller is a component controller whose component is a menu — <a href="/guide/07-10-menus">Chapter 7.10</a>. A flow controller whose flow is an action controller's `async` function is called an <strong>action flow controller</strong>; the name is for the common case, and the rules are the same for every flow controller.

Four rules hold across the roles:

<div class="rule">
<span class="rule-label">The rules</span>

1. <strong>A controller that is not tested contains no logic.</strong> It knows when, never how. A decision is a transition on the value it writes, or a function in the model or in an Action, where it is tested.
1. <strong>An operation that changes the model goes through its action controller</strong>, whoever starts it: a gesture, a view's flow controller, or a background controller. What counts as an operation, as opposed to a write small enough to call the manager directly, is the test in <a href="/guide/06-1-actions">Chapter 6.1</a>.
1. <strong>Whoever runs work keeps its task and offers the cancel:</strong> a view state controller for its reload, a flow controller for its flow, a background controller for its round. A view controller keeps no task.
1. <strong>An action controller offers every operation as an `async throws` function.</strong> A cancelled run throws `CancellationError`.

</div>

Two things follow for naming and placing a type. <strong>A role word in a name must be true</strong>: no name is fixed for a role, but a `…FlowController` is a flow controller and an `…ActionController` is an action controller. And <strong>a type that does the work itself is not a controller</strong>. One run of work that returns a result is an operation — an action controller's function when it touches the platform, such as opening the browser and waiting for its redirect, and otherwise a model function or an Action.

Everything beyond these rules is a judgment that depends on the scenario, and each role's chapter shows the real scenarios. The worked screens in <a href="/guide/07-12-screen-examples">Chapter 7.12</a> put several roles on one window at a time.

## Controllers aren't the MVC Controller

One nuance is worth being precise about, because the word invites a mix-up: in MVC terms, a view controller belongs to the <strong>View</strong> layer — it controls a slice of the view hierarchy, the way any container manages its children. It is not the MVC "Controller." The "Controller" in its name describes the bridging role this chapter is about, not membership in an MVC layer — which is exactly why the word shows up on both sides of the Foundation/AppKit boundary from <a href="/guide/01-getting-started">Chapter 1</a>: a view state controller and the view state model it writes are Foundation-only, below that line; an action controller, a background controller, a flow controller — which may call an action controller — a component controller and a view controller all sit above it. They're sorted by what they bridge, not by sharing a name.

## The litmus test

Four short tests separate a controller from its neighbors:

<div class="rule">
<span class="rule-label">The test</span>

If the job description is "when X happens, get Y to do Z," it's a controller. If it owns and computes domain state, it's a manager. If it renders, it's a view. And if it does one run of work itself and hands back the result, it's an operation, whatever its name says.

</div>

Hold that test in mind through the chapters ahead — every "controller" this guide introduces from here on is an instance of the same shape, wired to a different boundary. The first concrete kind, the background controller, is next.
