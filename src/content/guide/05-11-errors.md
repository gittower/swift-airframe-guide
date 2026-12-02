---
title: "Errors"
description: "A failure leaves the model layer the same way a result does: through the manager, once, in one shape. This subchapter covers how the app's errors are cut into types, the struct-with-a-code shape of one, where a library's error becomes the domain's, the three parts an error carries — a code for code, texts for the user, details for the logs — what each place shows of it, and the answers that look like errors but aren't."
order: 5
subOrder: 11
---

A failure leaves the model layer the same way a result does: through the manager, once, in one shape. This subchapter covers how the app's errors are cut into types, the struct-with-a-code shape of one, where a library's error becomes the domain's, the three parts an error carries — a code for code, texts for the user, details for the logs — what each place shows of it, and the answers that look like errors but aren't.

## One type per domain

Scope an error type by the domain its errors come from — a library, an external system, a subsystem. Not by the operation or the screen that ran into the error, and not one type for the whole app.

<div class="table-wrap">
<table>
<thead><tr><th></th><th>Scope</th><th>What goes wrong</th></tr></thead>
<tbody>
<tr><td>Too fine</td><td>One type per operation or per screen — <code>PullFailure</code>, <code>SignInSheetError</code></td><td>Near-identical types repeat the same cases ("no connection", "other") once per operation. The same failure gets a different code depending on where it surfaced, and every type needs its own mapping, texts and tests.</td></tr>
<tr><td><strong>Right</strong></td><td><strong>One type per domain</strong> — <code>SyncError</code></td><td>A code means the same thing everywhere in the domain. One mapping, one set of texts, one place to test.</td></tr>
<tr><td>Too coarse</td><td>One <code>AppError</code> for everything</td><td>Unrelated domains share one huge <code>switch</code>, codes lose their meaning, and every feature depends on the one type.</td></tr>
</tbody>
</table>
</div>

Apple's frameworks are cut the same way: `URLError` covers the whole URL loading system, whichever API ran the request; `CocoaError` covers Foundation's file and data handling; `DecodingError` covers every decoder.

In the notebook app, every request to the sync server — pulling a notebook, pushing a note, signing in, verifying an account — can fail in the same ways: no connection, a session the server no longer accepts, a notebook that is gone, a conflicting change, too many requests, a server failure. One `SyncError` covers all of them. Exporting a notebook through the external converter is another domain, with its own `ExportError`.

- <strong>Scope by what callers can do about it.</strong> Two operations that fail the same way, and whose callers react the same way, share the code.
- <strong>A code means the same everywhere in its domain.</strong> "No connection" is one code, whether a pull or a sign-in ran into it.
- <strong>Split a domain's type only when its error sets diverge</strong> — callers handle the groups differently, and the codes barely overlap.
- <strong>The type lives next to the manager that maps into it.</strong> `NotebookCore` provides `NoteManager` and `SyncManager`, so `SyncError` is a public type of `NotebookCore`, with its codes and its texts. `SyncClient` in `NotebookSync`, the library below the model from <a href="/guide/01-1-project-layout">Chapter 1.1</a>, provides no manager: it throws its own `SyncClientError` and carries no user-facing texts.
- <strong>A package's texts don't name the app.</strong> A model package can serve more than one app, so its error texts say what happened without the product's name: "The sync server couldn’t be reached.", not "Notebook couldn’t reach the sync server." Only app code names the app.

## The shape: a struct with a code

```swift
// NotebookCore/Sync/SyncError.swift
public struct SyncError: Error {
    public enum Code: Int, Sendable {
        case noConnection = 1
        case unauthorized
        case notebookNotFound
        case conflict
        case rateLimited
        case rejected
        case serverFailure
        case signInAlreadyInProgress
    }

    public let code: Code
    /// The error that was mapped, kept for logs and the activity list. The texts never read it.
    public let underlyingError: (any Error)?
    /// What the server said, verbatim — a detail, never part of the texts.
    public let serverMessage: String?

    /// The one mapping from the sync client's errors. Internal: only NotebookCore maps.
    init(_ error: any Error) {
        underlyingError = error
        serverMessage = (error as? SyncClientError)?.serverMessage
        code = switch error as? SyncClientError {
        case .offline?: .noConnection
        case .httpStatus(401, _)?: .unauthorized
        case .httpStatus(404, _)?: .notebookNotFound
        case .httpStatus(409, _)?: .conflict
        case .httpStatus(422, _)?: .rejected
        case .httpStatus(429, _)?: .rateLimited
        default: .serverFailure
        }
    }

    /// A failure the sync stack finds itself, with no client error behind it — and what previews and tests build.
    public init(_ code: Code) {
        self.code = code
        underlyingError = nil
        serverMessage = nil
    }
}

extension SyncError: CustomNSError {
    public static let errorDomain = "com.example.NotebookCore.SyncError"
    public static let serverMessageKey = "SyncServerMessage"

    public var errorCode: Int { code.rawValue }

    public var errorUserInfo: [String: Any] {
        var userInfo: [String: Any] = [:]
        userInfo[NSUnderlyingErrorKey] = underlyingError
        userInfo[Self.serverMessageKey] = serverMessage
        return userInfo
    }
}
```

The texts — one per code — come further down. Why a struct with a nested `Code`, rather than an enum with an associated value on each case:

- <strong>Codes compare.</strong> Callers switch on `error.code`, and a value that holds the error compares it by domain and code (below).
- <strong>Context is a field, not a payload repeated on every case.</strong> The underlying error, the server's message, the notebook the error is about: each is stored once, not on every case that might need it.
- <strong>Adding a code doesn't change the type's shape</strong>, and `CustomNSError` bridges the code into `NSError` without a hand-kept table.
- <strong>It is the shape Apple uses.</strong> `URLError` and `CocoaError` are structs with a nested `Code`.

A plain enum is fine for a small, closed set that never leaves one module and carries no context — `TemplateError.emptyTitle` from <a href="/guide/05-7-model-shapes">Chapter 5.7</a>. The moment one of its cases can reach the user, it needs texts like any other.

<strong>Keep the underlying error.</strong> Swift has no built-in chain of causes. The mapping keeps the error it mapped as `underlyingError` and bridges it as `NSUnderlyingErrorKey`; the logs and the activity list read it, the texts never do.

<strong>The domain is reverse-DNS, under the app's own prefix</strong>, followed by the module and the type. Pick it once and never rename it: logs and crash reports group by it.

## Where an error is mapped

An error from a library or an external system becomes the domain's error in the model layer — in the job that calls the library, or in the manager function that calls it directly. A manager's public methods throw the domain's error and `CancellationError` for a cancelled run (<a href="/guide/05-3-the-manager">Chapter 5.3</a>). Everything above the manager passes the error on unchanged.

<div class="table-wrap">
<table>
<thead><tr><th>Who calls the library</th><th>Maps its errors in</th></tr></thead>
<tbody>
<tr><td>A job a manager runs — <code>PullNotesJob</code></td><td>The job's <code>perform</code></td></tr>
<tr><td>A manager function, without a job — <code>SyncManager.signIn</code></td><td>The manager's one private funnel</td></tr>
<tr><td>A manager a package provides itself</td><td>That manager, inside the package — the app never maps what it throws</td></tr>
</tbody>
</table>
</div>

A job maps at the call, and lets a cancellation through as it is:

```swift
// NotebookCore/Notes/Jobs/PullNotesJob.swift
nonisolated func perform() async throws -> [Note] {
    do {
        let notes = try await SyncClient(config: .shared).fetchNotes(in: notebookID)
        try Task.checkCancellation()
        return notes
    } catch is CancellationError {
        throw CancellationError()
    } catch {
        throw SyncError(error)
    }
}
```

A manager whose operations call the client directly runs every one of them through a single private funnel, which maps there, so no public method maps on its own:

```swift
// NotebookCore/Sync/SyncManager.swift
/// Every operation that calls the client runs through here. Maps a failure once; a cancellation stays one.
private func mappingErrors<T: Sendable>(_ call: () async throws -> T) async throws -> T {
    do {
        return try await call()
    } catch is CancellationError {
        throw CancellationError()
    } catch {
        throw SyncError(error)
    }
}
```

What holds it together:

- <strong>Once.</strong> When a job maps, its `finalize`, the manager, the Action, the action controller and the flow controller all receive the `SyncError` and pass it on. Because `perform` maps, what `finalize` records after a failure already switches on the domain's codes (<a href="/guide/05-4-jobs">Chapter 5.4</a>).
- <strong>One mapping per error source.</strong> Every job and manager function of the domain maps with the same initializer. An operation whose generic failure should name it passes the operation to that mapping; it doesn't get an error type of its own.
- <strong>A cancellation passes through unmapped.</strong> `CancellationError` stays `CancellationError`, so the run ends as cancelled, not failed — and its activity row says so (<a href="/guide/05-9-cancellation">Chapter 5.9</a>).
- <strong>The original stays attached</strong> as the underlying error, and what the server said stays a detail. The mapping never copies a server's message into the texts.

### Above the mapping

- <strong>Actions and action controllers pass the error on.</strong> They never map. An Action that would have to map has a library below it without a ready manager, and that is fixed in the model layer, not in the Action (<a href="/guide/06-1-actions">Chapter 6.1</a>).
- <strong>A flow controller's value holds the error as it came</strong>, as `failed(any Error)`. Its transitions decide whether a run may begin, and that an answer arriving after a cancel leaves no failure behind; they don't classify the error.
- <strong>The view shows the error's own texts.</strong> A failure alert takes the error and shows its description and recovery suggestion, as `NSAlert(error:)` does.
- <strong>A place that needs other wording or behavior switches on the code</strong> — a sheet's inline message for the codes it knows, a sign-in step offered for `.unauthorized`. It never maps again.

`Error` is not `Equatable`, so a value that holds one compares it by domain and code. Two failures with the same code show the same texts, so the view has nothing to redraw between them:

```swift
// The activity of the sync account sheet's flow controller — Chapter 7.6 builds the sheet
enum Activity: Equatable {
    case connecting
    case failed(any Error)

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
```

## Three parts, three jobs

An error that can reach the user carries three things, and each has one job:

<div class="table-wrap">
<table>
<thead><tr><th>Part</th><th>Job</th><th>Read by</th></tr></thead>
<tbody>
<tr><td><strong>Code</strong> — domain and code</td><td>Says what went wrong, for code to act on.</td><td>Anything that needs a different or briefer text, or behaves differently: a sheet's inline message, a notebook's sync status, a retry.</td></tr>
<tr><td><strong>Standard texts</strong> — description, failure reason, recovery suggestion</td><td>Say it to the user, complete and readable on their own.</td><td>The default error alert, <code>NSAlert(error:)</code>, with no extra work.</td></tr>
<tr><td><strong>Details</strong> — a key of their own</td><td>Hold what isn't fit for the default message: what the server returned, the fields it rejected.</td><td>Places with room and the right audience: the activity list, logs.</td></tr>
</tbody>
</table>
</div>

<strong>The code decides.</strong> Code that reacts to an error switches on its code, never on its `localizedDescription`. A place that needs its own wording words the codes it knows and falls back to the error's description for any other — never to its details.

<strong>The standard texts work on their own.</strong> Conform the type to `LocalizedError` for the texts; bridging to `NSError` then fills the keys an alert reads. Set the description, and the recovery suggestion when there is something to do; set the failure reason only when it says more than the description. Every error the app creates needs real texts — an `NSError` without them falls back to "The operation couldn’t be completed. (Cocoa error 3584.)".

```swift
extension SyncError: LocalizedError {
    public var errorDescription: String? {
        switch code {
        case .noConnection: "The sync server couldn’t be reached."
        case .unauthorized: "The sync server didn’t accept the account’s sign-in."
        case .notebookNotFound: "The notebook no longer exists on the sync server."
        case .conflict: "The notebook changed on the sync server while it was being saved."
        case .rateLimited: "The sync server is receiving too many requests."
        case .rejected: "The sync server didn’t accept the changes that were sent."
        case .serverFailure: "The sync server ran into a problem."
        case .signInAlreadyInProgress: "A sign-in is already in progress."
        }
    }

    public var recoverySuggestion: String? {
        switch code {
        case .noConnection: "Check your internet connection, and then try again."
        case .unauthorized: "Sign in again to continue syncing."
        case .conflict: "Sync the notebook to get the latest changes, and then try again."
        case .rateLimited: "Wait a few minutes, and then try again."
        case .serverFailure: "Try again later."
        case .notebookNotFound, .rejected, .signInAlreadyInProgress: nil
        }
    }
}
```

What the standard keys hold, and what the default alert does with each:

<div class="table-wrap">
<table>
<thead><tr><th>Key — <code>LocalizedError</code> property</th><th>Holds</th><th>In <code>NSAlert(error:)</code></th></tr></thead>
<tbody>
<tr><td><code>NSLocalizedDescriptionKey</code> — <code>errorDescription</code></td><td>What happened, and usually why.</td><td>The alert's title.</td></tr>
<tr><td><code>NSLocalizedFailureReasonErrorKey</code> — <code>failureReason</code></td><td>Why it happened, on its own.</td><td>Not shown.</td></tr>
<tr><td><code>NSLocalizedRecoverySuggestionErrorKey</code> — <code>recoverySuggestion</code></td><td>What the user can do about it.</td><td>The alert's informative text.</td></tr>
<tr><td><code>NSLocalizedRecoveryOptionsErrorKey</code> with <code>NSRecoveryAttempterErrorKey</code> — <code>RecoverableError</code></td><td>Buttons that act on the error, and the object that performs them.</td><td>The alert's buttons.</td></tr>
<tr><td><code>NSHelpAnchorErrorKey</code> — <code>helpAnchor</code></td><td>A help book anchor.</td><td>A Help button.</td></tr>
</tbody>
</table>
</div>

The wording follows Apple's Human Interface Guidelines for alerts and Apple's own errors, which read like this: "The file “Report.pages” couldn’t be opened because you don’t have permission to view it."

- <strong>The description</strong> is a complete sentence in sentence-style capitalization, with a period, at most two lines: what happened, in context, and usually why. Not "Invalid input" or "Sync error", but "The sync server didn’t accept the changes that were sent."
- <strong>The recovery suggestion</strong> is there only when it adds something, as short as possible, in complete sentences: what the user can do next. With nothing to do, leave it empty — the alert then shows the title alone, as many of Apple's own errors do.
- <strong>Names</strong> of notebooks, files and servers go in curly quotes — “Recipes” — with typographic apostrophes throughout.
- <strong>Tone:</strong> direct, neutral, approachable. Don't blame the user, and don't hide how serious the problem is. No "Error 4012 occurred", no status codes, no internal names: a code belongs in the details, not in the text.

<strong>Details go in their own key.</strong> What a server returned — its message, the fields it rejected — is often verbatim, lowercase, technical or long, so it never goes into the texts. `SyncError` keeps it under `serverMessageKey`. The activity list and the logs print it next to the texts and the code. Alerts don't show it by default; whether one offers it behind a button is a decision for that alert, not a property of the error. And crash and error reports never send it: details can contain notebook titles, email addresses or host names. Send the code, and only the context known to be safe.

## Each place shows what it has room for

<div class="table-wrap">
<table>
<thead><tr><th>Place</th><th>Shows</th></tr></thead>
<tbody>
<tr><td>A sheet's inline message</td><td>One brief line, two at most, in the sheet's own words for the codes it knows; the description for any other. Never details, never a recovery paragraph.</td></tr>
<tr><td>An alert</td><td>The description as the title and the recovery suggestion as the text, as <code>NSAlert(error:)</code> shows them.</td></tr>
<tr><td>The activity list, logs</td><td>Everything: description, code, failure reason, recovery suggestion, details, and the underlying error.</td></tr>
</tbody>
</table>
</div>

The sync account sheet words the two failures it expects itself, by code, and falls back to the description for the rest:

```swift
// UI/Screens/SyncAccount/SyncAccountFormView.swift — the inline message under the fields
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
```

The activity list reads the details from their key, and never assumes they are there:

```swift
let serverMessage = (error as NSError).userInfo[SyncError.serverMessageKey] as? String
```

## Not every failure is an error

Swift's own error-handling rationale tells three things apart:

<div class="table-wrap">
<table>
<thead><tr><th>Kind</th><th>Handled with</th></tr></thead>
<tbody>
<tr><td>An expected answer that isn't what the caller hoped for</td><td>A result: an enum outcome, an optional</td></tr>
<tr><td>A recoverable error</td><td><code>throws</code></td></tr>
<tr><td>A programming mistake</td><td>A precondition</td></tr>
</tbody>
</table>
</div>

An answer the server gives on purpose is a result. Joining a shared notebook the user already belongs to is not a failure — the server says so, and the caller wants to open the notebook either way — so `join(invitation:)` returns `.joined` or `.alreadyMember`, and only a request that actually failed throws. Don't throw an expected answer, and don't give it an error code. A cancellation is no error to show either: the activity list marks the run cancelled, and no alert appears.

<strong>Throw untyped by default.</strong> Plain `throws`: code above the mapping receives `any Error`, and a value that shows a failure holds `any Error`. Typed throws — `throws(SyncError)` — is for errors thrown and handled within one module, where the set is closed and the caller handles every case; for generic code that only passes its closure's errors through; and for constrained environments where boxing the error costs something. Everywhere else it freezes an API around an error set that grows, can't say "this calls two domains", and gives callers that only show the error nothing they use.

## Testing

The mapping is tested on the error type, from the client errors it maps, without running a job: `SyncErrorMappingTests` builds `SyncClientError` values and checks the code each one becomes, every status once. One test through `NoteManager` then pins that a failed pull surfaces a `SyncError` at all — the plumbing, not the matrix. What `finalize` records after a failure is tested on the model method it calls, from a `SyncError(.noConnection)` built directly. <a href="/guide/09-5-inside-a-test-class">Chapter 9.5</a> shows the split.

<div class="rule">
<span class="rule-label">The rules</span>

<strong>One type per domain, a struct with a code.</strong> Not per operation, not one for the app. Callers switch on the code, never on the text; a value that holds an error compares it by domain and code.

<strong>Mapped once, in the model layer.</strong> The job's <code>perform</code> or the manager's funnel turns a library's error into the domain's, keeps the original as the underlying error and the server's words as a detail, and lets <code>CancellationError</code> through. A manager throws nothing else, and nothing above it maps again.

<strong>Texts for the user, details for the logs.</strong> Every error that can reach the user has a description that reads as a complete sentence, and a recovery suggestion only when there is something to do. What a server said stays in its own key, out of alerts and out of reports.

</div>

## Red flags

- An error type per operation or per screen whose cases repeat a domain's codes, or one `AppError` with cases from unrelated domains.
- An enum whose cases all carry the same associated value, such as the underlying error on each one.
- Code that switches on an error's `localizedDescription` instead of its code.
- Code above the manager — an Action, an action controller, a flow controller, a view or its value — that maps a library's error, or switches over a library's error type to decide what it shows.
- The same error mapped twice: a job maps it, and the Action maps the result again. Or a job- or Action-specific wrapper type instead of the domain's error.
- A mapping that turns a cancellation into an error, or falls back to the server's message as the text.
- A model package that provides a manager but leaves its error type, or its texts, to the app.
- User-facing texts on the errors of a library that provides no manager.
- An expected answer thrown as an error, or typed throws on an API whose callers only show the error.

<div class="seealso">
<strong>Ahead in this guide</strong>
That completes the Model layer. What actually calls into a manager — and how a write earns the overhead of a full Action that passes these errors on — is <a href="/guide/06-actions-and-controllers">Chapter 6</a>, next. The sheet that holds a failure and shows it inline is <a href="/guide/07-6-flow-controllers">Chapter 7.6</a>.
</div>
