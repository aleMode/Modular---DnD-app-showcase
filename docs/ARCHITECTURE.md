# Architecture

Detail behind the summary in the [main README](../README.md). Everything here
describes code that exists; nothing planned is described as built.

---

## 1. Module structure

The application is one Flutter package. The top level of `lib/` separates
feature code from the small amount of code that is genuinely shared:

```
lib/
  main_dev.dart · main_staging.dart · main_prod.dart   three build flavors
  app.dart · bootstrap.dart                            composition root
  config/                                              flavor configuration
  router/                                              central go_router config
  core/ · shared/                                      cross-feature primitives
  database/                                            Drift user database
  features/
    character_manager/     the module grid + 28 sheet modules
    character_sheet/       derived character-level state
    compendium/            9-tab reference browser
    homebrew/              user-authored content: build, import, export
    spellbook/             standalone spell lists
    home/ settings/ tutorial/ bug_report/
```

A feature owns its models, repositories, providers, screens and widgets. The
rule is that a feature directory should be readable on its own; anything two
features both need moves to `shared/` rather than being imported across the
boundary. This is a convention enforced in review — see the limitations section
of the README for why that is weaker than it should be.

### How a character-sheet module is organised

`features/character_manager/modules/` contains 28 subsystems: `hp_tracker`,
`attacks`, `attributes`, `inventory`, `equipment`, `spellcasting`, `spellbook`,
`conditions`, `skills`, `stats`, `counters`, `dice_roller`, `combat`,
`combat_log`, `money`, `notes`, `quests`, `progress`, `feats_abilities`,
`resistances_vulnerabilities`, `wild_shape`, `companion`, `calculator`, `chat`,
`character_info`, `character_sheet`, `image_module`, and a tutorial dispatcher.

Each ships the same four files:

| File | Responsibility |
|---|---|
| `<name>_model.dart` | Immutable state shape, JSON serialisation |
| `<name>_table.dart` | Drift table definition for its persisted rows |
| `<name>_provider.dart` | Riverpod notifier: loads, mutates, persists |
| `<name>_widget.dart` | The tile rendered inside the grid |

A module does not know what hosts it. The grid places tiles and passes an
instance id; the module reads and writes its own rows keyed by
`(characterId, instanceId)`. That is what makes multiple instances of the same
module on one sheet possible — two separate inventories with independent
contents, several spellbook tiles with different tab configurations.

The grid itself persists layout per orientation. `CharacterGridLayouts` is keyed
by `(characterId, orientation)`, so portrait and landscape are independently
arranged rather than one being a reflow of the other. Layout JSON is parsed off
the main isolate via `compute()` because deserialising a full layout was
measurably janky on load.

---

## 2. State management

Riverpod, in two idioms: 242 hand-declared provider instances and 20 using the
`@riverpod` annotation with generated code. Feature providers live next to the
feature (`compendium_providers.dart`, `<module>_provider.dart`).

The pattern that matters is derived state. A number displayed on the sheet is
rarely stored — it is resolved from contributing sources at read time. The
attribute system makes this explicit: an aggregator takes base values plus
contributions from race, class, feats, equipment, conditions and user overrides,
and returns a resolved stack. Because that resolution is not free, it runs off
the main isolate through `compute()`, so consumers observe it as an async value.

```mermaid
flowchart TD
    A["User action<br/>(apply condition, equip item)"] --> B["Module notifier<br/>(Riverpod)"]
    B --> C["Drift write<br/>character DB"]
    B --> D["Provider state update"]
    D --> E["resolvedAttributesProvider"]
    E -->|compute isolate| F["AttributeAggregator<br/>base + contributions → stack"]
    F --> G["Derived values<br/>attack bonus · save DC · AC"]
    G --> H["Dependent module widgets rebuild"]
    C --> I["Reload on next launch"]

    J["Search keystroke"] --> K["Compendium provider"]
    K -->|coalesceKey| L["Query isolate"]
    L --> M[("compendium.db<br/>read-only")]
    M --> L
    L --> N["Rows → typed models"]
    N --> O["Result list rebuilds"]
```

Two isolate boundaries appear in that diagram and they exist for different
reasons. The compendium worker is long-lived because the cost being avoided is
connection setup. The attribute `compute()` is per-call because the cost being
avoided is frame-budget occupancy by CPU work, and there is no connection to
keep warm.

---

## 3. Persistence

Three SQLite databases, plus `SharedPreferences` for a small amount of state
that predates the schema (per-character counter lists and per-tile chat
history).

| Store | Access | Managed by | Contents |
|---|---|---|---|
| `compendium.db` | read-only | raw `sqlite3` in a worker isolate | bundled reference data, 10,010 entities |
| character database | read-write | Drift (25 generated tables) | characters, layouts, per-module rows |
| homebrew database | read-write | raw `sqlite3` | user-authored entities, schema mirrors the compendium |
| `SharedPreferences` | read-write | `shared_preferences` | counters, chat history |

The compendium is copied out of the app bundle into the application support
directory on first run, then opened read-only. Drift is used for user data
because that is where migrations, type-safe queries and generated companions
earn their keep. The compendium and homebrew databases use raw `sqlite3`
because their schema is defined by the pipeline and the import format rather
than by Dart, and because the read path needs a synchronous handle.

### Reference schema, conceptually

The design is a single `entities` spine with typed satellite tables. Every
compendium entry — spell, monster, item, class, feat, race, background,
condition, and 22 further types — has exactly one row in `entities`, carrying
identity (`id`, `type`, `name`), provenance (`source`, `edition`, `page`,
`srd`), the complete original record as a JSON `data` column, and a flattened
`search_text`. Anything that needs to be *filtered or sorted on* is promoted
into a typed satellite table keyed by the same `id`.

This is a deliberate hybrid. A pure relational model for 5e content requires
dozens of tables to express the irregularity of the source material; a pure
document model makes "all concentration spells of level 3 or lower" an
unindexed scan. Promoting only the queryable fields keeps filters on real
columns while leaving the long tail of irregular structure in JSON, where it is
read once on the detail screen and never queried.

```mermaid
erDiagram
    entities ||--o| spells : "id"
    entities ||--o| monsters : "id"
    entities ||--o| items : "id"
    entities ||--o| classes : "id"
    entities ||--o| subclasses : "id"
    entities ||--o| races : "id"
    entities ||--o| feats : "id"
    entities ||--|| entities_fts : "indexed by"

    spells ||--o{ spell_classes : "castable by"
    spells ||--o{ spell_tags : "tagged"
    monsters ||--o{ monster_tags : "tagged"
    items ||--o{ item_properties : "has"
    classes ||--o{ class_features : "grants"
    classes ||--o{ class_proficiencies : "grants"
    classes ||--o{ class_progression : "levels"
    classes ||--o{ class_spell_slots : "slots"
    classes ||--o{ subclasses : "specialises"
    subclasses ||--o{ subclass_features : "grants"
    subclasses ||--o{ subclass_spells : "grants"
    races ||--o{ races : "parent_race_id"
    entities ||--o{ grants : "granter"
    entities ||--o{ reprints : "superseded by"
    sources ||--o{ entities : "published in"

    entities {
        TEXT id PK
        TEXT type "CHECK: 30 permitted values"
        TEXT name
        TEXT source
        TEXT source_type
        TEXT edition
        INTEGER page
        INTEGER srd
        TEXT data "full record, JSON"
        TEXT search_text "markup stripped"
    }
    spells {
        TEXT id FK
        INTEGER level
        TEXT school
        INTEGER ritual
        INTEGER concentration
        TEXT casting_time
        TEXT range_type
        INTEGER range_distance
        TEXT duration_type
        TEXT attack_type
    }
    monsters {
        TEXT id FK
        TEXT size
        TEXT cr
        REAL cr_numeric "sortable"
        INTEGER ac
        INTEGER hp_average
        TEXT hp_formula
        INTEGER str
        INTEGER dex
        INTEGER con
        INTEGER speed_walk
        INTEGER speed_fly
    }
    items {
        TEXT id FK
        TEXT rarity
        TEXT weapon_category
        TEXT armor_category
        INTEGER requires_attunement
        REAL weight
        INTEGER value_cp
        TEXT damage_dice
        TEXT damage_type
        TEXT base_item_id "variant of"
    }
    spell_classes {
        TEXT spell_id FK
        TEXT class_id FK
        TEXT subclass_id FK
        TEXT grant_type
        TEXT granter_id
    }
    grants {
        TEXT granter_id FK
        TEXT granted_id FK
        TEXT grant_type
        TEXT grant_context
    }
```

Three details in that diagram carry most of the design weight:

`cr_numeric` alongside `cr`. Challenge rating is written as `1/8`, `1/4`, `1/2`,
`5`, `21`. Sorting or range-filtering on the display string is wrong. The
pipeline computes a numeric parallel column at load time so the app never parses
fractions at query time.

`spell_classes` is not a simple join. A spell can be available to a class
directly, to a subclass only, or by virtue of another entity granting it, so the
row carries `grant_type` and an optional `granter_id` in addition to the two
foreign keys. 8,388 such rows exist. Collapsing this to `(spell_id, class_id)`
would produce a browser that lies about which spells a character can actually
take.

`grants` is a generic edge table for "entity A confers entity B" —
a feat granting a proficiency, a race granting a trait, a subclass granting a
spell. Modelling each of those as its own table would have meant a new table per
relationship kind; one typed edge table absorbs them.

### Full-text search

`entities_fts` is an FTS5 virtual table over `(name, search_text, type)`,
declared as an external-content table with `content='entities'` and
`content_rowid='rowid'`. The index therefore stores only the inverted index, not
a second copy of the text — the row data is read back from `entities`.
Three triggers on `entities` (after insert, after delete, after update) keep the
index synchronised, using FTS5's `'delete'` command form so external-content
deletes do not corrupt the index.

`search_text` is not the raw record. The source records carry inline markup for
cross-references and dice notation; indexing that verbatim means a search for a
term fails when it appears inside markup, and succeeds on markup keywords the
user never typed. The pipeline strips markup to plain prose before indexing, so
the index contains what a reader would consider the text of the entry.

### Character schema

The user database is intentionally shallow. `Characters` is the root; every
other table references it and is keyed by `(characterId, …)`.

```mermaid
erDiagram
    Characters ||--o{ CharacterGridLayouts : "per orientation"
    Characters ||--o{ CharacterInventory : "per instance"
    Characters ||--o{ CharacterSpellbooks : "per instance"
    Characters ||--o{ CharacterModuleState : "per module type"
    Characters ||--o{ CharacterModuleTabs : "per grid tile"
    Characters ||--o| CharacterEquipment : ""
    Characters ||--o| CharacterSpellcasting : ""
    Characters ||--o| CharacterFeats : ""
    Characters ||--o| CharacterActiveAttributes : ""

    Characters {
        TEXT id PK
        TEXT name
        TEXT dataJson
        DATETIME createdAt
        DATETIME updatedAt
    }
    CharacterGridLayouts {
        TEXT characterId PK_FK
        TEXT orientation PK "portrait | landscape"
        TEXT layoutJson "tile placement, size, minimised"
    }
    CharacterInventory {
        TEXT characterId PK_FK
        TEXT instanceId PK
        TEXT dataJson
    }
    CharacterModuleState {
        TEXT characterId PK_FK
        TEXT moduleType PK
        TEXT dataJson
    }
    CharacterModuleTabs {
        TEXT characterId PK_FK
        TEXT moduleInstanceId PK "grid tile id"
        TEXT dataJson "ordered tabs, active tab"
    }
```

Module payloads are stored as JSON in a `dataJson` column rather than as
columns. That is a real tradeoff and worth defending: 28 modules evolving
independently would otherwise mean 28 schema migrations per release cycle, and
no module's contents are ever queried across characters — they are always read
whole, for one character, by the module that owns them. Where a field *is*
queried or sorted, it gets a column. Where it is only ever round-tripped, it
stays in JSON. This is the same principle as the compendium's spine-and-
satellite split, applied to the write side.

### Export, import and backup

Characters serialise to a self-describing JSON envelope with an explicit version
number (currently 2; v1 covered only Drift rows, v2 added the
`SharedPreferences`-backed counters and chat history that v1 silently lost).
Import always allocates a fresh id and creates a new character rather than
overwriting, so importing a file can never destroy the character already on the
device. Backups are ZIP archives containing every character plus settings;
restore unzips and runs each entry through the same import path, which means the
backup format has no separate parser to keep in sync.

---

## 4. Testing and CI

**Suite.** 33 test files, 3,676 lines, 202 tests, all passing. Coverage is
concentrated where logic is pure and consequences are silent: homebrew import
parsing and its error reporting, attribute aggregation and stacking order,
attack expression evaluation, character export/import round-trips, HP tracker
arithmetic, and the query worker. The query worker tests include a performance
assertion — that warm queries do not re-pay isolate spawn — which is what
produced the ~443 µs measurement quoted in the README.

Widget coverage is thin and there are no golden tests or end-to-end tests. This
is stated in the README's limitations rather than glossed.

**CI.** `.github/workflows/ci.yaml` runs on push to `main` and on pull requests
against it, deliberately scoped so a PR branch is not built twice per commit.
The job:

1. checkout, install Flutter (stable), restore cache
2. write `local.properties` with CI-resolved SDK paths before dependency resolution
3. `flutter pub get`
4. `dart run build_runner build --delete-conflicting-outputs` — Riverpod and Drift codegen
5. `flutter analyze --fatal-infos` — infos are failures, not warnings
6. `flutter test --coverage`
7. debug APK build as a smoke check

Three further workflows are `workflow_dispatch`-only release builds producing an
Android APK, a Linux tarball and a Windows ZIP. Codegen runs in CI rather than
generated files being committed, so a stale `.g.dart` cannot pass review.

There is no iOS or macOS workflow, and coverage output is collected but not
gated on a threshold.
