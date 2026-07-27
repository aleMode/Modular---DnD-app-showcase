# Data pipeline

A Python ETL that turns a corpus of structured 5e JSON files into the normalised
SQLite database the application ships with. ~5,500 lines, standard library only
apart from a single dependency used by the acquisition step.

The database it produces holds 10,010 entities across 29 types, 28 tables and
views, and a full-text index.

---

## Why this exists

The input format is designed for a JavaScript reference site, not for a client
that needs to filter and sort. Three properties of it drive the entire design of
the pipeline:

1. **Records are irregular.** A record's shape depends on its type and often on
   its individual content. Fields that exist on one spell are absent on another.
2. **Records inherit from one another.** Many entries are expressed as "the same
   as that other entry, with these differences" and are not self-contained.
3. **Prose contains inline markup.** Descriptive text is interleaved with
   reference and dice markup, and is split across multiple files — mechanics in
   one, lore in another.

None of these are problems for a website that resolves them in the browser at
render time. All three are problems for a mobile client that must answer "all
concentration spells of level 3 or lower that a bard can cast" in under a frame,
offline. The pipeline exists to resolve them once, ahead of time, so the client
never has to.

---

## The four phases

```mermaid
flowchart TD
    A["Phase 1 — Acquisition<br/>assemble JSON corpus<br/>into local working directory"] --> B

    subgraph P2["Phase 2 — Merge"]
        B["match lore files to mechanical<br/>records by (name, source)"]
        B --> B2["embed as _fluff on entity"]
    end

    B2 --> C

    subgraph P3["Phase 3 — Normalise"]
        C["resolve inheritance<br/>_copy + _preserve deep merge"]
        C --> C2["expand shorthand codes<br/>V → evocation, mw → melee weapon attack"]
        C2 --> C3["strip inline markup<br/>→ search_text"]
        C3 --> C4["generate deterministic ids<br/>slug(name)|source"]
        C4 --> C5["derive sortable parallels<br/>cr '1/8' → cr_numeric 0.125"]
    end

    C5 --> D
    C5 --> E

    subgraph P4["Phase 4 — Output"]
        D["consolidated JSON<br/>per entity type"]
    end

    subgraph LOAD["Load"]
        E["per-type loaders<br/>spells · classes · subclasses<br/>monsters · items · races · simple"]
        E --> F["spine + satellite inserts"]
        F --> G["FTS5 index via triggers"]
        G --> H[("compendium.db")]
    end
```

**Phase 1 — Acquisition.** Collects the input JSON into a local working
directory. Where those inputs come from is out of scope for this document and
for the public repository; nothing acquired is redistributed here. Phases 2–4
operate purely on a local directory of files and are where the engineering is.
The phase is skippable (`--skip-download`) precisely so the rest of the pipeline
can be run and re-run against a fixed corpus, which is what makes it debuggable.

**Phase 2 — Merge.** Descriptive and lore content lives in files parallel to the
mechanical records. This phase builds a `(name, source)` lookup over the lore
files and embeds each match onto its mechanical entity. It is separated from
normalisation because the matching is lossy — not every entity has lore, key
naming is inconsistent across types, and a missing lore file must degrade to an
empty result rather than aborting a five-minute run.

**Phase 3 — Normalise.** The substance of the pipeline. Four independent
transforms, each in its own module so each can be unit-tested against a fixture
without running the pipeline: inheritance resolution, code expansion, markup
stripping, and deterministic id generation. See below.

**Phase 4 — Output.** Emits consolidated per-type JSON. The loader — an
entry point plus one module per entity type — then writes the SQLite database:
creates the schema, loads core entities first, then satellite and relationship
rows, then prints per-table statistics. Ordering is explicit because satellite
tables carry foreign keys into `entities`.

The split between "produce consolidated JSON" and "load SQLite" was originally
so the intermediate could be inspected without a database client. In practice it
led to duplicated transform logic between the two programs — noted honestly in
the [README's limitations](../README.md#known-limitations-and-what-i-would-do-differently).

---

## Data-modelling problems solved

### Inheritance resolution

**The problem.** A large fraction of records are not self-contained. A record
may declare that it copies another record — identified by name and source — and
then override selected fields. A further list names fields that must be
*preserved* from the copy target even when the copying record supplies its own
value. Copy targets can live in a different file from the record that references
them. Loading such a record naively yields an entity missing most of its
mechanics: a monster variant with no statistics, an item variant with no damage.

**The solution.** A resolver builds a lookup over all loaded entities, and for
each record carrying a copy reference, deep-merges the target's fields under the
record's own, honouring the preserve list. It accepts an optional cross-type
index so references that point outside the current file still resolve. Resolution
happens before any typed extraction, so every downstream transform sees complete
records and no loader needs to know that inheritance exists.

### Search text versus stored data

**The problem.** Prose fields contain inline markup of the form
`{@tag content|source|display}` — cross-references, dice expressions, attack
notation, formatting. Indexing that verbatim breaks search in both directions: a
user searching for a word that appears inside a reference gets no hit, and
searching for a markup keyword gets hits on text no reader ever saw.

**The solution.** Two representations, generated once. The `data` column keeps
the record verbatim, markup intact, because the detail screen needs the
references in order to render them as links. A separate `search_text` column
holds markup-stripped plain prose, and that is what FTS5 indexes. The stripper is
tag-aware rather than a blanket regex delete: reference tags reduce to their
display name, dice and attack tags reduce to the value a reader sees, formatting
tags reduce to their content, and a handful of notation tags expand to the words
they stand for so that a natural-language search matches them.

### Shorthand code expansion

**The problem.** The input encodes many categorical fields as single letters or
short codes — a spell school as one character, an optional-feature category as a
two-letter code, an attack type as an abbreviation. These are meaningless to a
user, unfilterable in the UI, and inconsistent (some categories are multi-letter,
several distinct codes map to the same logical category).

**The solution.** Explicit maps in one module, applied at load time so the
database stores expanded values. The maps are the one place a new code has to be
added, and an unmapped code is visible in the output rather than silently
becoming a blank filter option.

### Deterministic identity

**The problem.** The input has no stable primary keys. Records are identified by
the pair (name, source). Generating surrogate keys — auto-increment or random —
would mean every pipeline re-run produces a database whose ids differ from the
one users already have installed, invalidating every stored reference: a spell in
a character's spellbook, an item in an inventory.

**The solution.** Ids are derived deterministically from content:
`slug(name)|lowercased-source`, with slugification applying Unicode NFKD
normalisation and ASCII folding so accented names produce stable keys. Nested
entities that are not unique by name alone compose additional discriminators —
a class feature's id includes its class and level, a subclass feature's includes
class, subclass and level. Re-running the pipeline over the same corpus yields
byte-identical ids, so a database rebuild is a safe upgrade rather than a
migration.

### Deduplication and supersession

**The problem.** The same logical entity is republished across editions and
supplements. Naively loading everything produces duplicate search results;
naively deduplicating by name discards genuinely different versions that a user
may deliberately want.

**The solution.** Both versions are kept as distinct entities, and a `reprints`
table records `(old_id, new_id)` edges — 2,205 of them — built from the
supersession fields in the source records. The application decides at query time
whether to present the older entry, the newer one, or both, and an edition toggle
in the compendium UI uses exactly this. Deduplication becomes a presentation
decision instead of an irreversible pipeline decision.

### Query-shaped columns

**The problem.** Fields as written are not sortable. Challenge rating appears as
`1/8`, `1/2`, `5`, `21` — string ordering puts `1/8` next to `1` and `21` before
`5`. Distances, durations and monetary values have similar issues.

**The solution.** Sortable parallels are computed at load time and stored beside
the display value: `cr` keeps `"1/8"` for display, `cr_numeric` holds `0.125` for
the range filter. The same principle produces `range_distance` next to
`range_type`, and `value_cp` as a single normalised copper-piece integer for
items priced in mixed denominations.

---

## Full-text search

The index is an FTS5 virtual table over three columns — `name`, `search_text`,
`type` — declared as external-content (`content='entities'`,
`content_rowid='rowid'`). External content means FTS5 stores only the inverted
index and reads row data back from `entities`, rather than holding a second copy
of every description. On a dataset this size that is the difference between one
copy of the prose and two.

Synchronisation is by trigger, not by application code: three triggers on
`entities` (after insert, after delete, after update) maintain the index, with
delete and update using FTS5's `'delete'` command form, which external-content
tables require in order to remove the old terms before new ones are inserted.
Putting this in the schema rather than in the loader means the invariant holds
for any writer — including the application's homebrew path, which uses the same
schema.

Query behaviour in the app: search terms go to `entities_fts`, and the resulting
rowids join back to `entities` and then to the type-specific satellite table for
whatever facet filters are active. So a query is one FTS match intersected with
relational predicates on real indexed columns — not a scan over JSON. All of it
runs inside the compendium's background isolate; the measured warm round-trip is
~443 µs.

---

## Adding your own libraries

The application accepts content libraries in a documented JSON format, imported
through the homebrew screen. Entries are grouped under a user-supplied source
label so an imported library can be browsed, filtered, and removed as a unit,
and imported content flows through the same schema, the same detail renderers,
and the same search as bundled content.

The importer takes a single object, a bare array, or an `entries` batch. `type`
and `name` are the only required fields; an omitted `id` is generated, and an
omitted `source` files the entry under `Unsorted`. Fields the importer
recognises for a given type are promoted to queryable columns, and the rest is
retained for rendering.

**Excerpt — illustrative, showing the shape of the format only:**

```jsonc
{
  "entries": [
    {
      "type": "spell",
      "name": "Example Cantrip",
      "source": "My Homebrew",
      "level": 0,
      "school": "evocation",
      "concentration": false,
      "casting_time": "1 action",
      "data": {
        "entries": ["A short description of what the spell does."]
      }
    }
  ]
}
```

Supported entry types are spell, item, monster, feat, race, optional feature and
class; classes take an additional payload describing progression. The app ships
worked examples per type behind a "View example" action in the builder, so the
format is discoverable without external documentation.

---

## Data sources and licensing

The public repository contains **no game data**: no database, no JSON corpus, no
raw inputs. Only the code and this documentation.

The dataset the beta build ships with is derived from third-party 5e JSON files
that are not mine to redistribute. That is why the acquisition phase is
described here only as a step, why no source is named, and why the database is
absent from the public repository. The pipeline consequently cannot be
demonstrated end to end without supplying your own inputs — a real limitation of
this showcase, and an accurate reflection of the rights involved.

What is portable is the pipeline itself and the import format. Anyone holding a
corpus they have the right to use can run phases 2–4 over it, and any library
authored in the documented format above can be added to the app without touching
the pipeline at all.
