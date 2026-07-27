# D&D 5e Companion — Engineering Showcase

A cross-platform character sheet and reference application for D&D 5th Edition.
The character sheet is a user-arranged grid of independent modules (hit points,
attacks, inventory, spellcasting, conditions, notes, and 20+ others) that the
player places and resizes to match how they actually play. A bundled reference
database of ~10,000 game entities backs in-app lookup, and everything works with
no network connection. It targets players who want one sheet that behaves the
same on a phone at the table and on a desktop at home.

**Status** — Closed beta, not publicly released (`version 1.0.0+1`).
Development began 2026-03-03; most recent commit 2026-07-24.
Two contributors: I authored 391 of 429 non-merge commits (91%), including the
data pipeline, the compendium subsystem, the persistence layer, and the module
grid; a second contributor added 38 commits, principally early character-sheet
submodules and the extraction of the character manager into its own feature.
Developed with [Claude Code](https://claude.com/claude-code) as the primary
authoring tool.
**The source repository is private. It is available for review on request.**

---

## Screenshots

![Main menu](assets/main-menu.png)

![Screen 1](assets/screen1.png)

![Screen 2](assets/screen2.png)

![Screen 3](assets/screen3.png)

![Detail 1](assets/detail1.png)

![Detail 2](assets/detail2.png)

![Detail 3](assets/detail3.png)

---

## Tech stack

Verified against `pubspec.yaml`; nothing is listed here that the project does
not actually depend on.

**Application** — Flutter, Dart SDK `^3.11.0`. Targets scaffolded for Android,
iOS, Windows, macOS and Linux (no web target).

| Concern | Package |
|---|---|
| State management | `flutter_riverpod` 2.6, `riverpod_annotation`, `riverpod_generator` |
| Navigation | `go_router` 14 |
| User data persistence | `drift` 2.18 + `drift_dev` |
| Reference/homebrew data | `sqlite3` 2.9, `sqlite3_flutter_libs` |
| Files, sharing, archives | `file_picker`, `share_plus`, `archive`, `path_provider` |
| Preferences | `shared_preferences` |
| UI | `google_fonts`, `flutter_svg`, `auto_size_text`, `flutter_markdown_plus`, `tutorial_coach_mark` |
| Desktop | `window_manager`, `pasteboard` |
| Platform/diagnostics | `device_info_plus`, `package_info_plus`, `http` |
| Lint | `flutter_lints` 6, `riverpod_lint`, `custom_lint` |

**Data pipeline** — Python 3, standard library only apart from one dependency
used for the acquisition step. No Python framework, no ORM; SQLite is driven
through the stdlib `sqlite3` module.

**CI** — GitHub Actions.

---

## Architecture

The application is a single Flutter package organised by feature. `lib/features/`
holds nine self-contained features — compendium, character manager, character
sheet, spellbook, homebrew, home, settings, tutorial, bug report — each owning
its own models, repositories, providers and widgets. Cross-feature code is
limited to `lib/core/`, `lib/shared/`, the router, and the theme. The intent is
that a feature can be read, tested, or removed without tracing references across
the tree.

The character sheet is the largest feature and has its own internal convention.
`features/character_manager/modules/` contains 28 subsystems, each shipping the
same four files: a model, a Riverpod provider, a Drift table, and a widget. A
module owns its state and its storage and knows nothing about the grid that
hosts it. Adding a module is a mechanical operation rather than a design
exercise, which is why there are 28 of them.

Persistence is split across three SQLite databases with different lifecycles.
The reference compendium ships as a read-only asset, copied out of the bundle on
first run and never written to. User character data lives in a separate
Drift-managed database with 25 generated tables. User-authored homebrew content
lives in a third database that deliberately mirrors the compendium's schema, so
the same models, row parsers and detail renderers work against either without a
branch. Keeping the read-only dataset physically separate means it can be
replaced wholesale on update without migrating user data.

All compendium reads go through a long-lived background isolate that holds one
open SQLite connection for the life of the process. Spawning the isolate and
opening the database is paid once, not per query. The worker supports request
coalescing: a newer request tagged with the same key supersedes an older queued
one, which keeps search-as-you-type from queueing work the UI has already
discarded. Measured warm round-trip in the test suite is ~443 µs per query.

The application performs no network I/O except one call: submitting the in-app
bug report form. There is no account system, no sync, and no server. This is a
deliberate reduction from an earlier plan — see Engineering decisions.

```mermaid
graph TD
    subgraph UI["UI layer — lib/features/"]
        CM["character_manager<br/>28 grid modules"]
        CP["compendium<br/>9-tab browser"]
        HB["homebrew<br/>build / import"]
        SB["spellbook"]
        ST["settings · tutorial · bug_report"]
    end

    subgraph State["State — Riverpod"]
        PR["providers<br/>242 declarations"]
    end

    subgraph Data["Persistence"]
        DR["Drift<br/>character DB<br/>read-write"]
        WK["query isolate<br/>coalescing"]
        CD[("compendium.db<br/>read-only asset")]
        HD[("homebrew.db<br/>read-write<br/>mirrors schema")]
        SP["SharedPreferences<br/>counters · chat"]
    end

    CM --> PR
    CP --> PR
    HB --> PR
    SB --> PR
    ST --> PR
    PR --> DR
    PR --> WK
    PR --> SP
    WK --> CD
    PR --> HD
```

Full detail in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

---

## Engineering decisions

### 1. Riverpod with code generation, over `setState` or an inherited-widget store

**Alternative considered:** plain `StatefulWidget` state lifted to a common
ancestor; BLoC.
**Why this one:** the character sheet has 28 modules that must react to shared
derived values — a condition applied in one module changes the attack bonus
displayed in another, which changes the roll produced by a third. Modelling that
with lifted state means every module's state ends up owned by the grid, which
defeats the module boundary. Riverpod lets a module declare its own provider and
lets consumers depend on derived providers without either side knowing about the
other. Compile-time-checked provider generation catches misuse that runtime
lookup would not.
**Tradeoff accepted:** a code-generation step in the build, and a provider graph
large enough (242 declarations) that reasoning about invalidation cascades takes
real effort. Only 20 providers use the newer annotation syntax; the rest are
hand-declared, so the codebase carries two idioms at once.

### 2. Bundled read-only reference database, separate from the user database

**Alternative considered:** one database containing both reference and user
data; or shipping reference data as JSON assets parsed at startup.
**Why this one:** the reference dataset is ~47 MB and ~10,000 entities. Parsing
that as JSON on every launch is not viable, and putting it in the user's
read-write database means every app update needs a data migration that touches
rows the user owns. As a separate read-only file it can be swapped wholesale on
update, and the read path can assume immutability — no write locks, no
invalidation, no cache coherency problem.
**Tradeoff accepted:** app download size carries the full dataset whether or not
the user opens the compendium, and per-user annotations on reference entities
cannot be stored as columns on those entities. They require a join through the
user database, which is more code than a single-database design.

### 3. A single long-lived query isolate, rather than per-query isolates or main-thread queries

**Alternative considered:** running queries on the main isolate (simplest);
using `compute()` per query; a connection pool with several workers.
**Why this one:** main-thread queries dropped frames during search-as-you-type.
`compute()` per query re-pays isolate spawn and `sqlite3.open` on every
keystroke, which is more expensive than the query itself. One persistent worker
pays that cost once. Because the database is read-only, serialising all reads
through a single connection costs nothing — there is no writer to block on — and
it removes any need for pooling or locking. Request coalescing was added on top
because the real problem in a search box is not query time but the volume of
results being marshalled back for keystrokes the user has already overtaken.
**Tradeoff accepted:** every result crosses an isolate boundary and is copied.
For large result sets that copy dominates the query itself, so the design is
only correct as long as queries stay selective. A pathological unfiltered query
is slower than it would be on the main thread.

### 4. Offline-first with no backend, after scaffolding one

**Alternative considered:** the original plan was a hosted backend providing
auth, a Postgres database, realtime sync and storage. The scaffolding for it was
created early.
**Why this one:** every feature that actually matters at a game table —
consulting a rule, tracking damage, spending a slot — must work in a basement
with no signal. Adding a server meant auth, row-level security, conflict
resolution and an operating cost, all in service of features (cross-device sync,
shared campaigns) that no beta user had yet asked for. Sharing was solved
instead with export/import: characters serialise to a self-describing versioned
JSON envelope, and backups are ZIP archives that can be restored on another
device.
**Tradeoff accepted:** no cross-device sync and no multi-user campaign features,
which are genuinely wanted. Sharing is manual. The codebase still carries inert
scaffolding from the abandoned plan — unused configuration fields and empty
directories — which is technical debt I have not yet removed.

### 5. Homebrew storage mirrors the compendium schema instead of using its own model

**Alternative considered:** a purpose-built schema for user content, with an
adapter layer converting it to the shape the UI expects.
**Why this one:** user-authored content has to render identically to bundled
content — same detail screens, same filters, same search, same pickers when
attaching a spell to a character. If the two use different shapes, every
renderer needs a branch and every branch is a place for them to drift apart.
Mirroring the schema means the row parsers and detail widgets are written once
and the question "is this official or homebrew?" only exists at query time.
**Tradeoff accepted:** the homebrew schema inherits fields that only make sense
for bundled data, and any change to the compendium schema is now a coordinated
change across two databases plus the import format.

### 6. Attribute resolution as an explicit aggregation stack, computed off the main isolate

**Alternative considered:** computing derived values inline in each widget as it
builds.
**Why this one:** a single displayed number — an attack bonus, a saving throw —
is the result of a base value plus contributions from race, class features,
feats, equipment, temporary conditions, and user overrides, several of which can
be conditional. Computing that inline in a widget means the rule for how effects
stack is spread across the UI and is impossible to test. An explicit aggregator
takes the contributing sources and returns a resolved stack, so the stacking
rules live in one testable place and the widget only renders the answer.
**Tradeoff accepted:** the aggregation runs off the main isolate to keep it off
the frame budget, which makes resolved values asynchronous. Widgets must handle
a pending state for numbers that conceptually are always available, and the
isolate hop costs more than the arithmetic for simple characters.

---

## Metrics

Measured on the repository at commit `2d006d4` (2026-07-24). Commands used are
listed so the numbers can be reproduced.

| Metric | Value | Source |
|---|---:|---|
| Dart source files (`lib/`) | 341 | `find lib -name "*.dart"` |
| Dart lines, total | 104,121 | `find lib -name "*.dart" -exec cat {} + \| wc -l` |
| Dart lines, hand-written | ~93,490 | total minus 10,631 generated lines |
| Generated files (`*.g.dart`) | 31 | `find lib -name "*.g.dart"` |
| Test files / tests | 33 / **202 passing** | `flutter test` |
| Test lines | 3,676 | `find test -name "*.dart" -exec cat {} + \| wc -l` |
| Static analysis | **0 issues** | `flutter analyze` |
| Python pipeline lines | 5,473 | `wc -l` over pipeline sources |
| Commits (non-merge) | 429 | `git log --no-merges` |
| Development period | 2026-03-03 → 2026-07-24 | `git log` |
| Character-sheet modules | 28 | `ls features/character_manager/modules` |
| Riverpod provider declarations | 242 | `grep -rn "Provider("` |
| Drift table classes | 25 | `grep -rn "extends Table"` |
| Reference DB: entities | 10,010 | `SELECT count(*) FROM entities` |
| Reference DB: tables/views | 28 | `sqlite_master` |
| Largest entity types | 3,433 monsters · 2,642 items · 936 spells | `GROUP BY type` |
| Relationship rows (largest join tables) | 13,593 monster tags · 8,388 spell-class links | `SELECT count(*)` |
| Warm compendium query, round-trip | ~443 µs | measured in `compendium_query_worker_test.dart` |

---

Deeper documentation: [Architecture](docs/ARCHITECTURE.md) ·
[Data pipeline](docs/DATA-PIPELINE.md)
