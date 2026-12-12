---
description: How an internal reference is addressed, stored and resolved: slug-path input before ingestion, one stored node-id form after, and the anchors a projection writes.
---

# Internal Linking & Addressing <a name='id/BlockNode:00CDBYV4T0001' class='aperas-anchor aperas-id'></a>

An internal reference is written in several input forms, stored in one id form, and projected as a file link that anchors back.

## Context <a name='id/BlockNode:00CDBYV4T0002' class='aperas-anchor aperas-id'></a>

The documents of linking's other concerns.

- **Discussion**: <a name='id/BlockNode:00CDBYV4T0004' class='aperas-anchor aperas-id'></a> [Why this syntax, and what we considered instead](../discussion/linking.md).
- **Issues**: <a name='id/BlockNode:00CDBYV4T0005' class='aperas-anchor aperas-id'></a> [No open design questions; pending implementation tasks](../issues/linking.md#id/BlockNode:00CDBYV5A8003).
- **Planning**: <a name='id/BlockNode:00CDBYV4T8000' class='aperas-anchor aperas-id'></a> [First implementation slice](../planning/linking.md).
- **History**: <a name='id/BlockNode:00CDBYV4T8001' class='aperas-anchor aperas-id'></a> [Convention timeline](../history/linking.md#id/BlockNode:00CDBZ7698003).

## Architecture <a name='id/BlockNode:00CDBYV4T8002' class='aperas-anchor aperas-id'></a>

A reference addresses its target by slug path before ingestion and by node id after, and only the id form is stored.

A markdown document in the corpus can reference another node, whether an artifact, a folder, a heading or a block. It can do so before the document has ever been ingested into Apeiron, and after. The two addressing styles this implies are not two permanent, interchangeable choices, but the two stages of a lifecycle:

- **Slugified-path addressing**: <a name='id/BlockNode:00CDBYV4T8003' class='aperas-anchor aperas-id'></a> A path of `slugify()`-derived segments, computed directly from the raw markdown text. It is manual by design and the only option before ingestion, when no node id exists yet to reference. A writer hand-injects it while authoring or refactoring a document.
  
  - **Drafting input**: <a name='id/BlockNode:00E89KXNSR002' class='aperas-anchor aperas-id'></a> It is converted to the id form when the document is ingested or the text is inserted or updated, and it is never stored (see [The stored form and the conversion](#id/BlockNode:00E599ZN98001)).
- **Node-ID addressing**: <a name='id/BlockNode:00CDBYV4T8004' class='aperas-anchor aperas-id'></a> A stable, opaque identifier that exists only *after* ingestion. It is a snowflake, minted once at node creation and never derived from or invalidated by content. It is the one form that is stored.
- **Discussion**: <a name='id/BlockNode:00E89KZ70G001' class='aperas-anchor aperas-id'></a> [The trade-off that doesn't go away](../discussion/linking.md#id/BlockNode:00CDBZ76TG001).

**The compatibility bridge**: <a name='id/BlockNode:00CDC0D59000B' class='aperas-anchor aperas-id'></a> Ingestion mints a node id for the target block in the graph only, and never writes to disk. Projecting the block back to the file mirror adds an `id/<ID>` anchor beside its slug-path anchor, without replacing it (see [Workflows](#id/BlockNode:00CDBYV4TG007)). A referring link in a file so keeps navigating unchanged.

- **Drafted links**: <a name='id/BlockNode:00E89KZ860002' class='aperas-anchor aperas-id'></a> A referring link drafted in a slug-path form is converted to the id form when its own document is ingested. The graph then holds no reference that the slug-path anchor serves (see [The stored form and the conversion](#id/BlockNode:00E599ZN98001)).
- **A bridge, not a second form**: <a name='id/BlockNode:00E89KZ860003' class='aperas-anchor aperas-id'></a> The `aperas-tree` anchors are removed once the conversion has run, since the stored form needs none. [The stored form and the conversion](#id/BlockNode:00E599ZN98001), [Anchors](#id/BlockNode:00CDBYV4T800H) and the [Pending Tasks](../issues/linking.md#id/BlockNode:00CDBYV5A8003) of linking's issues hold the details.

This guarantee covers ingestion only. A later change of a heading's *title* is a separate, manual and untracked event, with no such promise. Resolution re-`slugify()`s a candidate's *current* title live, so a slug-path fragment written against the old title no longer reaches the renamed block.

- **Discussion**: <a name='id/BlockNode:00E89KZ9CG000' class='aperas-anchor aperas-id'></a> [Landing on standard links + injected anchors](../discussion/linking.md#id/BlockNode:00CDBZ76TG002).
- **Issue**: <a name='id/BlockNode:00E89KZ9CG001' class='aperas-anchor aperas-id'></a> ["No automated rename repair"](../issues/linking.md#id/BlockNode:00CDBYV5A800E), resolved.

## Topology <a name='id/BlockNode:00CDBYV4T8007' class='aperas-anchor aperas-id'></a>

Two syntactic contexts write the two addressing styles, and the canonical id form is the one that is stored.

The stored form of an internal reference is a standard CommonMark link, `[title](aperas://id/<ID>)`. The other forms below are what a projection writes and what a draft may use as input, and [The stored form and the conversion](#id/BlockNode:00E599ZN98001) gives the conversion between them. No separate bracket syntax (`[[link]]`) is needed, at least for now, since the syntactic markers below already make an internal reference unambiguous without a wrapper.

- **Discussion**: <a name='id/BlockNode:00E89M1P88003' class='aperas-anchor aperas-id'></a> [Landing on standard links + injected anchors](../discussion/linking.md#id/BlockNode:00CDBZ76TG002).

Two syntactic contexts apply orthogonally to the two addressing styles of Architecture. The canonical form is the stored one, and the compatible form is for a file on disk and for drafting.

### In-App Context <a name='id/BlockNode:00CDBYV4T8009' class='aperas-anchor aperas-id'></a>

A reference in this context is resolved directly against the graph by Apeiron's own tooling (`kg:tree`, `kg:unfold`, a future webapp), never against files on disk. Its canonical syntax uses the `aperas://` scheme:

- `[title](aperas://<graph id>/<slug-path>)`: <a name='id/BlockNode:00CDBYV4T800A' class='aperas-anchor aperas-id'></a> Slugified-path addressing, in the graph that the id names (see [The graph in a path address](#id/BlockNode:00E599ZN98008)). It is resolved when it is read, accepted as drafting input and converted to the id form, and never stored.
- `[title](aperas://id/<ID>)`: <a name='id/BlockNode:00CDBYV4T800B' class='aperas-anchor aperas-id'></a> Node-ID addressing, the one form that is stored (see [The stored form and the conversion](#id/BlockNode:00E599ZN98001)).

### Projected/Pre-Ingestion Context <a name='id/BlockNode:00CDBYV4T800C' class='aperas-anchor aperas-id'></a>

This context is a markdown file meant to work as a plain file on disk too, either a projected artifact whose links a browser can follow or a document drafted for ingestion. Its compatible syntax is an ordinary relative file link, optionally with a `#fragment` that addresses one block within the target file. A projection writes it and a draft may use it as input, but it is never the stored form (see [The stored form and the conversion](#id/BlockNode:00E599ZN98001)):

- `[title](../folder/file#<block-slug-path>)`: <a name='id/BlockNode:00CDBYV4T800D' class='aperas-anchor aperas-id'></a> Slugified-path addressing.
- `[title](../folder/file#id/<ID>)`: <a name='id/BlockNode:00CDBYV4T800E' class='aperas-anchor aperas-id'></a> Node-ID addressing. The literal `id/` prefix of the fragment tells it apart from a slug-path fragment. A `name="id/<ID>"` anchor backs it, by the same mechanism as the slug-path form (see [Anchors](#id/BlockNode:00CDBYV4T800H)).
- `[title](../folder/file)`: <a name='id/BlockNode:00CJATTNZ8001' class='aperas-anchor aperas-id'></a> A whole-file or whole-folder reference. With no fragment, the link resolves directly to the target's own `ArtifactNode` or `FolderNode`. It is the counterpart of the two fragment forms above, which each address one block within the file in addition.

`<ID>` is always the full `Kind:snowflake` form (e.g. `BlockNode:00C5H15NT0000`), never a bare snowflake alone.

**The trailing address**: <a name='id/BlockNode:00CDBYV4T800G' class='aperas-anchor aperas-id'></a> It is the same in both contexts, `<slug-path>` or `id/<ID>`, and only the leading part differs, `aperas://<graph id>/` or `aperas://id/` against a relative file path followed by `#`. Translating the id form between the two contexts swaps the leading part, and for the compatible link computes the relative path from the document to the target. It never changes the trailing address itself.

- **A slug path**: <a name='id/BlockNode:00E89M20XR002' class='aperas-anchor aperas-id'></a> Turning a slug-path form into the id form is a resolution against the graph, not a swap.

### The stored form and the conversion <a name='id/BlockNode:00E599ZN98001' class='aperas-anchor aperas-id'></a>

A reference has one stored form and several input forms.

- **The stored form**: <a name='id/BlockNode:00E599ZN98002' class='aperas-anchor aperas-id'></a> Every block holds an internal reference in its text as `[title](aperas://id/<ID>)` and in no other form. A stored reference is so stable, and a rename or a move of the target, or a change in how its path is written, leaves it as it is. A deep path (`aperas://<graph id>/<slug-path>`) and a compatible link are never stored.
- **What the agents write and read**: <a name='id/BlockNode:00E599ZN98003' class='aperas-anchor aperas-id'></a> The canonical form is supported everywhere, and the compatible form serves to navigate a projected file in a browser. The agents write a reference in the canonical form through `insert` and `update`, and read it in that form through `show --text`, `tree` and `unfold`. No agent so computes a relative path or an anchor.
- **The input forms**: <a name='id/BlockNode:00E599ZN98004' class='aperas-anchor aperas-id'></a> Where no id is known beforehand, a reference may also be written as `aperas://<graph id>/<slug-path>` or as any compatible link (`[title](../folder/file#<slug-path>)`, `[title](../folder/file#id/<ID>)`, `[title](../folder/file)`). That is the case of a markdown file drafted by hand for ingestion, and of the text given to `insert` or `update`. A relative path is read from the document that holds the link, and for a thread document from its alias path (see [The address of a thread document](packaging.md#id/BlockNode:00DB63KR0R001)).
- **The conversion**: <a name='id/BlockNode:00E599ZN98005' class='aperas-anchor aperas-id'></a> Ingest, `insert` and `update` convert every input form to the stored form by one rule. The target is resolved against the graph, and the reference is stored as `aperas://id/<ID>` of the node found.
- **A target that does not exist yet**: <a name='id/BlockNode:00E599ZN98006' class='aperas-anchor aperas-id'></a> A draft may name a target that a later part of the same draft creates, as the ingestion of a new document does. The placeholder was designed for that case, and `insert` and `update` follow ingest. The conversion keeps the placeholder, with three side points:
  
  - **A placeholder at once**: <a name='id/BlockNode:00E89M5Z2R002' class='aperas-anchor aperas-id'></a> A reference to such a target gets a placeholder, a node with the `holder` flag (see [The Aperas schema](core.md#id/BlockNode:00D4MZ15AR001)). It is stored at once as `aperas://id/<ID>` of that node, in ingest, `insert` and `update` alike. The stored form is so the id form from the first write, and no unresolved reference is kept apart.
  - **The takeover**: <a name='id/BlockNode:00E89M5Z2R003' class='aperas-anchor aperas-id'></a> The real content takes the placeholder over later and is given its id, so the stored reference needs no rewrite. That follows the rule of [Ids that ingest keeps](#id/BlockNode:00E5A93WKG001), and not the code of today, which takes a placeholder over with its id only for an `update` by id, a bare promotion, and an artifact or a folder found by its path.
  - **An unreplaced placeholder**: <a name='id/BlockNode:00E89M5Z2R004' class='aperas-anchor aperas-id'></a> `check-links` reports a placeholder that nothing has replaced (see [What `check-links` verifies](#id/BlockNode:00E59SS2Q0005)).
- **The projection**: <a name='id/BlockNode:00E599ZN98007' class='aperas-anchor aperas-id'></a> Each stored reference is written as a compatible link computed from the target's current location, with the path relative to the projected file. A block gets `[title](<relative path>#id/<ID>)`, and an artifact or a folder gets `[title](<relative path>)`. The `aperas-id` anchors stay in projected files, on the targets, so that those fragments navigate (see [Anchors](#id/BlockNode:00CDBYV4T800H)).
  
  - **Reading back**: <a name='id/BlockNode:00E89M608G002' class='aperas-anchor aperas-id'></a> Ingesting a projection again converts its compatible links back to the stored form.
  - **Tombstones and other mirrors**: <a name='id/BlockNode:00E89M608G003' class='aperas-anchor aperas-id'></a> A tombstoned target and a target in another content mirror are matters of the graph and not of the projection, which adds no rule for them.
  - **Another graph**: <a name='id/BlockNode:00E89M608G004' class='aperas-anchor aperas-id'></a> A compatible link to another graph is `../<graph id>/…`, with the other graph's id, a domain name, as a directory beside this one. A user who wants to browse projected files across mirrors symlinks the mirrors to match that layout.
- **The graph in a path address**: <a name='id/BlockNode:00E599ZN98008' class='aperas-anchor aperas-id'></a> `<graph id>` is the id of a graph of the project, as [Addressing](core.md#id/BlockNode:00D5AYBPWR001) defines it. A path into a content mirror other than the default one is refused as not designed yet, so a draft reference to one is written by the id of its target (see [Several content mirrors and the operations that take a path](packaging.md#id/BlockNode:00DB6BBH28001)). The id takes three values:
  
  - **A mirror's id**: <a name='id/BlockNode:00E89M61E0002' class='aperas-anchor aperas-id'></a> The id that a mirror defines, or `tree` for a mirror that defines none, which is the `aperas://tree/…` of earlier text.
  - **`.threads`**: <a name='id/BlockNode:00E89M61E0003' class='aperas-anchor aperas-id'></a> The alias of `aperas://threads.<projectId>`.
  - **`id`**: <a name='id/BlockNode:00E89M61E0004' class='aperas-anchor aperas-id'></a> Reserved for `aperas://id/<ID>`.

- **The label**: <a name='id/BlockNode:00E59SS2Q0001' class='aperas-anchor aperas-id'></a> The title of a stored reference stays as typed, so that `[title](aperas://id/<ID>)` keeps the title its writer gave it through the conversion, the migration and a projection. A bare `aperas://id/<ID>` with no label is accepted as a reference, and takes its label from the target.
- **Anchor matching**: <a name='id/BlockNode:00E59SS2Q0002' class='aperas-anchor aperas-id'></a> Only the fragment of a compatible link is held to the [Anchor-Matching Requirement for Resolution](#id/BlockNode:00CDBYV4TG005). An `aperas://` address names its target by its scheme and needs no anchor on the target.
- **A plain `#section` anchor**: <a name='id/BlockNode:00E59SS2Q0003' class='aperas-anchor aperas-id'></a> A link whose destination is a fragment alone, with no `aperas-tree` anchor of that name on a block of the document, is an ordinary markdown anchor. It is neither converted nor a reference, and it needs no `aperas-tree` anchor.
- **The `aperas-tree` anchors**: <a name='id/BlockNode:00E59SS2Q0004' class='aperas-anchor aperas-id'></a> They are removed once the conversion has run, because the stored form needs none. The `aperas-id` anchors stay (see [Anchors](#id/BlockNode:00CDBYV4T800H)).
- **What `check-links` verifies**: <a name='id/BlockNode:00E59SS2Q0005' class='aperas-anchor aperas-id'></a> It looks for three findings, and scans the `description` of an artifact or a folder for them as it scans the text of a block.
  
  - **A dead id**: <a name='id/BlockNode:00E89M677R002' class='aperas-anchor aperas-id'></a> The target of every `aperas://id/<ID>` must exist and be live.
  - **A form other than the id form**: <a name='id/BlockNode:00E89M677R003' class='aperas-anchor aperas-id'></a> A reference left in another form after the migration is flagged.
  - **An unreplaced placeholder**: <a name='id/BlockNode:00E89M677R004' class='aperas-anchor aperas-id'></a> A placeholder that nothing has replaced is reported.
  - **Stored links**: <a name='id/BlockNode:00E89M677R005' class='aperas-anchor aperas-id'></a> A dead id that a stored Link backs is reported once, among the dead ids. The stored-link group holds only a Link whose text no longer names its target, or a Link with no target.
- **The migration of the stored text**: <a name='id/BlockNode:00E59SS2Q0006' class='aperas-anchor aperas-id'></a> An `aperas migrate` command shipped in the package converts the text stored in the compatible form. It needs the engine, since a whole-file link is resolved against the graph, and it is a second tool beside the file-level script of the layout (see [Whether the migration script ships in the package or becomes an `aperas migrate` verb](packaging.md#id/BlockNode:00DD3G9YW8001)). A reference that names a node of another graph, as the references of the main graph to the threads graph do, is kept as an id and reported by the migration.

### Ids that ingest keeps <a name='id/BlockNode:00E5A93WKG001' class='aperas-anchor aperas-id'></a>

Ingest keeps the ids it is given, so that every stored `aperas://id/<ID>` stays valid across a re-ingest, a move and a rebuild of a mirror. Ingest reads the id anchor of a file, and a block with no anchor keeps its id only when the reconcile matches it by its text or title.

- **The requirements**: <a name='id/BlockNode:00E5A93WKG002' class='aperas-anchor aperas-id'></a> Two requirements stand and a third is refused.
  
  - **The anchors give the ids**: <a name='id/BlockNode:00E5A93WKG003' class='aperas-anchor aperas-id'></a> A file that carries `<a name='id/<ID>' class='aperas-anchor aperas-id'></a>` anchors gives its nodes those ids and not new ones, so every stored `aperas://id/<ID>` to them stays valid.
  - **The takeover keeps the id**: <a name='id/BlockNode:00E5A93WKG004' class='aperas-anchor aperas-id'></a> The content that takes a placeholder over (see [A target that does not exist yet](#id/BlockNode:00E599ZN98006)) is given the id of the placeholder.
  - **An id with no node stays refused**: <a name='id/BlockNode:00E5A93WKG005' class='aperas-anchor aperas-id'></a> An `aperas://id/<ID>` that names no node is refused, as today, and ingest makes no node for it.
- **Where an anchor is read**: <a name='id/BlockNode:00E5A93WKG006' class='aperas-anchor aperas-id'></a> The trailing anchor of a heading, and the anchor of a list item or a paragraph after its lead-in colon, outside a code span and a code block. The text keeps no anchor, as today.
- **Anchor and text disagree**: <a name='id/BlockNode:00E5A93WKG007' class='aperas-anchor aperas-id'></a> The anchor wins, and a block with no anchor is matched by its text as today. A pair matched by its id whose text differs is a changed block.
- **A tombstoned id**: <a name='id/BlockNode:00E5A93WKG008' class='aperas-anchor aperas-id'></a> An anchor that names a tombstoned node is never reused, and the block gets a new id.
- **Blocks with no anchor**: <a name='id/BlockNode:00E5A93WKG009' class='aperas-anchor aperas-id'></a> A paragraph with no lead-in colon, `code`, `table`, `blockquote`, `html`, `thematicBreak`, ArtifactNode and FolderNode carry no anchor, so their ids survive by the text match only. The migration reports how many `#id/` links target such blocks.
- **A placeholder document**: <a name='id/BlockNode:00E5A93WKG00A' class='aperas-anchor aperas-id'></a> A file takes it over by the title of each heading without its marks. A placeholder that no content matched is kept, and `check-links` reports it.
- **A heading placeholder from a link path**: <a name='id/BlockNode:00E5A93WKG00B' class='aperas-anchor aperas-id'></a> It is written with its title, its marks and a depth taken from the path, so that a heading of a file can match it.
- **The id check**: <a name='id/BlockNode:00E5A93WKG00C' class='aperas-anchor aperas-id'></a> It runs over the whole run, as a pass over the anchors of every path before any write. The first file in path order keeps an id that two files give.
- **A projection reads back**: <a name='id/BlockNode:00E5A93WKG00D' class='aperas-anchor aperas-id'></a> A projected file reads back to the same blocks, or the ids of its anchors would go to blocks of another shape. Two things keep it so: the parser drops the space that stays before an anchor at the end of a lead-in colon, and the projection indents the sub-items of a task item by the width of the marker, so that they do not come back as a code block.
- **An anchor that names a node of another document**: <a name='id/BlockNode:00E5A93WKG00E' class='aperas-anchor aperas-id'></a> A file's anchor keeps its id only if no node has that id, or the node is in the same artifact. In every other case the block gets a new id, the anchor is dropped, and the next projection writes the new one.
  
  - **A block edited into another file**: <a name='id/BlockNode:00E5AAKG60001' class='aperas-anchor aperas-id'></a> It does not keep its id, and the supported move is `insert <id> --after <anchor>`.
  - **A later extension**: <a name='id/BlockNode:00E5AAKG60002' class='aperas-anchor aperas-id'></a> A rule that is move-aware over the whole run, so that a block moved between two documents keeps its id whatever the order of ingest, is a direction and not a rule.
- **Piped text**: <a name='id/BlockNode:00E5ADJ1E0001' class='aperas-anchor aperas-id'></a> Anchors give ids to files only. Text piped to `insert` and `update` always gets new ids, and an anchor in it is dropped, so a copy never steals the id of the original.
- **The anchor of insert**: <a name='id/BlockNode:00E5BBCK38001' class='aperas-anchor aperas-id'></a> Built (`refuseNonBlockAnchor` in `kgInsert.ts`). `insert --after` and `--before` take a block as the anchor, in the move and in the create mode. An anchor that is an artifact or a folder is refused with a message that names its kind.
  
  - **README content**: <a name='id/BlockNode:00E89MA1J8002' class='aperas-anchor aperas-id'></a> It is added by anchoring on a README block or by appending to the folder.
  - **Rationale**: <a name='id/BlockNode:00E89MA1J8003' class='aperas-anchor aperas-id'></a> The projection loses the position of a block among a folder's artifacts, and a move there would take the block out of its document.
- **A link to an id given in the same ingest**: <a name='id/BlockNode:00E5ADKCWR001' class='aperas-anchor aperas-id'></a> It is accepted, and it resolves once the block exists, since ingest resolves links after the hydrate. An id that no node holds and no anchor of the run gives stays refused.

### Anchors <a name='id/BlockNode:00CDBYV4T800H' class='aperas-anchor aperas-id'></a>

A target block carries its anchors inline, each with a `class` that names its kind, and never on a separate line before it. The placement depends on the shape of the block, as the examples below show.

- **Rationale**: <a name='id/BlockNode:00E89MA2T8002' class='aperas-anchor aperas-id'></a> `<a>` is not a CommonMark block-level HTML tag, so a standalone `<a name=...></a>` line does not stay structurally inert. It parses as an ordinary paragraph and is consumed as the following heading's leading text, which reorders it on projection. Where leading prose already exists, it displaces that prose into a separate block.
- **Discussion**: <a name='id/BlockNode:00E89MA2T8003' class='aperas-anchor aperas-id'></a> [Verifying anchor placement against the real parser](../discussion/linking.md#id/BlockNode:00CDBZ76TG004).

For a **heading**, the anchor is appended to the end of the heading's own line. Before ingestion:

```markdown
### Sub 1.1 <a name='--top-heading/---sub-1/----sub-1-1' class='aperas-anchor aperas-tree'></a>
```

After ingestion, once a node id exists, the id anchor is added alongside:

```markdown
### Sub 1.1 <a name='--top-heading/---sub-1/----sub-1-1' class='aperas-anchor aperas-tree'></a><a name='id/BlockNode:00C5H15NT0000' class='aperas-anchor aperas-id'></a>
```

For a **list item or a paragraph**, the anchor sits inline, right after the lead-in colon:

```markdown
- **Term**: <a name='id/BlockNode:00C5H15NT0000' class='aperas-anchor aperas-id'></a> rest of text
```

**The two classes**: <a name='id/BlockNode:00CDC0D59000Y' class='aperas-anchor aperas-id'></a> `aperas-tree` marks a compatibility anchor, removed once the conversion has run (see [The stored form and the conversion](#id/BlockNode:00E599ZN98001)), and `aperas-id` marks the permanent one. `aperas-id` is expected to dominate now that editing goes through the graph directly (`kg:insert`/`kg:update`, then `kg:project` to disk). A block created or renamed straight in the graph already has a real id, and needs no draft form.

- **The rare case of `aperas-tree`**: <a name='id/BlockNode:00E89MA6FG002' class='aperas-anchor aperas-id'></a> It is left for drafting markdown where no id exists yet to reference. That is hand-editing without a running Apeiron service, or a new document whose parts refer to one another.
- **`aperas-id` in projected files**: <a name='id/BlockNode:00E89MA6FG003' class='aperas-anchor aperas-id'></a> These anchors stay, because the compatible link of a projection navigates by them (see [The stored form and the conversion](#id/BlockNode:00E599ZN98001)).
- **Finding the anchors to remove**: <a name='id/BlockNode:00E89MA6FG004' class='aperas-anchor aperas-id'></a> The class is what lets the removal find the `aperas-tree` anchors, rather than leaving them to accumulate (see the [Pending Tasks](../issues/linking.md#id/BlockNode:00CDBYV5A8003) of linking's issues).

- **The `name` attribute**: <a name='id/BlockNode:00CDC0D59000Z' class='aperas-anchor aperas-id'></a> It holds the address, either `<block-slug-path>` or `id/<ID>`, with the same literal-prefix convention as the link fragment. `<block-slug-path>` is the `/`-joined `slugify()` output of every segment from the document root down to the target. The author hand-writes it before ingestion, and projecting the block back to the file mirror adds the `id/<ID>` form beside it (see [Workflows](#id/BlockNode:00CDBYV4TG007)).
  
  - **A segment**: <a name='id/BlockNode:00E89MA7N8002' class='aperas-anchor aperas-id'></a> Each is `slugify()` applied to the block's own raw title text. That is a heading's raw line with its `#` markers, or at unbounded depth in a list a colon-delimited lead-in term (see the [Resolved](../issues/linking.md#id/BlockNode:00CDBYV5A800A) issues of linking).
- **The `id` attribute**: <a name='id/BlockNode:00CDC0D590010' class='aperas-anchor aperas-id'></a> This design leaves it unassigned. `name` serves anchor and fragment navigation, and `id` serves the future webapp's own management of HTML elements, a concern this document does not specify. The slug-path form could not go there anyway, since an `id` value should not contain `/` and a slug path does.

For a heading, the anchor is stripped out of the raw line before the line is used as `title`, and is kept separately (see [Workflows](#id/BlockNode:00CDBYV4TG007)), so `title` stays clean. For a list item or a paragraph, nothing is stripped, and `text` keeps the anchor unchanged where it was written, right after the lead-in colon. The block's `title` is a separate, read-only label taken from the span before the colon, and never subtracted from `text`.

- **Rationale**: <a name='id/BlockNode:00E89MAA08002' class='aperas-anchor aperas-id'></a> This is safe because the `text` of a list item or a paragraph is what is rendered back to markdown. Its `title` is not serialized on its own as a heading's is, so there is nothing to reassemble.

### Lead-In Term Detection <a name='id/BlockNode:00CDBYV4TG000' class='aperas-anchor aperas-id'></a>

A lead-in term is found by walking the block's own parsed inline structure, not by scanning raw characters. A candidate colon (`:`, or `：` for Japanese) is accepted only in plain visible text, never inside inline code or inside a `**bold**` or `*italic*` span. A rejected candidate does not end the search, which goes on to a later colon in the same text.

- **The lead-in term**: <a name='id/BlockNode:00E89MAB50002' class='aperas-anchor aperas-id'></a> The colon-delimited title that a list item or a paragraph uses in place of a heading, at unbounded depth in a list (see the [Resolved](../issues/linking.md#id/BlockNode:00CDBYV5A800A) issues of linking).
- **Inline code**: <a name='id/BlockNode:00E89MAB50003' class='aperas-anchor aperas-id'></a> The colon in `` `Kind:snowflake` `` is data, not punctuation.

Two further checks are made, and both are best-effort rather than exact.

- **Length cap**: <a name='id/BlockNode:00CDC0D598000' class='aperas-anchor aperas-id'></a> The visible, non-code text before the colon must be short, at most 10 words for a space-delimited script or 20 characters for Japanese, which has no spaces to count words by. A lead-in term is short in every real example. A colon reached only after a long run of prose is a sentence's own colon, not a lead-in delimiter.
  
  - **Length, not sentence boundaries**: <a name='id/BlockNode:00E89MADFR002' class='aperas-anchor aperas-id'></a> It was confirmed live that sentence-boundary detection alone does not tell that case apart, and only length does.
- **Space after the colon**: <a name='id/BlockNode:00CDC0D598001' class='aperas-anchor aperas-id'></a> For space-delimited scripts only. A genuine lead-in always reads "Term: rest", space included, while a technical string never wrapped in backticks, such as a bare `aperas://tree/...` URL or a `key:value` pair, almost never has a space after its colon. This catches what the inline-code exclusion cannot, a colon that is real data but not fenced as such.
  
  - **Nothing after the colon**: <a name='id/BlockNode:00E89MAENR002' class='aperas-anchor aperas-id'></a> A colon whose inline content ends there, as in a lead-in followed only by nested list children, counts as a space. There is no adjacent non-space character to be suspicious of.

- **A wrongly detected term**: <a name='id/BlockNode:00E89MACA0002' class='aperas-anchor aperas-id'></a> It is corrected as any title now is, by editing the lead-in term in the text, and there is no separate override any more (see [Milestones](../history/linking.md#id/BlockNode:00CDBZ7698003)).

Which script's rules apply is read from a `lang: en|ja|vi` frontmatter field, defaulting to `en`, for English, Japanese and Vietnamese, the first three supported. Vietnamese, like English, is space-delimited and uses the word-count cap. Only Japanese, whose prose is not space-delimited, uses the character-count cap and skips the space-after-colon check.

### Anchor-Matching Requirement for Resolution <a name='id/BlockNode:00CDBYV4TG005' class='aperas-anchor aperas-id'></a>

Finding a name-token or id match for a reference's target, by the deep-path walk or a direct id lookup, yields only a *candidate*. The candidate is accepted as the target only if it also carries a `class="aperas-anchor"` tag whose `name` equals the fragment being resolved. That tag is the heading's stashed anchor, or is found by a literal scan of a list item's or a paragraph's own `text`.

- **Ordinary anchor links**: <a name='id/BlockNode:00E89MFDEG002' class='aperas-anchor aperas-id'></a> A block nobody tagged is so never mistaken for a link target. That tells an internal reference apart from an unrelated same-page anchor link, such as `[jump to top](#top)`, now that no `[[...]]` wrapper marks the intent as one did before.
- **Scope**: <a name='id/BlockNode:00E89MFDEG003' class='aperas-anchor aperas-id'></a> The requirement applies to the fragment of a compatible link only. An `aperas://` address names its target by its scheme and needs no anchor on the target. A fragment alone that no `aperas-tree` anchor of the document carries is an ordinary markdown anchor, neither converted nor a reference (see [The stored form and the conversion](#id/BlockNode:00E599ZN98001)).
- **Discussion**: <a name='id/BlockNode:00E89MFDEG004' class='aperas-anchor aperas-id'></a> [Distinguishing a wikilink from an ordinary anchor link](../discussion/linking.md#id/BlockNode:00CDBZ76TG006).

### Full-Path Collisions <a name='id/BlockNode:00CDBYV4TG006' class='aperas-anchor aperas-id'></a>

Two blocks must never resolve to the same full `<block-slug-path>`. That is a hard authoring error, refused at write time, and not a case that needs disambiguation. Reusing a heading *title* at different tree positions is ordinary and never collides, as with two sibling sections that each have an "Overview" subheading.

- **A genuine duplicate**: <a name='id/BlockNode:00E89MFEP8002' class='aperas-anchor aperas-id'></a> Full paths differ by their distinct ancestor segments. Only two blocks at the same tree position with the same heading text give an identical full path.

- **How the refusal finds a collision**: <a name='id/BlockNode:00E7FNRH8G001' class='aperas-anchor aperas-id'></a> A write looks up the slug path of the changed block among its siblings, and for a heading renamed or a block moved into another parent, among the blocks below it too. A move inside the same parent is not checked, because the path of a block is its parent's path plus its own slug and so cannot collide there.
- **Anchor names**: <a name='id/BlockNode:00E7FNRH8G002' class='aperas-anchor aperas-id'></a> A block also answers to its anchors, so an index of anchor names, kept in step by the write layer, refuses a second block with the same name. It covers a heading's `treeAnchor` prop and a list item's or a paragraph's `text` outside a code span, and a tombstone or a removed block holds none.
- **Which writes refuse**: <a name='id/BlockNode:00E7FNRH8G003' class='aperas-anchor aperas-id'></a> Insert, update, ingest, move into another parent, retype and rename refuse a collision with `Full-slug-path collision: …` before anything is written. A retype checks the anchors of the new type for the block itself, and the path of the blocks below only when its slug changes.

## Workflows <a name='id/BlockNode:00CDBYV4TG007' class='aperas-anchor aperas-id'></a>

A cross-reference is drafted by slug path or written by id, and the conversion leaves only the id form and the `aperas-id` anchors.

Before ingestion, a cross-reference is authored by computing the target's slug path and writing it as a standard link with a `#fragment`. A hand-written `<a name="..." class="aperas-anchor aperas-tree">` anchor backs it, placed inline on the target's own line, at the end of a heading's line or right after a list item's lead-in colon (see [Anchors](#id/BlockNode:00CDBYV4T800H)). The reference may also be written as `aperas://<graph id>/<slug-path>`.

- **Conversion**: <a name='id/BlockNode:00E89MFFVG003' class='aperas-anchor aperas-id'></a> Either form is converted to the id form when the document is ingested or the text is inserted or updated. A target that does not exist yet keeps its placeholder until it does (see [The stored form and the conversion](#id/BlockNode:00E599ZN98001)).

**At ingestion**: <a name='id/BlockNode:00CDC0D598006' class='aperas-anchor aperas-id'></a> The target's node id is minted in the graph only, and nothing is written to disk yet. Projecting the block back to the file mirror adds an `<a name="id/<ID>" class="aperas-anchor aperas-id">` anchor beside its slug-path anchor. A referring link in a file keeps navigating by the slug-path anchor unchanged.

- **Placement**: <a name='id/BlockNode:00E89MFH3G002' class='aperas-anchor aperas-id'></a> The anchor is appended at the end of a heading's line. For a list item or a paragraph, it is spliced into `text` right after the lead-in colon, and the rest of `text` is left as it is.
- **Idempotent**: <a name='id/BlockNode:00E89MFH3G003' class='aperas-anchor aperas-id'></a> The anchor is spliced only if `text` does not already hold the block's own id anchor, so a second projection does not duplicate it.
- **Drafted references**: <a name='id/BlockNode:00E89MFH3G004' class='aperas-anchor aperas-id'></a> The references drafted in the document being ingested are converted to the id form, so nothing in the graph refers to the slug-path anchor after that (see [The stored form and the conversion](#id/BlockNode:00E599ZN98001)).
- **The `id` attribute**: <a name='id/BlockNode:00E89MFH3G005' class='aperas-anchor aperas-id'></a> This step does not write it, and leaves it for the webapp's own future use.

**After ingestion**: <a name='id/BlockNode:00CDBYV4TG009' class='aperas-anchor aperas-id'></a> Where the target already has a node id, a cross-reference addresses it with `aperas://id/<ID>`. That is the form that `tree`, `unfold` and `show --text` print, and the form that is stored. The compatible link with `#id/<ID>` is accepted as input and converted to it.

Once the conversion has run, the `aperas-tree` anchors are removed, leaving only `aperas-id` (see [The stored form and the conversion](#id/BlockNode:00E599ZN98001)).

**Link staleness across artifacts**: <a name='id/BlockNode:00CDC0D598009' class='aperas-anchor aperas-id'></a> A referring artifact whose text does not change can still see the resolution of its links change. The target of a link is free to change shape, by a rename, a new anchor or a first ingestion, while the referrer's text stays as it is. An artifact whose file hash is unchanged since its last ingestion is never re-ingested on its own, so nothing would re-run its link resolution against the graph's current state.

- **The retry**: <a name='id/BlockNode:00E89MFKH0002' class='aperas-anchor aperas-id'></a> `kg:ingest` closes this gap with a small mechanism. Every code a block fails to resolve is stashed on its own artifact, one `danglingRef` prop per distinct code, rewritten whole on every ingestion so that a code that stops applying disappears with it. Once the requested artifacts and the folder tree are settled, the stashed codes of every live artifact are retried against the current graph.
- **The forced re-ingest**: <a name='id/BlockNode:00E89MFKH0003' class='aperas-anchor aperas-id'></a> An artifact with at least one code that now resolves is re-ingested by force. Its own text is unchanged, so this is a refresh of link resolution and not a real re-parse, but it goes through the same reconciliation path as any other ingestion.
- **Every code form**: <a name='id/BlockNode:00E89MFKH0004' class='aperas-anchor aperas-id'></a> The retry covers every code form, including a `#fragment` link never flagged as dangling. Most of those never resolve, by design (see [Anchor-Matching Requirement for Resolution](#id/BlockNode:00CDBYV4TG005)), and they are retried silently and never warned about.
- **Under the conversion**: <a name='id/BlockNode:00E89MFKH0005' class='aperas-anchor aperas-id'></a> A reference to a target that does not exist yet is stored at once as the id of its placeholder, which the real content is meant to take over with the id unchanged (see [Ids that ingest keeps](#id/BlockNode:00E5A93WKG001)). The stored text of the referrer so needs no re-resolution for it. A fragment that matches no anchor is an ordinary markdown anchor and not a reference.
- **Discussion**: <a name='id/BlockNode:00E89MFKH0006' class='aperas-anchor aperas-id'></a> [Cross-artifact link staleness](../discussion/linking.md#id/BlockNode:00CDBZ76TR008), on why re-ingesting is not re-parsing here, and why one retry pass and not a fixed-point loop.
