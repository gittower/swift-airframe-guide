# Agent Instructions

This repo is managed mainly by AI agents. Read this file first.

## What this is

The guide site for **Swift Airframe** — a layered architecture for native macOS apps (AppKit as the skeleton, SwiftUI hosted inside it as a rendering layer). It's an Astro static site: numbered chapters as markdown in a content collection, rendered through a dynamic route. See `README.md` for the technical structure, dev commands, and the GitHub Pages hosting setup.

This repo is **standalone** — it has no MCP server, no database, and no content-routing rules of its own. It's a derived artifact: a generic, publishable version of architecture patterns that actually live, in their real (Tower-specific) form, in a different repo's knowledge base.

## Where to derive information from by default

The **`tower-kb`** MCP server — normally available in the same Claude session, connected to a Supabase-backed knowledge base — is the source of truth for everything this guide documents. Two domains matter here:

- **`tower-mac-dev`** — the primary source. Tower's actual internal engineering docs on macOS app architecture: MVC layering, the model layer's manager pattern, Actions and Activities, the serial task runner and concurrency primitives, AppKit/SwiftUI integration, menus, view state management, testing conventions. Every chapter in this guide originated as a genericized, de-Tower-ified version of specific documents in this domain.
- **`apple-dev`** — platform-level Apple/AppKit/SwiftUI/Foundation reference (WWDC session summaries, Cocoa API notes) that isn't Tower-specific to begin with. Reach for this when a claim is about the platform itself rather than Tower's architecture choices — e.g. Observation framework mechanics, `NSHostingController` lifecycle quirks, actor reentrancy.

Before writing new content or extending a chapter, use `search_knowledge` / `get_document` / `list_knowledge` against these domains rather than reconstructing a pattern from general Swift knowledge alone — the KB documents usually already state the pattern precisely, with the reasoning and the edge cases worked out.

If `tower-kb`'s MCP tools aren't connected in the current session, say so rather than inventing architectural claims that sound plausible but aren't grounded in the source docs.

## The genericization rule

This is the easiest thing to get wrong when extending the guide, so it's worth stating explicitly:

- **Nothing in this guide may be Tower-specific.** No `TowerCore`, `GTGitRepository`, `FNGit`, or any other real Tower class, type, or product name. No git/repository-flavored examples — that's what Tower's real docs use, and porting an example over without translating it is the most common way Tower-specificity leaks in.
- **The running example across all chapters is a fictional notebook/note-taking app** — `Notebook`, `Note`, `NoteManager`, `SyncManager`/`SyncStore`/`SyncConfig`, `NotebookNavigationState`, and so on. Stay consistent with it. Introducing a second example domain partway through fragments the guide and makes chapters harder to read side by side.
- **When pulling a new pattern from `tower-mac-dev` to extend or add a chapter, translate it:** Tower's real class names become generic equivalents; Tower's git/repository domain concepts become the notebook/note domain; anything that's a Tower *product* concern rather than a general native-app-*framework* concern gets left out. (This is why the original ten-chapter table of contents dropped things like the Text Plugin System, the What's New feature, licensing, and Tower's release/versioning process — real and documented in `tower-mac-dev`, but specific to Tower rather than to the architecture pattern itself.)
- If unsure whether a pattern generalizes or is too Tower-specific to include, that's a judgment call worth surfacing to the user rather than guessing silently either way.

## Editorial direction and structure

Decisions made with Alex (2026-09) that govern how the guide grows:

- **The goal is showing readers how they would build their app.** Content centers on worked examples in the notebook domain, not abstract pattern description. When a chapter deepens, that should mean the running example gets more real — a concrete, liftable piece (a tag filter button, a sync badge, a background controller) — not more prose about the pattern.
- **A cookbook/recipes section is planned** as a second content collection: problem-shaped entries ("Observing state that never notifies") entered sideways via search or cross-link, no reading order. Recipes apply concepts; they link back into chapters for every concept they use and never re-explain them. Prefer "Cookbook"/"Recipes" over "Best Practices" as the name — the chapters *are* the best practices.
- **The chapter-vs-cookbook boundary is likelihood, not difficulty.** A chapter covers its pattern plus every question a first implementation predictably raises (Chapter 7.8's seeding and `didSet` re-arm edge cases are the template — readers hit those immediately, so they stay in-chapter). The cookbook takes situational material most apps never hit (shared-toolbar-family dynamics, Objective-C owners of Swift protocol-extension APIs, no-change-signal observation).
- **Subchapters are a third tier, between a chapter and the cookbook.** A subchapter (`NN-M-slug.md`, e.g. `06-1-actions.md`) holds material that still passes the likelihood rule — readers hit it on a first implementation — but is too big to live inline in its parent chapter without burying the parent's own throughline. The parent chapter becomes a short overview of how its subchapters relate, plus the rules that hold across all of them; each subchapter stands on its own with a sentence or two of framing. The cookbook still takes the situational material that fails the likelihood rule regardless of size. Subchapters insert under an existing chapter number without renumbering the spine — see the numbering rule below.
- **The model is the Rails guides: one page, one topic, explained by example** (decided with Alex 2026-12-02). The guide should read as an easy-to-follow explanation of the architecture, the way the official Rails guides explain Rails. Three rules follow from that:
  - **One topic per page.** A page explains one concept a reader can name — "the flow controller", not "view state". When a page covers several concepts that each have their own job, rules and example (e.g. the view state controller, the flow controller and the component controller), each gets its own subchapter, and the parent page keeps only how they relate. A page that needs a table of contents to be navigable is usually several pages. Splitting a page into subchapters is the expected response, not a last resort; renumbering subchapters *within* a chapter is fine when done in one commit with a stale-link grep (the spine numbering rule below is about top-level chapters).
  - **Every concept gets an example.** Each page shows the concept in the notebook domain — real, liftable Swift — before or right alongside the rules. A rule with no example nearby is a gap to fill, not a style choice.
  - **Diagrams where they help understanding.** When a concept is about structure or flow — who owns what, who calls whom, what happens in which order, which layer something sits in — draw it. Diagrams are inline SVG in `<figure class="diagram">` with a `<figcaption>`, drawn with `currentColor` and `var(--accent)` for the one thing the reader should follow, `var(--font-display)`/`var(--font-mono)` for text, and a full `aria-label` describing the picture (see the existing diagrams in Chapters 1 and 5). Don't add a diagram that only restates a sentence. **Every diagram must work in both light and dark mode**, because the site follows the reader's system appearance. Color comes only from `currentColor` and the theme variables in `src/styles/global.css` (`var(--accent)`, `var(--ink-soft)`, …) — never a hex value, `black`, `white` or any other fixed color, and never a filled background that assumes one mode. Leave `<text>` without a `fill` (the global CSS gives it `currentColor`) unless it is meant to be the accent. A raster image or an SVG that can't follow the theme needs a light and a dark variant, served through `<picture>` with a `prefers-color-scheme` source; if both can't be provided, draw it as inline SVG instead.
- **Keep the single numbered chapter spine and avoid renumbering.** Inserting a chapter renames every later file and touches hardcoded `/guide/NN-slug` cross-links across many chapters — do it deliberately, in one commit, with a grep for stale links. Introduce a frontmatter-based "parts" grouping only if the spine grows past ~13–14 chapters; depth growth should flow into recipes instead of new chapters where the likelihood rule allows, or into a subchapter where it doesn't.
- **When a source KB doc changes, propagate to its chapter** (and vice versa — corrections agreed in conversation may need to land in the KB first, then flow here genericized). The two drift otherwise. Detecting that drift is mechanical — see **KB sync tracking** below.

## KB sync tracking

`kb-sync/` makes "did the KB change since the guide last synced?" a diff instead of a guess:

- **`kb-sync/manifest.json`** (committed) — one entry per `tower-mac-dev` document under `documents`: `updated_at` as of the last sync, a `sha256` of the raw doc content at that time, and `chapters` (which guide chapters the doc feeds; `scope` marks docs that are `out-of-scope` for the guide, `cookbook-candidate` for the planned recipes section, or `unmapped` when undecided). An entry may carry `pendingChapterUpdate: true`, meaning the KB change was snapshotted but the chapter edit hasn't landed yet. The three cross-platform testing docs from `tower-engineering` (`testing-philosophy`, `which-tests-to-write`, `test-design-principles`) feed Chapter 9 too and are tracked with the same entry shape under `otherDomains.tower-engineering.documents`; the rest of `tower-engineering` is process, not architecture, and stays untracked.
- **`kb-sync/snapshots/<domain>/<slug>.md`** (gitignored, local-only) — the raw `get_document` output, saved verbatim. **Never commit these: the repo is public and the snapshots are Tower's internal docs.** They exist only so a changed doc can be content-diffed against its last-synced version.

**Checking for updates** (the "did tower-kb change?" task):

1. `list_knowledge` on `tower-mac-dev` (and on `tower-engineering` for the three tracked testing docs); compare each doc's `updated_at` against the manifest. Newer timestamp (or a `tower-mac-dev` slug missing from the manifest) = drifted.
2. For each drifted doc: `get_document`, write the raw output to the snapshot path, and `git diff --no-index` old vs. new (keep the old snapshot around until diffed). On a machine without local snapshots the diff is unavailable — fall back to reading the whole doc against its mapped chapters.
3. The manifest's `chapters` field says which chapter(s) to propagate into; apply the genericization rule as always.
4. After the chapter edits land, update the doc's manifest entry (`updated_at`, `sha256` via `shasum -a 256`, clear `pendingChapterUpdate`) and commit the manifest alongside or after the chapter commits. Snapshot files are refreshed in place and stay untracked.

### Formatting gotcha

Markdown is **not** processed inside raw HTML blocks. The hand-written `<div class="table-wrap"><table>` tables (and any other raw HTML) must use `<code>`, `<strong>`, `<em>` — backticks inside them render literally. Backticks are fine everywhere else.

## Hosting

Deployed to GitHub Pages under `gittower/swift-airframe-guide`, served from a subpath (`base: '/swift-airframe-guide/'` in `astro.config.mjs`). See `README.md` → **Hosting** before touching any internal link or the Astro config — the subpath has real, non-obvious consequences (a rehype plugin rewrites links inside markdown content at build time; see `src/utils/rehype-base-links.mjs`) that are easy to silently break.
