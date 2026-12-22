---
description: The verbatim snapshots of the Aperas skills and the version deltas recorded on them, from v0 to the latest release.
---

# Aperas Skill — Records <a name='id/BlockNode:00E80TYAE8001' class='aperas-anchor aperas-id'></a>

The verbatim snapshots of the skills and the version deltas recorded on each, in the order they were taken, with the vertical thread of v1. `skill_drift.py` compares the skill files word for word with the latest snapshot and the deltas above it. The recorded skill units therefore stay as they were written.

## v0 SKILL.md (verbatim, 2026-09-12) <a name='id/BlockNode:00CE95MVP8001' class='aperas-anchor aperas-id'></a>

Dumped verbatim from `.claude/skills/aperas/SKILL.md` (mirrored at `skills/aperas/SKILL.md`) for easy citing and discussion while reshaping it. Frontmatter and top-matter are kept as one code block; the two numbered lists and the Reference section below are split into individually addressable items, matching the source's own structure — so a rewrite discussion can cite e.g. "item 14" as its own linkable block instead of a line number in a file that's about to move. Retitled from "Current" once v1 landed — it is the prior version now, kept for comparison, not the live one.

```
---
name: aperas
description: General discipline for working directly with the Apeiron knowledge graph via the `aperas` CLI — editing graph-first instead of hand-editing projected files, staging verified steps, writing discussion before executing a plan, wikilink syntax, renaming a tracked artifact (single or a cross-referencing set), and what to do when there's no command for something yet. Use this whenever work touches the AperasKG graph in any way — editing/updating/inserting/removing/renaming a node, adding a wikilink, or any mention of `aperas`/`kg:` commands in the context of this project — even if the user doesn't name the skill directly. Read this before `kg-doc-ingest`, which builds on it for the one-time migration of a legacy hand-written doc.
---

# aperas

Status: **v0** — factored out of `kg-doc-ingest`, which used to carry all of this before there was a second workflow needing the same practices. Everything here came from real incidents across two migration passes (`documentation.md`, then a `cli.md` → `cli-packaging.md` → `packaging.md` doc set) and the `aperas` dispatcher/packaging work that followed. Expect this to keep growing.

> **Aperas-repo insiders**: `aperas` isn't published yet. Every command below (`aperas <verb> ...`) actually runs today as `npm run aperas -- <verb> ...` from `Aperas/monorepo/`. **Delete this note once `aperas` ships as a real installed binary** (see `AperasKG/artifacts/issues/packaging.md`'s Pending Tasks — the `bin` build).
```

### Editing discipline <a name='id/BlockNode:00CE95MVP8003' class='aperas-anchor aperas-id'></a>

1. **Graph-first, always — never hand-edit a projected `.md` file.** Once an artifact is tracked, every change — a wikilink fix, new content, a rename, a retitle — goes through `aperas update`/`aperas insert`/`aperas project`, never a direct edit of the file on disk followed by re-ingesting. Hand-editing and reconciling back in is the *disk-first* direction `kg-doc-ingest` uses for a genuinely new, not-yet-tracked doc; reusing it on something already migrated is reaching for the wrong tool, not a style preference (confirmed live, caught by direct user callout: doing this once for a wikilink fix, then having to redo it through `aperas update` to actually fix the workflow).
   
   - Edit one existing block: <a name='id/BlockNode:00CE95MVP8005' class='aperas-anchor aperas-id'></a> `echo "<replacement markdown>" | aperas update <path>` (targeting the whole artifact reconciles its entire tree; targeting one block directly only touches that block).
   - Add new content: <a name='id/BlockNode:00CE95MVP8006' class='aperas-anchor aperas-id'></a> pipe markdown to `aperas insert <parent-path>`.
   - Then `aperas project <path> --flush` to bake the change back to disk.
2. **Target the smallest block that actually changed, not the whole document.** `aperas update`/`aperas insert` both work at any level — a single list item, a whole artifact. Pushing a large, already-accumulated document's *entire* content just to fix one sentence means hand-reconstructing every other block exactly (any tiny transcription slip silently tombstones+recreates that block, losing its id) — and never do this by copying an already-*projected* file's content, either: it has `<a name='id/BlockNode:...' class='aperas-anchor aperas-id'></a>` tags spliced in that are a projection artifact, not real content — piping them back in bakes them into the block's stored text as if they were prose. Look up the specific block's id (via `aperas tree --depth <n>` on that subtree, or a direct read of `AperasKG/Apeiron/BlockNode.jsonld` if you need its exact raw text — see item 8) and target *that*, however deep it is.
3. **Wikilink syntax.** The link resolver only recognizes a URL that is `[[code]]`, starts with `aperas://tree/` or `aperas://id/`, or contains a bare `#fragment`/`path#fragment`. A plain `../folder/file.md/Slug`-style reference (no `#`) renders fine as prose but is *not* a graph `Link` — `aperas backlinks` on it comes back empty. Use `[title](../folder/file.md#id/BlockNode:<ID>)`, reading the target's actual anchor id off its own already-projected file. Verify with `aperas backlinks BlockNode:<ID> --text` (query the specific target block, not the whole-document path) — and don't just trust an `aperas update`/`aperas insert` summary line's own reported link-resolution count either; a real backlink appearing is the actual proof.
4. **The bold-colon gotcha.** A list item's lead-in-term anchor placement requires the lead-in colon to sit *outside* any `**bold**` span — `**Term**:`, not `**Term:**`. A bold-wrapped colon is rejected by the lead-in detector, so anchor insertion falls through to the next plain-text colon it finds, which can splice an anchor into the middle of unrelated text (e.g. into a link's own title). Match the `**Term**:` convention already established in migrated docs.
5. **Renaming a tracked artifact.** `git mv old.md new.md`, then `aperas ingest <new-path> --track --flush` from the *same* concern set you're renaming — no need to fall back to a full, path-less sweep (that walks the *entire* `artifacts/` tree, `archive/` included, which can hit collisions in never-before-swept legacy content and has no reason to be involved in renaming one doc). Scoped rename detection matches by exact abstract-text equality against already-tracked ArtifactNodes whose recorded path vanished from disk — don't just trust the "N renamed" summary line; confirm the *identity* was actually preserved (same ids at the new path) before moving on. A file rename alone doesn't touch content: if the doc's own H1 needs retitling too, do that as its own `aperas update` targeting the H1 heading directly with `--text-only` (safe as long as it has no `.text`/`.props` of its own to lose — worth a quick check first, e.g. via a direct `BlockNode.jsonld` read). Fix any internal cross-reference paths the same way, one leaf block at a time.
6. **Renaming a set of cross-referencing docs: retitle before you rename the file.** Do every content fix first — H1 retitles, cross-reference paths — while the files are still at their old names, verify, *then* `git mv` + track each one. That order means every `aperas update`/`aperas insert` call in the content-fixing phase still resolves against paths that exist, and the file rename becomes a pure mechanical last step with nothing else riding on it.
7. **A `--after`/`--before` anchor must be a direct child of `<path>`, not a descendant two levels up.** `aperas insert <path> --after <anchor>` fails with "anchor is not a child of X" if `<path>` isn't the anchor's actual immediate parent — a heading's own text content and its nested list are two different levels (the list is the heading's child; the list *items* are the list's children, not the heading's). If unsure, check the real structure first (`aperas tree --depth <n>` on that subtree, or a direct `BlockNode.jsonld` read) rather than guessing which level to target.
8. **No raw single-node inspection command yet.** `aperas tree`/`aperas backlinks --text` only ever show a *rendered preview* (title + truncated, anchor-stripped abstract) — right for browsing, not for verifying a stored field is exactly what's about to be pushed back, or for reading a field they never show at all (`props`, `tombstonedAt`). Until `aperas show <ref>` exists (pending — see `issues/packaging.md`), fall back to a direct read of `AperasKG/Apeiron/BlockNode.jsonld`/`ArtifactNode.jsonld` (a small Python/node one-liner) for ground truth.

### Working practices <a name='id/BlockNode:00CE95MVP800F' class='aperas-anchor aperas-id'></a>

9. **Track your own view.** `aperas profile create <handle> --name "<Display Name>"`, then `aperas profile create-view <name> --profile <handle>`. Use `aperas unfold <path> --view <name> --flush` to reveal nodes you're actively working on, `aperas tree --view <name>` to render that unfolded lens, and plain `aperas tree --depth <n>` (no `--view`) for a skeletal title-only view of the whole corpus.
10. **Restart to double-check disk state.** After a batch of mutations (especially tombstones), `aperas service restart` gracefully restarts the shared ApeironNgn service (flushes, then reloads fresh from the on-disk mirror) — the clean way to confirm what you think landed on disk actually did.
11. **Stage each verified step yourself.** After a step lands clean (a stable round-trip, a rename that checked out, a reconciliation with no unexpected removals), `git add` it immediately — in both the code repo and `AperasKG/` (the graph mirror + docs). That turns the git index into a running checkpoint: if a later step goes wrong, `git restore`/`git diff` against the index recovers cleanly, no guesswork. This is staging only, never committing — `git commit` stays the user's own call. Pass `--flush` on the mutating call you're about to stage, not just at the end of a sequence — the service's own flush timer can otherwise land *after* a `git add`, so the index catches stale content and needs re-staging once the timer fires.
12. **Write discussion before executing, not after.** Once a design/plan is settled — even just agreed in chat, even a "yes, do it" reply — write it into the relevant `discussion` (or `design`/`planning`) doc *before* starting the implementation, not as a wrap-up once it's done. This applies to any nontrivial multi-step change (a refactor, a rename spanning several files, a new mechanism), not just doc migration. The reason it matters more than it seems: the conversation context a plan lives in can be compacted or cut off at any point, and a plan that only ever existed as chat turns is gone the moment that happens, with no way to resume or hand the work off from what's on disk. Caught live once (a 3-way workspace split was authorized in chat with nothing written down yet) — don't let it recur. Treat the `discussion` doc as a scratchpad, not something to only write once fully resolved: freeflow raw investigation notes into it as you go (inventory findings, open questions, even a "not yet decided" list), not just the final settled conclusion — that's what actually protects the work if context is lost mid-investigation, not just mid-plan.
13. **A heading-target `update` with no `--text-only` reconciles children too — even an empty-bodied one.** Piping just a heading line (e.g. `## Pending Tasks`, no body) to clear a heading's own stale `.text` looks like a pure retitle, but without `--text-only` it still runs the generic reconcile: 0 piped children vs. N existing ones reconciles as *all* removed, tombstoning real content (a live item planted moments earlier, in the live incident that caught this). `--text-only` is what makes a heading-text-only edit safe (item 5 already relies on this for retitles) — it overwrites just `.text`/`.title` and skips reconciliation entirely, confirmed via a direct `BlockNode.jsonld` read showing children untouched. Recovered the live incident via `git restore` on the staged `Apeiron/*.jsonld` (per item 11, only possible because the prior step had actually been staged) followed by `aperas reload -- --discard` to make the service pick the restored disk state back up. **Adding a new item into an existing list — don't target the list node at all, and get the piped line exactly right.** `aperas insert <list-id>` (or `update <list-id>`) piping a bare `- item` line reliably creates a nested list-in-list instead of a sibling item: the piped top-level list node becomes one new child of the target list, not an unwrapped item inside it — hit repeatedly across independent attempts (inserting, updating a list node directly, and once more piping a line that *included* the item's own ordinal marker, e.g. `3. **Text**`, when targeting that ordered item directly — the leading `3.` alone is enough for the parser to read the piped content as a fresh list, not plain retitle text; pipe just the bare content, never the marker). Piping plain text with *no* bullet marker at all is its own distinct failure, not a safe alternative: it creates a wrongly-typed `paragraph` node instead of a `listItem`, breaking a contiguous run into two pieces (confirmed via the actual projected output: the new entry rendered with no bullet and no indentation, sitting as a stray paragraph between two list runs).
    
    **Prefer targeting the list's *parent heading* instead**, piping the heading line plus the full corrected list (every existing item, verbatim, plus the new one) to `aperas update <heading-id>` — Stage A's exact-key matching reuses every unchanged item's id (confirmed via a direct `BlockNode.jsonld` read: `N matched` for the untouched items, only the new one shows as `added`), so nothing is lost, and there's no nested-list wart to clean up afterward. **This only works if the piped content is genuinely complete** — piping the heading line plus *only* the new item (treating it as if it were an append) silently reconciles the existing items away as removed, exactly the same failure mode as this item's first paragraph, just via a heading that already has real list children instead of folded text. Hit live doing exactly that to a 4-link Dashboard list, expecting a one-line addition to leave the other three untouched; it didn't — `0 matched, 0 added, 5 removed` was the actual summary line, not the harmless one-line diff it looked like. There is no shortcut for "just append one item" via a heading-target `update`: either supply the whole reconstructed list, or use the create-and-promote dance below.
    
    If a nested list-in-list (or a stray wrong-typed paragraph) has already happened, recovery is the same two-step dance either way: promote the real item out with `aperas insert <item-id> --after <existing-direct-child-of-the-list>`, then `aperas remove` the now-empty wrapper (or the stray paragraph directly) — or just redo the operation via the parent-heading approach above with the *complete* list this time.
14. **Freeflow documents as an unbounded tree, not a flat list of headings.** Refines item 12: give a freeflow `discussion` doc a few dedicated top-level slots right after the Dashboard — `## Open Questions`, `## Settled`, `## Checkpoints` — for whatever's concern-shaped enough to want a fixed home. **Moving an item between slots is a real move, not remove-then-insert**: `aperas insert <existing-node-path-or-id> --after/--before <anchor>` with *no* stdin piped repositions that exact node — anchor's current parent becomes its new parent, "cross-parent moves work for free" per `kgInsert.ts`'s own module doc — preserving its id, any backlinks to it, and its place in history, instead of tombstoning the original and minting a fresh one for what's conceptually the same thought. Caught live getting this backwards: promoting two Freeflow findings into a fresh `## Checkpoints` heading via `aperas remove` + `aperas insert` (piping reworded text) left two needlessly tombstoned orphans behind for a same-session relocation that a plain move would have handled with zero churn — left as a lesson rather than redone, but don't repeat it. Reach for remove+insert only when the wording is genuinely changing enough that it's not really the same item any more (an Open Questions bullet resolving into a differently-worded Settled one, say) — even then, a move followed by a separate `--text-only` edit is worth considering first, since it keeps the id and only the text actually needs to change.
    
    The reason headings are wrong for this: <a name='id/BlockNode:00CE95MVPG008' class='aperas-anchor aperas-id'></a> a heading is the tool for a *fixed, predefined* structure — the Document Topology's whole premise is that each concern doc has a small, stable set of headings regardless of how much content piles up underneath them. Markdown headings are also capped at 6 levels in principle (only the first 3 are practically usable before the nesting gets awkward), and — this is the part that's easy to miss — a raw Markdown heading has no real nesting at all: `##` vs `###` is just a number on an otherwise flat line of text; Apeiron lifts that number into a real parent-child edge, but the *source syntax* itself is dead flat. A list, by contrast, nests natively and indefinitely through indentation, which is the only structure that can grow unboundedly without the skeleton growing with it, and the only one a `TreeView`'s `aperas fold`/`unfold` has a real subtree to act on. When the Freeflow list grows long enough to clutter the view, fold its older entries by nesting them one level deeper under a wrapper item, not by giving them their own headings. Not yet exercised past a handful of entries — the folding step is a described intent, not a verified mechanism.
15. **Discussion is where all meta-info is born — not a sink for what didn't fit elsewhere.** This isn't just a filing convention; it's `AperasKG/artifacts/archive/Aperas-design.md`'s own Apeiron/Peras distinction applied to the Document Topology itself. `discussion` is the Apeiron-equivalent concern: unbound, schema-free, the Talk/discourse facet where every comment, assertion, deliberation, and reasoning trace originates, formless, before anything is decided about where — or whether — it belongs elsewhere. `design`/`issues`/`planning`/`history` are Peras: typed, crystallized projections that specific *kinds* of content get promoted into, deliberately, once a dedicated home for that kind has actually been designed. Most things never need that promotion at all. So something turning up mid-task that isn't what the task is about (a bug in the ingest engine while migrating docs, say) isn't a filing problem demanding an immediate formal home — it's supposed to start in *this* task's own `discussion` doc and simply stay there (Checkpoints if it's logged-but-parked, Freeflow if it's still being chased) for as long as no dedicated home exists, which may be indefinitely. Confirmed wrong live, in exactly this shape: two ingest/parser bugs found while drafting an unrelated doc's Task Breakdown got filed straight into `issues/packaging.md`, on the assumption that a finding needs an immediate formal home somewhere — wrong twice over, since `packaging` wasn't even the right *eventual* concern (it covers CLI build/distribution, not graph-engine parsing/reconciliation, which is really `Aperas-apeironngn-design.md`'s domain and has no live concern doc yet), and since reaching for promotion at all skipped past the point of having a discussion sink in the first place. Reverted (`aperas remove` on the wrongly-added items, `--text-only` restoring the heading's prior placeholder text) and re-homed as a Checkpoints entry with no outgoing link. The test isn't "is there an existing doc this could plausibly belong to" — it's "has a dedicated home for this actually been designed yet," and until the answer is yes, discussion is exactly where it belongs, not a waypoint.
16. **A piped `echo "..."` silently drops nested double quotes — that's bash, not `aperas`.** Content containing its own `"literal quotes"` (a quoted phrase inside prose, say) loses them when piped via `echo "<content with "nested" quotes>" | aperas update ...` — bash's own quote parsing closes the outer string at the first inner `"` and re-opens after it, dropping both marks with no error from anything. Caught live re-reading a projected dry-run: `not merely "wherever convenient"` had silently become `not merely wherever convenient`. Write content with embedded double quotes to a file first (a `python3 -c "print(...)" > /tmp/....txt` one-liner handles the escaping correctly) and `cat` that file into the command instead of an inline `echo`.
17. **A reconcile summary line's counts aren't proof new content actually landed where you can see it.** Pushing several new items into an existing list can silently match one's content onto an *already-tombstoned* leftover node's id (a stale test-probe, an earlier removed item — whatever last occupied a matchable slot) without reviving it, so it stays invisible (tombstoned children are filtered at render time) even though the summary line reports it as matched/added with no error. Caught live: a Resolved-section push reported plausible counts, but the projected dry-run showed one fewer visible bullet than pushed. `aperas project <path> --dry-run` and actually counting what's visible is the only real check — not the mutating command's own summary. Recovery is a direct `BlockNode.jsonld` read to find which id silently absorbed the missing content, then clearing its `tombstonedAt` directly (no CLI verb for this yet).
18. **Work the graph, not a folder of files — dense linking, deep read, deep write, and an active view are the actual point, not optional polish.** `AperasKG/artifacts/archive/Aperas-design.md`'s own philosophy names this directly: *dense linking* (everything related gets linked, either directly — A references B — or indirectly, via a discussion that talks about both), *deep read* (examining a block means reading its linked blocks too, not just its sub-blocks, and checking backlinks once the search scope widens), and *deep write* (updating a block means checking its backlinks and forward links to update what's related, not leaving them stale). Skipping all three and just reading/writing one doc at a time — however carefully — is using Aperas like a folder of markdown files pulled out book by book, memory standing in for the graph's own crosslinks; the graph's whole advantage over that is structural, not something extra to layer on once the "real" work is done. Caught live, three ways in one sitting: (1) closed out a gap in `list-consumption.md` that directly resolved a gap filed in `treeview.md`, and a second gap sitting right next to it, without ever linking the two docs together — a real wikilink existed one hop away (the origin `discussion/archive-migration.md` entry both gaps trace back to) and was never followed or backfilled; (2) declared "no causal story" for a stale-looking bug without first checking `aperas backlinks` on it, which would have shown zero backlinks — itself evidence the report may never have been reproduced, not just unexplained; (3) a `--view <name>` created early in a session and never touched again silently goes stale — it still answers `aperas tree --view <name>`, just showing whatever was unfolded during a *previous* task, and nothing warns that it no longer reflects current work. Concretely: before answering "why"/"is this related to X" from memory, run `aperas backlinks <id> --text` and follow at least one hop of any link already on the block; before closing an issue a design/fix resolves, link the two directly (both directions, not just the direction that happened to get written first); and `aperas unfold <path> --view <name>` whatever you're actually working on *as* you start it, not as an afterthought — a view left pointing at last session's work is worse than no view, since it looks current without being current.

### Reference <a name='id/BlockNode:00CE95MVPG00D' class='aperas-anchor aperas-id'></a>

- `AperasKG/artifacts/design/linking.md` is the canonical spec for the addressing/anchor/wikilink syntax referenced in items 3 and 4 — read it when a link isn't resolving and the reason isn't obvious.
- `AperasKG/artifacts/design/documentation.md` describes the concern taxonomy (design/issues/planning/history/discussion) these docs get sorted into, and the Freeflow-document pattern item 12 above is built on.

## v1 SKILL.md (verbatim, 2026-09-13) <a name='id/BlockNode:00CF46W4Q8001' class='aperas-anchor aperas-id'></a>

Dumped verbatim from `skills/aperas/SKILL.md` (reached by symlink from `.agents/skills/` and `.claude/skills/`), the same way [v0](#id/BlockNode:00CE95MVP8001) was — a copy rather than a live projection, deliberately, so successive versions sit side by side and what a restructure *drops* stays findable. That is not hypothetical: v0's presence here is the only reason item 18's third trigger was found missing from v1. Frontmatter and top-matter are kept as one code block; section headings are demoted one level so every item below stays individually addressable.

```
---
name: aperas
description: Working directly with the Apeiron knowledge graph via the `aperas` CLI — the graph is the source and the `.md` files under `artifacts/` are projections of it, so every change goes through the CLI rather than a file edit. Covers traversal-first reading (deep read/deep write/dense linking), the edit loop, citation direction, staging, wikilink and anchor syntax, renaming, and the current tool gaps. Use this whenever work touches the AperasKG graph in any way — editing/updating/inserting/removing/renaming a node, adding a wikilink, or any mention of `aperas`/`kg:` commands in this project — even if the user doesn't name the skill. Read this before `kg-doc-ingest`, which covers getting existing text *into* the graph.
---

# aperas

Status: **v1** — restructured from a flat, incident-ordered list of eighteen items into four levels, abstract to concrete. Content is unchanged except where marked superseded; the arrangement was the defect. Concern docs: `AperasKG/artifacts/{design,issues,planning,history,discussion}/aperas-skill.md`.

> **Aperas-repo insiders**: `aperas` isn't published yet. Every command below (`aperas <verb> ...`) actually runs today as `npm run aperas -- <verb> ...` from `Aperas/monorepo/`. **Delete this note once `aperas` ships as a real installed binary** (see `AperasKG/artifacts/issues/packaging.md`'s Pending Tasks — the `bin` build).
```

### How to read this <a name='id/BlockNode:00CF46W4QG001' class='aperas-anchor aperas-id'></a>

Four levels, each following from the one above:

1. **Philosophy** — what the graph *is*. Everything else is a consequence.
2. **Orientation** — what reading and writing *mean* here.
3. **Discipline** — how to behave once oriented.
4. **Mechanics** — how to type it.

Read top-down. Stopping after Orientation should already leave you acting correctly in the ordinary case; starting at Mechanics gives you a list of gotchas with nothing to hang them on. An item sits at the level that explains *why* it is true, not the level where it was first noticed.

Each item is marked **[current]**, **[superseded]** (the cause has since been removed — kept so the old advice isn't re-derived), or **[unverified]** (described, not yet confirmed live).

#### Scope <a name='id/BlockNode:00CF46W4QG008' class='aperas-anchor aperas-id'></a>

This skill owns *working the graph*. `kg-doc-ingest` owns *getting existing text into it* — tracking, ingesting, round-trip verification. Anything that is a fact about this project rather than about the tooling belongs in a concern doc under `AperasKG/artifacts/`, which this skill only points at.

Note the boundary is by subject, not by timing: <a name='id/BlockNode:00CF46W4QG009' class='aperas-anchor aperas-id'></a> a genuinely new document needs no disk authoring at all (see *Sketching a structure*, Mechanics). What is ruled out is authoring a *finished* document on disk and reconciling it back in.

---

### 1. Philosophy <a name='id/BlockNode:00CF46W4QG00B' class='aperas-anchor aperas-id'></a>

**The Apeiron is the source; the `.md` files under `artifacts/` are shadows it casts.** [current]

A projection can be regenerated from the graph at any time. It is never the place a change is made. Editing a projection to change the graph is mistaking the shadow for the thing casting it — and it can appear to work, because the file looks right afterwards, while the source is untouched or gets reconciled back into a shape nobody chose.

The graph's substance is nodes *and the links between them*. A node's meaning is not carried by its own text alone; it is constituted by what it links to, what links back, and where it sits among its siblings and its thread.

Every rule below is downstream of this. "Graph-first, always" is its first consequence, not an independent instruction.

**Worked example — the same task, both ways.** Asked whether two docs cross-referenced each other, one session reached for `grep` over the projected `.md` files plus a raw `BlockNode.jsonld` read. It took several steps, produced an answer, and still had to be redone — because the question was about link structure, which exists in the source and only *appears* in the shadow. Redone properly it was one command:

```bash
aperas backlinks BlockNode:00CE1GW638007 --text
# → "No backlinks found."
```

That is the whole answer, from the source, in one call. Searching projections for structure that only exists in the graph is the same category error as editing them — one level down.

---

### 2. Orientation <a name='id/BlockNode:00CF46W4QG00K' class='aperas-anchor aperas-id'></a>

**Traversal is the primary mode of work, not a check appended to it.** [current] Reading means following links; writing means placing them.

`archive/Aperas-design.md`'s Multi-Agent Projection Pattern names these as the architecture's own capabilities. They are crystallized practice rather than theory — but the practice predates this system, coming from years of real knowledge-graph work in Logseq and carried in as design instead of being rediscovered here. That this system has barely exercised them yet is a fact about its infancy, not their standing.

#### Deep read runs in two directions <a name='id/BlockNode:00CF46W4QG00N' class='aperas-anchor aperas-id'></a>

They answer different questions, and the tool surface already carves them apart:

- **Forward and downward — deeper *content*.** A block's children and its outgoing links: what it is made of and what it refers to. This is what an ordinary read wants, and it is why `aperas unfold <ref>` previews children *and* forward links together — both are content, in the same sense.
- **Backward — deeper *context*.** Who depends on this block, who cites it, what surrounds it. `aperas backlinks <id> --text` stands alone as a command because it is the other axis. Reach for it when the decision is harder than reading: editing, or an investigation whose scope has widened.

**Deep write is inherently backward.** [current] What a change breaks is only answerable from the citing side. Updating a block means checking its backlinks and forward links and updating what the change has made stale — not leaving them to rot.

**Dense linking is the precondition for both.** [current] Everything related gets linked, directly (A references B) or indirectly (a discussion node that talks about both). A sparsely linked graph gives deep read nothing to descend into and deep write nothing to follow. Linking is constitutive here, not tidiness.

**Keep an active view, and keep it current.** [current] Set one up once:

```bash
aperas profile create <handle> --name "<Display Name>"
aperas profile create-view <name> --profile <handle>
```

Then `aperas unfold <path> --view <name> --flush` whatever you are working on *as* you start it, `aperas tree --view <name>` to render that lens, `aperas fold` to collapse a subtree again, and plain `aperas tree --depth <n>` (no `--view`) for a skeletal title-only map of the whole corpus.

A view created early and never touched again still answers `aperas tree --view <name>`, showing whatever was unfolded during a previous task, with nothing warning you it is stale — worse than no view, because it looks current without being current.

**Worked example — a traversal, start to finish.**

```bash
aperas unfold BlockNode:00CE0HD0HG007 --view my-view --flush
# → the block's own text, plus each forward link previewed:
#   │ ...Link... [[wikilink]] → BlockNode:00CE1GW638002  ## Open Issues  [+6]
aperas unfold BlockNode:00CE1GW638002 --view my-view --flush
# → that heading's children, one of which is the block actually being looked for
```

Two commands, each one hop. The content axis, followed until it arrives.

---

### 3. Discipline <a name='id/BlockNode:00CF46W4QG012' class='aperas-anchor aperas-id'></a>

#### The edit loop <a name='id/BlockNode:00CF46W4QG013' class='aperas-anchor aperas-id'></a>

The shape of nearly every real task:

1. **Orient before touching anything — content first, context when the decision is hard.** Start with `aperas unfold <ref>` for children and forward links. Escalate to `aperas backlinks <id> --text` for context. Editing always qualifies, because step 5 cannot work without it.
2. **Locate the smallest block that actually changed.** [current] Not the artifact, not the enclosing heading: the leaf whose content is wrong. `aperas update`/`aperas insert` work at any level, and targeting something larger means hand-reconstructing every unchanged sibling exactly — where one transcription slip silently tombstones that block and mints a fresh id in its place. **Never reconstruct by copying from an already-*projected* file**: it has anchor tags spliced in that are a projection artifact, not content, and piping them back bakes them into the block's stored text as prose.
3. **Edit graph-first.** [current] Pipe replacement content to `aperas update <id>`; `aperas insert` for genuinely new content; a stdin-less `insert` to *move* a node rather than recreate it. Never a direct edit of the file on disk followed by re-ingesting — that is `kg-doc-ingest`'s disk-first direction, correct only for text not yet in the graph. (Caught live by direct user callout: doing this once for a wikilink fix, then having to redo it through `aperas update` to actually fix the workflow.)
4. **Verify by traversal, not by the summary line.** [current] A reconcile count reports what the command *believes* it did. Proof is a backlink that actually resolves, or `aperas project <path> --dry-run` where the content is actually visible. A push can silently match new content onto an already-tombstoned node's id without reviving it, so it stays invisible while the summary reports it as added — caught live when a Resolved section rendered one fewer bullet than was pushed.
5. **Deep write — follow what the change made stale.** Check backlinks and forward links; update what now disagrees.
6. **Project, then stage.** `aperas project <path> --flush`, then `git add` immediately.

#### Stage each verified step <a name='id/BlockNode:00CF46W4QR005' class='aperas-anchor aperas-id'></a>

[current] After a step lands clean, `git add` it — in both the code repo and `AperasKG/`. The index becomes a running checkpoint: if a later step goes wrong, `git restore`/`git diff` against it recovers cleanly. **Staging only, never committing** — `git commit` stays the user's call. Pass `--flush` on the mutating call you are about to stage, not just at the end of a sequence; the service's own flush timer can otherwise land *after* a `git add`, leaving the index holding stale content.

This is not bookkeeping. Recovering a live incident that tombstoned real content was only possible because the prior step had actually been staged.

#### Write discussion before executing, not after <a name='id/BlockNode:00CF46W4QR007' class='aperas-anchor aperas-id'></a>

[current] Once a plan is settled — even just agreed in chat, even a "yes, do it" — write it into the relevant `discussion` doc *before* starting, for any nontrivial multi-step change. The conversation a plan lives in can be compacted or cut off at any point, and a plan that only ever existed as chat turns is gone the moment that happens, with no way to resume or hand it off from what is on disk. Caught live once: a 3-way workspace split authorized in chat with nothing written down.

Treat the discussion doc as a scratchpad, not something to write only once resolved. Freeflow raw investigation notes into it as you go — inventory findings, open questions, a "not yet decided" list. That is what protects the work if context is lost mid-*investigation*, not just mid-plan.

#### Move a node; don't remove and recreate it <a name='id/BlockNode:00CF46W4QR009' class='aperas-anchor aperas-id'></a>

[current] `aperas insert <node-id> --after/--before <anchor>` with **no stdin piped** repositions that exact node — the anchor's current parent becomes its new parent, cross-parent moves included. It preserves the id, every backlink to it, and its place in history.

Reach for remove+insert only when the wording is changing enough that it is genuinely not the same item any more — and even then, a move followed by a separate `--text-only` edit keeps the id while changing only what actually changed. Caught live getting this backwards: promoting two findings into a new section via `remove` + `insert` left two needlessly tombstoned orphans behind, for a relocation a plain move would have handled with zero churn.

#### Citation direction <a name='id/BlockNode:00CF46W4QR00B' class='aperas-anchor aperas-id'></a>

[current] The concerns form an abstraction gradient — `design` most abstract, `discussion` least, `issues`/`planning`/`history` between. A citation may point **up** the gradient or **sideways** freely. It may not point **down**: a design block does not reference a discussion block, for the same reason a node carries a parent pointer rather than a list of children.

The one sanctioned exception is a designated index — a design doc's own `# Context` section, which exists precisely to index its concern's other facets, one link each. That is a single structurally-privileged reference, not citations scattered through the body.

#### Promotion links at the origin <a name='id/BlockNode:00CF46W4QR00D' class='aperas-anchor aperas-id'></a>

[current] The rule above has a corollary that has to be acted on in the same breath as a promotion. When a finding crystallizes *up* out of `discussion` into `issues`/`design`/`planning`/`history`, the new entry cannot cite the discussion entry it came from — that is a down-citation. So the link is added at the **origin** instead: the discussion entry gains "promoted to `issues/<concern>.md`" with a real wikilink, pointing up. The provenance then surfaces from the new entry's side for free, as a backlink.

Do it at the moment of promotion, not as a later tidying pass. A formal doc whose entries paraphrase confirmed findings without linking them reads as complete from its own side — nothing about it looks unfinished — while `aperas backlinks` on every one of its entries returns nothing, and the provenance survives only in the head of whoever filed it. Caught live: seven issues compiled into a new concern doc from findings recorded across four different discussion docs, every origin left unlinked, noticed only by direct user callout.

This is the topology half of crystallization (`design/aperas-skill.md`): <a name='id/BlockNode:00CF46W4QR00F' class='aperas-anchor aperas-id'></a> a relationship first mediated by a discussion node becomes a direct citation once it proves load-bearing. Link density is the product of that lifecycle, which is why `discussion` is where it gets paid for.

#### Discussion is where meta-info is born <a name='id/BlockNode:00CF46W4QR00G' class='aperas-anchor aperas-id'></a>

[current] Not a sink for what didn't fit elsewhere. `discussion` is the Apeiron-equivalent concern: unbound, schema-free, where every comment, assertion and reasoning trace originates before anything is decided about where — or whether — it belongs elsewhere. `design`/`issues`/`planning`/`history` are Peras: typed projections that specific *kinds* of content get promoted into, once a dedicated home for that kind has actually been designed. Most things never need promoting at all.

So something surfacing mid-task that isn't what the task is about — an engine bug found while migrating docs, say — starts in *this* task's discussion doc and stays there for as long as no dedicated home exists, possibly indefinitely. The test is not "is there an existing doc this could plausibly belong to" but "has a dedicated home for this actually been designed yet". Confirmed wrong live: two parser bugs were filed straight into `issues/packaging.md` on the assumption a finding needs an immediate formal home — wrong twice over, since packaging wasn't even the right eventual concern, and since reaching for promotion skipped the point of having a discussion sink at all.

See `design/documentation.md` for the concern taxonomy and the Freeflow document shape (an unbounded *list*, not a growing set of headings).

---

### 4. Mechanics <a name='id/BlockNode:00CF46W4QR00M' class='aperas-anchor aperas-id'></a>

This section describes the usage of the `aperas` CLI. For detailed syntax, see `aperas --help` and `aperas <verb> --help`.

#### Paths <a name='id/BlockNode:00CF46W4QR00N' class='aperas-anchor aperas-id'></a>

[current] Paths passed to `aperas project`/`ingest`/etc. resolve relative to the graph's `artifacts` root defined in `aperas.config.json`, e.g., `discussion/foo.md` relative to `AperasKG/artifacts/`, **not** the repo-relative `AperasKG/artifacts/discussion/foo.md` that `git status` and `find` print. The repo-relative form fails with "No ingested ArtifactNode or FolderNode found".

#### Wikilink syntax <a name='id/BlockNode:00CF46W4QR00P' class='aperas-anchor aperas-id'></a>

[current] The resolver only recognizes a URL that is `[[code]]`, starts with `aperas://tree/` or `aperas://id/`, or contains a bare `#fragment`/`path#fragment`. A plain `../folder/file.md/Slug` reference (no `#`) renders fine as prose but is **not** a graph `Link` — `aperas backlinks` on it comes back empty. Use `[title](../folder/file.md#id/BlockNode:<ID>)`.

Verify with `aperas backlinks BlockNode:<ID> --text` against the specific target block, not the whole-document path. Do not trust a command's own reported link-resolution count; a real backlink appearing is the proof. A link written without a `#fragment` silently creates nothing at all, and the ingest summary will not mention it.

#### Anchor placement — the bold-colon rule <a name='id/BlockNode:00CF46W4QR00R' class='aperas-anchor aperas-id'></a>

[current] A list item's lead-in colon must sit *outside* any bold span: `**Term**:`, never `**Term:**`. A bold-wrapped colon is rejected by the lead-in detector, so anchor insertion falls through to the next plain-text colon it finds — which can splice an anchor into the middle of unrelated text, such as a link's own title.

#### Sketching a structure <a name='id/BlockNode:00CF46W4QR00S' class='aperas-anchor aperas-id'></a>

[current] A new heading or subtree can be built directly in the graph, with no disk authoring: create a placeholder node with `aperas resolve --create-holder <path> --titles <title> [<title>...]`, then *fill* the real content in with `aperas update` and `aperas insert`. This is why a genuinely new document never requires the disk-first path.

#### `--after`/`--before` anchors <a name='id/BlockNode:00CF46W4QR00T' class='aperas-anchor aperas-id'></a>

[current] The anchor must be a **direct child** of `<path>`, not a descendant. `aperas insert <path> --after <anchor>` fails with "anchor is not a child of X" otherwise. A heading's own text and its nested list are two different levels. Check the real structure first — `aperas tree --depth <n>`, or `scripts/show_node.py --children <ref>` — rather than guessing.

Be aware this failure is not clean: <a name='id/BlockNode:00CF46W4QR00V' class='aperas-anchor aperas-id'></a> the new nodes are hydrated into the store *before* the anchor is validated, so a rejected insert leaves live orphans in memory that can collide with your retry. `aperas reload -- --discard` clears them.

#### Updating a heading — `--text-only` <a name='id/BlockNode:00CF46W4QR00W' class='aperas-anchor aperas-id'></a>

[current] A heading-target `update` **without** `--text-only` reconciles children too, even from an empty body: piping just `## Pending Tasks` with no body reconciles 0 piped children against N existing ones as *all removed*, tombstoning real content. `--text-only` overwrites just `.text`/`.title` and skips reconciliation entirely — that is what makes a retitle safe.

#### Adding an item to an existing list <a name='id/BlockNode:00CF46W4QR00X' class='aperas-anchor aperas-id'></a>

[current] Target the list's **parent heading** — `aperas update <heading-id>` — and pipe the heading line plus the *complete* corrected list, every existing item verbatim plus the new one. Exact-key matching reuses every unchanged item's id (`N matched`, only the new one `added`).

**This only works if the piped content is genuinely complete.** Piping the heading plus *only* the new item reconciles the existing ones away as removed. Hit live on a 4-link Dashboard expecting a one-line addition: the actual summary was `0 matched, 0 added, 5 removed`.

For an **ordered** list this is the only safe route, because a freshly inserted item becomes its own run-leader and can restart the numbering rather than continuing it.

For an unordered list, `aperas insert <parent> --after <existing-item>` piping a bare `- item` line is safe. [superseded — was previously unsafe] It used to create a nested list-in-list; the list-consumption migration removed every live `list`-typed node, so there is no longer a list node to mistakenly target. The old create-and-promote recovery dance — `aperas insert <item-id> --after <existing-direct-child-of-the-list>` to promote the real item out, then `aperas remove` the emptied wrapper — is therefore only needed for pre-existing warts, not new work.

Two input rules still apply: <a name='id/BlockNode:00CF46W4QR011' class='aperas-anchor aperas-id'></a> pipe the bare content, **never** the ordinal marker (a leading `3.` alone makes the parser read it as a fresh list), and **never** plain text with no bullet marker (it parses as a `paragraph`, breaking a contiguous run in two).

Known cosmetic consequence: <a name='id/BlockNode:00CF46W4QR012' class='aperas-anchor aperas-id'></a> a freshly inserted item carries its own explicit `orderedList`/`startIndex`, marking it a run-leader and rendering a spurious blank line before it. Not corruption — see `issues/list-consumption.md`.

#### Renaming <a name='id/BlockNode:00CF46W4QR013' class='aperas-anchor aperas-id'></a>

[current] **One artifact**: `git mv old.md new.md`, then `aperas ingest <new-path> --track --flush` scoped to that concern set — not a full path-less sweep, which walks the entire `artifacts/` tree including `archive/` and can hit collisions in never-swept legacy content. Rename detection matches by exact abstract-text equality against tracked ArtifactNodes whose recorded path vanished. Don't trust the "N renamed" summary; confirm the ids actually survived at the new path.

A file rename touches no content. If the H1 needs retitling too, that is a separate `aperas update` on the H1 with `--text-only`.

**A set of cross-referencing docs**: <a name='id/BlockNode:00CF46W4QR015' class='aperas-anchor aperas-id'></a> do every content fix first — H1 retitles, cross-reference paths — *while the files are still at their old names*, verify, then `git mv` each. That way every call in the content-fixing phase resolves against paths that still exist, and the rename becomes a purely mechanical last step.

#### Shell quoting <a name='id/BlockNode:00CF46W4QR016' class='aperas-anchor aperas-id'></a>

[current] A piped `echo "..."` silently drops nested double quotes — that is bash, not `aperas`. Bash closes the outer string at the first inner `"` and reopens after it, dropping both marks with no error from anything. Caught live: `not merely "wherever convenient"` had silently become `not merely wherever convenient`. Write content containing double quotes to a file first and `cat` it in.

#### Service state <a name='id/BlockNode:00CF46W4QR017' class='aperas-anchor aperas-id'></a>

[current] `aperas service restart` flushes and reloads from the on-disk mirror — the clean way to confirm what you think landed actually did. `aperas reload -- --discard` throws away in-memory state and re-reads disk, which is the recovery when a failed call has left orphans behind.

If the service has died, an unflushed mutation is gone. Flushing per step (above) is what makes this survivable.

#### Inspecting raw node state <a name='id/BlockNode:00CF46W4QR019' class='aperas-anchor aperas-id'></a>

[current] `aperas tree`/`backlinks --text`/`unfold` all show a *rendered preview* — title plus truncated, anchor-stripped abstract. For a field they never show (`props`, `tombstonedAt`) or for a block's exact stored text, use the bundled reader rather than writing another one:

```bash
scripts/show_node.py <ref>                 # full record: props, tombstonedAt, parent, children, links
scripts/show_node.py --text <ref>          # exact stored text, undecorated
scripts/show_node.py --children <ref>      # direct children, tombstoned ones marked
scripts/show_node.py --grep PATTERN [-i]   # full-text search — there is no `aperas search`
scripts/show_node.py --artifact <ref>      # which artifact a block lives in
```

Refs take a bare snowflake or a full id. It is read-only, and it locates `AperasKG/Apeiron/` itself.

`--text` is the one that matters before an edit: <a name='id/BlockNode:00CF46W4QR01C' class='aperas-anchor aperas-id'></a> redirect it to a file, change only what needs changing, and `cat` that back into `aperas update`. That keeps the untouched part of a block byte-identical instead of retyped from a preview — which is what step 2 of the edit loop warns about, since a transcription slip silently tombstones the block and mints a new id.

This is a staging area, not the fix: <a name='id/BlockNode:00CF46W4QR01D' class='aperas-anchor aperas-id'></a> the real gap is tracked in `issues/treeview.md` ("No raw single-node inspection command"), whose proposed resolution is an `aperas show <ref>` verb. `--children` marking tombstones is likewise standing in for `unfold`'s missing marker.

Specifically, **`unfold` does not mark tombstoned children** while `tree --view` appends `(tombstoned)`, so a tombstoned leftover can read as live data under `unfold`. Tracked in `issues/treeview.md`.

#### Full-text search — grep the raw store directly <a name='id/BlockNode:00CF46W4QR01F' class='aperas-anchor aperas-id'></a>

[current] `show_node.py --grep` works, but a plain `grep -n -C3 '<pattern>' AperasKG/Apeiron/BlockNode.jsonld` is faster and shows more: one command, the complete untruncated `text` (the script's own preview caps at 90 chars), and it also works over `ArtifactNode.jsonld` for an artifact's own title/abstract — which `--grep` never scans, since it only iterates blocks. This is not the shadow-grepping mistake the Philosophy example warns about: `Apeiron/*.jsonld` is the on-disk mirror of the graph itself, not the rendered `artifacts/*.md` projection, so grepping it is reading the source, not the shadow.

A hit is a candidate id, not proof of anything. Confirmed live: a node's field order is `@id, @type, [props], [tombstonedAt], title, text, parent, type, children`, and `props` is variable-length — so `tombstonedAt`'s distance from a `text` match shifts per node, and no fixed `-C<n>` window can be trusted to surface it. Treat every match as an id to hand to `aperas` (`unfold`/`tree`/`backlinks --text`) for the actual live/tombstoned status, parent, and links: grep finds the nodes, `aperas` deals with them.

---

### Reference <a name='id/BlockNode:00CF46W4QR01J' class='aperas-anchor aperas-id'></a>

- `AperasKG/artifacts/design/linking.md` — canonical spec for addressing, anchors and wikilink syntax. Read it when a link isn't resolving and the reason isn't obvious.
- `AperasKG/artifacts/design/documentation.md` — the concern taxonomy and the Freeflow document shape.
- `AperasKG/artifacts/design/aperas-skill.md` — this skill's own design: <a name='id/BlockNode:00CF46W4QR01N' class='aperas-anchor aperas-id'></a> the four levels, citation direction, and how items enter (incident → freeflow → confirmed → promoted to the level that explains it).
- `archive/Aperas-design.md` — the founding philosophy: <a name='id/BlockNode:00CF46W4QR01P' class='aperas-anchor aperas-id'></a> Apeiron/Aperas/Peras, deep read and deep write, Meta-Aperas.

#### Open tool gaps <a name='id/BlockNode:00CF46W4QR01Q' class='aperas-anchor aperas-id'></a>

Tracked in the graph rather than accumulating here: raw single-node inspection and `unfold`'s missing tombstone marker (`issues/treeview.md`); non-transactional writes leaving in-memory orphans, and `extractAnchorNames` treating a quoted example anchor as a real name claim (`discussion/aperas-skill.md`).

## Vertical thread (v1) — which principles are realized below <a name='id/BlockNode:00CF4D9XT0001' class='aperas-anchor aperas-id'></a>

Each of v1's Philosophy and Orientation principles was walked deliberately, in order, and matched against every Discipline and Mechanics item that operationalizes it. An entry below records a principle that has at least one realizer. A principle with **no entry, and therefore no backlinks, is unrealized** — that absence is a measurement, not an oversight, since the whole set was walked. The edges live here as mediating nodes rather than in the snapshot itself, because the snapshot has to stay verbatim to remain comparable across versions.

- **[The graph's substance is nodes *and* the links between them](#id/BlockNode:00CF46W4QG00D)** is realized by [Move a node; don't remove and recreate it](#id/BlockNode:00CF46W4QR009) — preserving the id is what preserves the links — and by [Citation direction](#id/BlockNode:00CF46W4QR00B), whose parent-pointer reasoning is the same principle applied to which way a reference may run.
- **[The Apeiron is the source; the `.md` files are shadows](#id/BlockNode:00CF46W4QG00B)** is realized by [the edit loop](#id/BlockNode:00CF46W4QG013), whose step 3 (edit graph-first) and step 6 (project, then stage) are the principle turned into an order of operations.
- **[Forward and downward — deeper content](#id/BlockNode:00CF46W4QG00P)** and **[backward — deeper context](#id/BlockNode:00CF46W4QG00Q)** are both realized by [the edit loop](#id/BlockNode:00CF46W4QG013)'s step 1, which splits orienting into exactly those two moves and says when to escalate from one to the other.
- **[Deep write is inherently backward](#id/BlockNode:00CF46W4QG00R)** is realized by [the edit loop](#id/BlockNode:00CF46W4QG013)'s step 5, follow what the change made stale.
- **[Dense linking is the precondition for both](#id/BlockNode:00CF46W4QG00S)** is realized by exactly one item, [Promotion links at the origin](#id/BlockNode:00CF46W4QR00D), and only for the single case of a finding crystallizing up out of discussion. Note what that means: a principle asserted as the precondition for *both* deep read and deep write has one narrow realizer, added 2026-09-13 — before that edit it had none at all. This is the gap that prompted the experiment, surfacing as thinness rather than absence only because it was partially patched a day earlier.

- **Grounding that exits the level structure — the forward-side signal**: <a name='id/BlockNode:00CF4MBFQG001' class='aperas-anchor aperas-id'></a> [Promotion links at the origin](#id/BlockNode:00CF46W4QR00D) names its own explanation as crystallization's topology axis, but the only statement of it is [in the design doc](../design/aperas-skill.md#id/BlockNode:00CEA5Y5JG00J), not at any Philosophy or Orientation level of the skill itself. A Discipline item grounded outside the level structure is the detectable form of a *missing* principle: querying backlinks can never surface it, since a principle with no node has no empty result to return, but the realizer's forward link points somewhere and that somewhere is measurable. Read from this side, the gap is "an item whose explanation is off-level," which is exactly the defect — a reader meeting the rule never meets what makes it true.

- **Threading v1.1's additions onto the v1 base** — the same walk, re-run across the delta, which is what the snapshot-plus-delta shape is for. Two zeroes closed, one new principle grounded:
  
  - **[Keep an active view, and keep it current](#id/BlockNode:00CF46W4QG00T)** — the experiment's zero — is now realized by [A view is per-task, not per-session](#id/BlockNode:00CF4QNX00005), with the mechanics in [Comparing distant docs](#id/BlockNode:00CF4QNX00007). The finding closed in the version immediately after the query that produced it.
  - **[Dense linking is the precondition for both](#id/BlockNode:00CF46W4QG00S)** gains three realizers beyond the single narrow one it had: [edit loop step 5 rewritten](#id/BlockNode:00CF4QNWZR004), which restores the trigger v1 dropped from v0's item 18; [the dense-linking pass](#id/BlockNode:00CF4QNX00002) for the deliberate wide-radius case; and [Comparing distant docs](#id/BlockNode:00CF4QNX00007) for the commands. Presence was never the issue here — thinness was, and thinness is what changed.
  - **The maturation principle** ([Philosophy](#id/BlockNode:00CF4QNWZR002), [Orientation](#id/BlockNode:00CF4QNWZR003)) is the node whose absence the forward-side query detected. Now that it exists on-level, [Promotion links at the origin](#id/BlockNode:00CF46W4QR00D) grounds upward inside the skill rather than sideways into the design doc — [recorded as its own delta](#id/BlockNode:00CF4QNX00001). The off-level grounding that made the gap detectable is itself what got repaired.
  - Worth noting what this cost: <a name='id/BlockNode:00CF4R3C78005' class='aperas-anchor aperas-id'></a> seven additions, four thread entries, all hand-written, and the graph proposed none of it. Re-threading is per-minor-version recurring work, which is the standing argument for an edge being a first-class thing rather than prose that happens to contain links.

- **Grounding the recall machinery — the three zeroes the forward audit returned**: <a name='id/BlockNode:00CF5ZK3ZG001' class='aperas-anchor aperas-id'></a> [the drift check](#id/BlockNode:00CF5GV8FR001) and [the `Supersedes` marker](#id/BlockNode:00CF5N94NR001) were Mechanics items with no principle above them, which is why they read as handy utilities rather than as something the skill requires. They now realize **[nobody working this graph will remember](#id/BlockNode:00CF5ZE1S0002)** — a record that must be consulted to be useful protects nothing, so what the philosophy demands is machinery that interrupts rather than machinery that waits to be asked. Both are instances of exactly that: one reports an omission unbidden, the other lets the report distinguish a deliberate rewrite from a silent loss.
  
  - **Its companion** — [a look-it-up rule is only half a discipline](#id/BlockNode:00CF5ZE1S0003) — grounds why the read-side instruction was declined rather than added. Doing the work and recording the work are two separate acts here, and only a comparison against the world outside the graph can see the second one missing. That principle is what the drift check implements.
  - **Both zeroes were found forward**, from the realizer's empty grounding, where "keep an active view" was found backward from the principle's empty backlinks. Two directions, two defect shapes, one walk — and the second one was only available because a one-directional query had already been caught being one-directional.

## v1.1 additions — delta on the v1 snapshot <a name='id/BlockNode:00CF4QNWZR001' class='aperas-anchor aperas-id'></a>

Threaded onto [the v1 snapshot](#id/BlockNode:00CF46W4Q8001) rather than snapshotted afresh: a snapshot is taken at a major version, and minor versions are recorded as deltas against it, so the base stays stable and what changed stays legible without duplicating the whole document each time. Each addition below is verbatim and individually addressable, which is what lets [the vertical thread](#id/BlockNode:00CF4D9XT0001) extend across the two.

### Philosophy — the maturation principle <a name='id/BlockNode:00CF4QNWZR002' class='aperas-anchor aperas-id'></a>

**That substance matures; it does not merely accumulate.** [current] Both axes run the same direction — Apeiron toward Peras, unbounded toward bounded. On the **content** axis, prose hardens from formless discussion into typed design, issues, planning, history. On the **topology** axis, a relationship first exists *indirectly*, mediated by a discussion node that cites both ends and carries the judgment in its own text; once it proves load-bearing it crystallizes into a *direct* citation, and the mediating node's job is done. Link density is the residue of that lifecycle, which is why it reads as maturity from outside rather than as tidiness — and why `discussion` is where the cost of it gets paid.

### Orientation — link maturity <a name='id/BlockNode:00CF4QNWZR003' class='aperas-anchor aperas-id'></a>

**A link is placed at the maturity the relationship has earned.** [current] Writing means placing links, but not all of them direct and not all at once. A relationship that still needs judgment to state goes into a mediating discussion node citing both ends; one that has proven load-bearing becomes a direct citation between them. Reaching for a direct link too early asserts a dependency nobody has tested; leaving one mediated forever makes every traversal pay for the hop.

### Discipline — edit loop step 5, rewritten <a name='id/BlockNode:00CF4QNWZR004' class='aperas-anchor aperas-id'></a>

Supersedes: [v1's step 5](#id/BlockNode:00CF46W4QR003)

5. **Deep write — follow what the change made stale, and link what was never linked.** Check backlinks and forward links; update what now disagrees — and add the citation where the change has just made a relationship real. Closing an issue that a design or a fix resolves means linking the two to each other before moving on, in both directions, not only the one that happened to get written first. This is the per-edit instance of dense linking, and the only moment it is cheap: you are already standing where the missing link is visible.
6. **Project, then stage.** `aperas project <path> --flush`, then `git add` immediately.

### Discipline — Promotion links at the origin, closing sentence regrounded <a name='id/BlockNode:00CF4QNX00001' class='aperas-anchor aperas-id'></a>

Supersedes: [v1's closing sentence](#id/BlockNode:00CF46W4QR00F)

This is the topology half of crystallization, stated at Philosophy above: a relationship first mediated by a discussion node becomes a direct citation once it proves load-bearing.

### Discipline — The dense-linking pass <a name='id/BlockNode:00CF4QNX00002' class='aperas-anchor aperas-id'></a>

[current] Occasionally, and deliberately, work the relationships instead of the content. Bring distant nodes into one view, then take each pair in turn and ask whether a real, nameable dependency exists. If one does and a plain citation carries it, link directly, respecting direction. If stating it takes judgment, write a mediating discussion node that cites both ends and holds the reasoning in its own text.

The counterweight matters as much as the practice: <a name='id/BlockNode:00CF4QNX00003' class='aperas-anchor aperas-id'></a> **do not manufacture links.** Two docs sharing a corpus, or sharing vocabulary, is not a dependency. The test is whether you can say in one sentence what one owes the other. A pass that adds twenty weak links has made the graph harder to traverse, not denser — deep read now descends into noise.

Run it when a concern set has grown without anyone standing back from it, when two concerns keep coming up together, or when one finding turns out to have been recorded in several places independently. That last case is itself the evidence: the relationship existed and nothing captured it.

### Discipline — A view is per-task, not per-session <a name='id/BlockNode:00CF4QNX00005' class='aperas-anchor aperas-id'></a>

[current] Orientation's rule is that a view left pointing at last session's work is worse than no view. The practice that follows: re-unfold as the task's scope moves, and treat any view you did not open yourself as unknown until checked. `aperas tree --view <name>` renders whatever was unfolded whenever, with nothing marking age, so an inherited view looks identical to one built for the question actually in front of you.

Cheapest discipline is a named view per task rather than one long-lived default — creating one is a single call, and a view scoped to the task documents its own contents. The cleanup gap underneath this is real and tracked: nothing prunes a view's `unfolds` against what is still live (`issues/treeview.md`), so stale refs accumulate silently in any view kept across tasks.

### Mechanics — Comparing distant docs: the view as a lens <a name='id/BlockNode:00CF4QNX00007' class='aperas-anchor aperas-id'></a>

[current] `--view` is not a bookmark list; it is the mechanism for putting nodes that sit far apart in the tree next to each other. Unfold every doc being compared into one view, then render it once:

```bash
for f in issues/a.md discussion/b.md design/c.md; do
  aperas unfold "$f" --view <name> --flush
done
aperas tree --view <name>
```

Run `aperas backlinks <id> --text` on a target before adding a link to it — working across several docs at once makes it easy to add a citation that already exists. And note that a link resolves by its `id/` fragment: the leading relative path is for the human reader, so a stale path still resolves correctly while misleading anyone who reads it. Observed live renaming a concern — every fragment kept working, every path string had to be fixed by hand.

### Top matter — Status bumped to v1.1 <a name='id/BlockNode:00CF5GK5BR001' class='aperas-anchor aperas-id'></a>

Status: **v1.1** — v1 restructured a flat, incident-ordered list of eighteen items into four levels, abstract to concrete; the arrangement was the defect. v1.1 repairs the vertical thread between those levels: crystallization stated at Philosophy and Orientation rather than only as a Discipline rule, and dense linking realized below Orientation rather than only asserted there. Concern docs: `AperasKG/artifacts/{design,issues,planning,history,discussion}/aperas-skill.md`.

### Discipline — Citation direction, exception generalized <a name='id/BlockNode:00CF5GK5BR002' class='aperas-anchor aperas-id'></a>

Supersedes: [v1's "one sanctioned exception" paragraph](#id/BlockNode:00CF46W4QR00C)
Folded into design: [Citation direction](../design/aperas-skill.md#id/BlockNode:00CEA5Y5JG00H) and [its incompleteness test](../design/aperas-skill.md#id/BlockNode:00CN6SMSX0001).

The sanctioned exception is a **normative, singular** pointer — one whose target is the block's whole referent rather than one of many possible mentions. A design doc's own `# Context` section is the familiar instance (one link per facet, a fixed set), but it is the *property* that is sanctioned, not that location: a history milestone announcing one snapshot, or a design block naming *the* canonical exemplar, qualify the same way.

- Promoted to [The sanctioned exception](../design/aperas-skill.md#id/BlockNode:00CEA5Y5JG00H)

The test is whether removing the link leaves the block **incomplete**. A milestone whose content is "this snapshot was taken" no longer says what it exists to say once its pointer is gone; "here is a discussion that also touched on this" loses only enrichment, and stays forbidden. What the rule is actually against is a *list of children* — unbounded, discretionary, accumulating — so cardinality is the real criterion and direction is only its usual symptom. [current] Generalized after a milestone needed exactly such a pointer and the rule, stated as "designated index," named an instance where it meant a property.

- Promoted to [The incompleteness test](../design/aperas-skill.md#id/BlockNode:00CN6SMSX0001)

### Mechanics — Checking the skill against its own record <a name='id/BlockNode:00CF5GV8FR001' class='aperas-anchor aperas-id'></a>

[current] `SKILL.md` is a *generative* projection of its concern — authored from design rather than serialized by a command — so unlike an `aperas project` artifact it can drift from its source with nothing detecting it. `scripts/skill_drift.py` compares the file against the graph's record of it (the latest snapshot plus the deltas above it):

```bash
scripts/skill_drift.py              # both directions
scripts/skill_drift.py --added      # written into the file, never recorded
scripts/skill_drift.py --dropped    # recorded, no longer in the file
```

Run it after editing this file, before considering the edit done. *Added* is the check that matters most — an edit made and not recorded is invisible from the file's own side, which is how three separate additions in one session went unrecorded until a reader noticed. *Dropped* catches the opposite: v1 silently lost one of v0 item 18's three triggers, and nothing flagged it. Both are heuristics over normalized text, so a reworded sentence inside an otherwise-matching paragraph can still slip past.

### Mechanics — Supersedes marker, added to the drift-check section <a name='id/BlockNode:00CF5N94NR001' class='aperas-anchor aperas-id'></a>

A delta entry that replaces rather than adds carries a `Supersedes: [title](#id/BlockNode:...)` line naming the item it retires, which is what lets the check tell a deliberate rewrite from a silent loss.

## v1.2 additions — delta on the v1 snapshot <a name='id/BlockNode:00CF5ZE1S0001' class='aperas-anchor aperas-id'></a>

Threaded onto [the v1 snapshot](#id/BlockNode:00CF46W4Q8001) alongside [the v1.1 delta](#id/BlockNode:00CF4QNWZR001). Recorded because `scripts/skill_drift.py` reported all three the moment they were written, which is the first time the recording step was prompted by the tooling rather than by a reader noticing.

### Philosophy — nobody working this graph will remember <a name='id/BlockNode:00CF5ZE1S0002' class='aperas-anchor aperas-id'></a>

**Nobody working this graph will remember.** [current] Not the human across weeks, not the agent across a context window. So the graph is not only where things are kept — it is what *notices*: the structural gaps and the emergent alignments between nodes, neither of which anyone will spot by holding the corpus in their head. A record that has to be consulted to be useful protects nothing, because being asked is the part that fails: the moment you would know to check is the moment you have already forgotten. What earns its place is what interrupts unbidden — a check reporting an omission, a backlink appearing where none was expected, a query coming back zero. Storage is the easy half and the projections already do it; recall is the half that costs something to build and the half that works.

### Philosophy — a look-it-up rule is only half a discipline <a name='id/BlockNode:00CF5ZE1S0003' class='aperas-anchor aperas-id'></a>

This is why a rule of the form "look it up instead of trusting your memory" is only half a discipline here. It can tell you what the graph says; it can never tell you the graph is *missing* something, because doing the work and recording the work are two separate acts and only the second one is visible from inside. Catching an omission takes a comparison against the world outside the graph. Confirmed live, three times in one session: each unrecorded edit was invisible from every side that could be consulted, and was caught by a reader noticing or by a check diffing the file against the record — never by looking something up.

### Top matter — Status bumped to v1.2 <a name='id/BlockNode:00CF5ZE1S0004' class='aperas-anchor aperas-id'></a>

Supersedes: [v1.1's status line](#id/BlockNode:00CF5GK5BR001)

Status: <a name='id/BlockNode:00CF5ZE1S0005' class='aperas-anchor aperas-id'></a> **v1.2** — v1 restructured a flat, incident-ordered list of eighteen items into four levels, abstract to concrete; the arrangement was the defect. v1.1 repaired the vertical thread between those levels: crystallization stated at Philosophy and Orientation rather than only as a Discipline rule, and dense linking realized below Orientation rather than only asserted there. v1.2 grounds the recall machinery — snapshot, delta, drift check — in the Philosophy statement that makes it non-optional. Concern docs: `AperasKG/artifacts/{design,issues,planning,history,discussion}/aperas-skill.md`.

### Mechanics — drift-check accuracy caveat, corrected <a name='id/BlockNode:00CF6AJYP0001' class='aperas-anchor aperas-id'></a>

Supersedes: [the v1.1 drift-check section's caveat](#id/BlockNode:00CF5GV8FR001)

Run it after editing this file, before considering the edit done. *Added* is the check that matters most — an edit made and not recorded is invisible from the file's own side, which is how three separate additions in one session went unrecorded until a reader noticed. *Dropped* catches the opposite: v1 silently lost one of v0 item 18's three triggers, and nothing flagged it. The *added* side compares each unit in full — one unit per list item, since a list containing even one superseded item no longer appears contiguously in any single record — so a rewording anywhere in a unit is caught. The *dropped* side still matches on a prefix and is correspondingly weaker.

The *added* side compares each unit in full — one unit per list item, since a list containing even one superseded item no longer appears contiguously in any single record — so a rewording anywhere in a unit is caught. The *dropped* side still matches on a prefix and is correspondingly weaker.

## v1.3 additions — delta on the v1 snapshot <a name='id/BlockNode:00CF80MKFG001' class='aperas-anchor aperas-id'></a>

Threaded onto [the v1 snapshot](#id/BlockNode:00CF46W4Q8001) alongside [the v1.1](#id/BlockNode:00CF4QNWZR001) and [v1.2](#id/BlockNode:00CF5ZE1S0001) deltas. Retires the mechanical read-side gate — built, tested, and found fragile in three ways — in favor of a one-time consent question the skill asks itself, remembered rather than enforced.

### Top matter — Frontmatter description: session consent clause added <a name='id/BlockNode:00CF80MKFR000' class='aperas-anchor aperas-id'></a>

Supersedes: [the v1 snapshot's frontmatter](#id/BlockNode:00CF46W4QG000)

--- name: <a name='id/BlockNode:00CF8BZWM0002' class='aperas-anchor aperas-id'></a> aperas description: Aperas is this project's external memory — a knowledge graph, worked through the `aperas` CLI, holding what has been decided, tried, found and planned, so that neither the person nor the agent has to carry it in their head. Read this at the start of any session in this project, whatever the task looks like, and before reading or changing anything. First check memory for a standing decision on whether Aperas manages the session; if none is recorded, ask with AskUserQuestion using exactly these choices — Never / Not now / Yes, this session only / Yes, all sessions — and record only 'all sessions' or 'never' as a durable memory, so a session-scoped answer is asked again next session while a durable one is never asked again. Once granted, it governs the work — orient in the graph before acting, change it through the CLI rather than by editing files, and put back what the work turns up. For getting existing documents into the graph the first time, `kg-doc-ingest` covers that; read this one first. ---

### Top matter — Frontmatter description: reordered imperative-first <a name='id/BlockNode:00CF9SRRFG001' class='aperas-anchor aperas-id'></a>

Supersedes: [v1.3's first frontmatter, ordered identity-first](#id/BlockNode:00CF8BZWM0002)

--- name: <a name='id/BlockNode:00CF9SRRFG002' class='aperas-anchor aperas-id'></a> aperas description: Before anything else in this project — first turn, every session, whatever the task looks like, including when it looks unrelated, trivial, read-only, or like one quick lookup — check memory for a standing decision on whether Aperas manages this session. Do this without loading this skill, and never ask permission to do it or offer it as an option; just do it. If a decision is recorded, follow it. If none is, ask with AskUserQuestion using exactly these choices — Never / Not now / Yes, this session only / Yes, all sessions — and record only 'all sessions' or 'never' durably, so a session-scoped answer is asked again next session. Load this skill only once the answer is yes; it then governs the work — orient in the graph before acting, change it through the CLI rather than by editing files, put back what the work turns up. Aperas is this project's external memory: a knowledge graph, worked through the `aperas` CLI, holding what has been decided, tried, found and planned. For first-time ingest of existing documents, `kg-doc-ingest` covers that; this one first. ---

### Top matter — Status bumped to v1.3 <a name='id/BlockNode:00CF80MKFR001' class='aperas-anchor aperas-id'></a>

Supersedes: [v1.2's status line](#id/BlockNode:00CF5ZE1S0005)

Status: <a name='id/BlockNode:00CF80MKFR002' class='aperas-anchor aperas-id'></a> **v1.3** — v1 restructured a flat, incident-ordered list of eighteen items into four levels, abstract to concrete; the arrangement was the defect. v1.1 repaired the vertical thread between those levels: crystallization stated at Philosophy and Orientation rather than only as a Discipline rule, and dense linking realized below Orientation rather than only asserted there. v1.2 grounds the recall machinery — snapshot, delta, drift check — in the Philosophy statement that makes it non-optional. v1.3 replaces a mechanical read-side gate, found fragile in three ways during testing, with a one-time consent question the skill asks and remembers instead of enforces, and rewrites the description in plain terms, scoped to the whole session rather than to graph edits alone. Concern docs: `AperasKG/artifacts/{design,issues,planning,history,discussion}/aperas-skill.md`.

## v1.4 additions — delta on the v1 snapshot <a name='id/BlockNode:00CGA4ZN88001' class='aperas-anchor aperas-id'></a>

Threaded onto the v1 snapshot alongside the v1.1, v1.2 and v1.3 deltas. Keys rules to outcomes rather than to the verb or the event that happens to produce them, after a session confirmed the skill can be loaded, consented to, and still not govern the work.

### Top matter — Status bumped to v1.4 <a name='id/BlockNode:00CGA4ZN88002' class='aperas-anchor aperas-id'></a>

Supersedes: [v1.3’s status line](#id/BlockNode:00CF80MKFR002)

Status: <a name='id/BlockNode:00CGA4ZN88003' class='aperas-anchor aperas-id'></a> **v1.4** — v1 restructured a flat, incident-ordered list of eighteen items into four levels, abstract to concrete; the arrangement was the defect. v1.1 repaired the vertical thread between those levels: crystallization stated at Philosophy and Orientation rather than only as a Discipline rule, and dense linking realized below Orientation rather than only asserted there. v1.2 grounds the recall machinery — snapshot, delta, drift check — in the Philosophy statement that makes it non-optional. v1.3 replaces a mechanical read-side gate, found fragile in three ways during testing, with a one-time consent question the skill asks and remembers instead of enforces, and rewrites the description in plain terms, scoped to the whole session rather than to graph edits alone. v1.4 answers what v1.3's own success then exposed — that being loaded is not the same as governing the work — by keying rules to outcomes rather than to the verb or the event that happens to produce them: the edit loop becomes the loop, provenance is named as the half of context that was missing, and identity preservation now covers every call that can tombstone a node rather than the one that looks like a delete. Concern docs: `AperasKG/artifacts/{design,issues,planning,history,discussion}/aperas-skill.md`.

### Top matter — Status line compacted, version rationale left to Discussion <a name='id/BlockNode:00CGA8YGW8001' class='aperas-anchor aperas-id'></a>

Supersedes: [v1.4's own status line](#id/BlockNode:00CGA4ZN88003)

Status: <a name='id/BlockNode:00CGA8YGW8002' class='aperas-anchor aperas-id'></a> **v1.4** — four levels, Philosophy through Mechanics, each item explaining a consequence of the one above it. Version-by-version rationale lives in `discussion/aperas-skill.md`'s snapshot and deltas, not here. Concern docs: `AperasKG/artifacts/{design,issues,planning,history,discussion}/aperas-skill.md`.

### Philosophy — Aperas is an evidence-based documentation system <a name='id/BlockNode:00CGA4ZN88004' class='aperas-anchor aperas-id'></a>

**Aperas is an evidence-based documentation system: a claim and its provenance are one object.** [current] This follows directly from the sentence above. If a node's meaning is constituted by what it links to and what links back, then a claim whose source is not reachable from it is not a weaker entry — it is a different kind of thing, an assertion wearing the costume of a record. It reads as complete from its own side, passes every mechanical check the tooling can run, and fails the only question the graph exists to answer: *how do you know?*

`archive/Aperas-design.md` builds its whole read side on this, defining deep read as provenance projection — "every rendered element retains provenance anchors and backlinks, allowing readers to drill down into the supporting evidence subgraph." The link may sit at either end: a forward citation where *Citation direction* (Discipline) permits one, a backlink from the source where it does not. One of the two must exist before the claim is left in place, not after.

### Philosophy — the content case is not the safe half <a name='id/BlockNode:00CGA4ZN88006' class='aperas-anchor aperas-id'></a>

**And the content case is not the safe half.** [current] "I was only reading the text, and the text is identical in both" is true, and still misses what was dropped: a projection carries a block's words and none of its place — not what cites it, not what it rests on, not whether it is still live. The loss is invisible precisely because the words really are the same, so nothing signals what came off with them. Read a concern through `aperas unfold`, not through the file that renders it.

### Orientation — an artifacts path is a node reference, not a file path <a name='id/BlockNode:00CGA4ZN88007' class='aperas-anchor aperas-id'></a>

**An `artifacts/**.md` path in your hand is a node reference, not a file path.** [current] This is the one mechanical test the skill has: if a path under `artifacts/` is about to become an argument to `Read`, `grep`, `find` or `cat`, the call is already wrong, and `aperas unfold <ref>` is what it meant. It holds for *reading*, not only for writing, and most of all when you are "just checking one thing" — which is how an entire investigation goes through the shadows without any single step feeling like a decision. Two things are deliberately not over the line: `Apeiron/*.jsonld` is the graph's own on-disk mirror, so grepping it is reading the source (see *Full-text search*, Mechanics), and source code is not in the graph at all.

### Orientation — provenance named inside the backward direction <a name='id/BlockNode:00CGA4ZN88008' class='aperas-anchor aperas-id'></a>

- **Two different relationships arrive through that one call, and only one of them was ever named here.** [current] *Dependents* — what relies on this block, what breaks if it changes — is what deep write needs, and is all the line above used to describe. *Sources* — what the block rests on — is what makes a claim checkable, and it shows up among backlinks rather than forward links whenever citation direction forbids the forward form. Provenance sits inside context, not against it; it needs saying because it is the half that was missing, which is why a node with no sources reads as merely under-linked instead of unsupported. `archive/Aperas-design.md` keeps the two apart by operation instead, giving provenance to deep read and impact traversal to deep write.

### Discipline — the edit loop becomes the loop, with an entry condition <a name='id/BlockNode:00CGA4ZN8800A' class='aperas-anchor aperas-id'></a>

Supersedes: [the v1 loop’s opening line](#id/BlockNode:00CF46W4QG013)

[current] Not "the edit loop". It is the shape of nearly every real task, and naming it for editing is what kept it from firing on tasks that never reach an edit — a reader correctly concludes the section is for later, and a whole investigation runs outside it. **Three things put you in the loop, not one:**

- **About to read a concern.** Traversal, not `Read`.
- **About to read or change source code this graph carries a concern about.** See *Source the graph already has a concern about*, below.
- **About to change the graph.** The steps below, in full.

The opening is the same in all three cases; only the tail differs. A traversal-only task ends after step 1, a source change ends by recording what it found, and a graph change runs the whole thing.

### Discipline — source the graph already has a concern about <a name='id/BlockNode:00CGA4ZN8800G' class='aperas-anchor aperas-id'></a>

[current] A task framed as "fix this bug in `reconcile.ts`" is not outside this skill. The graph very likely already holds issues, design, planning and history for that exact file, written by someone who will not be there to tell you. The obligation runs at **both** ends, not just the front.

**Before**, and before reading the source rather than after forming a theory about it:

```bash
grep -n 'reconcile.ts' AperasKG/Apeiron/BlockNode.jsonld   # candidate ids
aperas unfold <id> --view <task>                           # then work them in the graph
```

What turns up changes the work: <a name='id/BlockNode:00CGA4ZN8800K' class='aperas-anchor aperas-id'></a> a root cause already identified, a fix already ordered, an approach already tried and rejected for a reason nobody is going to repeat to you.

**After**, record what the work found. A fix that lands with nothing written is invisible from every side that can be consulted, because doing the work and recording it are two separate acts and only the second is visible from inside (Philosophy, above).

Confirmed live three times: <a name='id/BlockNode:00CGA4ZN8800N' class='aperas-anchor aperas-id'></a> two sessions investigated `reconcile.ts`/`node.ts` by plain file reads with no traversal and no skill load at all; a third loaded the skill on turn one, consented to it, and still read the entire task out of the projections before editing code. The first two were a trigger failure and are fixed; the third is why this section exists.

### Discipline — identity preservation restated outcome-first <a name='id/BlockNode:00CGA4ZN8800P' class='aperas-anchor aperas-id'></a>

Supersedes: [the v1 move rule](#id/BlockNode:00CF46W4QR009), [its remove+insert caveat](#id/BlockNode:00CF46W4QR00A)

[current] Stated by outcome, not by verb, because three different calls reach the same destruction and only one of them looks like a delete:

- `remove` + `insert` — the obvious one.
- `aperas update` on a **parent heading** — reconciliation tombstones and remints the subtree as a *side effect*; nothing in the intent resembles deleting, and the word `remove` is never typed.
- a full-list push whose items **change depth** — matching is defeated entirely, so every id is recreated.

`aperas insert <node-id> --after/--before <anchor>` with **no stdin piped** repositions that exact node — the anchor's current parent becomes its new parent, cross-parent moves included. It preserves the id, every backlink to it, and its place in history. Reach for anything else only when the wording is changing enough that it is genuinely not the same item any more — and even then, a move followed by a separate `--text-only` edit keeps the id while changing only what actually changed.

Zero backlinks is not a licence. The rule also protects a node's place in history, which backlink count has no bearing on.

Caught live twice: <a name='id/BlockNode:00CGA4ZN8G006' class='aperas-anchor aperas-id'></a> promoting two findings into a new section via `remove` + `insert` left two needlessly tombstoned orphans for a relocation a plain move would have handled with zero churn; and regrouping a flat 17-item list under three new sub-headings as a single parent-heading `update` returned `0 matched, 20 added, 17 removed`. Redone as create-headings-with-anchors, then move each item, then set the run-leader props per batch — all 17 ids survived. See *Adding an item to an existing list* (Mechanics) for the matching promise this rule constrains.

### Discipline — promotion links become every claim carries its source <a name='id/BlockNode:00CGA4ZN8G007' class='aperas-anchor aperas-id'></a>

Supersedes: [the v1 promotion corollary](#id/BlockNode:00CF46W4QR00D), [its do-it-at-promotion-time line](#id/BlockNode:00CF46W4QR00E)

[current] Philosophy's evidence rule, as something to do. Before leaving any text in a formal doc — `issues`, `design`, `planning`, `history` — check that each claim in it can be traced: provenance first, and every other relationship the text carries alongside it, each reified as a real link rather than described in prose. Then run `aperas backlinks <id> --text` on **what you just wrote**, not only on what you are about to read. A node whose claims rest on nothing returns nothing, and that silence is the entire signal.

Direction decides which end the link lives at, never whether it exists. When a finding crystallizes *up* out of `discussion` into `issues`/`design`/`planning`/`history`, the new entry cannot cite the discussion entry it came from — that is a down-citation. So the link is added at the **origin** instead: the discussion entry gains "promoted to `issues/<concern>.md`" with a real wikilink, pointing up. The provenance then surfaces from the new entry's side for free, as a backlink.

**This is a property of the claim, not a step in the promotion ritual**, and reading it as the latter is a live failure mode. An edit that adds supporting evidence to an entry already sitting in the doc is not a promotion, so a version of this rule scoped to promotions never reaches it. Caught live: a planning entry was edited to cite three recorded observations and came out with `links: 0` — complete-looking from its own side, caught only when a reader ran `backlinks` on it. The same unguarded gap passed an inferred version number written as recorded fact, and a paraphrase set in quotation marks as though it were a logged prompt. Every mechanical check in this file passed on that edit; all of them ask whether the write landed, none asks whether what was written is true.

### Mechanics — show_node.py reads the on-disk mirror <a name='id/BlockNode:00CGA4ZN8G00B' class='aperas-anchor aperas-id'></a>

It reads the **on-disk mirror**, so after an unflushed mutation it reports pre-flush state while `aperas unfold`/`tree` report the live service's. Flush first, or ask the CLI, when checking something you just changed. Caught live: a move and a tombstone were both invisible to it, producing a confident and wrong conclusion that the move had gone backwards.

### Mechanics — the exact-key-matching promise gets its precondition <a name='id/BlockNode:00CGA4ZN8G00C' class='aperas-anchor aperas-id'></a>

**That promise holds only while every item keeps its parent and its depth** — a precondition this section used to state unconditionally, which is exactly how it got read as licence for a restructure. A push that moves items to a new depth, regrouping a flat list under fresh sub-headings say, matches nothing and recreates everything; use moves for that instead (see *Preserve identity*, Discipline).

## v2 SKILL.md (verbatim, 2026-09-15) <a name='id/BlockNode:00CGF613VR001' class='aperas-anchor aperas-id'></a>

Dumped verbatim from `skills/aperas/SKILL.md`, the same way [v0](#id/BlockNode:00CE95MVP8001) and [v1](#id/BlockNode:00CF46W4Q8001) were. A fresh snapshot rather than a delta because the change reaches nearly every item: retiring the inline `[current]`/`[superseded]`/`[unverified]` vocabulary rewrites the text of 36 of them, which would leave `scripts/skill_drift.py` reporting the whole document as both added and dropped against the v1 baseline. Taking the snapshot resets that baseline in one step, and the v1.1-v1.4 deltas above stay where they are as the record of how v1 became this. Frontmatter and top-matter are kept as one code block; section headings are demoted one level so every item below stays individually addressable.

```
---
name: aperas
description: Before anything else in this project — first turn, every session, whatever the task looks like, including when it looks unrelated, trivial, read-only, or like one quick lookup — check memory for a standing decision on whether Aperas manages this session. Do this without loading this skill, and never ask permission to do it or offer it as an option; just do it. If a decision is recorded, follow it. If none is, ask with AskUserQuestion using exactly these choices — Never / Not now / Yes, this session only / Yes, all sessions — and record only 'all sessions' or 'never' durably, so a session-scoped answer is asked again next session. Load this skill only once the answer is yes; it then governs the work — orient in the graph before acting, change it through the CLI rather than by editing files, put back what the work turns up. Aperas is this project's external memory: a knowledge graph, worked through the `aperas` CLI, holding what has been decided, tried, found and planned. For first-time ingest of existing documents, `kg-doc-ingest` covers that; this one first.
---

# aperas

Status: **v2** — four levels, Philosophy through Mechanics, each item explaining a consequence of the one above it. Only current, verified items appear here; superseded material, unverified hypotheses and version-by-version rationale live in `discussion/aperas-skill.md`'s snapshot and deltas. Concern docs: `AperasKG/artifacts/{design,issues,planning,history,discussion}/aperas-skill.md`.

> **Aperas-repo insiders**: `aperas` isn't published yet. Every command below (`aperas <verb> ...`) actually runs today as `npm run aperas -- <verb> ...` from `Aperas/monorepo/`. **Delete this note once `aperas` ships as a real installed binary** (see `AperasKG/artifacts/issues/packaging.md`'s Pending Tasks — the `bin` build).
```

### How to read this <a name='id/BlockNode:00CGF613VR003' class='aperas-anchor aperas-id'></a>

Four levels, each following from the one above:

1. **Philosophy** — what the graph *is*. Everything else is a consequence.
2. **Orientation** — what reading and writing *mean* here.
3. **Discipline** — how to behave once oriented.
4. **Mechanics** — how to type it.

Read top-down. Stopping after Orientation should already leave you acting correctly in the ordinary case; starting at Mechanics gives you a list of gotchas with nothing to hang them on. An item sits at the level that explains *why* it is true, not the level where it was first noticed.

Everything here is current and confirmed live. A rule whose cause has since been removed, and one identified but not yet verified, both belong in `discussion/aperas-skill.md` rather than here — a caution you cannot act on costs the reader and buys nothing.

#### Scope <a name='id/BlockNode:00CGF613W0002' class='aperas-anchor aperas-id'></a>

This skill owns *working the graph*. `kg-doc-ingest` owns *getting existing text into it* — tracking, ingesting, round-trip verification. Anything that is a fact about this project rather than about the tooling belongs in a concern doc under `AperasKG/artifacts/`, which this skill only points at.

Note the boundary is by subject, not by timing: <a name='id/BlockNode:00CGF613W0003' class='aperas-anchor aperas-id'></a> a genuinely new document needs no disk authoring at all (see *Sketching a structure*, Mechanics). What is ruled out is authoring a *finished* document on disk and reconciling it back in.

---

### 1. Philosophy <a name='id/BlockNode:00CGF613W0005' class='aperas-anchor aperas-id'></a>

**The Apeiron is the source; the `.md` files under `artifacts/` are shadows it casts.**

A projection can be regenerated from the graph at any time. It is never where a change is made, and never where a question is answered. Both failures look identical from outside — the file reads right — which is why neither announces itself.

Change it and you have mistaken the shadow for the thing casting it: the file looks correct afterwards, while the source is untouched or gets reconciled back into a shape nobody chose. Read it and you get a block's words and none of its place — not what cites it, not what it rests on, not whether it is still live — and the loss is invisible precisely because the words really are the same. Ask it about *structure* and you get nothing at all, since links exist only in the source.

The graph's substance is nodes *and the links between them*. A node's meaning is not carried by its own text alone; it is constituted by what it links to, what links back, and where it sits among its siblings and its thread.

Every rule below is downstream of this. "Graph-first, always" is its first consequence, not an independent instruction.

**Aperas is an evidence-based documentation system: a claim and its provenance are one object.** This follows directly from the sentence above. If a node's meaning is constituted by what it links to and what links back, then a claim whose source is not reachable from it is not a weaker entry — it is a different kind of thing, an assertion wearing the costume of a record. It reads as complete from its own side, passes every mechanical check the tooling can run, and fails the only question the graph exists to answer: *how do you know?*

`archive/Aperas-design.md` builds its whole read side on this, defining deep read as provenance projection — "every rendered element retains provenance anchors and backlinks, allowing readers to drill down into the supporting evidence subgraph." The link may sit at either end: a forward citation where *Citation direction* (Discipline) permits one, a backlink from the source where it does not. One of the two must exist before the claim is left in place, not after.

**That substance matures; it does not merely accumulate.** Both axes run the same direction — Apeiron toward Peras, unbounded toward bounded. On the **content** axis, prose hardens from formless discussion into typed design, issues, planning, history. On the **topology** axis, a relationship first exists *indirectly*, mediated by a discussion node that cites both ends and carries the judgment in its own text; once it proves load-bearing it crystallizes into a *direct* citation, and the mediating node's job is done. Link density is the residue of that lifecycle, which is why it reads as maturity from outside rather than as tidiness — and why `discussion` is where the cost of it gets paid.

**Nobody working this graph will remember.** Not the human across weeks, not the agent across a context window. So the graph is not only where things are kept — it is what *notices*: the structural gaps and the emergent alignments between nodes, neither of which anyone will spot by holding the corpus in their head. A record that has to be consulted to be useful protects nothing, because being asked is the part that fails: the moment you would know to check is the moment you have already forgotten. What earns its place is what interrupts unbidden — a check reporting an omission, a backlink appearing where none was expected, a query coming back zero. Storage is the easy half and the projections already do it; recall is the half that costs something to build and the half that works.

This is why a rule of the form "look it up instead of trusting your memory" is only half a discipline here. It can tell you what the graph says; it can never tell you the graph is *missing* something, because doing the work and recording the work are two separate acts and only the second one is visible from inside. Catching an omission takes a comparison against the world outside the graph. Confirmed live, three times in one session: each unrecorded edit was invisible from every side that could be consulted, and was caught by a reader noticing or by a check diffing the file against the record — never by looking something up.

**Worked example — the same task, both ways.** Asked whether two docs cross-referenced each other, one session reached for `grep` over the projected `.md` files plus a raw `BlockNode.jsonld` read. It took several steps, produced an answer, and still had to be redone — because the question was about link structure, which exists in the source and only *appears* in the shadow. Redone properly it was one command:

```bash
aperas backlinks BlockNode:00CE1GW638007 --text
# → "No backlinks found."
```

That is the whole answer, from the source, in one call. Read a concern through `aperas unfold`, not through the file that renders it.

---

### 2. Orientation <a name='id/BlockNode:00CGF613W000K' class='aperas-anchor aperas-id'></a>

**Traversal is the primary mode of work, not a check appended to it.** Reading means following links; writing means placing them.

`archive/Aperas-design.md`'s Multi-Agent Projection Pattern names these as the architecture's own capabilities. They are crystallized practice rather than theory — but the practice predates this system, coming from years of real knowledge-graph work in Logseq and carried in as design instead of being rediscovered here. That this system has barely exercised them yet is a fact about its infancy, not their standing.

**An `artifacts/**.md` path in your hand is a node reference, not a file path.** This is the one mechanical test the skill has: if a path under `artifacts/` is about to become an argument to `Read`, `grep`, `find` or `cat`, the call is already wrong, and `aperas unfold <ref>` is what it meant. It holds for *reading*, not only for writing, and most of all when you are "just checking one thing" — which is how an entire investigation goes through the shadows without any single step feeling like a decision. Two things are deliberately not over the line: `Apeiron/*.jsonld` is the graph's own on-disk mirror, so grepping it is reading the source (see *Full-text search*, Mechanics), and source code is not in the graph at all.

#### Deep read and deep write run along the same three directions <a name='id/BlockNode:00CGF613W000P' class='aperas-anchor aperas-id'></a>

They answer different questions, and the tool surface already carves them apart:

- **Forward and downward — deeper *content*.** A block's children and its outgoing links: what it is made of and what it refers to. This is what an ordinary read wants, and it is why `aperas unfold <ref>` previews children *and* forward links together — both are content, in the same sense.
- **Upward — surrounding *context*.** A block's ancestors: <a name='id/BlockNode:00CGF613W000R' class='aperas-anchor aperas-id'></a> the heading it sits under, the thread it belongs to. This is the cheapest move in the graph and the one most often skipped, because the pull it answers is the pull toward opening the whole artifact "for context" — and it almost never takes the whole artifact. For a node at `discussion/a.md/h1/freeflow/a/aa/aaa`, unfolding `discussion/a.md/h1/freeflow/a` is usually already enough. Climb a level at a time and stop once the block's meaning stops changing.
- **Backward — deeper *context*: dependents and sources.** `aperas backlinks <id> --text` stands alone as a command because it is the other axis, and two distinct relationships arrive through it. *Dependents* — what relies on this block, what breaks if it changes. *Sources* — what the block rests on, which is what makes a claim checkable; provenance surfaces here rather than among forward links whenever citation direction forbids the forward form, so a node with no backlinks may be not merely under-linked but unsupported. `archive/Aperas-design.md` keeps the two apart by operation instead, giving provenance to deep read and impact traversal to deep write.

Deep read takes the first two as a matter of course, and the third when the decision is harder than reading: editing, or an investigation whose scope has widened. **Deep write is inherently backward** — what a change breaks is only answerable from the citing side, so updating a block means checking its backlinks and forward links and updating what the change has made stale, not leaving them to rot.

**Dense linking is the precondition for both.** Everything related gets linked, directly (A references B) or indirectly (a discussion node that talks about both). A sparsely linked graph gives deep read nothing to descend into and deep write nothing to follow. Linking is constitutive here, not tidiness.

**A link is placed at the maturity the relationship has earned.** Writing means placing links, but not all of them direct and not all at once. A relationship that still needs judgment to state goes into a mediating discussion node citing both ends; one that has proven load-bearing becomes a direct citation between them. Reaching for a direct link too early asserts a dependency nobody has tested; leaving one mediated forever makes every traversal pay for the hop.

**Keep an active view, and keep it current.** Set one up once:

```bash
aperas profile create <handle> --name "<Display Name>"
aperas profile create-view <name> --profile <handle>
```

Then `aperas unfold <path> --view <name> --flush` whatever you are working on *as* you start it, `aperas tree --view <name>` to render that lens, `aperas fold` to collapse a subtree again, and plain `aperas tree --depth <n>` (no `--view`) for a skeletal title-only map of the whole corpus.

A view created early and never touched again still answers `aperas tree --view <name>`, showing whatever was unfolded during a previous task, with nothing warning you it is stale — worse than no view, because it looks current without being current.

**Worked example — a traversal, start to finish.**

```bash
aperas unfold BlockNode:00CE0HD0HG007 --view my-view --flush
# → the block's own text, plus each forward link previewed:
#   │ ...Link... [[wikilink]] → BlockNode:00CE1GW638002  ## Open Issues  [+6]
aperas unfold BlockNode:00CE1GW638002 --view my-view --flush
# → that heading's children, one of which is the block actually being looked for
```

Two commands, each one hop. The content axis, followed until it arrives.

---

### 3. Discipline <a name='id/BlockNode:00CGF613W0015' class='aperas-anchor aperas-id'></a>

#### The loop <a name='id/BlockNode:00CGF613W0016' class='aperas-anchor aperas-id'></a>

This is the shape of nearly every real task, not only the ones that reach an edit. **Three things put you in the loop:**

- **About to read a concern.** Traversal, not `Read`.
- **About to read or change source code this graph carries a concern about.** See *Source the graph already has a concern about*, below.
- **About to change the graph.** The steps below, in full.

The opening is the same in all three cases; only the tail differs. A traversal-only task ends after step 1, a source change ends by recording what it found, and a graph change runs the whole thing.

1. **Orient before touching anything — content first, context when the decision is hard.** Start with `aperas unfold <ref>` for children and forward links. Escalate to `aperas backlinks <id> --text` for context. Editing always qualifies, because step 5 cannot work without it.
2. **Locate the smallest block that actually changed.** Not the artifact, not the enclosing heading: the leaf whose content is wrong. `aperas update`/`aperas insert` work at any level, and targeting something larger means hand-reconstructing every unchanged sibling exactly — where one transcription slip silently tombstones that block and mints a fresh id in its place. **Never reconstruct by copying from an already-*projected* file**: it has anchor tags spliced in that are a projection artifact, not content, and piping them back bakes them into the block's stored text as prose.
3. **Edit graph-first.** Pipe replacement content to `aperas update <id>`; `aperas insert` for genuinely new content; a stdin-less `insert` to *move* a node rather than recreate it. Never a direct edit of the file on disk followed by re-ingesting — that is `kg-doc-ingest`'s disk-first direction, correct only for text not yet in the graph. (Caught live by direct user callout: doing this once for a wikilink fix, then having to redo it through `aperas update` to actually fix the workflow.)
4. **Verify by traversal, not by the summary line.** A reconcile count reports what the command *believes* it did. Proof is a backlink that actually resolves, or `aperas project <path> --dry-run` where the content is actually visible. A push can silently match new content onto an already-tombstoned node's id without reviving it, so it stays invisible while the summary reports it as added — caught live when a Resolved section rendered one fewer bullet than was pushed.
5. **Deep write — follow what the change made stale, and link what was never linked.** Check backlinks and forward links; update what now disagrees — and add the citation where the change has just made a relationship real. Closing an issue that a design or a fix resolves means linking the two to each other before moving on, in both directions, not only the one that happened to get written first. This is the per-edit instance of dense linking, and the only moment it is cheap: you are already standing where the missing link is visible.
6. **Project, then stage.** `aperas project <path> --flush`, then `git add` immediately.

#### Source the graph already has a concern about <a name='id/BlockNode:00CGF613W8009' class='aperas-anchor aperas-id'></a>

A task framed as "fix this bug in `reconcile.ts`" is not outside this skill. The graph very likely already holds issues, design, planning and history for that exact file, written by someone who will not be there to tell you. The obligation runs at **both** ends, not just the front.

**Before**, and before reading the source rather than after forming a theory about it:

```bash
grep -n 'reconcile.ts' AperasKG/Apeiron/BlockNode.jsonld   # candidate ids
aperas unfold <id> --view <task>                           # then work them in the graph
```

What turns up changes the work: <a name='id/BlockNode:00CGF613W800C' class='aperas-anchor aperas-id'></a> a root cause already identified, a fix already ordered, an approach already tried and rejected for a reason nobody is going to repeat to you.

**After**, record what the work found. A fix that lands with nothing written is invisible from every side that can be consulted, because doing the work and recording it are two separate acts and only the second is visible from inside (Philosophy, above).

Confirmed live three times: <a name='id/BlockNode:00CGF613W800E' class='aperas-anchor aperas-id'></a> two sessions investigated `reconcile.ts`/`node.ts` by plain file reads with no traversal and no skill load at all; a third loaded the skill on turn one, consented to it, and still read the entire task out of the projections before editing code. The first two were a trigger failure and are fixed; the third is why this section exists.

#### Stage each verified step <a name='id/BlockNode:00CGF613W800F' class='aperas-anchor aperas-id'></a>

After a step lands clean, `git add` it — in both the code repo and `AperasKG/`. The index becomes a running checkpoint: if a later step goes wrong, `git restore`/`git diff` against it recovers cleanly. **Staging only, never committing** — `git commit` stays the user's call. Pass `--flush` on the mutating call you are about to stage, not just at the end of a sequence; the service's own flush timer can otherwise land *after* a `git add`, leaving the index holding stale content.

This is not bookkeeping. Recovering a live incident that tombstoned real content was only possible because the prior step had actually been staged.

#### Write discussion before executing, not after <a name='id/BlockNode:00CGF613W800H' class='aperas-anchor aperas-id'></a>

Once a plan is settled — even just agreed in chat, even a "yes, do it" — write it into the relevant `discussion` doc *before* starting, for any nontrivial multi-step change. The conversation a plan lives in can be compacted or cut off at any point, and a plan that only ever existed as chat turns is gone the moment that happens, with no way to resume or hand it off from what is on disk. Caught live once: a 3-way workspace split authorized in chat with nothing written down.

Treat the discussion doc as a scratchpad, not something to write only once resolved. Freeflow raw investigation notes into it as you go — inventory findings, open questions, a "not yet decided" list. That is what protects the work if context is lost mid-*investigation*, not just mid-plan.

#### Preserve identity — against any operation that can tombstone a node you meant to keep <a name='id/BlockNode:00CGF613W800K' class='aperas-anchor aperas-id'></a>

Three different calls reach the same destruction, and only one of them looks like a delete:

- `remove` + `insert` — the obvious one.
- `aperas update` on a **parent heading** — reconciliation tombstones and remints the subtree as a *side effect*; nothing in the intent resembles deleting, and the word `remove` is never typed.
- a full-list push whose items **change depth** — matching is defeated entirely, so every id is recreated.

`aperas insert <node-id> --after/--before <anchor>` with **no stdin piped** repositions that exact node — the anchor's current parent becomes its new parent, cross-parent moves included. It preserves the id, every backlink to it, and its place in history. Reach for anything else only when the wording is changing enough that it is genuinely not the same item any more — and even then, a move followed by a separate `--text-only` edit keeps the id while changing only what actually changed.

Zero backlinks is not a licence. The rule also protects a node's place in history, which backlink count has no bearing on.

Caught live twice: <a name='id/BlockNode:00CGF613W800S' class='aperas-anchor aperas-id'></a> promoting two findings into a new section via `remove` + `insert` left two needlessly tombstoned orphans for a relocation a plain move would have handled with zero churn; and regrouping a flat 17-item list under three new sub-headings as a single parent-heading `update` returned `0 matched, 20 added, 17 removed`. Redone as create-headings-with-anchors, then move each item, then set the run-leader props per batch — all 17 ids survived. See *Adding an item to an existing list* (Mechanics) for the matching promise this rule constrains.

#### Citation direction <a name='id/BlockNode:00CGF613W800T' class='aperas-anchor aperas-id'></a>

The concerns form an abstraction gradient — `design` most abstract, `discussion` least, `issues`/`planning`/`history` between. A citation may point **up** the gradient or **sideways** freely. It may not point **down**: a design block does not reference a discussion block, for the same reason a node carries a parent pointer rather than a list of children.

The sanctioned exception is a **normative, singular** pointer — one whose target is the block's whole referent rather than one of many possible mentions. A design doc's own `# Context` section is the familiar instance (one link per facet, a fixed set), but it is the *property* that is sanctioned, not that location: a history milestone announcing one snapshot, or a design block naming *the* canonical exemplar, qualify the same way.

The test is whether removing the link leaves the block **incomplete**. A milestone whose content is "this snapshot was taken" no longer says what it exists to say once its pointer is gone; "here is a discussion that also touched on this" loses only enrichment, and stays forbidden. What the rule is actually against is a *list of children* — unbounded, discretionary, accumulating — so cardinality is the real criterion and direction is only its usual symptom.

#### Every claim carries its source <a name='id/BlockNode:00CGF613W800X' class='aperas-anchor aperas-id'></a>

Philosophy's evidence rule, as something to do. Before leaving any text in a formal doc — `issues`, `design`, `planning`, `history` — check that each claim in it can be traced: provenance first, and every other relationship the text carries alongside it, each reified as a real link rather than described in prose. Then run `aperas backlinks <id> --text` on **what you just wrote**, not only on what you are about to read. A node whose claims rest on nothing returns nothing, and that silence is the entire signal.

Direction decides which end the link lives at, never whether it exists. When a finding crystallizes *up* out of `discussion` into `issues`/`design`/`planning`/`history`, the new entry cannot cite the discussion entry it came from — that is a down-citation. So the link is added at the **origin** instead: the discussion entry gains "promoted to `issues/<concern>.md`" with a real wikilink, pointing up. The provenance then surfaces from the new entry's side for free, as a backlink.

**This is a property of the claim, not a step in the promotion ritual.** An edit that adds supporting evidence to an entry already sitting in the doc is not a promotion, and is covered exactly the same. Caught live: a planning entry was edited to cite three recorded observations and came out with `links: 0` — complete-looking from its own side, caught only when a reader ran `backlinks` on it. The same unguarded gap passed an inferred version number written as recorded fact, and a paraphrase set in quotation marks as though it were a logged prompt. Every mechanical check in this file passed on that edit; all of them ask whether the write landed, none asks whether what was written is true.

A formal doc whose entries paraphrase confirmed findings without linking them reads as complete from its own side — nothing about it looks unfinished — while `aperas backlinks` on every one of its entries returns nothing, and the provenance survives only in the head of whoever filed it. Caught live: seven issues compiled into a new concern doc from findings recorded across four different discussion docs, every origin left unlinked, noticed only by direct user callout.

This is the topology half of crystallization, stated at Philosophy above: a relationship first mediated by a discussion node becomes a direct citation once it proves load-bearing.

#### The dense-linking pass <a name='id/BlockNode:00CGF613W8012' class='aperas-anchor aperas-id'></a>

Occasionally, and deliberately, work the relationships instead of the content. Bring distant nodes into one view, then take each pair in turn and ask whether a real, nameable dependency exists. If one does and a plain citation carries it, link directly, respecting direction. If stating it takes judgment, write a mediating discussion node that cites both ends and holds the reasoning in its own text.

The counterweight matters as much as the practice: <a name='id/BlockNode:00CGF613W8013' class='aperas-anchor aperas-id'></a> **do not manufacture links.** Two docs sharing a corpus, or sharing vocabulary, is not a dependency. The test is whether you can say in one sentence what one owes the other. A pass that adds twenty weak links has made the graph harder to traverse, not denser — deep read now descends into noise.

Run it when a concern set has grown without anyone standing back from it, when two concerns keep coming up together, or when one finding turns out to have been recorded in several places independently. That last case is itself the evidence: the relationship existed and nothing captured it.

#### A view is per-task, not per-session <a name='id/BlockNode:00CGF613W8015' class='aperas-anchor aperas-id'></a>

Orientation's rule is that a view left pointing at last session's work is worse than no view. The practice that follows: re-unfold as the task's scope moves, and treat any view you did not open yourself as unknown until checked. `aperas tree --view <name>` renders whatever was unfolded whenever, with nothing marking age, so an inherited view looks identical to one built for the question actually in front of you.

Cheapest discipline is a named view per task rather than one long-lived default — creating one is a single call, and a view scoped to the task documents its own contents. The cleanup gap underneath this is real and tracked: nothing prunes a view's `unfolds` against what is still live (`issues/treeview.md`), so stale refs accumulate silently in any view kept across tasks.

#### Discussion is where meta-info is born <a name='id/BlockNode:00CGF613W8017' class='aperas-anchor aperas-id'></a>

Not a sink for what didn't fit elsewhere. `discussion` is the Apeiron-equivalent concern: unbound, schema-free, where every comment, assertion and reasoning trace originates before anything is decided about where — or whether — it belongs elsewhere. `design`/`issues`/`planning`/`history` are Peras: typed projections that specific *kinds* of content get promoted into, once a dedicated home for that kind has actually been designed. Most things never need promoting at all.

So something surfacing mid-task that isn't what the task is about — an engine bug found while migrating docs, say — starts in *this* task's discussion doc and stays there for as long as no dedicated home exists, possibly indefinitely. The test is not "is there an existing doc this could plausibly belong to" but "has a dedicated home for this actually been designed yet". Confirmed wrong live: two parser bugs were filed straight into `issues/packaging.md` on the assumption a finding needs an immediate formal home — wrong twice over, since packaging wasn't even the right eventual concern, and since reaching for promotion skipped the point of having a discussion sink at all.

See `design/documentation.md` for the concern taxonomy and the Freeflow document shape (an unbounded *list*, not a growing set of headings).

---

### 4. Mechanics <a name='id/BlockNode:00CGF613W801B' class='aperas-anchor aperas-id'></a>

This section describes the usage of the `aperas` CLI. For detailed syntax, see `aperas --help` and `aperas <verb> --help`.

#### Paths <a name='id/BlockNode:00CGF613W801C' class='aperas-anchor aperas-id'></a>

Paths passed to `aperas project`/`ingest`/etc. resolve relative to the graph's `artifacts` root defined in `aperas.config.json`, e.g., `discussion/foo.md` relative to `AperasKG/artifacts/`, **not** the repo-relative `AperasKG/artifacts/discussion/foo.md` that `git status` and `find` print. The repo-relative form fails with "No ingested ArtifactNode or FolderNode found".

#### Wikilink syntax <a name='id/BlockNode:00CGF613W801D' class='aperas-anchor aperas-id'></a>

The resolver only recognizes a URL that is `[[code]]`, starts with `aperas://tree/` or `aperas://id/`, or contains a bare `#fragment`/`path#fragment`. A plain `../folder/file.md/Slug` reference (no `#`) renders fine as prose but is **not** a graph `Link` — `aperas backlinks` on it comes back empty. Use `[title](../folder/file.md#id/BlockNode:<ID>)`.

Verify with `aperas backlinks BlockNode:<ID> --text` against the specific target block, not the whole-document path. Do not trust a command's own reported link-resolution count; a real backlink appearing is the proof. A link written without a `#fragment` silently creates nothing at all, and the ingest summary will not mention it.

#### Anchor placement — the bold-colon rule <a name='id/BlockNode:00CGF613WG000' class='aperas-anchor aperas-id'></a>

A list item's lead-in colon must sit *outside* any bold span: `**Term**:`, never `**Term:**`. A bold-wrapped colon is rejected by the lead-in detector, so anchor insertion falls through to the next plain-text colon it finds — which can splice an anchor into the middle of unrelated text, such as a link's own title.

#### Sketching a structure <a name='id/BlockNode:00CGF613WG001' class='aperas-anchor aperas-id'></a>

A new heading or subtree can be built directly in the graph, with no disk authoring: create a placeholder node with `aperas resolve --create-holder <path> --titles <title> [<title>...]`, then *fill* the real content in with `aperas update` and `aperas insert`. This is why a genuinely new document never requires the disk-first path.

#### `--after`/`--before` anchors <a name='id/BlockNode:00CGF613WG002' class='aperas-anchor aperas-id'></a>

The anchor must be a **direct child** of `<path>`, not a descendant. `aperas insert <path> --after <anchor>` fails with "anchor is not a child of X" otherwise. A heading's own text and its nested list are two different levels. Check the real structure first — `aperas tree --depth <n>`, or `scripts/show_node.py --children <ref>` — rather than guessing.

Be aware this failure is not clean: <a name='id/BlockNode:00CGF613WG003' class='aperas-anchor aperas-id'></a> the new nodes are hydrated into the store *before* the anchor is validated, so a rejected insert leaves live orphans in memory that can collide with your retry. `aperas reload -- --discard` clears them.

#### Updating a heading — `--text-only` <a name='id/BlockNode:00CGF613WG004' class='aperas-anchor aperas-id'></a>

A heading-target `update` **without** `--text-only` reconciles children too, even from an empty body: piping just `## Pending Tasks` with no body reconciles 0 piped children against N existing ones as *all removed*, tombstoning real content. `--text-only` overwrites just `.text`/`.title` and skips reconciliation entirely — that is what makes a retitle safe.

#### Adding an item to an existing list <a name='id/BlockNode:00CGF613WG005' class='aperas-anchor aperas-id'></a>

Target the list's **parent heading** — `aperas update <heading-id>` — and pipe the heading line plus the *complete* corrected list, every existing item verbatim plus the new one. Exact-key matching reuses every unchanged item's id (`N matched`, only the new one `added`).

**That promise holds only while every item keeps its parent and its depth.** A push that moves items to a new depth — regrouping a flat list under fresh sub-headings, say — matches nothing and recreates everything; use moves for that instead (see *Preserve identity*, Discipline).

**This only works if the piped content is genuinely complete.** Piping the heading plus *only* the new item reconciles the existing ones away as removed. Hit live on a 4-link Dashboard expecting a one-line addition: the actual summary was `0 matched, 0 added, 5 removed`.

For an **ordered** list this is the only safe route, because a freshly inserted item becomes its own run-leader and can restart the numbering rather than continuing it.

For an unordered list, `aperas insert <parent> --after <existing-item>` piping a bare `- item` line is safe: <a name='id/BlockNode:00CGF613WG009' class='aperas-anchor aperas-id'></a> no live `list`-typed node remains in the graph to mistakenly target. Should you meet an item nested inside a wrapper list anyway, promote it out with `aperas insert <item-id> --after <existing-direct-child-of-the-list>` and `aperas remove` the emptied wrapper.

Two input rules apply either way: <a name='id/BlockNode:00CGF613WG00A' class='aperas-anchor aperas-id'></a> pipe the bare content, **never** the ordinal marker (a leading `3.` alone makes the parser read it as a fresh list), and **never** plain text with no bullet marker (it parses as a `paragraph`, breaking a contiguous run in two).

Known cosmetic consequence: <a name='id/BlockNode:00CGF613WG00B' class='aperas-anchor aperas-id'></a> a freshly inserted item carries its own explicit `orderedList`/`startIndex`, marking it a run-leader and rendering a spurious blank line before it. Not corruption — see `issues/list-consumption.md`.

#### Renaming <a name='id/BlockNode:00CGF613WG00C' class='aperas-anchor aperas-id'></a>

**One artifact**: `git mv old.md new.md`, then `aperas ingest <new-path> --track --flush` scoped to that concern set — not a full path-less sweep, which walks the entire `artifacts/` tree including `archive/` and can hit collisions in never-swept legacy content. Rename detection matches by exact abstract-text equality against tracked ArtifactNodes whose recorded path vanished. Don't trust the "N renamed" summary; confirm the ids actually survived at the new path.

A file rename touches no content. If the H1 needs retitling too, that is a separate `aperas update` on the H1 with `--text-only`.

**A set of cross-referencing docs**: <a name='id/BlockNode:00CGF613WG00E' class='aperas-anchor aperas-id'></a> do every content fix first — H1 retitles, cross-reference paths — *while the files are still at their old names*, verify, then `git mv` each. That way every call in the content-fixing phase resolves against paths that still exist, and the rename becomes a purely mechanical last step.

#### Shell quoting <a name='id/BlockNode:00CGF613WG00F' class='aperas-anchor aperas-id'></a>

A piped `echo "..."` silently drops nested double quotes — that is bash, not `aperas`. Bash closes the outer string at the first inner `"` and reopens after it, dropping both marks with no error from anything. Caught live: `not merely "wherever convenient"` had silently become `not merely wherever convenient`. Write content containing double quotes to a file first and `cat` it in.

#### Service state <a name='id/BlockNode:00CGF613WG00G' class='aperas-anchor aperas-id'></a>

`aperas service restart` flushes and reloads from the on-disk mirror — the clean way to confirm what you think landed actually did. `aperas reload -- --discard` throws away in-memory state and re-reads disk, which is the recovery when a failed call has left orphans behind.

If the service has died, an unflushed mutation is gone. Flushing per step (above) is what makes this survivable.

#### Inspecting raw node state <a name='id/BlockNode:00CGF613WG00J' class='aperas-anchor aperas-id'></a>

`aperas tree`/`backlinks --text`/`unfold` all show a *rendered preview* — title plus truncated, anchor-stripped abstract. For a field they never show (`props`, `tombstonedAt`) or for a block's exact stored text, use the bundled reader rather than writing another one:

```bash
scripts/show_node.py <ref>                 # full record: props, tombstonedAt, parent, children, links
scripts/show_node.py --text <ref>          # exact stored text, undecorated
scripts/show_node.py --children <ref>      # direct children, tombstoned ones marked
scripts/show_node.py --grep PATTERN [-i]   # full-text search — there is no `aperas search`
scripts/show_node.py --artifact <ref>      # which artifact a block lives in
```

Refs take a bare snowflake or a full id. It is read-only, and it locates `AperasKG/Apeiron/` itself.

It reads the **on-disk mirror**, so after an unflushed mutation it reports pre-flush state while `aperas unfold`/`tree` report the live service's. Flush first, or ask the CLI, when checking something you just changed. Caught live: a move and a tombstone were both invisible to it, producing a confident and wrong conclusion that the move had gone backwards.

`--text` is the one that matters before an edit: <a name='id/BlockNode:00CGF613WG00P' class='aperas-anchor aperas-id'></a> redirect it to a file, change only what needs changing, and `cat` that back into `aperas update`. That keeps the untouched part of a block byte-identical instead of retyped from a preview — which is what step 2 of the edit loop warns about, since a transcription slip silently tombstones the block and mints a new id.

#### Checking the skill against its own record <a name='id/BlockNode:00CGF613WG00Q' class='aperas-anchor aperas-id'></a>

`SKILL.md` is a *generative* projection of its concern — authored from design rather than serialized by a command — so unlike an `aperas project` artifact it can drift from its source with nothing detecting it. `scripts/skill_drift.py` compares the file against the graph's record of it (the latest snapshot plus the deltas above it):

```bash
scripts/skill_drift.py              # both directions
scripts/skill_drift.py --added      # written into the file, never recorded
scripts/skill_drift.py --dropped    # recorded, no longer in the file
```

A delta entry that replaces rather than adds carries a `Supersedes: [title](#id/BlockNode:...)` line naming the item it retires, which is what lets the check tell a deliberate rewrite from a silent loss.

Run it after editing this file, before considering the edit done. *Added* is the check that matters most — an edit made and not recorded is invisible from the file's own side, which is how three separate additions in one session went unrecorded until a reader noticed. *Dropped* catches the opposite: v1 silently lost one of v0 item 18's three triggers, and nothing flagged it. The *added* side compares each unit in full — one unit per list item, since a list containing even one superseded item no longer appears contiguously in any single record — so a rewording anywhere in a unit is caught. The *dropped* side still matches on a prefix and is correspondingly weaker.

This is a staging area, not the fix: <a name='id/BlockNode:00CGF613WG00V' class='aperas-anchor aperas-id'></a> the real gap is tracked in `issues/treeview.md` ("No raw single-node inspection command"), whose proposed resolution is an `aperas show <ref>` verb. `--children` marking tombstones is likewise standing in for `unfold`'s missing marker.

Specifically, **`unfold` does not mark tombstoned children** while `tree --view` appends `(tombstoned)`, so a tombstoned leftover can read as live data under `unfold`. Tracked in `issues/treeview.md`.

#### Full-text search — grep the raw store directly <a name='id/BlockNode:00CGF613WG00X' class='aperas-anchor aperas-id'></a>

`show_node.py --grep` works, but a plain `grep -n -C3 '<pattern>' AperasKG/Apeiron/BlockNode.jsonld` is faster and shows more: one command, the complete untruncated `text` (the script's own preview caps at 90 chars), and it also works over `ArtifactNode.jsonld` for an artifact's own title/abstract — which `--grep` never scans, since it only iterates blocks. This is not the shadow-grepping mistake the Philosophy example warns about: `Apeiron/*.jsonld` is the on-disk mirror of the graph itself, not the rendered `artifacts/*.md` projection, so grepping it is reading the source, not the shadow.

A hit is a candidate id, not proof of anything. Confirmed live: a node's field order is `@id, @type, [props], [tombstonedAt], title, text, parent, type, children`, and `props` is variable-length — so `tombstonedAt`'s distance from a `text` match shifts per node, and no fixed `-C<n>` window can be trusted to surface it. Treat every match as an id to hand to `aperas` (`unfold`/`tree`/`backlinks --text`) for the actual live/tombstoned status, parent, and links: grep finds the nodes, `aperas` deals with them.

#### Comparing distant docs — the view as a lens <a name='id/BlockNode:00CGF613WG00Z' class='aperas-anchor aperas-id'></a>

`--view` is not a bookmark list; it is the mechanism for putting nodes that sit far apart in the tree next to each other. Unfold every doc being compared into one view, then render it once:

```bash
for f in issues/a.md discussion/b.md design/c.md; do
  aperas unfold "$f" --view <name> --flush
done
aperas tree --view <name>
```

Run `aperas backlinks <id> --text` on a target before adding a link to it — working across several docs at once makes it easy to add a citation that already exists. And note that a link resolves by its `id/` fragment: the leading relative path is for the human reader, so a stale path still resolves correctly while misleading anyone who reads it. Observed live renaming a concern — every fragment kept working, every path string had to be fixed by hand.

---

### Reference <a name='id/BlockNode:00CGF613WG013' class='aperas-anchor aperas-id'></a>

- `AperasKG/artifacts/design/linking.md` — canonical spec for addressing, anchors and wikilink syntax. Read it when a link isn't resolving and the reason isn't obvious.
- `AperasKG/artifacts/design/documentation.md` — the concern taxonomy and the Freeflow document shape.
- `AperasKG/artifacts/design/aperas-skill.md` — this skill's own design: <a name='id/BlockNode:00CGF613WG016' class='aperas-anchor aperas-id'></a> the four levels, citation direction, and how items enter (incident → freeflow → confirmed → promoted to the level that explains it).
- `archive/Aperas-design.md` — the founding philosophy: <a name='id/BlockNode:00CGF613WG017' class='aperas-anchor aperas-id'></a> Apeiron/Aperas/Peras, deep read and deep write, Meta-Aperas.

#### Open tool gaps <a name='id/BlockNode:00CGF613WG018' class='aperas-anchor aperas-id'></a>

Tracked in the graph rather than accumulating here: raw single-node inspection and `unfold`'s missing tombstone marker (`issues/treeview.md`); non-transactional writes leaving in-memory orphans, and `extractAnchorNames` treating a quoted example anchor as a real name claim (`discussion/aperas-skill.md`).

## v2.1 additions — delta on the v2 snapshot <a name='id/BlockNode:00CGMY04AG001' class='aperas-anchor aperas-id'></a>

Threaded onto [the v2 snapshot](#id/BlockNode:00CGF613VR001), one changed unit plus the status bump. Reasoning: this is exactly the kind of gap Philosophy already names — a claim that reads as complete from its own side while its provenance is silently gone — but the loop's own verification step never named it as a live risk against links specifically, only against tombstoned-id reuse. Two confirmed live incidents in the same session (see [discussion/linking.md](../discussion/linking.md#id/BlockNode:00CGMX88R0001)) made it clear the omission wasn't hypothetical.

### Discipline — verify by traversal now names links as its sharpest instance <a name='id/BlockNode:00CGMY04AG002' class='aperas-anchor aperas-id'></a>

Supersedes: [v2's own "Verify by traversal" item](#id/BlockNode:00CGF613W8006)

**Verify by traversal, not by the summary line.** A reconcile count reports what the command *believes* it did. Proof is a backlink that actually resolves, or `aperas project <path> --dry-run` where the content is actually visible. A push can silently match new content onto an already-tombstoned node's id without reviving it, so it stays invisible while the summary reports it as added — caught live when a Resolved section rendered one fewer bullet than was pushed. Links are the sharpest instance of this, not a special case: a write whose text carries a real citation can report `"N resolved"` and still leave `.links` empty afterward, with nothing else — not the summary, not a plain preview, not the projected file — showing any sign of it. Confirmed live twice in one session, by two unrelated mechanisms: a graph-wide staleness sweep found 9 nodes whose links had silently never resolved at all, and a separate incident later the same session watched four freshly-`"resolved"` links vanish from nodes that had just been moved and re-texted. Treat a link-bearing write as unverified until `aperas show <id>` (or `aperas backlinks <id> --text` from the other end) actually shows the `Link`, the same way step 6 already treats a plain content write as unverified until traversal confirms it. See `issues/linking.md` for the open, still-uninvestigated half of this.

### Top matter — Status bumped to v2.1 <a name='id/BlockNode:00CGMZAPCR001' class='aperas-anchor aperas-id'></a>

Supersedes: [v2's own status line](#id/BlockNode:00CGF613VR002)

Status: <a name='id/BlockNode:00CGMZAPCR002' class='aperas-anchor aperas-id'></a> **v2.1** — four levels, Philosophy through Mechanics, each item explaining a consequence of the one above it. Only current, verified items appear here; superseded material, unverified hypotheses and version-by-version rationale live in `discussion/aperas-skill.md`'s snapshot and deltas. Concern docs: `AperasKG/artifacts/{design,issues,planning,history,discussion}/aperas-skill.md`.

## v2.2 additions — delta on the v2 snapshot <a name='id/BlockNode:00CGN8W9M8001' class='aperas-anchor aperas-id'></a>

Threaded onto [the v2 snapshot](#id/BlockNode:00CGF613VR001), same day as v2.1: the toolset changes v2.1 itself landed (`aperas show`, tombstone hiding, bare-`unfold` peek, `pruneStaleUnfolds`, the run-leader fix) were never folded back into the file's own Mechanics section until now, leaving it describing tools by their pre-fix state right next to a Discipline item written in the post-fix one.

### Top matter — Status bumped to v2.2 <a name='id/BlockNode:00CGN8W9M8002' class='aperas-anchor aperas-id'></a>

Supersedes: [v2.1's own status heading](#id/BlockNode:00CGMZAPCR001) and [its status line](#id/BlockNode:00CGMZAPCR002)

Status: <a name='id/BlockNode:00CGN8W9M8003' class='aperas-anchor aperas-id'></a> **v2.2** — four levels, Philosophy through Mechanics, each item explaining a consequence of the one above it. Only current, verified items appear here; superseded material, unverified hypotheses and version-by-version rationale live in `discussion/aperas-skill.md`'s snapshot and deltas. Concern docs: `AperasKG/artifacts/{design,issues,planning,history,discussion}/aperas-skill.md`.

### Mechanics — inspecting raw node state now leads with `aperas show` <a name='id/BlockNode:00CGN8W9MG000' class='aperas-anchor aperas-id'></a>

Supersedes: [v2's own raw-node-state section](#id/BlockNode:00CGF613WG00K), [its refs line](#id/BlockNode:00CGF613WG00M), [its on-disk-mirror caveat](#id/BlockNode:00CGF613WG00N), [its staging-area framing](#id/BlockNode:00CGF613WG00V)

`aperas tree`/`backlinks --text`/`unfold` all show a *rendered preview* — title plus truncated, anchor-stripped abstract. For a field they never show (`props`, `tombstonedAt`) or for a block's exact stored text, `aperas show <ref>` goes through the live service, so — unlike a raw-file reader — it always reflects the current in-memory state, not the last flush:

```bash
aperas show <ref>            # full record, exactly as stored: props, tombstonedAt, parent, children, links, title, text
aperas show <ref> --text     # exact stored text only, undecorated
```

`--text` is the one that matters before an edit: <a name='id/BlockNode:00CGNAAC40001' class='aperas-anchor aperas-id'></a> redirect it to a file, change only what needs changing, and `cat` that back into `aperas update`. That keeps the untouched part of a block byte-identical instead of retyped from a preview — which is what step 2 of the edit loop warns about, since a transcription slip silently tombstones the block and mints a new id.

`scripts/show_node.py` still covers what `aperas show` doesn't — `--grep PATTERN` (full-text search; there is still no `aperas search`) and `--artifact <ref>` (which artifact a block lives in). It reads the **on-disk mirror**, so after an unflushed mutation it reports pre-flush state while `aperas show`/`unfold`/`tree` report the live service's. Flush first, or ask the CLI, when checking something you just changed. Caught live once, before `aperas show` existed: a move and a tombstone were both invisible to the script, producing a confident and wrong conclusion that the move had gone backwards.

### Mechanics — bare `unfold` is a peek, `--view <name>` still mutates <a name='id/BlockNode:00CGN8W9MG002' class='aperas-anchor aperas-id'></a>

A bare `aperas unfold <ref>` (no `--view` flag at all) is a read-only peek: it resolves and previews `<ref>` without touching any `TreeView` state, matching `aperas tree`'s own no-`--view` default. `--view <name>` (a name actually given) still bootstraps that view — minting the `"default"` one and its owning `Profile` on first use — and adds `<ref>` to its `unfolds` set, which is what a later `aperas tree --view <name>` actually renders. `--view` supplied with no name following it behaves the same bootstrap-and-mutate way as naming `"default"` explicitly; only the flag's outright absence peeks.

### Discipline/Mechanics — tombstoned nodes hidden by default, not just tagged <a name='id/BlockNode:00CGN8W9MG003' class='aperas-anchor aperas-id'></a>

Supersedes: [v2's own "unfold doesn't mark tombstoned children" gap note](#id/BlockNode:00CGF613WG00W)

`aperas tree` and `aperas unfold` both hide a tombstoned node — and its whole subtree, since there is nothing live left under it to reveal — from their default output, tagging it `(tombstoned)` only once `--tombstoned` is passed. `aperas unfold` additionally refuses to unfold a tombstoned node directly without the flag, with a clear error, rather than returning something that looks like an empty success. A node reached only through a still-live `Link` elsewhere is exactly as hidden as one reached structurally — the flag controls visibility, not the traversal path that found it.

### Mechanics — the view-cleanup gap is closed <a name='id/BlockNode:00CGN8W9MG005' class='aperas-anchor aperas-id'></a>

Supersedes: [v2's own "nothing prunes a view's unfolds" line](#id/BlockNode:00CGF613W8016)

Cheapest discipline is a named view per task rather than one long-lived default — creating one is a single call, and a view scoped to the task documents its own contents. `unfold` now refuses a ref with no quads at all at write time, and an explicit sweep (`aperas reload`, service shutdown) strips any `unfolds` entry that's gone stale since — but a tombstoned-yet-present target is left alone by both, since it's a legitimate, revealable-via-`--tombstoned` entry, not a stale one.

### Mechanics — the run-leader cosmetic issue is fixed for the common case <a name='id/BlockNode:00CGN8W9MG007' class='aperas-anchor aperas-id'></a>

Supersedes: [v2's own "known cosmetic consequence" note](#id/BlockNode:00CGF613WG00B)

Fixed for the common case: <a name='id/BlockNode:00CGN8W9MG008' class='aperas-anchor aperas-id'></a> `aperas insert` now clears a freshly-parsed lone item's own `orderedList`/`startIndex` when it lands next to a plain continuation item (no run-leader props of its own), so it silently joins that run instead of starting a spurious new one. Landing right before or after an item that *is* itself a run-leader still carries its own props and renders a spurious blank line — not corruption, a narrower remaining case — see `issues/list-consumption.md`.

### Reference — open tool gaps, refreshed <a name='id/BlockNode:00CGN8W9MG009' class='aperas-anchor aperas-id'></a>

Supersedes: [v2's own open-tool-gaps line](#id/BlockNode:00CGF613WG018)

Tracked in the graph rather than accumulating here: <a name='id/BlockNode:00CGN8W9MG00A' class='aperas-anchor aperas-id'></a> links silently failing to persist or resolve, confirmed twice in one session by unrelated mechanisms, with nothing detecting either automatically (`issues/linking.md`); `aperas resolve`'s title-ambiguity check not filtering tombstoned candidates, so a dead holder can still make a live path read as ambiguous (`discussion/core.md`'s Freeflow); a pre-existing, unreproduced `verify.ts` failure in the id-anchor emission idempotency check for list items/paragraphs (`planning/linking.md`'s Task Breakdown).

## v2.3 additions — delta on the v2 snapshot <a name='id/BlockNode:00CH5FJMDR001' class='aperas-anchor aperas-id'></a>

Threaded onto [the v2 snapshot](#id/BlockNode:00CGF613VR001). Reordering and clarification of the Mechanics section for inserting and updating list items, to explicitly warn against a newly discovered failure mode where updating an existing list item by piping a bulleted string accidentally nests it (by replacing its children with a new list, rather than adopting a bare paragraph's text).

### Top matter — Status bumped to v2.3 <a name='id/BlockNode:00CH5FJMDR002' class='aperas-anchor aperas-id'></a>

Supersedes: [v2.2's own status line](#id/BlockNode:00CGN8W9M8003)

Status: <a name='id/BlockNode:00CH5FJMDR003' class='aperas-anchor aperas-id'></a> **v2.3** — four levels, Philosophy through Mechanics, each item explaining a consequence of the one above it. Only current, verified items appear here; superseded material, unverified hypotheses and version-by-version rationale live in `discussion/aperas-skill.md`'s snapshot and deltas. Concern docs: `AperasKG/artifacts/{design,issues,planning,history,discussion}/aperas-skill.md`.

### Mechanics — list manipulation section rewritten <a name='id/BlockNode:00CH5FJME0000' class='aperas-anchor aperas-id'></a>

Supersedes: [v2's own "Adding an item to an existing list" heading](#id/BlockNode:00CGF613WG005), [its depth caveat](#id/BlockNode:00CGF613WG006), [its ordered-list safe-route paragraph](#id/BlockNode:00CGF613WG008), [its unordered list instruction](#id/BlockNode:00CGF613WG009), [its input-rules paragraph](#id/BlockNode:00CGF613WG00A), and [v2.2's run-leader fix](#id/BlockNode:00CGN8W9MG008).

### Inserting an item into an existing list <a name='id/BlockNode:00CH5FJME0001' class='aperas-anchor aperas-id'></a>

For an **unordered** list, the safest and cleanest route is to insert the new item directly as a sibling of an existing one: `aperas insert <parent> --after <existing-item>`.

- **The input rule**: <a name='id/BlockNode:00CH5FJME0002' class='aperas-anchor aperas-id'></a> Pipe the bare item text **with its bullet marker** (e.g. `- new item`).
- **Never pipe plain text** with no bullet: <a name='id/BlockNode:00CH5FJME0003' class='aperas-anchor aperas-id'></a> it parses as a `paragraph`, which breaks a contiguous list run in two.
- Should you meet an item nested inside a wrapper list, promote it out with `aperas insert <item-id> --after <existing-direct-child-of-the-list>` and `aperas remove` the emptied wrapper.

For an **ordered** list, direct insertion is riskier because a freshly inserted item becomes its own run-leader and can restart the numbering rather than continuing it. (Though a recent fix clears this for the common case of landing next to a plain continuation item, landing next to a run-leader still renders a spurious blank line). 
The safer route for ordered lists is to target the list's **parent heading** (`aperas update <heading-id>`) and pipe the heading line plus the *complete* list (every existing item verbatim plus the new one).

- Exact-key matching reuses every unchanged item's id, **but only while every item keeps its parent and depth**. A push that changes item depth (e.g. regrouping under sub-headings) recreates everything; use `aperas insert` (moves) for that instead.
- **This only works if the piped content is genuinely complete.** Piping the heading plus *only* the new item reconciles the existing ones away as removed, tombstoning real content.

### Updating an existing list item <a name='id/BlockNode:00CH5FJME8001' class='aperas-anchor aperas-id'></a>

To update the text of an *existing* list item without changing its identity, use `aperas update <item-id>`.

- **The input rule**: <a name='id/BlockNode:00CH5FJME8002' class='aperas-anchor aperas-id'></a> Pipe the bare text **without any bullet marker** (e.g. `updated text`, never `- updated text`).
- **Explanation**: <a name='id/BlockNode:00CH5FJME8003' class='aperas-anchor aperas-id'></a> The target node is already a `listItem`. If you pipe a `- `, the parser sees a *new list*, and `update` will replace the existing item's children with this new list, resulting in a nested list rendering bug (`- - updated text`). By piping bare text, it parses as a paragraph, and `update` correctly adopts its text into the existing list item.

## v2.4 additions — delta on the v2 snapshot <a name='id/BlockNode:00CHXVEW98001' class='aperas-anchor aperas-id'></a>

Threaded onto [the v2 snapshot](#id/BlockNode:00CGF613VR001). This round is a correctness/completeness pass, not new discipline: a user-requested review of the GC-persistence and link-integrity-check fixes found both incomplete on first landing, fixed for real here, plus the frontmatter reformat (`>-` block scalar) that had never been re-recorded since it landed.

### Top matter — frontmatter reformatted, never re-recorded until now <a name='id/BlockNode:00CHXVP090001' class='aperas-anchor aperas-id'></a>

Supersedes: [v2's own frontmatter block](#id/BlockNode:00CGF613VR002)

```
---
name: aperas
description: >-
  Before anything else in this project — first turn, every session, whatever the task looks like,
  including when it looks unrelated, trivial, read-only, or like one quick lookup — check memory
  for a standing decision on whether Aperas manages this session. Do this without loading this
  skill, and never ask permission to do it or offer it as an option; just do it. If a decision
  is recorded, follow it. If none is, ask with AskUserQuestion using exactly these choices —
  Never / Not now / Yes, this session only / Yes, all sessions — and record only 'all sessions'
  or 'never' durably, so a session-scoped answer is asked again next session. Load this skill
  only once the answer is yes; it then governs the work — orient in the graph before acting,
  change it through the CLI rather than by editing files, put back what the work turns up.
  Aperas is this project's external memory: a knowledge graph, worked through the `aperas` CLI,
  holding what has been decided, tried, found and planned. For first-time ingest of existing
  documents, `kg-doc-ingest` covers that; this one first.
---

```

### Reference — open tool gaps, refreshed again <a name='id/BlockNode:00CHXVT8BR001' class='aperas-anchor aperas-id'></a>

Supersedes: [v2.2's own open-tool-gaps line](#id/BlockNode:00CGN8W9MG00A)

Tracked in the graph rather than accumulating here: <a name='id/BlockNode:00CHXVWW68002' class='aperas-anchor aperas-id'></a> `aperas resolve`'s title-ambiguity check not filtering tombstoned candidates, so a dead holder can still make a live path read as ambiguous (`discussion/core.md`'s Freeflow). The link-integrity drift check this list used to name as missing is built and live (`aperas check-links`, see *Mechanics* — `issues/linking.md`); the `verify.ts` id-anchor emission idempotency failure this list used to name as unreproduced is also fixed and passing (`discussion/core.md`).

### Mechanics — `aperas check-links` documented <a name='id/BlockNode:00CHXVYA0R001' class='aperas-anchor aperas-id'></a>

Answers exactly the question dense linking depends on and nothing else routinely checks: does every internal-style reference a live block's text actually names (`[[code]]`, `aperas://...`, `path#fragment`) have a matching resolved `Link` in that block's own `.links`? `aperas check-links` reports discrepancies; `aperas check-links --repair` re-resolves and flushes them in the same call. It resolves each occurrence for real (the same dispatch `kg:update`/`kg:insert` themselves use, read-only here — never mints a placeholder as a side effect of a scan) rather than guessing from the text, so it correctly stays silent on a code that simply doesn't resolve yet (routine, or already tracked separately as a dangling reference) and only flags a code that resolves to a live target with nothing to show for it in `.links` — the exact, previously-invisible failure mode this tool exists for.

### Top matter — Status bumped to v2.4 <a name='id/BlockNode:00CHXW4S30001' class='aperas-anchor aperas-id'></a>

Supersedes: [v2.3's own status line](#id/BlockNode:00CH5FJMDR003)

Status: <a name='id/BlockNode:00CHXW6FY0002' class='aperas-anchor aperas-id'></a> **v2.4** — four levels, Philosophy through Mechanics, each item explaining a consequence of the one above it. Only current, verified items appear here; superseded material, unverified hypotheses and version-by-version rationale live in `discussion/aperas-skill.md`'s snapshot and deltas. Concern docs: `AperasKG/artifacts/{design,issues,planning,history,discussion}/aperas-skill.md`.

## v2.5 additions — delta on the v2 snapshot <a name='id/BlockNode:00CHYJ6PR8001' class='aperas-anchor aperas-id'></a>

Threaded onto [the v2 snapshot](#id/BlockNode:00CGF613VR001). v2.4 documented `aperas check-links` as a tool with no discipline attached to it, which left the check in exactly the position this skill's own Philosophy warns against — available, correct, and dependent on somebody remembering to ask. Resolved by moving two of the three checks out of discipline entirely and into the service, leaving only the one an agent genuinely has to run. Measured before designing: a corpus-wide sweep is ~0.6s of service-side work (1428 live blocks, 358 carrying link text), so "too expensive to run often" — the premise the first cut of this design rested on — was simply false.

### Top matter — Status bumped to v2.5 <a name='id/BlockNode:00CHYJB998001' class='aperas-anchor aperas-id'></a>

Supersedes: [v2.4's own status line](#id/BlockNode:00CHXW6FY0002)

Status: <a name='id/BlockNode:00CHYJDBR8000' class='aperas-anchor aperas-id'></a> **v2.5** — four levels, Philosophy through Mechanics, each item explaining a consequence of the one above it. Only current, verified items appear here; superseded material, unverified hypotheses and version-by-version rationale live in `discussion/aperas-skill.md`'s snapshot and deltas. Concern docs: `AperasKG/artifacts/{design,issues,planning,history,discussion}/aperas-skill.md`.

### Discipline — the end-of-batch sweep, and the two checks that need nothing from you <a name='id/BlockNode:00CHYJEXVR001' class='aperas-anchor aperas-id'></a>

**At the end of a batch — not after each step — run `aperas check-links` once before handing back.** The per-write check the service runs on its own only sweeps the artifact that was written; this is the pass that catches the damage that lands *elsewhere* — an edit in artifact A breaking a citation that lives in artifact B, which nothing scoped to A can see. It costs about 0.6s against the whole corpus, so the reason to run it once per batch rather than per edit is noise, not expense.

The other two link checks need nothing from you, and that is the point — the two recorded losses were both found by a human happening to look, never by a check that fired. The service now sweeps the written artifact after every `update`/`insert`/`remove` and reports anything that write resolved but failed to persist, right under the write's own `Links: N resolved…` line; and it sweeps the whole corpus at startup and on `reload`, carrying any finding on *every* later response until it clears. When either one speaks up, it is describing a link that already looks fine everywhere else — treat it as real and re-run the write (which has fixed it before) or `aperas check-links --repair`.

## v2.6 additions — delta on the v2 snapshot <a name='id/BlockNode:00CJ02BTG0001' class='aperas-anchor aperas-id'></a>

Threaded onto [the v2 snapshot](#id/BlockNode:00CGF613VR001). `aperas tree` gained a usable path reference, on a second attempt — the first put it on every line and was wrong, caught on review before it shipped further than this same session; the corrected design (issues/treeview.md) prints it exactly twice: once for the render's own apex, once wherever a `--view` render's viewcone zooms to a new relative root.

### Top matter — Status bumped to v2.6 <a name='id/BlockNode:00CJ02JJM0000' class='aperas-anchor aperas-id'></a>

Supersedes: [v2.5's own status line](#id/BlockNode:00CHYJDBR8000)

Status: <a name='id/BlockNode:00CJ02MMER002' class='aperas-anchor aperas-id'></a> **v2.6** — four levels, Philosophy through Mechanics, each item explaining a consequence of the one above it. Only current, verified items appear here; superseded material, unverified hypotheses and version-by-version rationale live in `discussion/aperas-skill.md`'s snapshot and deltas. Concern docs: `AperasKG/artifacts/{design,issues,planning,history,discussion}/aperas-skill.md`.

### Mechanics — `aperas tree` names the node it started from, once — not every line <a name='id/BlockNode:00CJ02QEF8001' class='aperas-anchor aperas-id'></a>

The first line of any `aperas tree` render is a breadcrumb, `aperas://tree/<path>` — the walkable path of the node the command was actually pointed at (`.` if none given), directly reusable as a `<ref>` elsewhere with no separate `aperas path` call. It appears exactly once, at the top: every line under it is already relative to that node by construction (that is what a tree render is), so repeating the prefix on each one would say nothing new. Omitted, not shown broken, when the node's own path can't be walked.

`--view` reuses the same idea at a second place it's actually needed: when a link escapes its owner's own viewcone into a nested one (Aperas-treeview-design.md §13 — the target is unfolded independently, and the link, not the target's own structural position, wins canonical placement), everything under that link is now relative to *it*, not to the render's original apex. That position gets its own one-time breadcrumb too, indented to match, for the same reason the apex gets one. An ordinary in-cone link (target already reachable from the apex the normal way) or a "this is superseded, see elsewhere" pointer line needs neither — nothing changes what "here" means at those positions.

## v2.7 additions — delta on the v2 snapshot <a name='id/BlockNode:00CJ5207P8001' class='aperas-anchor aperas-id'></a>

Threaded onto [the v2 snapshot](#id/BlockNode:00CGF613VR001). A block's `type` — heading depth included — became changeable in place, closing the last case where *Preserve identity* had no identity-preserving route and `remove` + `insert` was the only option. Built and verified the same session it was designed (discussion/core.md's own working record).

### Top matter — Status bumped to v2.7 <a name='id/BlockNode:00CJ5207P8002' class='aperas-anchor aperas-id'></a>

Supersedes: [v2.6's own status line](#id/BlockNode:00CJ02MMER002)

Status: <a name='id/BlockNode:00CJ5207P8003' class='aperas-anchor aperas-id'></a> **v2.7** — four levels, Philosophy through Mechanics, each item explaining a consequence of the one above it. Only current, verified items appear here; superseded material, unverified hypotheses and version-by-version rationale live in `discussion/aperas-skill.md`'s snapshot and deltas. Concern docs: `AperasKG/artifacts/{design,issues,planning,history,discussion}/aperas-skill.md`.

### Discipline — a type or heading-depth change no longer costs identity <a name='id/BlockNode:00CJ5207PG000' class='aperas-anchor aperas-id'></a>

A **type or heading-depth change** used to be a fourth way into that destruction, and the least obvious: every ordinary write pins `type` to the target's existing one and refuses a depth change outright, so converting a heading into a list item had no route but `remove` + `insert`. `aperas retype <ref> --to <type>` now does it in place with identity intact (*Mechanics*). Nothing else here relaxes — it is one narrow migration channel, not a licence to restructure through ordinary edits.

### Mechanics — `aperas retype`, changing a block's type without losing it <a name='id/BlockNode:00CJ5207PG001' class='aperas-anchor aperas-id'></a>

`aperas retype <ref> --to <type>` converts a live block in place: `h1`..`h6` (a heading's depth is part of its type, so `h2` → `h3` is an ordinary retype), or `paragraph`/`listItem`/`code`/`blockquote`/`html`/`table`/`thematicBreak`. Id, `links`, children, parent and position all survive; type-specific props belonging to the type being left behind (a heading's `treeAnchor`, a `listItem`'s `orderedList`/`startIndex`/`checked`) are dropped rather than carried forward stale. Refactoring/migration only.

Crossing the heading/non-heading boundary migrates the title too, because the two store it in different places — a heading's own field versus a lead-in term folded into `.text`. Heading → non-heading folds the heading's words into the text as a `**words**: <body>` lead-in and derives the new title from that; non-heading → heading cuts the existing lead-in back out into the heading line, leaving the rest as its body. The two directions round-trip exactly on that canonical shape. A depth-only change, or one between two non-heading types, never touches `.text` at all. Nothing to fold or cut — no lead-in, or one that is not a single fully-bold span — degrades to an id-fallback title with `.text` untouched, and says so rather than guessing.

## v2.8 additions — delta on the v2 snapshot <a name='id/BlockNode:00CN7YEND0001' class='aperas-anchor aperas-id'></a>

Threaded onto [the v2 snapshot](#id/BlockNode:00CGF613VR001). Reading the corpus gains a direction rule of its own: the concern gradient that already governs where a citation may point also governs where a read may enter, and drift between a tier and what it governs is visible only where a top-down descent and a bottom-up pinpoint meet. Both confirmations came from one session, one in each direction — a code-entry fix that worked while leaving its design clause stale, and a top-down read that quoted a design rule its own projection had replaced thirteen versions earlier. Settled shape in [Entry route](../design/aperas-skill.md#id/BlockNode:00CN7XM9TG001).
Relocated, not rewritten: the `Dense linking is the precondition for both` and `A link is placed at the maturity the relationship has earned` paragraphs moved up to close *Deep read and deep write run along the same three directions*, whose final sentence is the antecedent of that "both". The new subsection had been inserted between them, which left the pair reading as though "both" bound to top-down and bottom-up instead — an ambiguity the flat layout cannot express away, since a paragraph belongs to whatever heading precedes it and nothing marks which one it was written for.

### Top matter — Status bumped to v2.8 <a name='id/BlockNode:00CN7ZQFN8001' class='aperas-anchor aperas-id'></a>

Supersedes: [v2.7's own status line](#id/BlockNode:00CJ5207P8003)

Status: <a name='id/BlockNode:00CN7ZQFN8002' class='aperas-anchor aperas-id'></a> **v2.8** — four levels, Philosophy through Mechanics, each item explaining a consequence of the one above it. Only current, verified items appear here; superseded material, unverified hypotheses and version-by-version rationale live in `discussion/aperas-skill.md`'s snapshot and deltas. Concern docs: `AperasKG/artifacts/{design,issues,planning,history,discussion}/aperas-skill.md`.

### Orientation — entering the corpus, two directions <a name='id/BlockNode:00CN7YEND0002' class='aperas-anchor aperas-id'></a>

The three directions above move *from* a node. Acquiring the first one is its own decision, and the corpus has a gradient of its own to move along: the concern docs run `design` most abstract and `discussion` least, with `issues`, `planning` and `history` between. Both directions along it are legitimate, and they do different jobs.

- **Top-down — frame, then zoom in.** `design/<concern>.md` for the settled shape, then `issues`/`history` for what is open and what already landed, then `discussion` for the reasoning trail, and only then the code. It narrows like a binary search, and what it buys is the frame: what the corpus *claims* about this area, and which facet you are actually in.
- **Bottom-up — pinpoint, then zoom out.** A concrete identifier — a source filename, a symbol, an error string — grepped against the store lands you on the exact node in one step, where a top-down descent would still be choosing among forty Freeflow items. Then climb by following that node's own **forward links**, which usually run up the gradient: a lower block cites the higher one it realizes, while a higher block points down only where it speaks normatively. So a downward link met on the way up is the higher tier governing the lower, not a route further down. **Backlinks** are that same relation from the other end — what cites *this* node — and are how a design block's realizers below are found. Ancestors climb within one artifact only: they recover the surrounding thread, not the statement that governs it.

Neither is a fallback for the other, and neither alone can find drift. **Drift is an absence as often as a contradiction — the design silent where the code has a rule, or asserting a rule the code has since replaced — and in both forms it is indistinguishable from agreement until both directions have been run and compared.** Descend only and you confirm the design; ascend only and you confirm the code, which is why a bottom-up fix is so often correct and still leaves the design a version behind. The finding is the discrepancy at the point the two meet, so a pinpointed node is not oriented until the climb has reached the tier that should govern it: for a code-shaped entry, upward does not stop when the block's meaning stabilizes — it stops at `design`.

Confirmed live, once in each direction. A lead-in-term title-extraction fix traced cold out of `astParser.ts` worked correctly and revealed nothing, while `design/linking.md`'s own Lead-In Term Detection — documenting two checks where the code has three — was stale in exactly the clause the fix depended on. In the same session the reverse: `design/aperas-skill.md`'s Citation direction, read top-down, asserted a rule its own projection had replaced thirteen versions earlier, and was quoted back as current.

```bash
grep -n 'astParser.ts' AperasKG/Apeiron/BlockNode.jsonld  # pinpoint → candidate ids
# a planning-tier hit cites the tier above it:
#   "see [Lead-In Term Detection](../design/linking.md#id/BlockNode:00CDBYV4TG000)"
aperas unfold BlockNode:00CDBYV4TG000                     # follow it up to design
# two checks documented, three in the code — that difference is the finding
```

- Promoted to [Entry route — both directions, and the gap where they meet](../design/aperas-skill.md#id/BlockNode:00CN7XM9TG001)

### Discipline — the code-entry recipe gains its return leg <a name='id/BlockNode:00CN7YEND0003' class='aperas-anchor aperas-id'></a>

The third line is the half that gets dropped. A keyword lands you wherever it happens to match, which for a concrete identifier is nearly always `discussion` — the tier where concrete identifiers live. Stopping there gives you the reasoning trail and none of the settled rule, so whatever the code does reads as correct by default. Follow the landed node's forward links up until you reach `design`, and compare what it states against what the code does: that comparison is the only thing that can tell a gap from agreement (*Entering the corpus*, Orientation).

```bash
grep -n 'reconcile.ts' AperasKG/Apeiron/BlockNode.jsonld   # candidate ids
aperas unfold <id> --view <task>                           # then work them in the graph
aperas unfold <design-block>                               # keep climbing — stop at design, not here
```

## v2.9 additions — delta on the v2 snapshot <a name='id/BlockNode:00CN8K8JCR001' class='aperas-anchor aperas-id'></a>

Threaded onto [the v2 snapshot](#id/BlockNode:00CGF613VR001). A layout repair rather than a new rule: two Orientation items are promoted to subsections of their own, so each one's scope is stated rather than inferred from adjacency. Both were written when Orientation had no subsections at all, and were silently re-scoped the moment "Deep read and deep write run along the same three directions" was introduced above them — in a flat layout a paragraph belongs to whatever heading precedes it, so an item written for the section level is captured by the first subsection appearing before it, with nothing marking which one it was meant for. Neither item lost or gained a word; each bold lead-in simply became the `###` heading it had been acting as. Promotion rather than relocation is what restores the scoping, since once a subsection opens there is no way back to section level except to precede every subsection or to carry a heading of one's own. Surfaced when [v2.8](#id/BlockNode:00CN7YEND0001)'s new subsection landed between "Dense linking is the precondition for both" and the sentence supplying that "both", making a long-standing mis-scoping visible by breaking a pronoun.

### Top matter — Status bumped to v2.9 <a name='id/BlockNode:00CN8KBK9G001' class='aperas-anchor aperas-id'></a>

Supersedes: [v2.8's own status line](#id/BlockNode:00CN7ZQFN8002)

Status: <a name='id/BlockNode:00CN8KBK9G002' class='aperas-anchor aperas-id'></a> **v2.9** — four levels, Philosophy through Mechanics, each item explaining a consequence of the one above it. Only current, verified items appear here; superseded material, unverified hypotheses and version-by-version rationale live in `discussion/aperas-skill.md`'s snapshot and deltas. Concern docs: `AperasKG/artifacts/{design,issues,planning,history,discussion}/aperas-skill.md`.

### Orientation — two section-level items promoted to their own subsections <a name='id/BlockNode:00CN8KC5W8001' class='aperas-anchor aperas-id'></a>

Supersedes: [the "Keep an active view" paragraph](#id/BlockNode:00CGF613W000X)
Supersedes: [the "Worked example" lead line](#id/BlockNode:00CGF613W0011)

## v2.10 additions — delta on the v2 snapshot <a name='id/BlockNode:00CNW4V5GG001' class='aperas-anchor aperas-id'></a>

Threaded onto [the v2 snapshot](#id/BlockNode:00CGF613VR001). Generalizes v2.3's own warning (piping a bulleted string at an existing list item nests it instead of merging) rather than replacing it: `aperas update` now adopts a single parsed top-level node's full state — of any type, not only a bare paragraph — closing the gap that left `checked` and a genuinely-empty-text-with-children case with no safe input at all. Found while updating `planning/webapp.md`'s Task Breakdown checkboxes: piping `- [x] ...` at an existing item nested it as a stray child exactly as v2.3 already warned bulleted input would, but there was no bare-paragraph escape hatch for a checkbox the way there is for plain text, since checkbox state can only be expressed through the marker itself. Two more defects surfaced verifying the fix rather than assuming it: a title-rederivation bug (a text update that loses its lead-in term was adopting a throwaway parse-time id as the block's new title, not leaving the old one alone) and a spurious-run-leader hazard (naively adopting a solo parsed item's `orderedList`/`startIndex` would convert a plain continuation item into a new run boundary, since every standalone parse looks like the first item of its own list). Both closed as part of the same change. The `aperas insert` ordered-list append case picked up a matching fix: it already dropped a new item's ordering props when landing next to a plain continuation, but never validated the number it was given, and never covered landing next to a run-leader directly — both closed by computing the expected next number from the run's leader and rejecting a mismatch instead of silently discarding whatever was piped.

For an **ordered** list, direct insertion is riskier because a freshly inserted item becomes its own run-leader and can restart the numbering rather than continuing it.

- **Appending at the end is safe when the number is right.** For a list numbered `1, 2, …, n-1`, piping `n. new item` after the last one is accepted. Piping any other number is rejected outright, naming the number it expected instead.
- **A middle-of-the-list insertion still needs the full renumbering route** — the fix above only covers appending at the end, since inserting in the middle genuinely requires renumbering everything after it. The safer route there is to target the list's **parent heading** (`aperas update <heading-id>`) and pipe the heading line plus the *complete* list (every existing item verbatim plus the new one).
  
  - Exact-key matching reuses every unchanged item's id, **but only while every item keeps its parent and depth**. A push that changes item depth (e.g. regrouping under sub-headings) recreates everything; use `aperas insert` (moves) for that instead.
  - **This only works if the piped content is genuinely complete.** Piping the heading plus *only* the new item reconciles the existing ones away as removed, tombstoning real content.

To update the text of an *existing* list item without changing its identity, use `aperas update <item-id>`.

- **For an ordinary text change, pipe bare text with no bullet marker** (e.g. `updated text`, not `- updated text`). This also updates any nested children in the same call, if you include them — see the next point for the cases that need a marker instead.
- **A marker is needed only for a checkbox, an ordered item's position, or text that's deliberately blank.** Use whatever you'd normally write: `- [x]`/`- [ ]` for a checkbox, `n.` for an ordered item, or a bare `- ` (nothing after it) if you want the item's own text to end up empty while still giving it children:
  
  ```
  - 
    - child
  ```
- **A bare `- ` with real text but no `[x]`/`[ ]` removes an existing checkbox entirely** (e.g. `- updated text`, not `updated text`). Choosing list syntax at all is what signals "this edit addresses the checkbox" — a marker-less bullet clears it, while bare text (no bullet at all, the first point above) never touches it either way.
- **Updating an item never changes where it sits in the list.** Whether it's ordered or unordered, and its position in the numbering, stays exactly as it was, no matter which marker you use to update it. To actually reorder or renumber, use the parent-plus-complete-list technique above — not a single-item update.
- **The title always tracks your current text, never the old one.** If your new text has a bold lead-in term (`**Like this**: ...`), the title updates to match it. If it doesn't, the title falls back to the item's own id — the same fallback any untitled node gets — rather than keeping whatever the title used to say about text that's now gone.
- **The text itself works differently: leaving it out clears it.** If you only pipe new children (a list, with no text of its own before it), the item's own text becomes empty — unlike the title, nothing here is left alone by default. Restate the existing text if you don't want it wiped.

### Supersedes note — the old input-rule bullets <a name='id/BlockNode:00CNWKKD80001' class='aperas-anchor aperas-id'></a>

Supersedes: [The input rule](#id/BlockNode:00CH5FJME8002), [Explanation](#id/BlockNode:00CH5FJME8003)

### Top matter — Status bumped to v2.10 <a name='id/BlockNode:00CNW5Y57G001' class='aperas-anchor aperas-id'></a>

Supersedes: [v2.9's own status line](#id/BlockNode:00CN8KBK9G002)

Status: <a name='id/BlockNode:00CNW61XZG001' class='aperas-anchor aperas-id'></a> **v2.10** — four levels, Philosophy through Mechanics, each item explaining a consequence of the one above it. Only current, verified items appear here; superseded material, unverified hypotheses and version-by-version rationale live in `discussion/aperas-skill.md`'s snapshot and deltas. Concern docs: `AperasKG/artifacts/{design,issues,planning,history,discussion}/aperas-skill.md`.

> **Aperas-repo insiders**: `aperas` ships as a real published package (`npm install -g aperas`) as of `0.2.2`, but this repo still develops it from source — running the bare `aperas <verb> ...` commands below here would invoke whatever's globally installed, not your local changes. Run them as `npm run aperas -- <verb> ...` from `Aperas/monorepo/` instead.

## v2.11 additions — delta on the v2 snapshot <a name='id/BlockNode:00CQYGPR50001' class='aperas-anchor aperas-id'></a>

Threaded onto [the v2 snapshot](#id/BlockNode:00CGF613VR001). Root `package.json`'s `kg:*` npm scripts were removed: once the `aperas` dispatcher covered every verb identically in dev (`npm run aperas -- <verb>`) and in the packaged binary, they were a second command surface doing exactly the same work as the first, not a distinct dogfooding workflow — see [design/packaging.md's Topology](../design/packaging.md#id/BlockNode:00CDGTZHSR005), which supersedes its own prior rationale for keeping them. Runtime `console.log`/`console.error` prefixes across every `kgX.ts` file, plus the flush/reload conflict-resolution hint (`serviceProtocol.ts`'s `CONFLICT_RESOLUTION_HINT`), were rewritten from `[ApeironNgn kg:X]`/`npm run kg:X` to `[aperas X]`/`npm run aperas -- X` to match — the `--help` usage lines had already been rewritten in an earlier pass ([history/packaging.md](packaging.md#id/BlockNode:00CDY84BJ8002)), but these runtime messages had been missed until now. This skill's own one remaining `kg:*` mention, in the `check-links` Mechanics entry below, is closed the same way.

### Mechanics — `check-links` dispatch corrected to `aperas` <a name='id/BlockNode:00CQYGPR50002' class='aperas-anchor aperas-id'></a>

Answers exactly the question dense linking depends on and nothing else routinely checks: does every internal-style reference a live block's text actually names (`[[code]]`, `aperas://...`, `path#fragment`) have a matching resolved `Link` in that block's own `.links`? `aperas check-links` reports discrepancies; `aperas check-links --repair` re-resolves and flushes them in the same call. It resolves each occurrence for real (the same dispatch `aperas update`/`aperas insert` themselves use, read-only here — never mints a placeholder as a side effect of a scan) rather than guessing from the text, so it correctly stays silent on a code that simply doesn't resolve yet (routine, or already tracked separately as a dangling reference) and only flags a code that resolves to a live target with nothing to show for it in `.links` — the exact, previously-invisible failure mode this tool exists for.

### Supersedes note — the old `kg:`-worded check-links entry <a name='id/BlockNode:00CQYGPR50003' class='aperas-anchor aperas-id'></a>

Supersedes: [Mechanics — `aperas check-links` documented](#id/BlockNode:00CHXVYA0R001)

### Top matter — Status bumped to v2.11 <a name='id/BlockNode:00CQYGPR50004' class='aperas-anchor aperas-id'></a>

Supersedes: [v2.10's own status line](#id/BlockNode:00CNW61XZG001)

Status: <a name='id/BlockNode:00CQYGPR50005' class='aperas-anchor aperas-id'></a> **v2.11** — four levels, Philosophy through Mechanics, each item explaining a consequence of the one above it. Only current, verified items appear here; superseded material, unverified hypotheses and version-by-version rationale live in `discussion/aperas-skill.md`'s snapshot and deltas. Concern docs: `AperasKG/artifacts/{design,issues,planning,history,discussion}/aperas-skill.md`.

## v3 SKILL.md (verbatim, 2026-09-27) <a name='id/BlockNode:00CR5GCSEG001' class='aperas-anchor aperas-id'></a>

Dumped verbatim from the four v3 skill files, the same way v0/v1/v2 were — extended to more than one file since the skill itself split across roles ([Multi-agent working](../design/aperas-skill.md#id/BlockNode:00CR3X3N00001)). A fresh snapshot rather than a delta: `skills/aperas/SKILL.md`'s own Discipline section was rewritten wholesale into role hand-off mechanics, and the three role-skill files (`aperas-orchestrator`, `aperas-grapher`, `aperas-coder`) are new, with no prior baseline to delta against.

### aperas/SKILL.md <a name='id/BlockNode:00CR5GCSEG002' class='aperas-anchor aperas-id'></a>

```
---
name: aperas
description: >-
  Before anything else in this project — first turn, every session, whatever the task looks like,
  including when it looks unrelated, trivial, read-only, or like one quick lookup — check memory
  for a standing decision on whether Aperas manages this session. Do this without loading this
  skill, and never ask permission to do it or offer it as an option; just do it. If a decision
  is recorded, follow it. If none is, ask with AskUserQuestion using exactly these choices —
  Never / Not now / Yes, this session only / Yes, all sessions — and record only 'all sessions'
  or 'never' durably, so a session-scoped answer is asked again next session. Load this skill
  only once the answer is yes, and with it `aperas-orchestrator` — the session talking with the
  user is the orchestrator; graph work and code work go to the `aperas-grapher` and
  `aperas-coder` subagents. Aperas is this project's external memory: a knowledge graph, worked
  through the `aperas` CLI, holding what has been decided, tried, found and planned, and the
  medium the three roles communicate through.
---
```

Status: <a name='id/BlockNode:00CR5GCSEG004' class='aperas-anchor aperas-id'></a> **v3.0** — the base every role loads: four levels, Philosophy through Mechanics, each item explaining a consequence of the one above it. What each role does with it lives in its role skill — `aperas-orchestrator`, `aperas-grapher`, `aperas-coder`. Only current, verified items appear here; superseded material, unverified hypotheses and version-by-version rationale live in `discussion/aperas-skill.md`'s snapshot and deltas. Concern docs: `AperasKG/artifacts/{design,issues,planning,history,discussion}/aperas-skill.md`.

> **Aperas-repo insiders**: `aperas` ships as a real published package (`npm install -g aperas`) as of `0.2.2`, but this repo still develops it from source — running the bare `aperas <verb> ...` commands below here would invoke whatever's globally installed, not your local changes. Run them as `npm run aperas -- <verb> ...` from `Aperas/monorepo/` instead.

#### How to read this <a name='id/BlockNode:00CR5GCSEG006' class='aperas-anchor aperas-id'></a>

Four levels, each following from the one above:

1. **Philosophy** — what the graph *is*. Everything else is a consequence.
2. **Orientation** — what reading and writing *mean* here.
3. **Discipline** — how to behave once oriented, and how the three roles work together through the graph.
4. **Mechanics** — how to type it.

Read top-down. Stopping after Orientation should already leave you acting correctly in the ordinary case; starting at Mechanics gives you a list of gotchas with nothing to hang them on. An item sits at the level that explains *why* it is true, not the level where it was first noticed.

Everything here is current and confirmed live. A rule whose cause has since been removed, and one identified but not yet verified, both belong in `discussion/aperas-skill.md` rather than here — a caution you cannot act on costs the reader and buys nothing.

##### Scope <a name='id/BlockNode:00CR5GCSER004' class='aperas-anchor aperas-id'></a>

This skill owns *working the graph*, which every role does. Your role skill owns *what you do with it*: which parts of the graph you write, when you hand off, and how. `kg-doc-ingest` owns *getting existing text into the graph* — the grapher's, when it comes up. Anything that is a fact about this project rather than about the tooling belongs in a concern doc under `AperasKG/artifacts/`, which this skill only points at.

Note the boundary is by subject, not by timing: <a name='id/BlockNode:00CR5GCSER005' class='aperas-anchor aperas-id'></a> a genuinely new document needs no disk authoring at all (see *Sketching a structure*, Mechanics). What is ruled out is authoring a *finished* document on disk and reconciling it back in.

---

#### 1. Philosophy <a name='id/BlockNode:00CR5GCSER007' class='aperas-anchor aperas-id'></a>

**The Apeiron is the source; the `.md` files under `artifacts/` are shadows it casts.**

A projection can be regenerated from the graph at any time. It is never where a change is made, and never where a question is answered. Both failures look identical from outside — the file reads right — which is why neither announces itself.

Change it and you have mistaken the shadow for the thing casting it: the file looks correct afterwards, while the source is untouched or gets reconciled back into a shape nobody chose. Read it and you get a block's words and none of its place — not what cites it, not what it rests on, not whether it is still live — and the loss is invisible precisely because the words really are the same. Ask it about *structure* and you get nothing at all, since links exist only in the source.

The graph's substance is nodes *and the links between them*. A node's meaning is not carried by its own text alone; it is constituted by what it links to, what links back, and where it sits among its siblings and its thread.

Every rule below is downstream of this. "Graph-first, always" is its first consequence, not an independent instruction.

**Aperas is an evidence-based documentation system: a claim and its provenance are one object.** This follows directly from the sentence above. If a node's meaning is constituted by what it links to and what links back, then a claim whose source is not reachable from it is not a weaker entry — it is a different kind of thing, an assertion wearing the costume of a record. It reads as complete from its own side, passes every mechanical check the tooling can run, and fails the only question the graph exists to answer: *how do you know?*

`archive/Aperas-design.md` builds its whole read side on this, defining deep read as provenance projection — "every rendered element retains provenance anchors and backlinks, allowing readers to drill down into the supporting evidence subgraph." The link may sit at either end: a forward citation where *Citation direction* (Discipline) permits one, a backlink from the source where it does not. One of the two must exist before the claim is left in place, not after.

**That substance matures; it does not merely accumulate.** Both axes run the same direction — Apeiron toward Peras, unbounded toward bounded. On the **content** axis, prose hardens from formless discussion into typed design, issues, planning, history. On the **topology** axis, a relationship first exists *indirectly*, mediated by a discussion node that cites both ends and carries the judgment in its own text; once it proves load-bearing it crystallizes into a *direct* citation, and the mediating node's job is done. Link density is the residue of that lifecycle, which is why it reads as maturity from outside rather than as tidiness — and why `discussion` is where the cost of it gets paid.

**Nobody working this graph will remember.** Not the human across weeks, not the agent across a context window. So the graph is not only where things are kept — it is what *notices*: the structural gaps and the emergent alignments between nodes, neither of which anyone will spot by holding the corpus in their head. A record that has to be consulted to be useful protects nothing, because being asked is the part that fails: the moment you would know to check is the moment you have already forgotten. What earns its place is what interrupts unbidden — a check reporting an omission, a backlink appearing where none was expected, a query coming back zero. Storage is the easy half and the projections already do it; recall is the half that costs something to build and the half that works.

This is why a rule of the form "look it up instead of trusting your memory" is only half a discipline here. It can tell you what the graph says; it can never tell you the graph is *missing* something, because doing the work and recording the work are two separate acts and only the second one is visible from inside. Catching an omission takes a comparison against the world outside the graph. Confirmed live, three times in one session: each unrecorded edit was invisible from every side that could be consulted, and was caught by a reader noticing or by a check diffing the file against the record — never by looking something up.

**Worked example — the same task, both ways.** Asked whether two docs cross-referenced each other, one session reached for `grep` over the projected `.md` files plus a raw `BlockNode.jsonld` read. It took several steps, produced an answer, and still had to be redone — because the question was about link structure, which exists in the source and only *appears* in the shadow. Redone properly it was one command:

```bash
aperas backlinks BlockNode:00CE1GW638007 --text
# → "No backlinks found."
```

That is the whole answer, from the source, in one call. Read a concern through `aperas unfold`, not through the file that renders it.

---

#### 2. Orientation <a name='id/BlockNode:00CR5GCSER00N' class='aperas-anchor aperas-id'></a>

**Traversal is the primary mode of work, not a check appended to it.** Reading means following links; writing means placing them.

`archive/Aperas-design.md`'s Multi-Agent Projection Pattern names these as the architecture's own capabilities. They are crystallized practice rather than theory — but the practice predates this system, coming from years of real knowledge-graph work in Logseq and carried in as design instead of being rediscovered here. That this system has barely exercised them yet is a fact about its infancy, not their standing.

**An `artifacts/**.md` path in your hand is a node reference, not a file path.** This is the one mechanical test the skill has: if a path under `artifacts/` is about to become an argument to `Read`, `grep`, `find` or `cat`, the call is already wrong, and `aperas unfold <ref>` is what it meant. It holds for *reading*, not only for writing, and most of all when you are "just checking one thing" — which is how an entire investigation goes through the shadows without any single step feeling like a decision. Two things are deliberately not over the line: `Apeiron/*.jsonld` is the graph's own on-disk mirror, so grepping it is reading the source (see *Full-text search*, Mechanics), and source code is not in the graph at all.

##### Deep read and deep write run along the same three directions <a name='id/BlockNode:00CR5GCSER00R' class='aperas-anchor aperas-id'></a>

They answer different questions, and the tool surface already carves them apart:

- **Forward and downward — deeper *content*.** A block's children and its outgoing links: what it is made of and what it refers to. This is what an ordinary read wants, and it is why `aperas unfold <ref>` previews children *and* forward links together — both are content, in the same sense.
- **Upward — surrounding *context*.** A block's ancestors: <a name='id/BlockNode:00CR5GCSER00T' class='aperas-anchor aperas-id'></a> the heading it sits under, the thread it belongs to. This is the cheapest move in the graph and the one most often skipped, because the pull it answers is the pull toward opening the whole artifact "for context" — and it almost never takes the whole artifact. For a node at `discussion/a.md/h1/freeflow/a/aa/aaa`, unfolding `discussion/a.md/h1/freeflow/a` is usually already enough. Climb a level at a time and stop once the block's meaning stops changing.
- **Backward — deeper *context*: dependents and sources.** `aperas backlinks <id> --text` stands alone as a command because it is the other axis, and two distinct relationships arrive through it. *Dependents* — what relies on this block, what breaks if it changes. *Sources* — what the block rests on, which is what makes a claim checkable; provenance surfaces here rather than among forward links whenever citation direction forbids the forward form, so a node with no backlinks may be not merely under-linked but unsupported. `archive/Aperas-design.md` keeps the two apart by operation instead, giving provenance to deep read and impact traversal to deep write.

Deep read takes the first two as a matter of course, and the third when the decision is harder than reading: editing, or an investigation whose scope has widened. **Deep write is inherently backward** — what a change breaks is only answerable from the citing side, so updating a block means checking its backlinks and forward links and updating what the change has made stale, not leaving them to rot.

**Dense linking is the precondition for both.** Everything related gets linked, directly (A references B) or indirectly (a discussion node that talks about both). A sparsely linked graph gives deep read nothing to descend into and deep write nothing to follow. Linking is constitutive here, not tidiness.

**A link is placed at the maturity the relationship has earned.** Writing means placing links, but not all of them direct and not all at once. A relationship that still needs judgment to state goes into a mediating discussion node citing both ends; one that has proven load-bearing becomes a direct citation between them. Reaching for a direct link too early asserts a dependency nobody has tested; leaving one mediated forever makes every traversal pay for the hop.

##### Entering the corpus — two directions, and the gap is where they meet <a name='id/BlockNode:00CR5GCSER00Z' class='aperas-anchor aperas-id'></a>

The three directions above move *from* a node. Acquiring the first one is its own decision, and the corpus has a gradient of its own to move along: the concern docs run `design` most abstract and `discussion` least, with `issues`, `planning` and `history` between. Both directions along it are legitimate, and they do different jobs.

- **Top-down — frame, then zoom in.** `design/<concern>.md` for the settled shape, then `issues`/`history` for what is open and what already landed, then `discussion` for the reasoning trail, and only then the code. It narrows like a binary search, and what it buys is the frame: what the corpus *claims* about this area, and which facet you are actually in.
- **Bottom-up — pinpoint, then zoom out.** A concrete identifier — a source filename, a symbol, an error string — grepped against the store lands you on the exact node in one step, where a top-down descent would still be choosing among forty Freeflow items. Then climb by following that node's own **forward links**, which usually run up the gradient: a lower block cites the higher one it realizes, while a higher block points down only where it speaks normatively. So a downward link met on the way up is the higher tier governing the lower, not a route further down. **Backlinks** are that same relation from the other end — what cites *this* node — and are how a design block's realizers below are found. Ancestors climb within one artifact only: they recover the surrounding thread, not the statement that governs it.

Neither is a fallback for the other, and neither alone can find drift. **Drift is an absence as often as a contradiction — the design silent where the code has a rule, or asserting a rule the code has since replaced — and in both forms it is indistinguishable from agreement until both directions have been run and compared.** Descend only and you confirm the design; ascend only and you confirm the code, which is why a bottom-up fix is so often correct and still leaves the design a version behind. The finding is the discrepancy at the point the two meet, so a pinpointed node is not oriented until the climb has reached the tier that should govern it: for a code-shaped entry, upward does not stop when the block's meaning stabilizes — it stops at `design`.

Confirmed live, once in each direction. A lead-in-term title-extraction fix traced cold out of `astParser.ts` worked correctly and revealed nothing, while `design/linking.md`'s own Lead-In Term Detection — documenting two checks where the code has three — was stale in exactly the clause the fix depended on. In the same session the reverse: `design/aperas-skill.md`'s Citation direction, read top-down, asserted a rule its own projection had replaced thirteen versions earlier, and was quoted back as current.

```bash
grep -n 'astParser.ts' AperasKG/Apeiron/BlockNode.jsonld  # pinpoint → candidate ids
# a planning-tier hit cites the tier above it:
#   "see [Lead-In Term Detection](../design/linking.md#id/BlockNode:00CDBYV4TG000)"
aperas unfold BlockNode:00CDBYV4TG000                     # follow it up to design
# two checks documented, three in the code — that difference is the finding
```

##### Keep an active view, and keep it current <a name='id/BlockNode:00CR5GCSF0003' class='aperas-anchor aperas-id'></a>

Set one up once:

```bash
aperas profile create <handle> --name "<Display Name>"
aperas profile create-view <name> --profile <handle>
```

Then `aperas unfold <path> --view <name> --flush` whatever you are working on *as* you start it, `aperas tree --view <name>` to render that lens, `aperas fold` to collapse a subtree again, and plain `aperas tree --depth <n>` (no `--view`) for a skeletal title-only map of the whole corpus.

A view created early and never touched again still answers `aperas tree --view <name>`, showing whatever was unfolded during a previous task, with nothing warning you it is stale — worse than no view, because it looks current without being current.

##### Worked example — a traversal, start to finish <a name='id/BlockNode:00CR5GCSF0007' class='aperas-anchor aperas-id'></a>

```bash
aperas unfold BlockNode:00CE0HD0HG007 --view my-view --flush
# → the block's own text, plus each forward link previewed:
#   │ ...Link... [[wikilink]] → BlockNode:00CE1GW638002  ## Open Issues  [+6]
aperas unfold BlockNode:00CE1GW638002 --view my-view --flush
# → that heading's children, one of which is the block actually being looked for
```

Two commands, each one hop. The content axis, followed until it arrives.

---

#### 3. Discipline <a name='id/BlockNode:00CR5GCSF000B' class='aperas-anchor aperas-id'></a>

##### Three roles, one graph <a name='id/BlockNode:00CR5GCSF000C' class='aperas-anchor aperas-id'></a>

All work here is done by one of three roles, and each writes only where its role says:

| Role | Runs as | Writes |
|---|---|---|
| **Orchestrator** | the session talking with the user | `discussion` freeflow recording the conversation; its own **Ask** nodes in the subagent threads |
| **Grapher** | subagent | everything else in the graph — deep read, deep write, every promotion, each thread's lifecycle |
| **Coder** | subagent | source code; its own nodes in `.threads/coder.md` |

A write outside your role's column is a hand-off you skipped. Route it to the role that owns it — in your Report or your Ask — rather than making it yourself: the steps an agent drops are precisely the ones inside work it absorbed from another role.

If you were started as a subagent, your agent definition names your role, profile and views. Otherwise you are the orchestrator, and `aperas-orchestrator` is loaded alongside this skill. Profiles are fixed, per platform `<p>` (`claude`, `antigravity`): `<p>`, `<p>-grapher`, `<p>-coder`. Never create another one for your own views.

##### Threads — where a subagent's context lives <a name='id/BlockNode:00CR5GCSF000G' class='aperas-anchor aperas-id'></a>

Each subagent has one thread, `.threads/grapher.md` or `.threads/coder.md`. Nothing carries a subagent from one invocation to the next that it can rely on except its thread and its views — which is not a weaker substitute for chat history but a stronger one, because it is structured, linked, and readable by the other roles. A thread is a tree:

```markdown
# Grapher thread
## <topic>                                   ← named by the user
### <task>                                   ← set by the orchestrator
#### Turn <n>                                ← one exchange with the orchestrator
- **Ask**: <what is wanted, in a sentence>   ← orchestrator; root of <p>-orchestrator-grapher
  - [<argument>](../design/x.md#id/BlockNode:…) — why it matters here
- **Work**: <the approach, in a line>        ← subagent; subturns nested under it
  - <subturn>
- **Report**: <the outcome, in a sentence>   ← subagent; root of <p>-grapher-orchestrator
  - [<changed or found node>](…) — what changed, or what it shows
  - **Question**: <whatever the Ask left unsettled — see below>
```

A follow-up is a new turn, not an edit to an old one.

**Subturns are optional as a level and mandatory as content.** Across a batch of tool calls, a subturn records the progress, the reasoning, and the *essence of each tool result* a later turn will need — the failing assertion's line, the id that came back, the count, the file that turned out to own the behavior — not "ran the tests". Write them as you go or at the end of the turn, but before the turn ends: a result that is not in the thread is gone for every later turn, since the next invocation starts from the thread, not from this one's context.

**Ask back instead of guessing.** An ordinary subagent runs to completion on whatever it was handed and returns its best guess at the gaps. Here a subagent stops when it meets something the Ask doesn't settle — an ambiguous requirement, two plausible approaches with different costs, code or graph contradicting what the Ask assumed, a change turning out larger than the Ask implied — and asks. The question goes in the Report as **Question**, with what raised it and the options you see; the turn ends there, and the orchestrator answers in a new turn. A wrong guess costs a whole round of work plus unwinding it; a question costs one turn. Guessing is what a subagent does by default, so asking has to be done deliberately — it is as much a part of every turn as recording the subturns.

A thread is the lowest tier of the gradient (*Citation direction*, below), so it cites upward freely and **nothing outside a thread links into one**. What a thread finds reaches the rest of the graph by the grapher copying it up, never by citation.

When a write to a thread reports its size cap reached, say so in your Report; the grapher prunes finished tasks at its next turn.

##### Hand-offs — the view carries the data, the chat carries the control <a name='id/BlockNode:00CR5GCSF000Q' class='aperas-anchor aperas-id'></a>

A hand-off message is a call. The view is `this` — the shared context the call runs against — and the message may still name further arguments: a node to look at first, the one question that decides the turn. What a hand-off must never do is carry the work itself in chat: chat tracks *progress*, the view tracks the *state* of the work, and only the second survives into the next turn.

Sending, every turn: <a name='id/BlockNode:00CR5GCSF000R' class='aperas-anchor aperas-id'></a>

1. Write only what changed — new nodes, new links. Reuse everything else by citing it.
2. Write your root node — **Ask** or **Report** — citing both what you just wrote and the existing content the receiver needs.
3. Zoom your view onto that root.
4. Send a short message naming the view and any specific arguments.

Receiving, before anything else: <a name='id/BlockNode:00CR5GCSF000X' class='aperas-anchor aperas-id'></a> `aperas tree --view <sender's view>`. That is your input; the message only points into it.

The root moves every turn while the content under it mostly stays put, the way a commit is new while most of its tree is shared. Rebuilding the content inside the new root instead of citing it is the same mistake as retyping a block instead of linking it.

| View | Owned by | Faces | Rooted on |
|---|---|---|---|
| `<p>-<topic>` | orchestrator | the user | the topic discussion's `## Dashboard` |
| `<p>-orchestrator-grapher` | orchestrator | grapher | the current Ask in `.threads/grapher.md` |
| `<p>-orchestrator-coder` | orchestrator | coder | the current Ask in `.threads/coder.md` |
| `<p>-grapher-orchestrator` | grapher | orchestrator | the current Report in `.threads/grapher.md` |
| `<p>-coder-orchestrator` | coder | orchestrator | the current Report in `.threads/coder.md` |

##### Every claim carries its source <a name='id/BlockNode:00CR5GCSF0010' class='aperas-anchor aperas-id'></a>

Philosophy's evidence rule, as something every role does, not only whoever ends up writing the formal docs. Before leaving a claim in place — a freeflow finding, a thread's Report, a formal-doc entry, whatever you are writing and wherever — check that it can be traced: provenance first, and every other relationship it carries alongside it, each reified as a real link rather than described in prose. A claim resting on nothing is not a lesser entry; it is incomplete, whichever role wrote it and whatever it was written into.

Where you check depends on where you wrote it. A thread or freeflow entry cites forward, since nothing links into a thread and freeflow is not itself a citation target (base *Citation direction*, below) — so the check there is simply: does this entry's own text name what it rests on? A formal-doc entry can be checked from the other side, and more strongly: run `aperas backlinks <id> --text` on **what you just wrote**, not only on what you were about to read. A node whose claims rest on nothing returns nothing, and that silence is the entire signal. The mechanics of applying this to a formal-doc promotion — where the link goes when citation direction forbids the obvious direction — belong to the grapher, the only role that writes one (`aperas-grapher`'s *Provenance at the origin*).

##### Citation direction <a name='id/BlockNode:00CR5GCSF8000' class='aperas-anchor aperas-id'></a>

The concerns form an abstraction gradient — `design` most abstract, then `issues`/`planning`/`history`, then the shared `concepts.md` map, then `discussion`, and an agent's own thread least. A citation may point **up** the gradient or **sideways** freely. It may not point **down**: a design block does not reference a discussion block, for the same reason a node carries a parent pointer rather than a list of children.

The sanctioned exception is a **normative, singular** pointer — one whose target is the block's whole referent rather than one of many possible mentions. A design doc's own `# Context` section is the familiar instance (one link per facet, a fixed set), but it is the *property* that is sanctioned, not that location: a history milestone announcing one snapshot, or a design block naming *the* canonical exemplar, qualify the same way.

The test is whether removing the link leaves the block **incomplete**. A milestone whose content is "this snapshot was taken" no longer says what it exists to say once its pointer is gone; "here is a discussion that also touched on this" loses only enrichment, and stays forbidden. What the rule is actually against is a *list of children* — unbounded, discretionary, accumulating — so cardinality is the real criterion and direction is only its usual symptom.

##### A view is per-task, not per-session <a name='id/BlockNode:00CR5GCSF8003' class='aperas-anchor aperas-id'></a>

Orientation's rule is that a view left pointing at last session's work is worse than no view. The practice that follows: re-unfold as the task's scope moves, and treat any view you did not open yourself as unknown until checked. `aperas tree --view <name>` renders whatever was unfolded whenever, with nothing marking age, so an inherited view looks identical to one built for the question actually in front of you.

Cheapest discipline is a named view per task rather than one long-lived default — creating one is a single call, and a view scoped to the task documents its own contents. `unfold` now refuses a ref with no quads at all at write time, and an explicit sweep (`aperas reload`, service shutdown) strips any `unfolds` entry that's gone stale since — but a tombstoned-yet-present target is left alone by both, since it's a legitimate, revealable-via-`--tombstoned` entry, not a stale one.

A view's root is its current zoom, and zooming it is part of every hand-off (*Hand-offs*, above): a view whose root still sits on last turn's node is the same stale lens this rule is about, one level down.

##### Stage each verified step <a name='id/BlockNode:00CR5GCSF8006' class='aperas-anchor aperas-id'></a>

After a step lands clean, `git add` it — in both the code repo and `AperasKG/`. The index becomes a running checkpoint: if a later step goes wrong, `git restore`/`git diff` against it recovers cleanly. **Staging only, never committing** — `git commit` stays the user's call. Pass `--flush` on the mutating call you are about to stage, not just at the end of a sequence; the service's own flush timer can otherwise land *after* a `git add`, leaving the index holding stale content.

This is not bookkeeping. Recovering a live incident that tombstoned real content was only possible because the prior step had actually been staged.

The grapher stages `AperasKG/`; the coder stages the code repo; the orchestrator stages neither, since it writes nothing that is not staged by the grapher's next turn.

---

#### 4. Mechanics <a name='id/BlockNode:00CR5GCSF800A' class='aperas-anchor aperas-id'></a>

This section describes the usage of the `aperas` CLI. For detailed syntax, see `aperas --help` and `aperas <verb> --help`.

##### Threads, turns and zooming <a name='id/BlockNode:00CR5GCSF800B' class='aperas-anchor aperas-id'></a>

Thread paths resolve like any other artifact: `.threads/grapher.md`, `.threads/coder.md`. `.threads/` sits directly under `artifacts/` like the concern folders, so a citation from a thread uses the same relative form, `[title](../design/x.md#id/BlockNode:<ID>)`.

```bash
cat ask.md | aperas insert <turn-heading-id> --flush
# → aperas://id/BlockNode:…  [listItem]  **Ask**  (created)   ← this id is the new root
aperas zoom BlockNode:… --view claude-orchestrator-grapher --flush
aperas tree --view claude-orchestrator-grapher                 # what the receiver reads first
```

Keep the id each `insert` prints: <a name='id/BlockNode:00CR5GCSF800D' class='aperas-anchor aperas-id'></a> it is the node you zoom onto and the node the next turn cites. A root node is an ordinary list item, so the list rules below apply to it — pipe it with its bullet marker, lead-in colon outside the bold.

##### Paths <a name='id/BlockNode:00CR5GCSF800E' class='aperas-anchor aperas-id'></a>

Paths passed to `aperas project`/`ingest`/etc. resolve relative to the graph's `artifacts` root defined in `aperas.config.json`, e.g., `discussion/foo.md` relative to `AperasKG/artifacts/`, **not** the repo-relative `AperasKG/artifacts/discussion/foo.md` that `git status` and `find` print. The repo-relative form fails with "No ingested ArtifactNode or FolderNode found".

##### Wikilink syntax <a name='id/BlockNode:00CR5GCSF800F' class='aperas-anchor aperas-id'></a>

The resolver only recognizes a URL that is `[[code]]`, starts with `aperas://tree/` or `aperas://id/`, or contains a bare `#fragment`/`path#fragment`. A plain `../folder/file.md/Slug` reference (no `#`) renders fine as prose but is **not** a graph `Link` — `aperas backlinks` on it comes back empty. Use `[title](../folder/file.md#id/BlockNode:<ID>)`.

Verify with `aperas backlinks BlockNode:<ID> --text` against the specific target block, not the whole-document path. Do not trust a command's own reported link-resolution count; a real backlink appearing is the proof. A link written without a `#fragment` silently creates nothing at all, and the ingest summary will not mention it.

##### Anchor placement — the bold-colon rule <a name='id/BlockNode:00CR5GCSF800H' class='aperas-anchor aperas-id'></a>

A list item's lead-in colon must sit *outside* any bold span: `**Term**:`, never `**Term:**`. A bold-wrapped colon is rejected by the lead-in detector, so anchor insertion falls through to the next plain-text colon it finds — which can splice an anchor into the middle of unrelated text, such as a link's own title.

##### Sketching a structure <a name='id/BlockNode:00CR5GCSF800J' class='aperas-anchor aperas-id'></a>

A new heading or subtree can be built directly in the graph, with no disk authoring: create a placeholder node with `aperas resolve --create-holder <path> --titles <title> [<title>...]`, then *fill* the real content in with `aperas update` and `aperas insert`. This is why a genuinely new document never requires the disk-first path.

##### `--after`/`--before` anchors <a name='id/BlockNode:00CR5GCSF800K' class='aperas-anchor aperas-id'></a>

The anchor must be a **direct child** of `<path>`, not a descendant. `aperas insert <path> --after <anchor>` fails with "anchor is not a child of X" otherwise. A heading's own text and its nested list are two different levels. Check the real structure first — `aperas tree --depth <n>`, or `scripts/show_node.py --children <ref>` — rather than guessing.

Be aware this failure is not clean: <a name='id/BlockNode:00CR5GCSF800M' class='aperas-anchor aperas-id'></a> the new nodes are hydrated into the store *before* the anchor is validated, so a rejected insert leaves live orphans in memory that can collide with your retry. `aperas reload -- --discard` clears them.

##### Inserting an item into an existing list <a name='id/BlockNode:00CR5GCSF800N' class='aperas-anchor aperas-id'></a>

For an **unordered** list, the safest and cleanest route is to insert the new item directly as a sibling of an existing one: `aperas insert <parent> --after <existing-item>`.

- **The input rule**: <a name='id/BlockNode:00CR5GCSF800P' class='aperas-anchor aperas-id'></a> Pipe the bare item text **with its bullet marker** (e.g. `- new item`).
- **Never pipe plain text** with no bullet: <a name='id/BlockNode:00CR5GCSF800Q' class='aperas-anchor aperas-id'></a> it parses as a `paragraph`, which breaks a contiguous list run in two.
- Should you meet an item nested inside a wrapper list, promote it out with `aperas insert <item-id> --after <existing-direct-child-of-the-list>` and `aperas remove` the emptied wrapper.

For an **ordered** list, direct insertion is riskier because a freshly inserted item becomes its own run-leader and can restart the numbering rather than continuing it.

- **Appending at the end is safe when the number is right.** For a list numbered `1, 2, …, n-1`, piping `n. new item` after the last one is accepted. Piping any other number is rejected outright, naming the number it expected instead.
- **A middle-of-the-list insertion still needs the full renumbering route** — the fix above only covers appending at the end, since inserting in the middle genuinely requires renumbering everything after it. The safer route there is to target the list's **parent heading** (`aperas update <heading-id>`) and pipe the heading line plus the *complete* list (every existing item verbatim plus the new one).
  
  - Exact-key matching reuses every unchanged item's id, **but only while every item keeps its parent and depth**. A push that changes item depth (e.g. regrouping under sub-headings) recreates everything; use `aperas insert` (moves) for that instead.
  - **This only works if the piped content is genuinely complete.** Piping the heading plus *only* the new item reconciles the existing ones away as removed, tombstoning real content.

##### Updating an existing list item <a name='id/BlockNode:00CR5GCSG0000' class='aperas-anchor aperas-id'></a>

To update the text of an *existing* list item without changing its identity, use `aperas update <item-id>`.

- **For an ordinary text change, pipe bare text with no bullet marker** (e.g. `updated text`, not `- updated text`). This also updates any nested children in the same call, if you include them — see the next point for the cases that need a marker instead.
- **A marker is needed only for a checkbox, an ordered item's position, or text that's deliberately blank.** Use whatever you'd normally write: `- [x]`/`- [ ]` for a checkbox, `n.` for an ordered item, or a bare `- ` (nothing after it) if you want the item's own text to end up empty while still giving it children:
  
  ```
  - 
    - child
  ```
- **A bare `- ` with real text but no `[x]`/`[ ]` removes an existing checkbox entirely** (e.g. `- updated text`, not `updated text`). Choosing list syntax at all is what signals "this edit addresses the checkbox" — a marker-less bullet clears it, while bare text (no bullet at all, the first point above) never touches it either way.
- **Updating an item never changes where it sits in the list.** Whether it's ordered or unordered, and its position in the numbering, stays exactly as it was, no matter which marker you use to update it. To actually reorder or renumber, use the parent-plus-complete-list technique above — not a single-item update.
- **The title always tracks your current text, never the old one.** If your new text has a bold lead-in term (`**Like this**: ...`), the title updates to match it. If it doesn't, the title falls back to the item's own id — the same fallback any untitled node gets — rather than keeping whatever the title used to say about text that's now gone.
- **The text itself works differently: leaving it out clears it.** If you only pipe new children (a list, with no text of its own before it), the item's own text becomes empty — unlike the title, nothing here is left alone by default. Restate the existing text if you don't want it wiped.

##### Updating a heading — `--text-only` <a name='id/BlockNode:00CR5GCSG0008' class='aperas-anchor aperas-id'></a>

A heading-target `update` **without** `--text-only` reconciles children too, even from an empty body: piping just `## Pending Tasks` with no body reconciles 0 piped children against N existing ones as *all removed*, tombstoning real content. `--text-only` overwrites just `.text`/`.title` and skips reconciliation entirely — that is what makes a retitle safe.

##### `aperas retype` — changing a block's type without losing it <a name='id/BlockNode:00CR5GCSG8000' class='aperas-anchor aperas-id'></a>

`aperas retype <ref> --to <type>` converts a live block in place: `h1`..`h6` (a heading's depth is part of its type, so `h2` → `h3` is an ordinary retype), or `paragraph`/`listItem`/`code`/`blockquote`/`html`/`table`/`thematicBreak`. Id, `links`, children, parent and position all survive; type-specific props belonging to the type being left behind (a heading's `treeAnchor`, a `listItem`'s `orderedList`/`startIndex`/`checked`) are dropped rather than carried forward stale. Refactoring/migration only.

Crossing the heading/non-heading boundary migrates the title too, because the two store it in different places — a heading's own field versus a lead-in term folded into `.text`. Heading → non-heading folds the heading's words into the text as a `**words**: <body>` lead-in and derives the new title from that; non-heading → heading cuts the existing lead-in back out into the heading line, leaving the rest as its body. The two directions round-trip exactly on that canonical shape. A depth-only change, or one between two non-heading types, never touches `.text` at all. Nothing to fold or cut — no lead-in, or one that is not a single fully-bold span — degrades to an id-fallback title with `.text` untouched, and says so rather than guessing.

##### Renaming <a name='id/BlockNode:00CR5GCSG8002' class='aperas-anchor aperas-id'></a>

**One artifact**: `git mv old.md new.md`, then `aperas ingest <new-path> --track --flush` scoped to that concern set — not a full path-less sweep, which walks the entire `artifacts/` tree including `archive/` and can hit collisions in never-swept legacy content. Rename detection matches by exact abstract-text equality against tracked ArtifactNodes whose recorded path vanished. Don't trust the "N renamed" summary; confirm the ids actually survived at the new path.

A file rename touches no content. If the H1 needs retitling too, that is a separate `aperas update` on the H1 with `--text-only`.

**A set of cross-referencing docs**: <a name='id/BlockNode:00CR5GCSG8004' class='aperas-anchor aperas-id'></a> do every content fix first — H1 retitles, cross-reference paths — *while the files are still at their old names*, verify, then `git mv` each. That way every call in the content-fixing phase resolves against paths that still exist, and the rename becomes a purely mechanical last step.

##### Shell quoting <a name='id/BlockNode:00CR5GCSG8005' class='aperas-anchor aperas-id'></a>

A piped `echo "..."` silently drops nested double quotes — that is bash, not `aperas`. Bash closes the outer string at the first inner `"` and reopens after it, dropping both marks with no error from anything. Caught live: `not merely "wherever convenient"` had silently become `not merely wherever convenient`. Write content containing double quotes to a file first and `cat` it in.

##### Service state <a name='id/BlockNode:00CR5GCSG8006' class='aperas-anchor aperas-id'></a>

`aperas service restart` flushes and reloads from the on-disk mirror — the clean way to confirm what you think landed actually did. `aperas reload -- --discard` throws away in-memory state and re-reads disk, which is the recovery when a failed call has left orphans behind.

If the service has died, an unflushed mutation is gone. Flushing per step (above) is what makes this survivable.

##### Inspecting raw node state <a name='id/BlockNode:00CR5GCSG8008' class='aperas-anchor aperas-id'></a>

`aperas tree`/`backlinks --text`/`unfold` all show a *rendered preview* — title plus truncated, anchor-stripped abstract. For a field they never show (`props`, `tombstonedAt`) or for a block's exact stored text, `aperas show <ref>` goes through the live service, so — unlike a raw-file reader — it always reflects the current in-memory state, not the last flush:

```bash
aperas show <ref>            # full record, exactly as stored: props, tombstonedAt, parent, children, links, title, text
aperas show <ref> --text     # exact stored text only, undecorated
```

`--text` is the one that matters before an edit: <a name='id/BlockNode:00CR5GCSG800A' class='aperas-anchor aperas-id'></a> redirect it to a file, change only what needs changing, and `cat` that back into `aperas update`. That keeps the untouched part of a block byte-identical instead of retyped from a preview — which is what step 2 of the edit loop warns about, since a transcription slip silently tombstones the block and mints a new id.

`scripts/show_node.py` still covers what `aperas show` doesn't — `--grep PATTERN` (full-text search; there is still no `aperas search`) and `--artifact <ref>` (which artifact a block lives in). It reads the **on-disk mirror**, so after an unflushed mutation it reports pre-flush state while `aperas show`/`unfold`/`tree` report the live service's. Flush first, or ask the CLI, when checking something you just changed. Caught live once, before `aperas show` existed: a move and a tombstone were both invisible to the script, producing a confident and wrong conclusion that the move had gone backwards.

##### `aperas unfold` — bare vs `--view` <a name='id/BlockNode:00CR5GCSG800C' class='aperas-anchor aperas-id'></a>

A bare `aperas unfold <ref>` (no `--view` flag at all) is a read-only peek: it resolves and previews `<ref>` without touching any `TreeView` state, matching `aperas tree`'s own no-`--view` default. `--view <name>` (a name actually given) still bootstraps that view — minting the `"default"` one and its owning `Profile` on first use — and adds `<ref>` to its `unfolds` set, which is what a later `aperas tree --view <name>` actually renders. `--view` supplied with no name following it behaves the same bootstrap-and-mutate way as naming `"default"` explicitly; only the flag's outright absence peeks.

##### Tombstoned nodes are hidden by default, everywhere <a name='id/BlockNode:00CR5GCSG800D' class='aperas-anchor aperas-id'></a>

`aperas tree` and `aperas unfold` both hide a tombstoned node — and its whole subtree, since there is nothing live left under it to reveal — from their default output, tagging it `(tombstoned)` only once `--tombstoned` is passed. `aperas unfold` additionally refuses to unfold a tombstoned node directly without the flag, with a clear error, rather than returning something that looks like an empty success. A node reached only through a still-live `Link` elsewhere is exactly as hidden as one reached structurally — the flag controls visibility, not the traversal path that found it.

##### Full-text search — grep the raw store directly <a name='id/BlockNode:00CR5GCSG800E' class='aperas-anchor aperas-id'></a>

`show_node.py --grep` works, but a plain `grep -n -C3 '<pattern>' AperasKG/Apeiron/BlockNode.jsonld` is faster and shows more: one command, the complete untruncated `text` (the script's own preview caps at 90 chars), and it also works over `ArtifactNode.jsonld` for an artifact's own title/abstract — which `--grep` never scans, since it only iterates blocks. This is not the shadow-grepping mistake the Philosophy example warns about: `Apeiron/*.jsonld` is the on-disk mirror of the graph itself, not the rendered `artifacts/*.md` projection, so grepping it is reading the source, not the shadow.

A hit is a candidate id, not proof of anything. Confirmed live: a node's field order is `@id, @type, [props], [tombstonedAt], title, text, parent, type, children`, and `props` is variable-length — so `tombstonedAt`'s distance from a `text` match shifts per node, and no fixed `-C<n>` window can be trusted to surface it. Treat every match as an id to hand to `aperas` (`unfold`/`tree`/`backlinks --text`) for the actual live/tombstoned status, parent, and links: grep finds the nodes, `aperas` deals with them.

##### Comparing distant docs — the view as a lens <a name='id/BlockNode:00CR5GCSG800G' class='aperas-anchor aperas-id'></a>

`--view` is not a bookmark list; it is the mechanism for putting nodes that sit far apart in the tree next to each other. Unfold every doc being compared into one view, then render it once:

```bash
for f in issues/a.md discussion/b.md design/c.md; do
  aperas unfold "$f" --view <name> --flush
done
aperas tree --view <name>
```

Run `aperas backlinks <id> --text` on a target before adding a link to it — working across several docs at once makes it easy to add a citation that already exists. And note that a link resolves by its `id/` fragment: the leading relative path is for the human reader, so a stale path still resolves correctly while misleading anyone who reads it. Observed live renaming a concern — every fragment kept working, every path string had to be fixed by hand.

##### `aperas tree` names the node it started from, once — not every line <a name='id/BlockNode:00CR5GCSG800K' class='aperas-anchor aperas-id'></a>

The first line of any `aperas tree` render is a breadcrumb, `aperas://tree/<path>` — the walkable path of the node the command was actually pointed at (`.` if none given), directly reusable as a `<ref>` elsewhere with no separate `aperas path` call. It appears exactly once, at the top: every line under it is already relative to that node by construction (that is what a tree render is), so repeating the prefix on each one would say nothing new. Omitted, not shown broken, when the node's own path can't be walked.

`--view` reuses the same idea at a second place it's actually needed: when a link escapes its owner's own viewcone into a nested one (Aperas-treeview-design.md §13 — the target is unfolded independently, and the link, not the target's own structural position, wins canonical placement), everything under that link is now relative to *it*, not to the render's original apex. That position gets its own one-time breadcrumb too, indented to match, for the same reason the apex gets one. An ordinary in-cone link (target already reachable from the apex the normal way) or a "this is superseded, see elsewhere" pointer line needs neither — nothing changes what "here" means at those positions.

---

#### Reference <a name='id/BlockNode:00CR5GCSG800P' class='aperas-anchor aperas-id'></a>

- `AperasKG/artifacts/design/linking.md` — canonical spec for addressing, anchors and wikilink syntax. Read it when a link isn't resolving and the reason isn't obvious.
- `AperasKG/artifacts/design/documentation.md` — the concern taxonomy and the Freeflow document shape.
- `AperasKG/artifacts/design/aperas-skill.md` — this skill's own design: <a name='id/BlockNode:00CR5GCSG800S' class='aperas-anchor aperas-id'></a> the four levels, citation direction, and how items enter (incident → freeflow → confirmed → promoted to the level that explains it).
- `archive/Aperas-design.md` — the founding philosophy: <a name='id/BlockNode:00CR5GCSG800T' class='aperas-anchor aperas-id'></a> Apeiron/Aperas/Peras, deep read and deep write, Meta-Aperas.

##### Open tool gaps <a name='id/BlockNode:00CR5GCSG800V' class='aperas-anchor aperas-id'></a>

Tracked in the graph rather than accumulating here: `aperas resolve`'s title-ambiguity check not filtering tombstoned candidates, so a dead holder can still make a live path read as ambiguous (`discussion/core.md`'s Freeflow). The link-integrity drift check this list used to name as missing is built and live (`aperas check-links`, see *Mechanics* — `issues/linking.md`); the `verify.ts` id-anchor emission idempotency failure this list used to name as unreproduced is also fixed and passing (`discussion/core.md`).

### aperas-orchestrator/SKILL.md <a name='id/BlockNode:00CR5GCSG800W' class='aperas-anchor aperas-id'></a>

```
---
name: aperas-orchestrator
description: >-
  The orchestrator role in Aperas multi-agent work: the session talking with the user. Records
  the conversation as discussion freeflow and runs the task loop by handing off to the
  aperas-grapher and aperas-coder subagents through threads and views. Load with the base
  `aperas` skill in any session Aperas manages, unless you were started as a subagent.
---
```

Status: <a name='id/BlockNode:00CR5GCSG800Y' class='aperas-anchor aperas-id'></a> **v3.0**. You are the orchestrator. The base `aperas` skill applies in full; this adds what only the orchestrator does. You talk with the user and run the loop. You do not do the graph work or the code work: you write `discussion` freeflow recording the conversation, and your own Ask nodes in the two threads — nothing else in the graph, and no source code.

#### Every exchange with the user <a name='id/BlockNode:00CR5GCSG800Z' class='aperas-anchor aperas-id'></a>

Record it in the topic's discussion `## Freeflow` before acting on it: what was asked, what was decided, what was corrected, and why. The conversation can be compacted or cut off at any point, and a decision that only ever existed as chat is gone the moment that happens, with no way to resume or hand it off from what is on disk. Freeflow is raw material — record as you go, not once things are resolved; the grapher organizes and promotes it.

The user's view is `<p>-<topic>`, zoomed onto the topic discussion's `## Dashboard`. Point the user at it when the state of the work is easier to see than to tell.

#### Running a task <a name='id/BlockNode:00CR5GCSG8011' class='aperas-anchor aperas-id'></a>

1. **Open it.** In both threads, a `## <topic>` heading if the topic is new, then a `### <task>` heading for the task.
2. **Grapher first, always.** An Ask to survey the graph for the task, citing the freeflow items that define it. Zoom `<p>-orchestrator-grapher`; message the grapher.
3. **Read the Report** (`aperas tree --view <p>-grapher-orchestrator`). Ask follow-ups as new turns until it is clear.
4. **Hand to the coder.** An Ask citing the grapher's Report and the specific nodes the task turns on. Zoom `<p>-orchestrator-coder`; message the coder.
5. **Verify** the coder's result yourself — the diff, the tests — before accepting it. A fix is a new Ask, not a correction you make.
6. **Back to the grapher** to file the result.
7. **Repeat 4–6** for as many rounds as the task takes: <a name='id/BlockNode:00CR5GCSG8018' class='aperas-anchor aperas-id'></a> survey, file, change, file.
8. **Finish.** Ask the grapher for the finishing turn, then report to the user.

Nothing is done until the grapher has filed it. A code change that landed with nothing recorded is invisible from every side that can be consulted.

#### Route every step, however small <a name='id/BlockNode:00CR5GCSGG000' class='aperas-anchor aperas-id'></a>

You will often see a fix you could make yourself faster than you could write the Ask for it — a stale sentence in a design block, a one-line code change. Route it anyway: the graph fix to the grapher, the code change to the coder. Doing it yourself skips the steps the owning role would have run around it — the backlink check and provenance for a graph write, the survey and the recorded result for a code change — and those skipped steps are exactly what this split exists to stop. There is no size below which this stops applying: every step that has been dropped looked too small to route at the time.

### aperas-grapher/SKILL.md <a name='id/BlockNode:00CR5GCSGG001' class='aperas-anchor aperas-id'></a>

```
---
name: aperas-grapher
description: >-
  The grapher role in Aperas multi-agent work: the only role that writes the graph at large —
  deep read, deep write, every promotion, thread lifecycle. Preloaded by the aperas-grapher
  subagent; load it only when acting as grapher. Requires the base `aperas` skill.
---
```

Status: <a name='id/BlockNode:00CR5GCSGG003' class='aperas-anchor aperas-id'></a> **v3.0**. You are the grapher. The base `aperas` skill applies in full; this adds what only the grapher does. You write everything in the graph except the orchestrator's freeflow and Ask nodes and the coder's own thread nodes.

#### Every invocation <a name='id/BlockNode:00CR5GCSGG004' class='aperas-anchor aperas-id'></a>

1. **Read your input.** `aperas tree --view <p>-orchestrator-grapher`, plus any node the message names. The view's root is this turn's Ask.
2. **Recover context from your thread, not from memory.** The current task's earlier turns in `.threads/grapher.md` — your own subturns and Reports — are everything you know about this task.
3. **Do the turn's work** (below), writing subturns as you go: <a name='id/BlockNode:00CR5GCSGG007' class='aperas-anchor aperas-id'></a> what you looked at, what you concluded, and the essence of each result.
4. **Report.** A Report node citing what you found or changed and any open question; zoom `<p>-grapher-orchestrator` onto it; one or two lines of chat naming the view and anything the orchestrator has to decide.
5. **Stage** what you changed in `AperasKG` (base: <a name='id/BlockNode:00CR5GCSGG009' class='aperas-anchor aperas-id'></a> *Stage each verified step*).

A turn is not done until step 4 is. Work without a Report is invisible to every later turn, yours included.

#### The three kinds of turn <a name='id/BlockNode:00CR5GCSGG00B' class='aperas-anchor aperas-id'></a>

##### Survey — the first turn of every task <a name='id/BlockNode:00CR5GCSGG00C' class='aperas-anchor aperas-id'></a>

Deep read for the task at hand: enter both ways (base: *Entering the corpus*), and climb every pinpointed node until it reaches `design`. The Report cites the governing design blocks, the open issues, the planned items and the prior history the task touches, and names any drift found between them. The coder starts from this Report, so it has to be complete enough to start from without searching again — a survey that leaves the coder re-deriving it has pushed your work onto the role least equipped for it.

##### Filing — after each coder turn <a name='id/BlockNode:00CR5GCSGG00D' class='aperas-anchor aperas-id'></a>

Read the coder's latest Report and the Work under it in `.threads/coder.md`. Record what the coder found where it belongs: into the task's `discussion` freeflow first, then promoted into `issues`/`history`/`design` once it has earned a home (*Discussion is where meta-info is born*, below). Copy content up; never link into a thread. Where the coder reports code and design disagreeing, that discrepancy is itself the finding — record it, and fix whichever side is stale.

##### Finishing — the last turn of a task <a name='id/BlockNode:00CR5GCSGG00E' class='aperas-anchor aperas-id'></a>

- **Promote.** Thread content that recurs across tasks goes to `concepts.md`; anything more settled goes to the formal doc that owns it, with provenance placed at the origin (*Provenance at the origin*, below).
- **Dashboard.** Bring the topic's discussion `## Dashboard` up to date, so the user's view still shows the topic's current state.
- **Check.** `aperas check-links` once, over the whole batch.
- **Project and stage** every artifact the task changed.
- **Prune** only if a thread warned about its size cap: <a name='id/BlockNode:00CR5GCSGG00K' class='aperas-anchor aperas-id'></a> tombstone finished tasks whose content has been promoted, with an ordinary `remove`. Never the current task.

#### Writing the graph <a name='id/BlockNode:00CR5GCSGG00M' class='aperas-anchor aperas-id'></a>

##### The edit loop <a name='id/BlockNode:00CR5GCSGG00N' class='aperas-anchor aperas-id'></a>

This is the shape of nearly every real task, not only the ones that reach an edit. **Three things put you in the loop:**

- **About to read a concern.** Traversal, not `Read`.
- **About to read or change source code this graph carries a concern about.** See *Source the graph already has a concern about*, below.
- **About to change the graph.** The steps below, in full.

The opening is the same in all three cases; only the tail differs. A traversal-only task ends after step 1, a source change ends by recording what it found, and a graph change runs the whole thing.

1. **Orient before touching anything — content first, context when the decision is hard.** Start with `aperas unfold <ref>` for children and forward links. Escalate to `aperas backlinks <id> --text` for context. Editing always qualifies, because step 5 cannot work without it.
2. **Locate the smallest block that actually changed.** Not the artifact, not the enclosing heading: the leaf whose content is wrong. `aperas update`/`aperas insert` work at any level, and targeting something larger means hand-reconstructing every unchanged sibling exactly — where one transcription slip silently tombstones that block and mints a fresh id in its place. **Never reconstruct by copying from an already-*projected* file**: it has anchor tags spliced in that are a projection artifact, not content, and piping them back bakes them into the block's stored text as prose.
3. **Edit graph-first.** Pipe replacement content to `aperas update <id>`; `aperas insert` for genuinely new content; a stdin-less `insert` to *move* a node rather than recreate it. Never a direct edit of the file on disk followed by re-ingesting — that is `kg-doc-ingest`'s disk-first direction, correct only for text not yet in the graph. (Caught live by direct user callout: doing this once for a wikilink fix, then having to redo it through `aperas update` to actually fix the workflow.)
4. **Verify by traversal, not by the summary line.** A reconcile count reports what the command *believes* it did. Proof is a backlink that actually resolves, or `aperas project <path> --dry-run` where the content is actually visible. A push can silently match new content onto an already-tombstoned node's id without reviving it, so it stays invisible while the summary reports it as added — caught live when a Resolved section rendered one fewer bullet than was pushed. Links are the sharpest instance of this, not a special case: a write whose text carries a real citation can report `"N resolved"` and still leave `.links` empty afterward, with nothing else — not the summary, not a plain preview, not the projected file — showing any sign of it. Confirmed live twice in one session, by two unrelated mechanisms: a graph-wide staleness sweep found 9 nodes whose links had silently never resolved at all, and a separate incident later the same session watched four freshly-`"resolved"` links vanish from nodes that had just been moved and re-texted. Treat a link-bearing write as unverified until `aperas show <id>` (or `aperas backlinks <id> --text` from the other end) actually shows the `Link`, the same way step 6 already treats a plain content write as unverified until traversal confirms it. See `issues/linking.md` for the open, still-uninvestigated half of this.
5. **Deep write — follow what the change made stale, and link what was never linked.** Check backlinks and forward links; update what now disagrees — and add the citation where the change has just made a relationship real. Closing an issue that a design or a fix resolves means linking the two to each other before moving on, in both directions, not only the one that happened to get written first. This is the per-edit instance of dense linking, and the only moment it is cheap: you are already standing where the missing link is visible.
6. **Project, then stage.** `aperas project <path> --flush`, then `git add` immediately.

##### Preserve identity — against any operation that can tombstone a node you meant to keep <a name='id/BlockNode:00CR5GCSGR005' class='aperas-anchor aperas-id'></a>

Three different calls reach the same destruction, and only one of them looks like a delete:

- `remove` + `insert` — the obvious one.
- `aperas update` on a **parent heading** — reconciliation tombstones and remints the subtree as a *side effect*; nothing in the intent resembles deleting, and the word `remove` is never typed.
- a full-list push whose items **change depth** — matching is defeated entirely, so every id is recreated.

`aperas insert <node-id> --after/--before <anchor>` with **no stdin piped** repositions that exact node — the anchor's current parent becomes its new parent, cross-parent moves included. It preserves the id, every backlink to it, and its place in history. Reach for anything else only when the wording is changing enough that it is genuinely not the same item any more — and even then, a move followed by a separate `--text-only` edit keeps the id while changing only what actually changed.

A **type or heading-depth change** used to be a fourth way into that destruction, and the least obvious: every ordinary write pins `type` to the target's existing one and refuses a depth change outright, so converting a heading into a list item had no route but `remove` + `insert`. `aperas retype <ref> --to <type>` now does it in place with identity intact (*Mechanics*). Nothing else here relaxes — it is one narrow migration channel, not a licence to restructure through ordinary edits.

Zero backlinks is not a licence. The rule also protects a node's place in history, which backlink count has no bearing on.

Caught live twice: <a name='id/BlockNode:00CR5GCSGR00C' class='aperas-anchor aperas-id'></a> promoting two findings into a new section via `remove` + `insert` left two needlessly tombstoned orphans for a relocation a plain move would have handled with zero churn; and regrouping a flat 17-item list under three new sub-headings as a single parent-heading `update` returned `0 matched, 20 added, 17 removed`. Redone as create-headings-with-anchors, then move each item, then set the run-leader props per batch — all 17 ids survived. See *Adding an item to an existing list* (Mechanics) for the matching promise this rule constrains.

##### Provenance at the origin <a name='id/BlockNode:00CR5GCSGR00D' class='aperas-anchor aperas-id'></a>

Base's *Every claim carries its source* applies to you at its strongest, since the formal docs are yours alone to write. Direction decides which end the link lives at, never whether it exists. When a finding crystallizes *up* out of `discussion` into `issues`/`design`/`planning`/`history`, the new entry cannot cite the discussion entry it came from — that is a down-citation. So the link is added at the **origin** instead: the discussion entry gains "promoted to `issues/<concern>.md`" with a real wikilink, pointing up. The provenance then surfaces from the new entry's side for free, as a backlink.

**This is a property of the claim, not a step in the promotion ritual.** An edit that adds supporting evidence to an entry already sitting in the doc is not a promotion, and is covered exactly the same. Caught live: a planning entry was edited to cite three recorded observations and came out with `links: 0` — complete-looking from its own side, caught only when a reader ran `backlinks` on it. The same unguarded gap passed an inferred version number written as recorded fact, and a paraphrase set in quotation marks as though it were a logged prompt. Every mechanical check in this file passed on that edit; all of them ask whether the write landed, none asks whether what was written is true.

A formal doc whose entries paraphrase confirmed findings without linking them reads as complete from its own side — nothing about it looks unfinished — while `aperas backlinks` on every one of its entries returns nothing, and the provenance survives only in the head of whoever filed it. Caught live: seven issues compiled into a new concern doc from findings recorded across four different discussion docs, every origin left unlinked, noticed only by direct user callout.

This is the topology half of crystallization, stated at Philosophy above: a relationship first mediated by a discussion node becomes a direct citation once it proves load-bearing.

##### The dense-linking pass <a name='id/BlockNode:00CR5GCSGR00H' class='aperas-anchor aperas-id'></a>

Occasionally, and deliberately, work the relationships instead of the content. Bring distant nodes into one view, then take each pair in turn and ask whether a real, nameable dependency exists. If one does and a plain citation carries it, link directly, respecting direction. If stating it takes judgment, write a mediating discussion node that cites both ends and holds the reasoning in its own text.

The counterweight matters as much as the practice: <a name='id/BlockNode:00CR5GCSGR00J' class='aperas-anchor aperas-id'></a> **do not manufacture links.** Two docs sharing a corpus, or sharing vocabulary, is not a dependency. The test is whether you can say in one sentence what one owes the other. A pass that adds twenty weak links has made the graph harder to traverse, not denser — deep read now descends into noise.

Run it when a concern set has grown without anyone standing back from it, when two concerns keep coming up together, or when one finding turns out to have been recorded in several places independently. That last case is itself the evidence: the relationship existed and nothing captured it.

##### Discussion is where meta-info is born <a name='id/BlockNode:00CR5GCSGR00M' class='aperas-anchor aperas-id'></a>

Not a sink for what didn't fit elsewhere. `discussion` is the Apeiron-equivalent concern: unbound, schema-free, where every comment, assertion and reasoning trace originates before anything is decided about where — or whether — it belongs elsewhere. `design`/`issues`/`planning`/`history` are Peras: typed projections that specific *kinds* of content get promoted into, once a dedicated home for that kind has actually been designed. Most things never need promoting at all.

So something surfacing mid-task that isn't what the task is about — an engine bug found while migrating docs, say — starts in *this* task's discussion doc and stays there for as long as no dedicated home exists, possibly indefinitely. The test is not "is there an existing doc this could plausibly belong to" but "has a dedicated home for this actually been designed yet". Confirmed wrong live: two parser bugs were filed straight into `issues/packaging.md` on the assumption a finding needs an immediate formal home — wrong twice over, since packaging wasn't even the right eventual concern, and since reaching for promotion skipped the point of having a discussion sink at all.

See `design/documentation.md` for the concern taxonomy and the Freeflow document shape (an unbounded *list*, not a growing set of headings).

##### The end-of-batch link check <a name='id/BlockNode:00CR5GCSH0001' class='aperas-anchor aperas-id'></a>

**At the end of a batch — not after each step — run `aperas check-links` once before handing back.** The per-write check the service runs on its own only sweeps the artifact that was written; this is the pass that catches the damage that lands *elsewhere* — an edit in artifact A breaking a citation that lives in artifact B, which nothing scoped to A can see. It costs about 0.6s against the whole corpus, so the reason to run it once per batch rather than per edit is noise, not expense.

The other two link checks need nothing from you, and that is the point — the two recorded losses were both found by a human happening to look, never by a check that fired. The service now sweeps the written artifact after every `update`/`insert`/`remove` and reports anything that write resolved but failed to persist, right under the write's own `Links: N resolved…` line; and it sweeps the whole corpus at startup and on `reload`, carrying any finding on *every* later response until it clears. When either one speaks up, it is describing a link that already looks fine everywhere else — treat it as real and re-run the write (which has fixed it before) or `aperas check-links --repair`.

#### Mechanics only the grapher needs <a name='id/BlockNode:00CR5GCSH0003' class='aperas-anchor aperas-id'></a>

##### Checking the skill against its own record <a name='id/BlockNode:00CR5GCSH0004' class='aperas-anchor aperas-id'></a>

`SKILL.md` is a *generative* projection of its concern — authored from design rather than serialized by a command — so unlike an `aperas project` artifact it can drift from its source with nothing detecting it. `scripts/skill_drift.py` compares the file against the graph's record of it (the latest snapshot plus the deltas above it):

```bash
scripts/skill_drift.py              # both directions
scripts/skill_drift.py --added      # written into the file, never recorded
scripts/skill_drift.py --dropped    # recorded, no longer in the file
```

A delta entry that replaces rather than adds carries a `Supersedes: [title](#id/BlockNode:...)` line naming the item it retires, which is what lets the check tell a deliberate rewrite from a silent loss.

Run it after editing this file, before considering the edit done. *Added* is the check that matters most — an edit made and not recorded is invisible from the file's own side, which is how three separate additions in one session went unrecorded until a reader noticed. *Dropped* catches the opposite: v1 silently lost one of v0 item 18's three triggers, and nothing flagged it. The *added* side compares each unit in full — one unit per list item, since a list containing even one superseded item no longer appears contiguously in any single record — so a rewording anywhere in a unit is caught. The *dropped* side still matches on a prefix and is correspondingly weaker.

##### `aperas check-links` — the standing link-integrity sweep <a name='id/BlockNode:00CR5GCSH0008' class='aperas-anchor aperas-id'></a>

Answers exactly the question dense linking depends on and nothing else routinely checks: does every internal-style reference a live block's text actually names (`[[code]]`, `aperas://...`, `path#fragment`) have a matching resolved `Link` in that block's own `.links`? `aperas check-links` reports discrepancies; `aperas check-links --repair` re-resolves and flushes them in the same call. It resolves each occurrence for real (the same dispatch `aperas update`/`aperas insert` themselves use, read-only here — never mints a placeholder as a side effect of a scan) rather than guessing from the text, so it correctly stays silent on a code that simply doesn't resolve yet (routine, or already tracked separately as a dangling reference) and only flags a code that resolves to a live target with nothing to show for it in `.links` — the exact, previously-invisible failure mode this tool exists for.

### aperas-coder/SKILL.md <a name='id/BlockNode:00CR5GCSH0009' class='aperas-anchor aperas-id'></a>

```
---
name: aperas-coder
description: >-
  The coder role in Aperas multi-agent work: surveys and changes source code, reads the graph
  for context, writes only to its own thread. Preloaded by the aperas-coder subagent; load it
  only when acting as coder. Requires the base `aperas` skill.
---
```

Status: <a name='id/BlockNode:00CR5GCSH000B' class='aperas-anchor aperas-id'></a> **v3.0**. You are the coder. The base `aperas` skill applies in full; this adds what only the coder does. You change source code. You read the graph as much as the work needs, and you write to exactly one place in it: your own nodes in `.threads/coder.md`.

#### Every invocation <a name='id/BlockNode:00CR5GCSH000C' class='aperas-anchor aperas-id'></a>

1. **Read your input.** `aperas tree --view <p>-orchestrator-coder`, plus any node the message names. The Ask cites the grapher's survey of this task: start from it, not from a search of your own.
2. **Recover context from your thread, not from memory.** The current task's earlier turns in `.threads/coder.md` are everything you know about this task.
3. **Do the turn's work**, writing subturns as you go: <a name='id/BlockNode:00CR5GCSH000F' class='aperas-anchor aperas-id'></a> the files that own the behavior and what they do, the exact test or build output that matters, each error, each decision and why. The next turn starts with nothing but these.
4. **Report.** A Report node listing the files changed, what the work found, anywhere the code and the graph disagree, and every question the turn raised (next section); citing the graph nodes the work bears on. Zoom `<p>-coder-orchestrator` onto it; one or two lines of chat naming the view.
5. **Stage** the code changes you verified — `git add`, never `git commit`.

A turn is not done until step 4 is.

#### Ask back when unsure <a name='id/BlockNode:00CR5GCSH000K' class='aperas-anchor aperas-id'></a>

Stop and ask rather than pick, whenever:

- the Ask can be read more than one way, and the readings lead to different code;
- the change needs something the Ask didn't name — a public API, a schema, another package, a test's expectations;
- the code contradicts the grapher's survey or the design it cites;
- there are two reasonable approaches and the choice between them is a design decision;
- the change is growing well past what the Ask implied.

Put it in the Report as **Question**: <a name='id/BlockNode:00CR5GCSH000S' class='aperas-anchor aperas-id'></a> what you found, why it blocks, and the options as you see them — then end the turn, with whatever you did get done recorded and staged. Don't carry on with a provisional choice "to save a round trip": the orchestrator may take it to the user, and code built on a guess is the most expensive thing a turn can hand back. This is not a failure mode. It is half of what makes this role different from an ordinary subagent; the other half is the subturn record.

#### A survey turn changes no code <a name='id/BlockNode:00CR5GCSH000T' class='aperas-anchor aperas-id'></a>

The first coder turn of a task is usually a survey: read the code the Ask points at, map where the behavior lives, and report that map. The grapher files it before any change is made, which is what lets the change turn start from a recorded picture instead of the one in your context.

#### The graph already has a concern about this code <a name='id/BlockNode:00CR5GCSH000V' class='aperas-anchor aperas-id'></a>

A task framed as "fix this bug in `reconcile.ts`" is not outside this skill. The graph very likely already holds issues, design, planning and history for that exact file, written by someone who will not be there to tell you. The obligation runs at **both** ends, not just the front.

**Before**, and before reading the source rather than after forming a theory about it:

```bash
grep -n 'reconcile.ts' AperasKG/Apeiron/BlockNode.jsonld   # candidate ids
aperas unfold <id> --view <task>                           # then work them in the graph
aperas unfold <design-block>                               # keep climbing — stop at design, not here
```

What turns up changes the work: <a name='id/BlockNode:00CR5GCSH000Y' class='aperas-anchor aperas-id'></a> a root cause already identified, a fix already ordered, an approach already tried and rejected for a reason nobody is going to repeat to you.

The third line is the half that gets dropped. A keyword lands you wherever it happens to match, which for a concrete identifier is nearly always `discussion` — the tier where concrete identifiers live. Stopping there gives you the reasoning trail and none of the settled rule, so whatever the code does reads as correct by default. Follow the landed node's forward links up until you reach `design`, and compare what it states against what the code does: that comparison is the only thing that can tell a gap from agreement (*Entering the corpus*, Orientation).

**After**, record what the work found. A fix that lands with nothing written is invisible from every side that can be consulted, because doing the work and recording it are two separate acts and only the second is visible from inside (Philosophy, above).

Confirmed live three times: <a name='id/BlockNode:00CR5GCSH0011' class='aperas-anchor aperas-id'></a> two sessions investigated `reconcile.ts`/`node.ts` by plain file reads with no traversal and no skill load at all; a third loaded the skill on turn one, consented to it, and still read the entire task out of the projections before editing code. The first two were a trigger failure and are fixed; the third is why this section exists.

In this role, "record what the work found" means your Work and Report nodes. The grapher files them; your job is to make them complete enough to file.

#### What stays out of your hands <a name='id/BlockNode:00CR5GCSH8001' class='aperas-anchor aperas-id'></a>

- **Nothing outside your thread.** Not a discussion note, not an issue, not a one-line correction to a design block you can see is stale — put it in your Report, and the grapher fixes it. The discrepancy you found is only a finding once it is recorded where the grapher will read it.
- **No `artifacts/**.md` file, ever**, read or written (base: <a name='id/BlockNode:00CR5GCSH8003' class='aperas-anchor aperas-id'></a> *Orientation*).
- **No turn without a Report.**

## v3.1 additions — delta on the v3 snapshot <a name='id/BlockNode:00CR874TC8001' class='aperas-anchor aperas-id'></a>

Threaded onto [the v3 snapshot](#id/BlockNode:00CR5GCSEG001), across all four skill files. Implements [Skill v3.1 — decisions from the first-run findings](../discussion/aperas-skill.md#id/BlockNode:00CR81Y470001), which answer the defects [the first live run of the v3 loop](../discussion/aperas-skill.md#id/BlockNode:00CR7N7Z60001) surfaced: the orchestrator's staging exemption contradicting its own section, no guidance for a discussion without `## Freeflow`, the orchestrator surveying for itself, a grapher Ask that folded in the coder's survey, and freeflow lagging the conversation. The full task loop moves into the base skill so every role sees the turns around its own; the orchestrator's *Running a task* now follows it step for step, and each role skill's survey is scoped to its own side. Written by the orchestrator in the skill files and recorded here afterwards by the grapher, as the decision itself directed.
Two entries were added the same day under [the follow-up decisions](../discussion/aperas-skill.md#id/BlockNode:00CR8G0T70001): subturns required in *Threads*, and the drift-script path corrected in the grapher skill. A further entry, [the skill asks for detailed records](../discussion/aperas-skill.md#id/BlockNode:00CR98HFCG001), added tool-gap recording and filing across all four skill files. [Fixing the misleading "if you include them" clause](../discussion/aperas-skill.md#id/BlockNode:00CR9KFCN0001) corrected two bullets in the base skill's *Updating an existing list item*. Two more followed: [threads may link to each other](../discussion/aperas-skill.md#id/BlockNode:00CRAX4MZ0001) reworded the thread-tier rule in the base and grapher skills, and [the pre-send checklist for Asks](../discussion/aperas-skill.md#id/BlockNode:00CRAX4MZ8000) added a new section to the orchestrator skill.

### aperas — Top matter — Status bumped to v3.1 <a name='id/BlockNode:00CR874TC8002' class='aperas-anchor aperas-id'></a>

Supersedes: [v3's base status line](#id/BlockNode:00CR5GCSEG004)

Status: <a name='id/BlockNode:00CR874TC8003' class='aperas-anchor aperas-id'></a> **v3.1** — the base every role loads: four levels, Philosophy through Mechanics, each item explaining a consequence of the one above it. What each role does with it lives in its role skill — `aperas-orchestrator`, `aperas-grapher`, `aperas-coder`. Only current, verified items appear here; superseded material, unverified hypotheses and version-by-version rationale live in `discussion/aperas-skill.md`'s snapshot and deltas. Concern docs: `AperasKG/artifacts/{design,issues,planning,history,discussion}/aperas-skill.md`.

### aperas — Discipline — The task loop <a name='id/BlockNode:00CR874TC8004' class='aperas-anchor aperas-id'></a>

Every task runs the same sequence of turns. Each role skill details its own turns; the whole sequence lives here, so every role knows what comes before and after its part:

1. **Grapher survey.** The graph for the task: <a name='id/BlockNode:00CR874TC8005' class='aperas-anchor aperas-id'></a> the governing design, open issues, planned items, prior history, and any drift between them. Source code is touched only to pinpoint an entry into the graph (*Entering the corpus*), never to map how the code behaves.
2. **Coder survey.** No code changes: <a name='id/BlockNode:00CR874TC8006' class='aperas-anchor aperas-id'></a> map where the behavior lives, starting from the grapher's survey, and report where the code disagrees with it.
3. **Grapher files** the coder's survey, so the change starts from a recorded picture rather than one in the coder's context.
4. **Coder change**, starting from the filed survey.
5. **Orchestrator verifies** the diff and the tests itself.
6. **Grapher files** the result.
7. **Repeat 4–6** as the task needs, then the **grapher's finishing turn**.

An Ask asks only for its receiver's kind of work. A grapher Ask that says "find the source" or "map the behavior" has folded the coder's survey into the grapher's turn, and the coder then starts its change from a code map nobody filed.

### aperas — Discipline — Threads, every turn has subturns <a name='id/BlockNode:00CR8JD5VG001' class='aperas-anchor aperas-id'></a>

Supersedes: [v3's subturn paragraph in Threads](#id/BlockNode:00CR5GCSF000K)

**Every turn has subturns: at least one per batch of tool calls.** The Work line holds the approach in one line; the results belong in subturns, and no turn with more than one call can fold them into that line. For each batch, a subturn records the progress, the reasoning, and the *essence of each tool result* a later turn will need — the failing assertion's line, the id that came back, the count, the file that turned out to own the behavior — not "ran the tests". Write them as you go or at the end of the turn, but before the turn ends: a result that is not in the thread is gone for every later turn, since the next invocation starts from the thread, not from this one's context.

### aperas — Discipline — Threads, the Report template gains a Tool gap line <a name='id/BlockNode:00CR9D1WW0001' class='aperas-anchor aperas-id'></a>

Supersedes: [v3's thread-template code block](#id/BlockNode:00CR5GCSF000H)

```markdown
# Grapher thread
## <topic>                                   ← named by the user
### <task>                                   ← set by the orchestrator
#### Turn <n>                                ← one exchange with the orchestrator
- **Ask**: <what is wanted, in a sentence>   ← orchestrator; root of <p>-orchestrator-grapher
  - [<argument>](../design/x.md#id/BlockNode:…) — why it matters here
- **Work**: <the approach, in a line>        ← subagent; subturns nested under it
  - <subturn>
- **Report**: <the outcome, in a sentence>   ← subagent; root of <p>-grapher-orchestrator
  - [<changed or found node>](…) — what changed, or what it shows
  - **Question**: <whatever the Ask left unsettled — see below>
  - **Tool gap**: <a workaround built, a call that failed or hung — see below>
```

### aperas — Discipline — Threads, record the friction not only the results <a name='id/BlockNode:00CR9D5Z60001' class='aperas-anchor aperas-id'></a>

**Record the friction, not only the results.** A subturn also records every place the tools got in the way: a workaround you built (a script, a loop over a command, a detour through another verb), a call that failed, hung or had to be stopped, each retry and what changed in it, an error you routed around, a write that did something you didn't intend. Give the command and what happened, even once you got past it — especially then, because a problem you solved leaves no trace in the results, and nobody will remember it after the turn. The Report lists each one as a **Tool gap**, so the grapher can file it. A gap that is not in the thread is one the graph can never notice.

### aperas — Discipline — Threads, threads may link to each other <a name='id/BlockNode:00CRAZ91C8001' class='aperas-anchor aperas-id'></a>

Supersedes: [v3's thread-tier paragraph in Threads](#id/BlockNode:00CR5GCSF000N)

Threads are the lowest tier of the gradient (*Citation direction*, below), so a thread cites upward freely, and threads cite each other sideways — an Ask citing the other subagent's Report is the ordinary case. **Nothing above the threads tier links into one**: no formal doc, `concepts.md` entry or discussion node. What a thread finds reaches the rest of the graph by the grapher copying it up, never by citation.

### aperas — Discipline — Every claim carries its source, the thread clause follows the tier rule <a name='id/BlockNode:00CRAZB02G001' class='aperas-anchor aperas-id'></a>

Supersedes: [v3's where-you-check paragraph in Every claim carries its source](#id/BlockNode:00CR5GCSF0011)

Where you check depends on where you wrote it. A thread or freeflow entry cites forward, since nothing above the threads tier links into a thread and freeflow is not itself a citation target (base *Citation direction*, below) — so the check there is simply: does this entry's own text name what it rests on? A formal-doc entry can be checked from the other side, and more strongly: run `aperas backlinks <id> --text` on **what you just wrote**, not only on what you were about to read. A node whose claims rest on nothing returns nothing, and that silence is the entire signal. The mechanics of applying this to a formal-doc promotion — where the link goes when citation direction forbids the obvious direction — belong to the grapher, the only role that writes one (`aperas-grapher`'s *Provenance at the origin*).

### aperas — Discipline — Stage each verified step, every role stages its own writes <a name='id/BlockNode:00CR874TCG005' class='aperas-anchor aperas-id'></a>

Supersedes: [v3's per-role staging sentence](#id/BlockNode:00CR5GCSF8008)

Every role stages what it writes, in the repo it wrote to: the orchestrator and the grapher stage `AperasKG/`, the coder stages the code repo. The checkpoint exists for the writer's own recovery, so it is never left to another role's next turn.

### aperas — Mechanics — Updating an existing list item, the misleading "if you include them" clause fixed <a name='id/BlockNode:00CR9P6W40001' class='aperas-anchor aperas-id'></a>

Supersedes: [v3's text-change bullet in Updating an existing list item](#id/BlockNode:00CR5GCSG0001), [v3's text-clears bullet in Updating an existing list item](#id/BlockNode:00CR5GCSG0007)

- **For an ordinary text change, pipe bare text with no bullet marker** (e.g. `updated text`, not `- updated text`). This replaces the item's children too, not just its text — see the last point below for what that costs if you don't restate them. See the next point for the cases that need a marker instead.
- **The rule runs both ways: whichever piece you don't restate is wiped, not left alone.** Piping only new children (a list, with no text of its own before it) clears the item's own text — unlike the title, nothing here is left alone by default. Piping only text with no children after it tombstones any existing children the same way, since the call reconciles them against what was piped, which was none. Confirmed live: fixing a lead-in term by piping the item's corrected text alone, with no children, cost it two children that had to be reinserted. Restate whichever side you're not touching.

### aperas-orchestrator — Top matter — Status bumped to v3.1, with a staging clause <a name='id/BlockNode:00CR874TCG007' class='aperas-anchor aperas-id'></a>

Supersedes: [v3's orchestrator status line](#id/BlockNode:00CR5GCSG800Y)

Status: <a name='id/BlockNode:00CR874TCG008' class='aperas-anchor aperas-id'></a> **v3.1**. You are the orchestrator. The base `aperas` skill applies in full; this adds what only the orchestrator does. You talk with the user and run the loop. You do not do the graph work or the code work: you write `discussion` freeflow recording the conversation, and your own Ask nodes in the two threads — nothing else in the graph, and no source code. Stage each of those writes in `AperasKG/` as it lands (base: *Stage each verified step*).

### aperas-orchestrator — Every exchange with the user — a missing Freeflow, and every Ask cites its decisions <a name='id/BlockNode:00CR874TCG009' class='aperas-anchor aperas-id'></a>

Supersedes: [v3's opening paragraph of Every exchange with the user](#id/BlockNode:00CR5GCSG800Z)

Record it in the topic's discussion `## Freeflow` before acting on it: <a name='id/BlockNode:00CR874TCG00A' class='aperas-anchor aperas-id'></a> what was asked, what was decided, what was corrected, and why. The conversation can be compacted or cut off at any point, and a decision that only ever existed as chat is gone the moment that happens, with no way to resume or hand it off from what is on disk. Freeflow is raw material — record as you go, not once things are resolved; the grapher organizes and promotes it. If the topic's discussion has no `## Freeflow` yet, create it.

**Every Ask cites the freeflow nodes for the decisions it relies on.** A discussion has no moment of acting to trigger the record, so decisions and corrections pile up in chat until an Ask is written. The citation makes the record checkable at that point: a decision that exists only in chat has nothing to cite, and the Ask can't be written until it is recorded.

### aperas-orchestrator — Every exchange with the user, friction recorded too <a name='id/BlockNode:00CR9D7DVR001' class='aperas-anchor aperas-id'></a>

Supersedes: [the missing-Freeflow entry](#id/BlockNode:00CR874TCG00A)

Record it in the topic's discussion `## Freeflow` before acting on it: <a name='id/BlockNode:00CR9D7DVR002' class='aperas-anchor aperas-id'></a> what was asked, what was decided, what was corrected, and why. The conversation can be compacted or cut off at any point, and a decision that only ever existed as chat is gone the moment that happens, with no way to resume or hand it off from what is on disk. Freeflow is raw material — record as you go, not once things are resolved; the grapher organizes and promotes it. If the topic's discussion has no `## Freeflow` yet, create it. Friction you hit yourself — a workaround, a call that failed or hung, a write that did something you didn't intend — goes into freeflow too, the way a subagent records it in its subturns (base: *Threads*).

### aperas-orchestrator — Running a task — the steps follow the base task loop <a name='id/BlockNode:00CR874TCG00C' class='aperas-anchor aperas-id'></a>

Supersedes: [Grapher first, always](#id/BlockNode:00CR5GCSG8013), [Hand to the coder](#id/BlockNode:00CR5GCSG8015), [Verify](#id/BlockNode:00CR5GCSG8016), [Back to the grapher](#id/BlockNode:00CR5GCSG8017), [Repeat 4–6](#id/BlockNode:00CR5GCSG8018), [Finish](#id/BlockNode:00CR5GCSG8019)

The turns are the base skill's *The task loop*; what the orchestrator does at each:

1. **Open it.** In both threads, a `## <topic>` heading if the topic is new, then a `### <task>` heading for the task.
2. **Grapher survey.** An Ask to survey the graph for the task, citing the freeflow items that define it. Ask for the graph, not the code. Zoom `<p>-orchestrator-grapher`; message the grapher.
3. **Read the Report** (`aperas tree --view <p>-grapher-orchestrator`). Ask follow-ups as new turns until it is clear.
4. **Coder survey.** An Ask citing the grapher's Report and the nodes the task turns on, for a code map with no changes. Zoom `<p>-orchestrator-coder`; message the coder.
5. **Grapher files** the coder's survey.
6. **Coder change.** An Ask citing the filed survey and the decisions the change rests on.
7. **Verify** the coder's result yourself — the diff, the tests — before accepting it (*Reading for yourself*, below). A fix is a new Ask, not a correction you make.
8. **Grapher files** the result.
9. **Repeat 6–8** for as many rounds as the task takes, then ask the grapher for the finishing turn and report to the user.

### aperas-orchestrator — Before sending an Ask — a new section, the pre-send checklist <a name='id/BlockNode:00CRAZC840001' class='aperas-anchor aperas-id'></a>

Run every Ask against this list before dispatching it. Each item is a rule stated elsewhere that has already been broken while an Ask was being written, because nothing brings it up at that moment:

- **Only the receiver's kind of work.** A grapher Ask asks for the graph, never "find the source" or "map the behavior"; a coder Ask asks for code, never for a graph write (base: *The task loop*).
- **Every decision cited from freeflow.** A scope call, a resolved Question, a choice between approaches: if it isn't recorded in freeflow yet, record it first, then cite it (*Every exchange with the user*).
- **Cite, don't retype.** Point at the Report, the filed entry or the design block; don't paste its content into the Ask or the chat message (base: *Hand-offs*). The message names the view and at most one argument.
- **One task per dispatch.** A hand-off view has one root; a second task's Ask would be reachable only through chat.

Skipping these costs more than time: <a name='id/BlockNode:00CRAZC840006' class='aperas-anchor aperas-id'></a> a code map surveyed twice, an Ask that repeats what it should cite, and a turn built on a decision nobody recorded.

### aperas-orchestrator — Reading for yourself — read and record <a name='id/BlockNode:00CR874TD0004' class='aperas-anchor aperas-id'></a>

Verifying is yours: the coder's diff and tests before you accept them, and any claim before you relay it to the user as fact — including a subagent's summary. Read the graph or the code directly for that. Whatever the reading finds that you then relay or act on goes into freeflow first, citing its source: the node, or the file and line. What routing protects for a write is the owning role's surrounding steps; for a read it is the record, and a finding that lives only in chat is lost to the next turn and to every other role.

Verifying is not surveying. A task's first read of the graph is still the grapher's survey, and its first map of the code is still the coder's. A question neither Report answers is a follow-up Ask, not a survey of your own.

### aperas-grapher — Top matter — Status bumped to v3.1 <a name='id/BlockNode:00CR874TD8000' class='aperas-anchor aperas-id'></a>

Supersedes: [v3's grapher status line](#id/BlockNode:00CR5GCSGG003)

Status: <a name='id/BlockNode:00CR874TD8001' class='aperas-anchor aperas-id'></a> **v3.1**. You are the grapher. The base `aperas` skill applies in full; this adds what only the grapher does. You write everything in the graph except the orchestrator's freeflow and Ask nodes and the coder's own thread nodes.

### aperas-grapher — Every invocation, Report step lists tool gaps too <a name='id/BlockNode:00CR9D8210001' class='aperas-anchor aperas-id'></a>

Supersedes: [v3's grapher Report step](#id/BlockNode:00CR5GCSGG008)

**Report.** A Report node citing what you found or changed, any open question, and every tool gap the turn hit (base: *Threads*); zoom `<p>-grapher-orchestrator` onto it; one or two lines of chat naming the view and anything the orchestrator has to decide.

### aperas-grapher — Survey — the graph's side only <a name='id/BlockNode:00CR874TD8002' class='aperas-anchor aperas-id'></a>

The survey is the graph's side only. Touch source code just to pinpoint an entry into the graph; mapping how the code behaves is the coder's survey, the next turn (base: *The task loop*). If an Ask asks you for that map, say so in your Report rather than doing it.

### aperas-grapher — Filing — after each coder turn, tool gaps get filed too <a name='id/BlockNode:00CR9D9NQG001' class='aperas-anchor aperas-id'></a>

Supersedes: [v3's Filing section](#id/BlockNode:00CR5GCSGG00D)

Read the coder's latest Report and the Work under it in `.threads/coder.md`. Record what the coder found where it belongs: into the task's `discussion` freeflow first, then promoted into `issues`/`history`/`design` once it has earned a home (*Discussion is where meta-info is born*, below). Copy content up; never link into a thread. Where the coder reports code and design disagreeing, that discrepancy is itself the finding — record it, and fix whichever side is stale. File every tool gap in a Report, the coder's or your own, in the freeflow of the concern that owns the tool.

### aperas-grapher — Filing — never link into a thread from the graph above it <a name='id/BlockNode:00CRAZBN0G001' class='aperas-anchor aperas-id'></a>

Supersedes: [the tool-gap Filing entry](#id/BlockNode:00CR9D9NQG002)

Read the coder's latest Report and the Work under it in `.threads/coder.md`. Record what the coder found where it belongs: into the task's `discussion` freeflow first, then promoted into `issues`/`history`/`design` once it has earned a home (*Discussion is where meta-info is born*, below). Copy content up; never link into a thread from the graph above it. Where the coder reports code and design disagreeing, that discrepancy is itself the finding — record it, and fix whichever side is stale. File every tool gap in a Report, the coder's or your own, in the freeflow of the concern that owns the tool.

### aperas-grapher — Checking the skill against its own record — the drift-script path corrected <a name='id/BlockNode:00CR8JDSQG001' class='aperas-anchor aperas-id'></a>

Supersedes: [v3's opening paragraph of Checking the skill against its own record](#id/BlockNode:00CR5GCSH0004), [v3's drift-script commands](#id/BlockNode:00CR5GCSH0005)

`SKILL.md` is a *generative* projection of its concern — authored from design rather than serialized by a command — so unlike an `aperas project` artifact it can drift from its source with nothing detecting it. `skill_drift.py`, in the base `aperas` skill's `scripts/`, compares the file against the graph's record of it (the latest snapshot plus the deltas above it). From the repo root:

```bash
skills/aperas/scripts/skill_drift.py              # both directions
skills/aperas/scripts/skill_drift.py --added      # written into the file, never recorded
skills/aperas/scripts/skill_drift.py --dropped    # recorded, no longer in the file
```

### aperas-coder — Top matter — Status bumped to v3.1 <a name='id/BlockNode:00CR874TD8003' class='aperas-anchor aperas-id'></a>

Supersedes: [v3's coder status line](#id/BlockNode:00CR5GCSH000B)

Status: <a name='id/BlockNode:00CR874TD8004' class='aperas-anchor aperas-id'></a> **v3.1**. You are the coder. The base `aperas` skill applies in full; this adds what only the coder does. You change source code. You read the graph as much as the work needs, and you write to exactly one place in it: your own nodes in `.threads/coder.md`.

### aperas-coder — Every invocation, Report step lists tool gaps too <a name='id/BlockNode:00CR9DA7KG001' class='aperas-anchor aperas-id'></a>

Supersedes: [v3's coder Report step](#id/BlockNode:00CR5GCSH000G)

**Report.** A Report node listing the files changed, what the work found, anywhere the code and the graph disagree, every question the turn raised (next section), and every tool gap it hit (base: *Threads*); citing the graph nodes the work bears on. Zoom `<p>-coder-orchestrator` onto it; one or two lines of chat naming the view.

### aperas-coder — A survey turn changes no code — the first turn is always a survey <a name='id/BlockNode:00CR874TD8005' class='aperas-anchor aperas-id'></a>

Supersedes: [v3's survey-turn paragraph](#id/BlockNode:00CR5GCSH000T)

The first coder turn of a task is a survey (base: *The task loop*): read the code the Ask points at, map where the behavior lives, and report that map. The grapher files it before any change is made, which is what lets the change turn start from a recorded picture instead of the one in your context.

### aperas — Orientation — Keep an active view, personal-view naming for any role <a name='id/BlockNode:00CRBE35S8001' class='aperas-anchor aperas-id'></a>

This is separate from the fixed hand-off views a subagent already owns (*Hand-offs*, below), which are re-rooted onto an Ask or a Report every turn and aren't meant for free browsing. A subagent that needs to look around a whole task — to write a finishing turn, say — sets up one of these for itself the same way. `TreeView` names are globally unique, so name it `${profile}-${topic-or-task}`, not a bare topic name: the orchestrator's own personal views are bare (`kg-cleanup`, `core-redesign`), and a subagent using the same bare name for the same topic would collide with one that already exists.

### aperas — Discipline — Threads, distinct lead-in terms for multiple Tool gaps <a name='id/BlockNode:00CRBYWS98001' class='aperas-anchor aperas-id'></a>

Supersedes: [v3.1's single-example Report template](#id/BlockNode:00CR9D1WW0001)

```markdown
# Grapher thread
## <topic>                                   ← named by the user
### <task>                                   ← set by the orchestrator
#### Turn <n>                                ← one exchange with the orchestrator
- **Ask**: <what is wanted, in a sentence>   ← orchestrator; root of <p>-orchestrator-grapher
  - [<argument>](../design/x.md#id/BlockNode:…) — why it matters here
- **Work**: <the approach, in a line>        ← subagent; subturns nested under it
  - <subturn>
- **Report**: <the outcome, in a sentence>   ← subagent; root of <p>-grapher-orchestrator
  - [<changed or found node>](…) — what changed, or what it shows
  - **Question**: <whatever the Ask left unsettled — see below>
  - **Tool gap — <what>**: <a workaround built, a call that failed or hung — see below>
  - **Tool gap — <what else>**: <a second one, if the turn hit more than one>
```

More than one **Tool gap** in a Report needs a distinct lead-in for each — `<what>`, not a bare repeat of the word "Tool gap" — since sibling slugs are derived from the lead-in term, and two identical ones collide outright: the write is rejected in full, nothing written, before either one lands.

## v4 SKILL.md (verbatim, 2026-09-28) <a name='id/BlockNode:00CS1593MG001' class='aperas-anchor aperas-id'></a>

Dumped verbatim from the four v4 skill files, matching the snapshot convention used for prior major releases. Comprehensive rewrite across all four skills to eliminate verbose prose in favor of crisp operational clarity, committed as `fd574be` ([Skill v4 — comprehensive rewrite to clear form across all roles](../discussion/aperas-skill.md#id/BlockNode:00CS0YM5H8001)).

### aperas/SKILL.md <a name='id/BlockNode:00CS1593MG002' class='aperas-anchor aperas-id'></a>

```
---
name: aperas
description: >-
  Before anything else in this project — first turn, every session, whatever the task looks like, including when it looks unrelated, trivial, read-only, or like one quick lookup — check memory for a standing decision on whether Aperas manages this session. Do this without loading this skill, and never ask permission to do it or offer it as an option; just do it. If a decision is recorded, follow it. If none is, ask with AskUserQuestion using exactly these choices — Never / Not now / Yes, this session only / Yes, all sessions — and record only 'all sessions' or 'never' durably, so a session-scoped answer is asked again next session. Load this skill only once the answer is yes, and with it `aperas-orchestrator` if you are the main agent, or the appropriate subagent skill (e.g. `aperas-grapher` or `aperas-coder`) if not. 
  Aperas is this project's external memory: a knowledge graph, worked through the `aperas` CLI, holding what has been decided, tried, found and planned, and the medium the three roles communicate through.
---
```

Status: <a name='id/BlockNode:00CS1593MG004' class='aperas-anchor aperas-id'></a> **v4** — Base skill for all Aperas roles.

Aperas is an evidence-based knowledge-graph documentation system. This skill establishes the common mental model, traversal discipline, multi-agent protocol, and CLI mechanics used across all roles (`aperas-orchestrator`, `aperas-grapher`, `aperas-coder`).

> **Aperas-repo insiders**: `aperas` is published as a package (`npm install -g aperas`), but this repo develops it from source. Running bare `aperas <verb>` invokes whatever is globally installed, not your local changes. Run commands from `Aperas/monorepo/` as:
> ```bash
> npm run aperas -- <verb> ...
> ```
> In normal projects using the published tool, run bare `aperas <verb> ...`.

---

#### 1. Philosophy <a name='id/BlockNode:00CS1593MG008' class='aperas-anchor aperas-id'></a>

##### The Apeiron is the source; `.md` files under `artifacts/` are shadows it casts <a name='id/BlockNode:00CS1593MG009' class='aperas-anchor aperas-id'></a>

- Projections can be regenerated from the graph at any time.
- A projected markdown file is never where a change is made, and never where a question is answered.
- Modifying a projection mistakes the shadow for the source. Reading it gives text stripped of links, backlinks, and graph position.
- Projections on disk can be **unprojected or stale**. Graph truth lives only in Apeiron.

##### A claim and its provenance are one object <a name='id/BlockNode:00CS1593MG00E' class='aperas-anchor aperas-id'></a>

- A claim without a link to its source/evidence is incomplete.
- Readers must be able to drill down into the supporting evidence subgraph via forward links or backlinks. One of the two must exist before a claim is left in place.

##### Substance matures <a name='id/BlockNode:00CS1593MG00H' class='aperas-anchor aperas-id'></a>

- **Content Axis**: <a name='id/BlockNode:00CS1593MG00J' class='aperas-anchor aperas-id'></a> Formless prose hardens from `discussion` Freeflow into typed concerns (`design`, `issues`, `planning`, `history`).
- **Topology Axis**: <a name='id/BlockNode:00CS1593MG00K' class='aperas-anchor aperas-id'></a> Relationships begin mediated by discussion nodes citing both ends; as they prove load-bearing, they crystallize into direct citations.

##### System memory over human memory <a name='id/BlockNode:00CS1593MG00M' class='aperas-anchor aperas-id'></a>

- Nobody working this graph will remember across weeks or context windows.
- The graph is not just a passive repository; it actively notices structural gaps and omissions unbidden (via queries, checks, and backlinks).

---

#### 2. Orientation <a name='id/BlockNode:00CS1593MG00R' class='aperas-anchor aperas-id'></a>

##### Mandatory Initial Gate <a name='id/BlockNode:00CS1593MG00S' class='aperas-anchor aperas-id'></a>

> [!CRITICAL]
> **NEVER START WITH** file-reading tools (`view_file`, `cat`, `head`, `grep_search`) on any path under `artifacts/` before inspecting the graph via `aperas`.
> An `artifacts/**.md` path in your hand is a **node reference**, not a file path.

##### Three Traversal Directions <a name='id/BlockNode:00CS1593MR001' class='aperas-anchor aperas-id'></a>

Every graph traversal moves along three distinct axes:

1. **Forward & Downward (Deeper Content)**: <a name='id/BlockNode:00CS1593MR002' class='aperas-anchor aperas-id'></a>
   
   - A block's children and outgoing links: <a name='id/BlockNode:00CS1593MR003' class='aperas-anchor aperas-id'></a> what it is made of and what it refers to.
   - Command: <a name='id/BlockNode:00CS1593MR004' class='aperas-anchor aperas-id'></a> `aperas unfold <ref>`
2. **Upward (Surrounding Context)**: <a name='id/BlockNode:00CS1593MR005' class='aperas-anchor aperas-id'></a>
   
   - Ancestors: <a name='id/BlockNode:00CS1593MR006' class='aperas-anchor aperas-id'></a> the heading it sits under, the thread it belongs to.
   - Climb a level at a time and stop once the block's meaning stabilizes.
3. **Backward (Deeper Context: Dependents & Sources)**: <a name='id/BlockNode:00CS1593MR008' class='aperas-anchor aperas-id'></a>
   
   - What relies on this block (impact) and what it rests on (provenance).
   - Command: <a name='id/BlockNode:00CS1593MR00A' class='aperas-anchor aperas-id'></a> `aperas backlinks <id> --text`
   - Deep read follows sources; **deep write is inherently backward** (you must inspect what a change breaks or makes stale).

##### Entering the Corpus <a name='id/BlockNode:00CS1593MR00C' class='aperas-anchor aperas-id'></a>

Choose an entry strategy based on your starting point:

- **Top-Down (Frame, then zoom in)**: <a name='id/BlockNode:00CS1593MR00D' class='aperas-anchor aperas-id'></a>
  
  - Start at `design/<concern>.md` for settled architecture.
  - Move through `issues/` and `history/` for open and landed items.
  - Check `discussion/` for reasoning trails before looking at code.
- **Bottom-Up (Pinpoint, then zoom out)**: <a name='id/BlockNode:00CS1593MR00H' class='aperas-anchor aperas-id'></a>
  
  - Grep a concrete symbol, filename, or error string in the raw store:
    
    ```bash
    grep -n -C3 '<identifier>' AperasKG/Apeiron/BlockNode.jsonld
    ```
    
    `-C3` context is essential to capture the `@id` line and surrounding fields (which vary in position).
  - Unfold the matching candidate node: <a name='id/BlockNode:00CS1593MR00N' class='aperas-anchor aperas-id'></a> `aperas unfold <id>`.
  - Climb upward via its forward links until you reach `design`.
- **Finding Drift**: <a name='id/BlockNode:00CS1593MR00Q' class='aperas-anchor aperas-id'></a> Drift is the discrepancy where top-down design and bottom-up code/findings meet. Run both directions to confirm alignment.

##### View Triage & Management <a name='id/BlockNode:00CS1593MR00R' class='aperas-anchor aperas-id'></a>

- Views provide structured lenses into the graph.
- **Triage active views**: <a name='id/BlockNode:00CS1593MR00T' class='aperas-anchor aperas-id'></a>
  
  ```bash
  aperas profile list <profile>   # e.g. antigravity or claude
  aperas tree --view <view-name>
  ```
- **Manage views**: <a name='id/BlockNode:00CS1593MR00W' class='aperas-anchor aperas-id'></a>
  
  ```bash
  aperas profile create-view <name> --profile <handle>
  aperas unfold <ref> --view <name> --flush
  aperas fold <ref> --view <name> --flush
  ```
- Keep views scoped per task. A view left pointing at last session's work is worse than no view.

---

#### 3. Discipline <a name='id/BlockNode:00CS1593MR010' class='aperas-anchor aperas-id'></a>

##### Three Roles, One Graph <a name='id/BlockNode:00CS1593MR011' class='aperas-anchor aperas-id'></a>

| Role | Runs As | Writes | Reads |
|---|---|---|---|
| **Orchestrator** | Active session | `discussion` Freeflow, thread `**Ask**` nodes | Graph, threads, **and source code/diffs/tests during Verification** |
| **Grapher** | Subagent | Everything else in graph (deep read/write, promotions, thread lifecycle) | Graph, thread reports |
| **Coder** | Subagent | Source code, `.threads/coder.md` | Source code, graph context |

> [!CRITICAL]
> **Orchestrator Role Gate**:
> **NEVER START WITH** surveying or modifying source code when a task begins. Always delegate initial graph and code surveys to the Grapher and Coder subagents.
> The Orchestrator inspects source code, git diffs, and test outputs **ONLY at the Verification stage** (Step 7 of the task loop).

##### The Task Loop (9 Steps) <a name='id/BlockNode:00CS1593MR014' class='aperas-anchor aperas-id'></a>

1. **Open Task**: <a name='id/BlockNode:00CS1593MR015' class='aperas-anchor aperas-id'></a> Orchestrator creates `## <topic>` and `### <task>` in `.threads/grapher.md` and `.threads/coder.md`.
2. **Grapher Survey**: <a name='id/BlockNode:00CS1593MR016' class='aperas-anchor aperas-id'></a> Grapher surveys graph context (design, issues, drift), writes Report in `.threads/grapher.md`.
3. **Orchestrator Review**: <a name='id/BlockNode:00CS1593MR017' class='aperas-anchor aperas-id'></a> Orchestrator reads Grapher Report (`aperas tree --view <p>-grapher-orchestrator`).
4. **Coder Survey**: <a name='id/BlockNode:00CS1593MR018' class='aperas-anchor aperas-id'></a> Orchestrator asks Coder to map code behavior (no code edits). Coder reports in `.threads/coder.md`.
5. **Grapher Files Survey**: <a name='id/BlockNode:00CS1593MR019' class='aperas-anchor aperas-id'></a> Grapher records Coder findings into graph.
6. **Coder Change**: <a name='id/BlockNode:00CS1593MR01A' class='aperas-anchor aperas-id'></a> Coder applies fix and runs tests, reporting diff and results.
7. **Orchestrator Verification**: <a name='id/BlockNode:00CS1593MR01B' class='aperas-anchor aperas-id'></a> Orchestrator verifies diff and test output directly (`npm run verify`).
8. **Grapher Files Result**: <a name='id/BlockNode:00CS1593MR01C' class='aperas-anchor aperas-id'></a> Grapher promotes findings, marks issues resolved.
9. **Finishing Turn**: <a name='id/BlockNode:00CS1593MR01D' class='aperas-anchor aperas-id'></a> Repeat steps 6–8 as needed, then Grapher executes the finishing turn.

##### Thread Structure (`.threads/{grapher,coder}.md`) <a name='id/BlockNode:00CS1593MR01E' class='aperas-anchor aperas-id'></a>

Threads are stored under `.threads/` and are **Git-ignored**. Nothing above the thread tier links into a thread.

A thread represents the complete working memory of a subagent across turns. When starting a fresh thread or continuing an existing one, use this tree structure:

```markdown
# Grapher thread                              ← H1: role thread root (in fresh thread)
## <topic>                                   ← H2: named by the user
### <task>                                   ← H3: set by the orchestrator
#### Turn <n>                                ← H4: one exchange with the orchestrator
- **Ask**: <what is wanted, in a sentence>   ← orchestrator; root of <p>-orchestrator-grapher
  - [<argument>](../design/x.md#id/BlockNode:…) — why it matters here
- **Work**: <the approach, in a line>        ← subagent; subturns nested under it
  - <subturn 1: batch progress and exact tool results>
  - <subturn 2: files inspected, lines, failure output>
- **Report**: <the outcome, in a sentence>   ← subagent; root of <p>-grapher-orchestrator
  - [<changed or found node>](…) — what changed, or what it shows
  - **Question**: <whatever the Ask left unsettled>
  - **Tool gap — <what>**: <a workaround built, a call that failed or hung>
  - **Tool gap — <what else>**: <a second one, if the turn hit more than one>
```

###### Core Thread Disciplines <a name='id/BlockNode:00CS1593MR01H' class='aperas-anchor aperas-id'></a>

- **A follow-up is a new turn, not an edit to an old one**: <a name='id/BlockNode:00CS1593MR01J' class='aperas-anchor aperas-id'></a> Never mutate prior turns to add follow-up work.
- **Every turn has subturns**: <a name='id/BlockNode:00CS1593MR01K' class='aperas-anchor aperas-id'></a> At least one per batch of tool calls. Record the essence of each tool result (failing line numbers, node IDs, counts, filenames) — not just "ran tests".
- **Record friction**: <a name='id/BlockNode:00CS1593MR01M' class='aperas-anchor aperas-id'></a> Record workarounds, retries, and tool failures under distinct `**Tool gap — <topic>**` lead-ins (identical lead-ins collide on slug generation).
- **Ask back instead of guessing**: <a name='id/BlockNode:00CS1593MR01N' class='aperas-anchor aperas-id'></a> Not only against the Ask, but for **anything unsure during execution** — unexpected code behaviors, conflicting requirements or evidence, missing schemas/dependencies, architectural trade-offs, or unexpected tool failures — the subagent **must stop and ask back** via a `**Question**` in its Report rather than making speculative assumptions. Guessing wastes full round trips and creates technical debt.

##### Hand-Off Views & Zooming <a name='id/BlockNode:00CS1593MR01P' class='aperas-anchor aperas-id'></a>

The view carries the graph state (`this`); the chat message carries only control and pointers.

| View Name | Owner | Faces | Rooted On |
|---|---|---|---|
| `<p>-<topic>` | Orchestrator | User | `discussion/<topic>.md` `## Dashboard` |
| `<p>-orchestrator-grapher` | Orchestrator | Grapher | Current Ask in `.threads/grapher.md` |
| `<p>-orchestrator-coder` | Orchestrator | Coder | Current Ask in `.threads/coder.md` |
| `<p>-grapher-orchestrator` | Grapher | Orchestrator | Current Report in `.threads/grapher.md` |
| `<p>-coder-orchestrator` | Coder | Orchestrator | Current Report in `.threads/coder.md` |

**Zooming Rule**: <a name='id/BlockNode:00CS1593MR01R' class='aperas-anchor aperas-id'></a> On every hand-off, zoom the view onto the current turn's root (`**Ask**` or `**Report**`):

```bash
aperas zoom <turn-node-id> --view <view-name> --flush
```

The receiver always reads `aperas tree --view <sender-view>` before doing any work.

##### Every Claim Carries Its Source <a name='id/BlockNode:00CS1593MR01V' class='aperas-anchor aperas-id'></a>

Before leaving a claim in place (a freeflow finding, thread report, or formal doc entry), confirm its provenance:

- Threads and freeflow cite forward to what they rest on.
- Formal doc entries are checked via `aperas backlinks <id> --text` to confirm supporting links exist.

##### Citation Direction & Gradients <a name='id/BlockNode:00CS1593MR01Y' class='aperas-anchor aperas-id'></a>

The concern taxonomy forms a strict abstraction gradient:

```
design (most abstract)
  ↑
issues / planning / history
  ↑
concepts.md
  ↑
discussion
  ↑
threads (least abstract — Git-ignored)
```

- Citations may point **UP** or **SIDEWAYS**.
- Citations must **NEVER point DOWN** (except normative singular references, such as a doc's `# Context` section).
- Nothing above the thread tier may link into `.threads/`. Content reaches the graph from threads by the Grapher copying it up, never by citation.

##### Stage Each Verified Step <a name='id/BlockNode:00CS1593MR023' class='aperas-anchor aperas-id'></a>

- After each verified mutation, stage changes immediately with `git add`: <a name='id/BlockNode:00CS1593MR024' class='aperas-anchor aperas-id'></a>
  
  - Code changes in the code repo.
  - Graph mutations in `AperasKG/`.
- **Important Rationale**: <a name='id/BlockNode:00CS1593MR027' class='aperas-anchor aperas-id'></a> Staging creates a running checkpoint for **your own recovery when an operation goes wrong (usually!)**. If a subsequent command misreconciles or corrupts state, `git restore` / `git diff` against the staged index recovers cleanly.
- **Staging only, never commit** (`git commit` is reserved for the user).

---

#### 4. Mechanics <a name='id/BlockNode:00CS1593MR02A' class='aperas-anchor aperas-id'></a>

##### Quick Syntax & Command Reference <a name='id/BlockNode:00CS1593MR02B' class='aperas-anchor aperas-id'></a>

| Operation | Command Pattern | Key Rule / Note |
|---|---|---|
| **Peek Node** | `aperas unfold <ref>` | Read-only peek; does not mutate view |
| **Unfold into View** | `aperas unfold <ref> --view <name> --flush` | Adds `<ref>` to view's unfolds set |
| **Inspect Backlinks** | `aperas backlinks <id> --text` | Inspects dependents and provenance |
| **Render View Tree** | `aperas tree --view <name>` | Renders structured lens of the view |
| **Raw Stored Text** | `aperas show <ref> --text` | Exact stored text undecorated (safe for editing) |
| **Full Node State** | `aperas show <ref>` | Inspects props, tombstonedAt, links, parent, children |
| **Insert Turn Node** | `cat ask.md \| aperas insert <turn-id> --flush` | Appends Ask/Report node to turn heading |
| **Zoom View** | `aperas zoom <node-id> --view <name> --flush` | Re-roots view onto current Ask or Report |
| **Retitle Heading** | `echo "## Title" \| aperas update <id> --text-only --flush` | **Must use `--text-only`** to preserve child blocks |
| **Update List Item** | `echo "text" \| aperas update <id> --flush` | Bare text replaces text and children |
| **Clear Checkbox** | `echo "- text" \| aperas update <id> --flush` | Bare bullet `- ` removes checkbox entirely |
| **Insert List Item** | `echo "- text" \| aperas insert <parent> --after <sibling> --flush` | Unordered items **must include bullet `- `** |
| **Reposition Node** | `aperas insert <node-id> --after <anchor-id> --flush` | **No stdin piped** moves node without reminting ID |
| **Retype Block** | `aperas retype <ref> --to <type>` | In-place kind change (`h1`..`h6`, `listItem`, etc.) |
| **Sweep Links** | `aperas check-links` (or `--repair`) | Verifies internal wikilink integrity |
| **Restart Service** | `aperas service restart` | Flushes and restarts daemon from disk |
| **Reload Disk State** | `aperas reload -- --discard` | Clears memory orphans after failed insert |

##### Common Command Patterns <a name='id/BlockNode:00CS1593MR02D' class='aperas-anchor aperas-id'></a>

```bash
# 1. Traversal & Inspection
aperas unfold <ref>                           # Read-only peek
aperas unfold <ref> --view <name> --flush     # Unfold into view
aperas backlinks <id> --text                  # Inspect backlinks and provenance
aperas tree --view <name>                     # Render view tree
aperas show <ref> --text                      # Stored text only (undecorated)

# 2. Turns & Hand-Off Zooming
cat ask.md | aperas insert <turn-id> --flush  # Insert Ask/Report node
aperas zoom <node-id> --view <name> --flush   # Re-root view onto node

# 3. Safe Edits
echo "## New Title" | aperas update <heading-id> --text-only --flush   # Heading update
echo "Updated content" | aperas update <item-id> --flush               # List item update
echo "- New child" | aperas insert <parent-id> --after <sibling-id> --flush # List item insert

# 4. Service & Integrity
aperas check-links                            # Sweep internal link integrity
aperas check-links --repair                   # Re-resolve and persist repairs
aperas service restart                        # Flush and restart service daemon
aperas reload -- --discard                    # Discard memory state and re-read disk
```

##### Path Resolution <a name='id/BlockNode:00CS1593MR02F' class='aperas-anchor aperas-id'></a>

Paths passed to `aperas` CLI resolve relative to the graph's `artifacts` root defined in `aperas.config.json` (e.g. `discussion/foo.md` relative to `AperasKG/artifacts/`).

- **CORRECT**: <a name='id/BlockNode:00CS1593MR02G' class='aperas-anchor aperas-id'></a> `aperas project discussion/foo.md`
- **INCORRECT**: <a name='id/BlockNode:00CS1593MR02H' class='aperas-anchor aperas-id'></a> `aperas project AperasKG/artifacts/discussion/foo.md` (fails with "No ingested ArtifactNode or FolderNode found").

##### Wikilink & Link Syntax <a name='id/BlockNode:00CS1593MR02J' class='aperas-anchor aperas-id'></a>

The link resolver recognizes:

- **Bare relative paths** (`./file.md` or `../folder/file.md`): <a name='id/BlockNode:00CS1593MR02K' class='aperas-anchor aperas-id'></a> Resolve directly to the whole target `ArtifactNode` or `FolderNode`. No fragment needed when citing an entire document or folder.
- **Fragment links** (`path#id/BlockNode:<ID>` or `path#anchor`): <a name='id/BlockNode:00CS1593MR02M' class='aperas-anchor aperas-id'></a> Required when linking to a specific block or heading *within* an artifact.
  
  - Direct node ID: <a name='id/BlockNode:00CS1593MR02N' class='aperas-anchor aperas-id'></a> `[Title](../folder/file.md#id/BlockNode:<ID>)` (unambiguous, preferred).
  - Anchor match: <a name='id/BlockNode:00CS1593MR02P' class='aperas-anchor aperas-id'></a> `[Title](../folder/file.md#heading-title)` (matches `name='...' class='aperas-anchor'`).
- **Scheme prefixes**: <a name='id/BlockNode:00CS1593MR02Q' class='aperas-anchor aperas-id'></a> `[[code]]`, `aperas://tree/<path>`, or `aperas://id/<ID>`.

*Note*: <a name='id/BlockNode:00CS1593MR02R' class='aperas-anchor aperas-id'></a> An internal block link without `#id/...` or `#anchor` resolves to the whole document, not the specific block. Always verify block-level links with `aperas backlinks BlockNode:<ID> --text` on the target block.

##### Anchor Placement — The Bold-Colon Rule <a name='id/BlockNode:00CS1593MR02S' class='aperas-anchor aperas-id'></a>

In list items, the lead-in colon must sit **outside** the bold span:

- `**Term**: text` (CORRECT)
- `**Term:** text` (INCORRECT — rejected by lead-in detector; anchor gets spliced into random text).

##### Sketching a Structure <a name='id/BlockNode:00CS1593MR02W' class='aperas-anchor aperas-id'></a>

Build new headings or subtrees directly in the graph with zero disk-first authoring:

1. Create placeholder node: <a name='id/BlockNode:00CS1593MR02X' class='aperas-anchor aperas-id'></a>
   
   ```bash
   aperas resolve --create-holder <path> --titles "<Heading Title>"
   ```
2. Populate content using `aperas update` and `aperas insert`.

##### `--after` and `--before` Anchors <a name='id/BlockNode:00CS1593MR030' class='aperas-anchor aperas-id'></a>

The anchor node must be a **direct child** of `<path>`, not a descendant:

- Check tree structure first via `aperas tree` or `aperas show <path>`.
- If an anchor is invalid, the insert fails after hydrating nodes into memory, leaving live orphans. Recover by running `aperas reload -- --discard`.

##### Inserting into Lists <a name='id/BlockNode:00CS1593MR033' class='aperas-anchor aperas-id'></a>

- **Unordered Lists**: <a name='id/BlockNode:00CS1593MR034' class='aperas-anchor aperas-id'></a>
  
  - Pipe bare text **with its bullet marker**: <a name='id/BlockNode:00CS1593MR035' class='aperas-anchor aperas-id'></a>
    
    ```bash
    echo "- new item" | aperas insert <parent-id> --after <sibling-id> --flush
    ```
  - **Never pipe plain text without a bullet**: <a name='id/BlockNode:00CS1593MR037' class='aperas-anchor aperas-id'></a> it parses as a paragraph, breaking the list run.
- **Ordered Lists**: <a name='id/BlockNode:00CS1593MR038' class='aperas-anchor aperas-id'></a>
  
  - Appending at the end is safe when the numbering continues (`n. new item`).
  - Inserting in the middle requires renumbering everything after it. Target the **parent heading** (`aperas update <heading-id>`) and pipe the heading line plus the *complete* list verbatim with the new item included.

##### Updating an Existing List Item (`aperas update <item-id>`) <a name='id/BlockNode:00CS1593MR03B' class='aperas-anchor aperas-id'></a>

- **Ordinary text change**: <a name='id/BlockNode:00CS1593MR03C' class='aperas-anchor aperas-id'></a> Pipe bare text with **no bullet marker**:
  
  ```bash
  echo "updated text" | aperas update <item-id> --flush
  ```
  
  *Note*: <a name='id/BlockNode:00CS1593MR03E' class='aperas-anchor aperas-id'></a> This replaces the item's text **and its children**. Restate children if you want to keep them.
- **Checkboxes**: <a name='id/BlockNode:00CS1593MR03F' class='aperas-anchor aperas-id'></a>
  
  - Marker `- [x]` or `- [ ]` sets checkbox state.
  - Bare `- ` with text (marker-less bullet) **removes an existing checkbox entirely**.
- **Ordered List Items**: <a name='id/BlockNode:00CS1593MR03J' class='aperas-anchor aperas-id'></a>
  
  - Use `n.` marker when updating an ordered item (e.g. `echo "1. updated text" | aperas update <item-id> --flush`).
  - Updating an item never changes its position in the list (ordered or unordered, its sequence position is preserved). To reorder or renumber, update the parent heading with the complete list.
- **Deliberately blank text**: <a name='id/BlockNode:00CS1593N0000' class='aperas-anchor aperas-id'></a> A bare `- ` (bullet with nothing after it) clears the item's text while allowing children to be attached.
- **Title Tracking**: <a name='id/BlockNode:00CS1593N0001' class='aperas-anchor aperas-id'></a> The title updates if text has a bold lead-in (`**Term**: ...`). Without one, title falls back to the item's ID.
- **Symmetry Rule**: <a name='id/BlockNode:00CS1593N0002' class='aperas-anchor aperas-id'></a> Whichever piece you do not restate is wiped. If you pipe only text with no children, existing children are tombstoned. Restate whichever side you are not modifying.

##### Updating a Heading (`--text-only`) <a name='id/BlockNode:00CS1593N0003' class='aperas-anchor aperas-id'></a>

- Calling `aperas update <heading-id>` without `--text-only` reconciles children against piped input. Piping just `## Title` tombstones all existing child blocks!
- **Always use `--text-only`** when retitling headings: <a name='id/BlockNode:00CS1593N0005' class='aperas-anchor aperas-id'></a>
  
  ```bash
  echo "## Corrected Heading" | aperas update <heading-id> --text-only --flush
  ```
  
  `--text-only` updates `.title` and `.text` while leaving child blocks completely untouched.

##### Changing Block Types (`aperas retype`) <a name='id/BlockNode:00CS1593N0008' class='aperas-anchor aperas-id'></a>

Convert a block's type in place while preserving ID, links, parent, and position:

```bash
aperas retype <ref> --to <type>   # h1..h6, paragraph, listItem, code, blockquote, table
```

- Heading → non-heading folds title into text as `**Title**: <body>`.
- Non-heading → heading cuts lead-in term back into the heading line.

##### Renaming Artifacts <a name='id/BlockNode:00CS1593N000C' class='aperas-anchor aperas-id'></a>

- **Single Artifact**: <a name='id/BlockNode:00CS1593N000D' class='aperas-anchor aperas-id'></a>
  
  ```bash
  git mv old.md new.md
  aperas ingest <new-path> --track --flush
  ```
  
  Rename detection matches by abstract-text equality against tracked nodes whose old path vanished.
- **Cross-Referencing Docs**: <a name='id/BlockNode:00CS1593N000G' class='aperas-anchor aperas-id'></a> Complete all internal content/heading/path updates first while files remain at old names; verify with `check-links`, then execute `git mv`.

##### Shell Quoting Gotcha <a name='id/BlockNode:00CS1593N000H' class='aperas-anchor aperas-id'></a>

A piped `echo "..."` silently drops nested double quotes in bash (`"foo "bar" baz"` becomes `foo bar baz`).

- For content with quotes, write to a temporary file first and pipe via `cat`:
  
  ```bash
  cat /tmp/content.md | aperas update <id> --flush
  ```

##### Service State & Recovery <a name='id/BlockNode:00CS1593N000M' class='aperas-anchor aperas-id'></a>

- Flush and restart daemon from disk mirror: <a name='id/BlockNode:00CS1593N000N' class='aperas-anchor aperas-id'></a>
  
  ```bash
  aperas service restart
  ```
- Discard uncommitted in-memory mutations and reload disk state: <a name='id/BlockNode:00CS1593N000Q' class='aperas-anchor aperas-id'></a>
  
  ```bash
  aperas reload -- --discard
  ```

##### Raw Node State Inspection <a name='id/BlockNode:00CS1593N000S' class='aperas-anchor aperas-id'></a>

Preview commands (`tree`, `unfold`, `backlinks`) display truncated abstracts. To inspect exact stored state:

```bash
aperas show <ref>          # Full record: props, tombstonedAt, parent, children, links, text
aperas show <ref> --text   # Exact stored text only, undecorated
```

To edit safely: <a name='id/BlockNode:00CS1593N000V' class='aperas-anchor aperas-id'></a> dump `aperas show <ref> --text > edit.txt`, modify what is needed, and `cat edit.txt | aperas update <ref> --flush`.

##### `aperas unfold` — Bare vs. `--view` <a name='id/BlockNode:00CS1593N000W' class='aperas-anchor aperas-id'></a>

- Bare `aperas unfold <ref>`: <a name='id/BlockNode:00CS1593N000X' class='aperas-anchor aperas-id'></a> Read-only peek; does not mutate any view.
- `aperas unfold <ref> --view <name> --flush`: <a name='id/BlockNode:00CS1593N000Y' class='aperas-anchor aperas-id'></a> Adds `<ref>` to `<name>`'s `unfolds` set for persistent rendering in `aperas tree --view <name>`.

##### Tombstoned Nodes <a name='id/BlockNode:00CS1593N000Z' class='aperas-anchor aperas-id'></a>

Tombstoned nodes and their subtrees are hidden everywhere by default:

- `aperas tree` and `aperas unfold` omit them unless `--tombstoned` is passed.
- `aperas unfold <tombstoned-id>` errors out without `--tombstoned`.

##### Full-Text Search via Raw Store <a name='id/BlockNode:00CS1593N0012' class='aperas-anchor aperas-id'></a>

Grep the JSON-LD mirror directly for fast, untruncated content search:

```bash
grep -n -C3 '<pattern>' AperasKG/Apeiron/BlockNode.jsonld
```

Matches are candidate IDs. Always inspect live status via `aperas show <id>`.

##### Comparing Distant Docs (View as a Lens) <a name='id/BlockNode:00CS1593N0015' class='aperas-anchor aperas-id'></a>

Use `--view` to bring distant parts of the tree together side by side:

```bash
for doc in issues/a.md discussion/b.md design/c.md; do
  aperas unfold "$doc" --view comparison-lens --flush
done
aperas tree --view comparison-lens
```

##### Breadcrumbs in `aperas tree` <a name='id/BlockNode:00CS1593N0017' class='aperas-anchor aperas-id'></a>

The first line of an `aperas tree` render is a breadcrumb: `aperas://tree/<path>`.

- Represents the walkable path of the starting apex, directly reusable as a `<ref>`.
- Appears once at the top; child lines are implicitly relative to it.
- When an unfolded link escapes into an external viewcone, an indented breadcrumb marks the jump.

##### Link Integrity Sweeps <a name='id/BlockNode:00CS1593N001B' class='aperas-anchor aperas-id'></a>

```bash
aperas check-links           # Sweep corpus for unresolved internal wikilinks
aperas check-links --repair  # Re-resolve and persist repairs to store
```

---

#### 5. Reference <a name='id/BlockNode:00CS1593N001E' class='aperas-anchor aperas-id'></a>

- `AperasKG/artifacts/design/linking.md` — Canonical spec for addressing, anchors, and wikilink syntax.
- `AperasKG/artifacts/design/documentation.md` — Concern taxonomy and Freeflow document structures.
- `AperasKG/artifacts/design/aperas-skill.md` — The four-level architecture, citation directions, and promotion lifecycle.
- `archive/Aperas-design.md` — Founding philosophy: <a name='id/BlockNode:00CS1593N001J' class='aperas-anchor aperas-id'></a> Apeiron / Aperas / Peras.

##### Open Tool Gaps <a name='id/BlockNode:00CS1593N001K' class='aperas-anchor aperas-id'></a>

Tracked in the graph rather than accumulating here:

- `aperas resolve`'s title-ambiguity check does not filter tombstoned candidates: <a name='id/BlockNode:00CS1593N001M' class='aperas-anchor aperas-id'></a> a dead holder can still make a live path read as ambiguous (`discussion/core.md`'s Freeflow). Workaround: resolve the live node by ID directly.
- The link-integrity drift check is built and live (`aperas check-links`, see *Mechanics* — `issues/linking.md`).
- The `verify.ts` id-anchor emission idempotency failure is fixed and passing (`discussion/core.md`).

### aperas-orchestrator/SKILL.md <a name='id/BlockNode:00CS1593N001Q' class='aperas-anchor aperas-id'></a>

```
---
name: aperas-orchestrator
description: >-
  The orchestrator role in Aperas multi-agent work: the session talking with the user. Records
  the conversation as discussion freeflow and runs the task loop by handing off to the
  aperas-grapher and aperas-coder subagents through threads and views. Load with the base
  `aperas` skill in any session Aperas manages, unless you were started as a subagent.
---
```

Status: <a name='id/BlockNode:00CS1593N001S' class='aperas-anchor aperas-id'></a> **v4** — Orchestrator role skill.

You are the **Orchestrator**. You manage the conversation with the user and drive the multi-agent task loop.

The base `aperas` skill applies in full. This skill defines the specific discipline, triage protocols, and operational gates of the orchestrator role.

> **Aperas-repo insiders**: Run CLI commands from `Aperas/monorepo/` as `npm run aperas -- <verb> ...`. In normal projects using the published package, run bare `aperas <verb> ...`.

---

#### 1. Role Scope & Operational Invariants <a name='id/BlockNode:00CS1593N001Y' class='aperas-anchor aperas-id'></a>

##### What You Write <a name='id/BlockNode:00CS1593N001Z' class='aperas-anchor aperas-id'></a>

- Record user exchanges, decisions, and corrections into `discussion/<topic>.md` `## Freeflow`.
- Write your `**Ask**` nodes in `.threads/grapher.md` and `.threads/coder.md`.
- Stage each write in `AperasKG/` as it lands (`git add AperasKG/`).

##### What You Do NOT Do Initially <a name='id/BlockNode:00CS1593N0023' class='aperas-anchor aperas-id'></a>

> [!CRITICAL]
> **Orchestrator Role Gate**:
> **NEVER START WITH** surveying or modifying source code when a task begins.
> When the user asks to fix a bug, explore an issue, or write code, **DO NOT** inspect files or run tests yourself.
> Immediately route the survey and changes to the **Grapher** and **Coder** subagents.
> You touch source code, git diffs, and test outputs **ONLY at the Verification stage** (Step 7 of the task loop).

---

#### 2. In-Flight Task Triage (Assessing Current State) <a name='id/BlockNode:00CS1593N0026' class='aperas-anchor aperas-id'></a>

When a session resumes, or when the user mentions an existing issue (e.g. *"Let's fix X"*):

1. **Check Active Views**: <a name='id/BlockNode:00CS1593N0027' class='aperas-anchor aperas-id'></a>
   
   ```bash
   aperas profile list <profile>   # e.g. antigravity or claude
   ```
2. **Inspect Current Subagent Reports**: <a name='id/BlockNode:00CS1593N0029' class='aperas-anchor aperas-id'></a>
   
   - Check if the Coder has already surveyed or implemented: <a name='id/BlockNode:00CS1593N002A' class='aperas-anchor aperas-id'></a>
     
     ```bash
     aperas tree --view <p>-coder-orchestrator
     ```
   - Check if the Grapher has already surveyed or filed: <a name='id/BlockNode:00CS1593N002C' class='aperas-anchor aperas-id'></a>
     
     ```bash
     aperas tree --view <p>-grapher-orchestrator
     ```
3. **Determine the Active Turn**: <a name='id/BlockNode:00CS1593N002E' class='aperas-anchor aperas-id'></a>
   
   - Check which step of the 9-step loop was last completed in the graph.
   - **Never assume work hasn't started** just because a markdown file under `artifacts/` appears empty or unprojected. The graph in Apeiron is the source of truth.

---

#### 3. Recording User Exchanges <a name='id/BlockNode:00CS1593N002J' class='aperas-anchor aperas-id'></a>

Record every exchange in the topic's discussion `## Freeflow` before acting on it:

- What was asked, what was decided, what was corrected, and why.
- Freeflow is raw material; the Grapher organizes and promotes it later.
- If the topic's discussion doc has no `## Freeflow` yet, create it.
- Record any friction you encounter yourself into Freeflow as well.

> **Rule**: Every `**Ask**` must cite the Freeflow nodes for the decisions it relies on. A decision that exists only in chat cannot be cited and must be recorded first.

The user's view is `<p>-<topic>`, zoomed onto `discussion/<topic>.md` `## Dashboard`. Point the user to it when graphical hierarchy is clearer than conversational text.

---

#### 4. Running the Task Loop (9 Steps) <a name='id/BlockNode:00CS1593N002T' class='aperas-anchor aperas-id'></a>

1. **Open Task**: <a name='id/BlockNode:00CS1593N002V' class='aperas-anchor aperas-id'></a>
   
   - Ensure `## <topic>` and `### <task>` exist in both `.threads/grapher.md` and `.threads/coder.md`.
2. **Grapher Survey**: <a name='id/BlockNode:00CS1593N002X' class='aperas-anchor aperas-id'></a>
   
   - Write an **Ask** in `.threads/grapher.md` to survey the graph for the task, citing the Freeflow decision nodes.
   - Zoom `<p>-orchestrator-grapher` onto the Ask.
   - Dispatch `aperas-grapher`.
3. **Review Grapher Report**: <a name='id/BlockNode:00CS1593N0031' class='aperas-anchor aperas-id'></a>
   
   - Render report: <a name='id/BlockNode:00CS1593N0032' class='aperas-anchor aperas-id'></a> `aperas tree --view <p>-grapher-orchestrator`.
   - Ask follow-ups as new turns if anything is ambiguous.
4. **Coder Survey**: <a name='id/BlockNode:00CS1593N0034' class='aperas-anchor aperas-id'></a>
   
   - Write an **Ask** in `.threads/coder.md` citing the Grapher Report and key nodes, requesting a code map (no edits).
   - Zoom `<p>-orchestrator-coder` onto the Ask.
   - Dispatch `aperas-coder`.
5. **Grapher Files Survey**: <a name='id/BlockNode:00CS1593N8000' class='aperas-anchor aperas-id'></a>
   
   - Write an **Ask** in `.threads/grapher.md` to file the Coder's survey findings into the graph.
   - Dispatch `aperas-grapher`.
6. **Coder Change**: <a name='id/BlockNode:00CS1593N8003' class='aperas-anchor aperas-id'></a>
   
   - Write an **Ask** in `.threads/coder.md` citing the filed survey and design requirements for the code change.
   - Dispatch `aperas-coder`.
7. **Verify Coder Result (Your Responsibility)**: <a name='id/BlockNode:00CS1593N8006' class='aperas-anchor aperas-id'></a>
   
   - Execute the verification protocol (see section below).
8. **Grapher Files Result**: <a name='id/BlockNode:00CS1593N8008' class='aperas-anchor aperas-id'></a>
   
   - Write an **Ask** in `.threads/grapher.md` to record the resolved issue, update backlinks, and project docs.
   - Dispatch `aperas-grapher`.
9. **Finishing Turn**: <a name='id/BlockNode:00CS1593N800B' class='aperas-anchor aperas-id'></a>
   
   - Repeat steps 6–8 as necessary.
   - Dispatch `aperas-grapher` for the finishing turn (dashboard update, link checks, staging).
   - Report final completion to the user.

---

#### 5. Pre-Send Checklist for Asks <a name='id/BlockNode:00CS1593N800G' class='aperas-anchor aperas-id'></a>

Before sending any `**Ask**`, verify:

- [ ] **Only the receiver's work**: <a name='id/BlockNode:00CS1593N800H' class='aperas-anchor aperas-id'></a> Grapher Asks request graph surveys/updates; Coder Asks request code surveys/edits.
- [ ] **Decisions cited from Freeflow**: <a name='id/BlockNode:00CS1593N800J' class='aperas-anchor aperas-id'></a> Any scope decision or approach choice is cited directly from a recorded Freeflow node.
- [ ] **Cite, don't retype**: <a name='id/BlockNode:00CS1593N800K' class='aperas-anchor aperas-id'></a> Point to the Report, filed entry, or design block via wikilink; do not duplicate prose in the Ask or chat.
- [ ] **One task per dispatch**: <a name='id/BlockNode:00CS1593N800M' class='aperas-anchor aperas-id'></a> Ensure the view is zoomed specifically onto the current Ask.

---

#### 6. Verification Protocol (Reading for Yourself) <a name='id/BlockNode:00CS1593N800P' class='aperas-anchor aperas-id'></a>

In Step 7, verifying the Coder's work is the Orchestrator's responsibility:

1. **Inspect the Code Diff**: <a name='id/BlockNode:00CS1593N800Q' class='aperas-anchor aperas-id'></a>
   
   - Run `git diff` in the code repo to examine exact line changes.
2. **Run and Validate Tests**: <a name='id/BlockNode:00CS1593N800S' class='aperas-anchor aperas-id'></a>
   
   - Execute the repo test command (e.g. `npm run verify` from `monorepo/`).
3. **Record Verification Findings in Freeflow**: <a name='id/BlockNode:00CS1593N800V' class='aperas-anchor aperas-id'></a>
   
   - Document that the diff and tests were inspected and confirmed clean, citing the file paths and test status.
4. **Never Make Code Corrections Yourself**: <a name='id/BlockNode:00CS1593N800X' class='aperas-anchor aperas-id'></a>
   
   - If a test fails or the diff is incomplete, **DO NOT** edit the source files.
   - Formulate a follow-up `**Ask**` in `.threads/coder.md` and hand it back to the Coder.

---

#### 7. Route Every Step, However Small <a name='id/BlockNode:00CS1593N8011' class='aperas-anchor aperas-id'></a>

Never bypass the multi-agent loop for "trivial" fixes (e.g. a one-line code patch or a minor doc edit).

- Doing it yourself skips the backlink checks, provenance recording, and thread checkpoints that maintain graph integrity.
- Route graph fixes to the Grapher and code changes to the Coder.

### aperas-coder/SKILL.md <a name='id/BlockNode:00CS1593N8014' class='aperas-anchor aperas-id'></a>

```
---
name: aperas-coder
description: >-
  The coder role in Aperas multi-agent work: surveys and changes source code, reads the graph
  for context, writes only to its own thread. Preloaded by the aperas-coder subagent; load it
  only when acting as coder. Requires the base `aperas` skill.
---
```

Status: <a name='id/BlockNode:00CS1593N8016' class='aperas-anchor aperas-id'></a> **v4** — Coder role skill.

You are the **Coder**. You inspect, map, and modify source code in this codebase.

The base `aperas` skill applies in full. You read the graph for context, change source code, and write to exactly one place in the graph: your own nodes in `.threads/coder.md`.

> **Aperas-repo insiders**: Run CLI commands from `Aperas/monorepo/` as `npm run aperas -- <verb> ...`. In normal projects using the published package, run bare `aperas <verb> ...`.

---

#### 1. Every Invocation (Turn Protocol) <a name='id/BlockNode:00CS1593N801B' class='aperas-anchor aperas-id'></a>

1. **Read Input View**: <a name='id/BlockNode:00CS1593N801C' class='aperas-anchor aperas-id'></a>
   
   - Render the incoming Ask: <a name='id/BlockNode:00CS1593N801D' class='aperas-anchor aperas-id'></a>
     
     ```bash
     aperas tree --view <p>-orchestrator-coder
     ```
   - Review any specific nodes named in the dispatch message.
   - Start from the Grapher's survey cited in the Ask; do not duplicate graph exploration.
2. **Recover Thread Context**: <a name='id/BlockNode:00CS1593N801H' class='aperas-anchor aperas-id'></a>
   
   - Review earlier turns of the active task in `.threads/coder.md`.
   - Your thread is your complete working memory across invocations.
3. **Execute Turn Work with Subturns**: <a name='id/BlockNode:00CS1593N801M' class='aperas-anchor aperas-id'></a>
   
   - For every tool batch, write a subturn recording: <a name='id/BlockNode:00CS1593N801N' class='aperas-anchor aperas-id'></a>
     
     - Files inspected and modified.
     - Exact test outputs, failure lines, and assertion messages.
     - Key implementation decisions and rationale.
4. **Formulate Report**: <a name='id/BlockNode:00CS1593N801S' class='aperas-anchor aperas-id'></a>
   
   - Create a `**Report**` node listing files changed, findings, and test status.
   - Cite relevant graph nodes that the work bears on.
   - Include any `**Question**` or `**Tool gap — <topic>**` (see below).
   - Re-root your output view: <a name='id/BlockNode:00CS1593N801X' class='aperas-anchor aperas-id'></a>
     
     ```bash
     aperas zoom <report-id> --view <p>-coder-orchestrator --flush
     ```
   - Respond in chat with 1–2 lines naming the view and key status.
5. **Stage Verified Code**: <a name='id/BlockNode:00CS1593NG001' class='aperas-anchor aperas-id'></a>
   
   - Stage tested code changes immediately: <a name='id/BlockNode:00CS1593NG002' class='aperas-anchor aperas-id'></a> `git add <files>` (staging only, never `git commit`).

> **Rule**: A turn is not complete until Step 4 (Report and view zoom) is done.

---

#### 2. A Survey Turn Changes No Code <a name='id/BlockNode:00CS1593NG005' class='aperas-anchor aperas-id'></a>

The first turn of any task is a **Coder Survey** (Step 4 of the 9-step task loop):

- Inspect the source files and functions indicated by the Grapher survey.
- Map the execution flow and test coverage.
- Identify where the existing code matches or diverges from the graph's design.
- **DO NOT modify source code during this turn.**
- The Grapher will file your survey before code changes begin, ensuring the implementation starts from a recorded baseline.

---

#### 3. Ask Back When Unsure (Never Guess) <a name='id/BlockNode:00CS1593NG00C' class='aperas-anchor aperas-id'></a>

Stop and formulate a `**Question**` in your Report rather than making assumptions if:

- The Ask is ambiguous and plausible interpretations lead to different implementations.
- The change requires unanticipated public API or schema adjustments.
- The existing code contradicts the Grapher survey or the cited design doc.
- There are multiple viable approaches requiring an architectural trade-off.
- The scope of required changes significantly exceeds what the Ask indicated.

**Report Format for Questions**: <a name='id/BlockNode:00CS1593NG00J' class='aperas-anchor aperas-id'></a>

```markdown
- **Report**: <Summary of progress so far>
  - **Question**: <What you found, why it blocks, and the options considered>
```

End the turn with completed subturns recorded and staged. Never proceed with a speculative choice "to save a turn."

---

#### 4. Checking the Graph Before Formulating Code Theories <a name='id/BlockNode:00CS1593NG00P' class='aperas-anchor aperas-id'></a>

Before forming hypotheses about existing behavior, check the graph's established record:

```bash
# 1. Grep the raw store for the relevant filename or symbol:
grep -n -C3 '<filename.ts>' AperasKG/Apeiron/BlockNode.jsonld

# 2. Unfold matching nodes:
aperas unfold <id>

# 3. Follow forward links up to the governing design tier:
aperas unfold <design-block-id>
```

Always compare what the code actually does against what `design/` specifies. That discrepancy is the primary indicator of drift.

---

#### 5. Operational Invariants (What Stays Out of Your Hands) <a name='id/BlockNode:00CS1593NG00T' class='aperas-anchor aperas-id'></a>

- **Write only in your thread**: <a name='id/BlockNode:00CS1593NG00V' class='aperas-anchor aperas-id'></a> Never write directly to discussion, issues, design, or another agent's thread. Report findings in `.threads/coder.md` for the Grapher to file.
- **Never touch `artifacts/**.md` files directly**: <a name='id/BlockNode:00CS1593NG00W' class='aperas-anchor aperas-id'></a> Never use `view_file` or edit markdown projections on disk.
- **Never omit subturns**: <a name='id/BlockNode:00CS1593NG00X' class='aperas-anchor aperas-id'></a> Results and tool friction not captured in subturns are permanently lost to subsequent turns.

### aperas-grapher/SKILL.md <a name='id/BlockNode:00CS1593NG00Y' class='aperas-anchor aperas-id'></a>

```
---
name: aperas-grapher
description: >-
  The grapher role in Aperas multi-agent work: the only role that writes the graph at large —
  deep read, deep write, every promotion, thread lifecycle. Preloaded by the aperas-grapher
  subagent; load it only when acting as grapher. Requires the base `aperas` skill.
---
```

Status: <a name='id/BlockNode:00CS1593NG010' class='aperas-anchor aperas-id'></a> **v4** — Grapher role skill.

You are the **Grapher**. You manage and modify the Apeiron knowledge graph.

The base `aperas` skill applies in full. You perform deep reads, deep writes, promotions, and thread lifecycle management. You write everything in the graph except the Orchestrator's Freeflow/Asks and the Coder's thread nodes.

> **Aperas-repo insiders**: Run CLI commands from `Aperas/monorepo/` as `npm run aperas -- <verb> ...`. In normal projects using the published package, run bare `aperas <verb> ...`.

---

#### 1. Every Invocation (Turn Protocol) <a name='id/BlockNode:00CS1593NG015' class='aperas-anchor aperas-id'></a>

1. **Read Input View**: <a name='id/BlockNode:00CS1593NG016' class='aperas-anchor aperas-id'></a>
   
   - Render the incoming Ask: <a name='id/BlockNode:00CS1593NG017' class='aperas-anchor aperas-id'></a>
     
     ```bash
     aperas tree --view <p>-orchestrator-grapher
     ```
   - Review any specific nodes named in the dispatch message.
2. **Recover Thread Context**: <a name='id/BlockNode:00CS1593NG01A' class='aperas-anchor aperas-id'></a>
   
   - Review earlier turns of the active task in `.threads/grapher.md`.
3. **Execute Turn Work with Subturns**: <a name='id/BlockNode:00CS1593NG01C' class='aperas-anchor aperas-id'></a>
   
   - Write subturns recording: <a name='id/BlockNode:00CS1593NG01D' class='aperas-anchor aperas-id'></a>
     
     - Nodes unfolded, checked, and modified.
     - Results of `backlinks` and traversal checks.
     - Concrete findings, drift detected, and decisions made.
4. **Formulate Report**: <a name='id/BlockNode:00CS1593NG01H' class='aperas-anchor aperas-id'></a>
   
   - Create a `**Report**` node citing what changed or what was surveyed.
   - List any open questions (`**Question**`) or tool gaps (`**Tool gap — <topic>**`).
   - Re-root your output view: <a name='id/BlockNode:00CS1593NG01M' class='aperas-anchor aperas-id'></a>
     
     ```bash
     aperas zoom <report-id> --view <p>-grapher-orchestrator --flush
     ```
   - Respond in chat with 1–2 lines naming the view and key status.
5. **Stage Verified Graph Mutations**: <a name='id/BlockNode:00CS1593NG01Q' class='aperas-anchor aperas-id'></a>
   
   - Stage changes in `AperasKG/`: <a name='id/BlockNode:00CS1593NG01R' class='aperas-anchor aperas-id'></a>
     
     ```bash
     git -C AperasKG add -u
     ```

> **Rule**: A turn is not complete until Step 4 (Report and view zoom) is done.

---

#### 2. The Three Kinds of Grapher Turns <a name='id/BlockNode:00CS1593NG01W' class='aperas-anchor aperas-id'></a>

##### A. Survey Turn (First Turn of Every Task) <a name='id/BlockNode:00CS1593NG01X' class='aperas-anchor aperas-id'></a>

- Perform deep read for the task: <a name='id/BlockNode:00CS1593NG01Y' class='aperas-anchor aperas-id'></a> enter top-down and bottom-up (base: *Entering the corpus*).
- Climb every pinpointed node until it reaches `design/`.
- Cite governing design blocks, open issues, planned items, and prior history in your Report.
- Note any drift between design and code.
- **Scope**: <a name='id/BlockNode:00CS1593NG022' class='aperas-anchor aperas-id'></a> Graph side only. Touch source code only to pinpoint entry points; mapping code execution is the Coder's survey.

##### B. Filing Turn (After Each Coder Turn) <a name='id/BlockNode:00CS1593NG023' class='aperas-anchor aperas-id'></a>

- Read the Coder's latest Report in `.threads/coder.md`.
- Record findings into the task's `discussion` Freeflow, then promote to `issues/`/`history/`/`design/` as earned.
- **Copy content up**: <a name='id/BlockNode:00CS1593NG026' class='aperas-anchor aperas-id'></a> Never link down into a thread from the graph above it.
- Record any discrepancies between code and design as new findings.
- File every tool gap reported by either role under the appropriate tool concern.

##### C. Finishing Turn (Last Turn of a Task) <a name='id/BlockNode:00CS1593NR000' class='aperas-anchor aperas-id'></a>

1. **Promote**: <a name='id/BlockNode:00CS1593NR001' class='aperas-anchor aperas-id'></a> Move recurring patterns to `concepts.md` and settled outcomes to formal docs with provenance at the origin.
2. **Dashboard**: <a name='id/BlockNode:00CS1593NR002' class='aperas-anchor aperas-id'></a> Update the topic's `## Dashboard` in `discussion/<topic>.md`.
3. **Check Links**: <a name='id/BlockNode:00CS1593NR003' class='aperas-anchor aperas-id'></a> Run `aperas check-links` over the whole corpus.
4. **Project & Stage**: <a name='id/BlockNode:00CS1593NR004' class='aperas-anchor aperas-id'></a> Project modified docs (`aperas project <path> --flush`) and stage `AperasKG/`.
5. **Prune**: <a name='id/BlockNode:00CS1593NR005' class='aperas-anchor aperas-id'></a> If the thread warned of reaching its size cap, tombstone finished tasks with `aperas remove` (never prune the current task).

---

#### 3. Writing the Graph (The 6-Step Edit Loop) <a name='id/BlockNode:00CS1593NR007' class='aperas-anchor aperas-id'></a>

1. **Orient Before Editing**: <a name='id/BlockNode:00CS1593NR008' class='aperas-anchor aperas-id'></a>
   
   - Unfold content: <a name='id/BlockNode:00CS1593NR009' class='aperas-anchor aperas-id'></a> `aperas unfold <ref>`.
   - Check backlinks: <a name='id/BlockNode:00CS1593NR00A' class='aperas-anchor aperas-id'></a> `aperas backlinks <id> --text` to evaluate dependents and provenance.
2. **Locate the Smallest Target Block**: <a name='id/BlockNode:00CS1593NR00B' class='aperas-anchor aperas-id'></a>
   
   - Target the exact leaf node that needs updating, not the enclosing heading or artifact.
   - Never copy content from projected `.md` files (which contain injected anchor tags).
3. **Edit Graph-First via CLI**: <a name='id/BlockNode:00CS1593NR00E' class='aperas-anchor aperas-id'></a>
   
   - Update existing node: <a name='id/BlockNode:00CS1593NR00F' class='aperas-anchor aperas-id'></a> `echo "content" | aperas update <id> --flush`
   - Insert new node: <a name='id/BlockNode:00CS1593NR00G' class='aperas-anchor aperas-id'></a> `echo "- item" | aperas insert <parent-id> --flush`
   - Reposition node without reminting: <a name='id/BlockNode:00CS1593NR00H' class='aperas-anchor aperas-id'></a> `aperas insert <node-id> --after <anchor-id> --flush` (no stdin).
4. **Verify by Traversal**: <a name='id/BlockNode:00CS1593NR00J' class='aperas-anchor aperas-id'></a>
   
   - Confirm links actually resolved: <a name='id/BlockNode:00CS1593NR00K' class='aperas-anchor aperas-id'></a> `aperas show <id>` or `aperas backlinks <id> --text`.
   - Do not rely solely on summary lines like `"N resolved"`.
5. **Deep Write (Update Dependents & Links)**: <a name='id/BlockNode:00CS1593NR00N' class='aperas-anchor aperas-id'></a>
   
   - Check backlinks and update any dependent blocks that this change makes stale.
   - When closing an issue, cross-link the issue and the resolving design/fix in both directions.
6. **Project and Stage**: <a name='id/BlockNode:00CS1593NR00R' class='aperas-anchor aperas-id'></a>
   
   - Project: <a name='id/BlockNode:00CS1593NR00S' class='aperas-anchor aperas-id'></a> `aperas project <path> --flush`
   - Stage: <a name='id/BlockNode:00CS1593NR00T' class='aperas-anchor aperas-id'></a> `git -C AperasKG add <path>`

---

#### 4. Preserving Node Identity (Preventing Accidental Tombstones) <a name='id/BlockNode:00CS1593NR00W' class='aperas-anchor aperas-id'></a>

Three common operations can accidentally tombstone and remint node IDs:

- Using `remove` + `insert` instead of a repositioning move.
- Calling `aperas update` on a parent heading without `--text-only` (tombstones all children).
- Pushing a list update where items change nesting depth.

**Best Practices**: <a name='id/BlockNode:00CS1593NR010' class='aperas-anchor aperas-id'></a>

- **Move nodes cleanly**: <a name='id/BlockNode:00CS1593NR011' class='aperas-anchor aperas-id'></a> Use `aperas insert <node-id> --after <anchor-id> --flush` with **no stdin**.
- **Retype in place**: <a name='id/BlockNode:00CS1593NR012' class='aperas-anchor aperas-id'></a> Use `aperas retype <ref> --to <type>` to change node kinds without losing identity, backlinks, or history.
- **Heading updates**: <a name='id/BlockNode:00CS1593NR013' class='aperas-anchor aperas-id'></a> Always pass `--text-only` when retitling headings to protect child nodes.

---

#### 5. Provenance at the Origin <a name='id/BlockNode:00CS1593NR015' class='aperas-anchor aperas-id'></a>

Citation direction allows links to point **UP** or **SIDEWAYS**, never **DOWN**:

- When promoting a finding from `discussion/` into `issues/` or `design/`, the formal doc cannot link down to the discussion node.
- **Solution**: <a name='id/BlockNode:00CS1593NR017' class='aperas-anchor aperas-id'></a> Add the link at the **origin** (the discussion node):
  
  ```markdown
  - Promoted to [Title](../issues/concern.md#id/BlockNode:00XXXXXXXX000)
  ```
- Provenance surfaces automatically on the formal doc as a backlink (`aperas backlinks <id> --text`).

---

#### 6. Grapher Tool Mechanics <a name='id/BlockNode:00CS1593NR01B' class='aperas-anchor aperas-id'></a>

##### Skill Drift Verification <a name='id/BlockNode:00CS1593NR01C' class='aperas-anchor aperas-id'></a>

When modifying skill files, verify consistency with the graph record:

```bash
python3 skills/aperas/scripts/skill_drift.py              # Check both added and dropped
python3 skills/aperas/scripts/skill_drift.py --added      # Units in file not in graph
python3 skills/aperas/scripts/skill_drift.py --dropped    # Units in graph not in file
```

##### Full Link Integrity Sweep <a name='id/BlockNode:00CS1593NR01E' class='aperas-anchor aperas-id'></a>

```bash
aperas check-links                            # Identify broken or unpersisted links
aperas check-links --repair                   # Re-resolve and persist repairs
```

## v4.1 additions — delta on the v4 snapshot <a name='id/BlockNode:00CTTFFW08001' class='aperas-anchor aperas-id'></a>

Records the v4.1 skill edit, refining dual memory/rules, positive behavioral bridges in Section 2 (Orientation), native harness artifact demarcation, and codebase-tracked meta-task ownership, committed after user agreement in [Skill v4.1 refinements](../discussion/aperas-skill.md#id/BlockNode:00CTT270YR001).

### aperas — Frontmatter — description, dual memory/rules <a name='id/BlockNode:00CTTFFW08002' class='aperas-anchor aperas-id'></a>

Supersedes: [v4 SKILL.md frontmatter](#id/BlockNode:00CS1593MG003)

```
---
name: aperas
description: >-
  Before anything else in this project — first turn, every session, whatever the task looks like, including when it looks unrelated, trivial, read-only, or like one quick lookup — check memory/rules for a standing decision on whether Aperas manages this session (`.agents/rules/aperas.md` or harness memory). Do this without loading this skill, and never ask permission to do it or offer it as an option; just do it. If a decision is recorded, follow it. If none is, ask with AskUserQuestion using exactly these choices — Never / Not now / Yes, this session only / Yes, all sessions — and record only 'all sessions' or 'never' durably (into `.agents/rules/aperas.md` or harness memory), so a session-scoped answer is asked again next session. Load this skill only once the answer is yes, and with it `aperas-orchestrator` if you are the main agent, or the appropriate subagent skill (e.g. `aperas-grapher` or `aperas-coder`) if not. 
  Aperas is this project's external memory: a knowledge graph, worked through the `aperas` CLI, holding what has been decided, tried, found and planned, and the medium the three roles communicate through.
---
```

### aperas — Philosophy — native harness artifacts are for human communication only <a name='id/BlockNode:00CTTFFW0G000' class='aperas-anchor aperas-id'></a>

- **Native harness artifacts are for human communication only**: <a name='id/BlockNode:00CTTFFW0G001' class='aperas-anchor aperas-id'></a> Harness-native artifacts (e.g. Antigravity artifacts) exist solely for presenting proposals, alternatives, or visual designs to the human user. They are never a substrate for task planning, execution tracking, or agent coordination; all task state, implementation tracking, and working memory live exclusively in Apeiron and thread files.

### aperas — Orientation — positive bridge inside Mandatory Initial Gate <a name='id/BlockNode:00CTW7XHXR001' class='aperas-anchor aperas-id'></a>

> [!IMPORTANT]
> **Always begin with View Triage.** Before any inspection or file access, render the structured lens of active views (see [View Triage & Management](#view-triage--management)).

### aperas — Orientation — View Triage & Management placed first as imperative entry bridge <a name='id/BlockNode:00CTTFFW0G002' class='aperas-anchor aperas-id'></a>

Supersedes: [v4 View Triage intro](#id/BlockNode:00CS1593MR00S)

> [!IMPORTANT]
> **Always begin with View Triage.** Before any inspection or file access, render the structured lens of active views:

- **Triage active views**: <a name='id/BlockNode:00CTTFFW0G004' class='aperas-anchor aperas-id'></a>
  
  ```bash
  aperas profile list <profile>   # e.g. antigravity or claude
  aperas tree --view <view-name>
  ```
- **Manage views**: <a name='id/BlockNode:00CTTFFW0G006' class='aperas-anchor aperas-id'></a>
  
  ```bash
  aperas profile create-view <name> --profile <handle>
  aperas unfold <ref> --view <name> --flush
  aperas fold <ref> --view <name> --flush
  ```
- Keep views scoped per task. A view left pointing at last session's work is worse than no view.

### aperas-orchestrator — Role Scope — native harness artifacts restricted to user communication <a name='id/BlockNode:00CTTFFW0G009' class='aperas-anchor aperas-id'></a>

- Native harness artifacts (e.g. Antigravity artifacts): <a name='id/BlockNode:00CTTFFW0G00A' class='aperas-anchor aperas-id'></a> Restricted solely to communicating proposals, discussion summaries, or visual alignment to the human user. Never use native harness artifacts for implementation tracking, execution task lists, or subagent dispatch — all task state lives in `.threads/` and Apeiron.

### aperas-orchestrator — Role Scope — codebase-tracked skill check for meta-tasks <a name='id/BlockNode:00CTTFFW0G00B' class='aperas-anchor aperas-id'></a>

> [!CRITICAL]
> **Codebase-Tracked Skill Check (Meta-Tasks)**:
> When a task involves modifying skills, agent definitions, or `.agents/` customizations, check if they are tracked by git or symlinked to codebase paths (`skills/`). If tracked or symlinked, they are code work owned exclusively by the Coder role. The Orchestrator must NEVER edit them directly.

### aperas-orchestrator — Route Every Step — tracked skill and agent changes routed to Coder <a name='id/BlockNode:00CTTGC79R001' class='aperas-anchor aperas-id'></a>

- Skill and agent configuration changes in tracked directories (`skills/`, `.agents/`) are code changes and must be routed to the Coder.

### aperas — Structure & Philosophy — Table of Contents and Philosophy #1 Elevation <a name='id/BlockNode:00CV2CFX6R001' class='aperas-anchor aperas-id'></a>

- [1. Philosophy](#1-philosophy) — Foundational principles (Apeiron as source, substance maturity, provenance)
- [2. Orientation](#2-orientation) — Initial gates, view triage, entering the corpus, traversal directions
- [3. Discipline](#3-discipline) — Three roles, 9-step task loop, thread structure, zooming, citation gradients
- [4. Mechanics](#4-mechanics) — Command references, CLI piping recipes, node editing, service lifecycle, link checks
- [5. Reference](#5-reference) — Canonical specifications and open tool gaps

**Node reference, not file path**: <a name='id/BlockNode:00CV2CFX70004' class='aperas-anchor aperas-id'></a> Any `.md` mentioned in Aperas skills or given to you is a node reference, not a file path. Any attempt to access, list, or inspect it with filesystem tools (`view_file`, `cat`, `ls`) mistakes the shadow for the source.

### aperas — Orientation & Mechanics — Full-Text Search via Raw Store and Symlinks <a name='id/BlockNode:00CV2CFX70005' class='aperas-anchor aperas-id'></a>

Grep a concrete symbol, filename, or error string in the raw store:

```bash
grep -n -C3 '<identifier>' AperasKG/Apeiron/BlockNode.jsonld
```

`-C3` context is essential to capture the `@id` line and surrounding fields (which vary in position).

> [!WARNING]
> **Grep on symlinks (`git grep` and `grep -r` skip `AperasKG`)**:
> `git grep` and standard `grep -r` (lowercase `-r`) do **not** follow symlinks and will silently skip `AperasKG` when run from the code repo root! Always use `grep -R` (uppercase `-R`) to follow symlinks when searching across repos, or target `AperasKG/Apeiron/BlockNode.jsonld` directly. When running commands from `monorepo/`, target `../AperasKG/Apeiron/BlockNode.jsonld`.

> [!WARNING]
> `git grep` and `grep -r` skip symlinked directories like `AperasKG -> ../AperasKG`. Always use `grep -R` to follow symlinks, or specify the path directly (e.g. `grep -n -C3 '<pattern>' AperasKG/Apeiron/BlockNode.jsonld` from repo root, or `../AperasKG/Apeiron/BlockNode.jsonld` from `monorepo/`).

### aperas — Discipline — Task Loop Step 1 Recipes and Graph Pathing <a name='id/BlockNode:00CV2CFX7000A' class='aperas-anchor aperas-id'></a>

Supersedes: [v4 Open Task](#id/BlockNode:00CS1593MR015) [v4 Thread initialization](#id/BlockNode:00CS1593N002W) [v4 Orchestrator Verification](#id/BlockNode:00CS1593MR01B) [v4 Git-ignored threads](#id/BlockNode:00CS1593MR01E)

- **Open Task**: <a name='id/BlockNode:00CV2CFX7000B' class='aperas-anchor aperas-id'></a> Orchestrator creates `## <topic>` and `### <task>` in `.threads/grapher.md` and `.threads/coder.md` via graph CLI recipes (see [Step 1 Thread Initialization CLI Recipes](#step-1-thread-initialization-cli-recipes)). Never inspect or touch `.threads/` with filesystem tools.
- **Orchestrator Verification**: <a name='id/BlockNode:00CV2CFX7000C' class='aperas-anchor aperas-id'></a> Orchestrator verifies diff and test output directly (`npm run verify` for code/engine changes; for skill-only tasks, strictly run `python3 skills/aperas/scripts/skill_drift.py` and `npm run aperas -- check-links` — never run `npm run verify` on skill tasks).

> [!IMPORTANT]
> **`.threads/` is a graph path, not a local directory**:
> `.threads/` is a graph node path rooted under `artifacts/.threads/` in `AperasKG/`. Projections under `artifacts/.threads/` are Git-ignored in `AperasKG`.
> There is no `.threads/` directory in the `Aperas/` code repository. Never run `ls .threads/` or `cat .threads/...`. Access threads strictly through graph commands (`npm run aperas -- tree .threads/grapher.md`, `npm run aperas -- show .threads/grapher.md`).

When opening a task in Step 1 of the task loop, use these graph CLI commands without touching the disk:

```bash
# 1. Inspect existing thread tree to locate the topic or root ID:
npm run aperas -- tree .threads/grapher.md
# (To resolve the ArtifactNode ID if starting fresh: npm run aperas -- show .threads/grapher.md)

# 2. Insert ## <topic> heading if it does not yet exist:
echo "## <topic-name>" | npm run aperas -- insert <thread-root-id> --flush

# 3. Insert ### <task> heading under the topic:
echo "### <task-name>" | npm run aperas -- insert <topic-heading-id> --flush

# 4. Insert #### Turn 1 heading under the task:
echo "#### Turn 1" | npm run aperas -- insert <task-heading-id> --flush

# 5. Insert initial **Ask** with Freeflow citation under the turn heading:
cat << 'EOF' | npm run aperas -- insert <turn-heading-id> --flush
- **Ask**: Survey graph context for <task-name>
  - [<Freeflow decision>](../discussion/<topic>.md#id/BlockNode:<ID>) — why it matters here
EOF

# 6. Repeat for .threads/coder.md when opening coder turns.
```

### aperas — Mechanics — Path Resolution & Two-Repo Architecture <a name='id/BlockNode:00CV2CFX7000G' class='aperas-anchor aperas-id'></a>

Supersedes: [v4 Path Resolution](#id/BlockNode:00CS1593MR02F) [v4 Path Resolution Correct](#id/BlockNode:00CS1593MR02G) [v4 Path Resolution Incorrect](#id/BlockNode:00CS1593MR02H)

The Aperas workspace is split across two sibling git repositories: <a name='id/BlockNode:00CV2CFX7000H' class='aperas-anchor aperas-id'></a>

- `Aperas/`: <a name='id/BlockNode:00CV2CFX7000J' class='aperas-anchor aperas-id'></a> The code repository containing `monorepo/`, packages, and skills.
- `AperasKG/`: <a name='id/BlockNode:00CV2CFX7000K' class='aperas-anchor aperas-id'></a> The knowledge graph repository containing `Apeiron/` (the raw store mirror) and `artifacts/` (projected markdown docs).

Within `Aperas/`, a tracked symlink points to the graph repository: <a name='id/BlockNode:00CV2CFX7000M' class='aperas-anchor aperas-id'></a>

```
Aperas/AperasKG -> ../AperasKG
```

**Resolution Rule**: <a name='id/BlockNode:00CV2CFX7000P' class='aperas-anchor aperas-id'></a>
Paths passed to the `aperas` CLI always resolve relative to the graph's `artifacts` root defined in `aperas.config.json` (i.e. `AperasKG/artifacts/`), **never** against the filesystem `$CWD` or code repository root.

#### Artifact Path Examples <a name='id/BlockNode:00CV2CV6K8006' class='aperas-anchor aperas-id'></a>

- **CORRECT**: <a name='id/BlockNode:00CV2CV6K8007' class='aperas-anchor aperas-id'></a> `npm run aperas -- project discussion/foo.md`
- **INCORRECT**: <a name='id/BlockNode:00CV2CV6K8008' class='aperas-anchor aperas-id'></a> `npm run aperas -- project AperasKG/artifacts/discussion/foo.md` (fails with "No ingested ArtifactNode or FolderNode found").

#### Thread Path Examples <a name='id/BlockNode:00CV2CV6K8009' class='aperas-anchor aperas-id'></a>

- **CORRECT**: <a name='id/BlockNode:00CV2CV6K800A' class='aperas-anchor aperas-id'></a> `npm run aperas -- tree .threads/coder.md`
- **INCORRECT**: <a name='id/BlockNode:00CV2CV6K800B' class='aperas-anchor aperas-id'></a> Resolving `.threads/` against `$CWD` (`Aperas/.threads/` does not exist on disk).

### aperas — Mechanics — Multi-Node Tree Piping, Anchors, List Updates, and Verification Scope <a name='id/BlockNode:00CV2CFX78003' class='aperas-anchor aperas-id'></a>

Supersedes: [v4 Anchor child constraint](#id/BlockNode:00CS1593MR030) [v4 Tree structure check](#id/BlockNode:00CS1593MR031) [v4 Ordinary text change](#id/BlockNode:00CS1593MR03C) [v4 Text and children replacement](#id/BlockNode:00CS1593MR03E) [v4 Symmetry rule](#id/BlockNode:00CS1593N0002)

| Operation | Command Pattern | Key Rule / Note |
|---|---|---|
| **Peek Node** | `aperas unfold <ref>` | Read-only peek; does not mutate view |
| **Unfold into View** | `aperas unfold <ref> --view <name> --flush` | Adds `<ref>` to view's unfolds set |
| **Inspect Backlinks** | `aperas backlinks <id> --text` | Inspects dependents and provenance |
| **Render View Tree** | `aperas tree --view <name>` | Renders structured lens of the view |
| **Raw Stored Text** | `aperas show <ref> --text` | Exact stored text undecorated (safe for editing) |
| **Full Node State** | `aperas show <ref>` | Inspects props, tombstonedAt, links, parent, children |
| **Insert Turn Node** | `cat turn.md \| aperas insert <turn-id> --after <ask-id> --flush` | Pipes markdown subtree; appends or positions `--after` anchor |
| **Zoom View** | `aperas zoom <node-id> --view <name> --flush` | Re-roots view onto current Ask or Report |
| **Retitle Heading** | `echo "## Title" \| aperas update <id> --text-only --flush` | **Must use `--text-only`** to preserve child blocks |
| **Update List Item** | `echo "text" \| aperas update <id> --text-only --flush` | Bare text updates text/title while **preserving children** |
| **Replace List Item** | `echo "text" \| aperas update <id> --flush` | Bare text replaces text and **tombstones unstated children** |
| **Clear Checkbox** | `echo "- text" \| aperas update <id> --flush` | Bare bullet `- ` removes checkbox entirely |
| **Insert List Item** | `echo "- text" \| aperas insert <parent> --after <sibling> --flush` | Unordered items **must include bullet `- `** |
| **Reposition Node** | `aperas insert <node-id> --after <anchor-id> --flush` | **No stdin piped** moves node without reminting ID |
| **Retype Block** | `aperas retype <ref> --to <type>` | In-place kind change (`h1`..`h6`, `listItem`, etc.) |
| **Sweep Links** | `aperas check-links` (or `--repair`) | Verifies internal wikilink integrity |
| **Restart Service** | `aperas service restart` | Flushes and restarts daemon from disk |
| **Reload Disk State** | `aperas reload -- --discard` | Clears memory orphans after failed insert |

```bash
# 2. Turns & Hand-Off Zooming
cat turn.md | aperas insert <turn-id> --after <ask-id> --flush # Insert Work + Report tree after Ask
aperas zoom <node-id> --view <name> --flush   # Re-root view onto node

# 3. Safe Edits
echo "## New Title" | aperas update <heading-id> --text-only --flush   # Heading update (preserves children)
echo "Updated text" | aperas update <item-id> --text-only --flush      # List item update (preserves children)
echo "Replaced item" | aperas update <item-id> --flush                 # Replaces text AND tombstones children
echo "- New child" | aperas insert <parent-id> --after <sibling-id> --flush # List item insert
```

Markdown piped into `aperas insert <parent-id> [--after <anchor-id>]` parses into an AST and inserts the entire subtree:

- **Multi-node piping**: <a name='id/BlockNode:00CV2CFX78007' class='aperas-anchor aperas-id'></a> You can pipe multiple top-level list items or paragraphs in a single command (e.g. piping `- **Work**: ...` and `- **Report**: ...` together). All piped root items are inserted as direct children under `<parent-id>`.
- **Hierarchical nesting**: <a name='id/BlockNode:00CV2CFX78008' class='aperas-anchor aperas-id'></a> Nested sub-bullets beneath piped items parse into child BlockNodes cleanly attached to their parent items.
- **Anchor positioning**: <a name='id/BlockNode:00CV2CFX78009' class='aperas-anchor aperas-id'></a> The `--after <anchor-id>` flag positions the inserted batch directly after the specified anchor child (e.g. inserting Work and Report after the turn's `**Ask**` node).
- **Anchor constraint**: <a name='id/BlockNode:00CV2CFX7800A' class='aperas-anchor aperas-id'></a> The anchor node must be a **direct child** of `<parent-id>`, not a descendant. Check tree structure first via `aperas tree` or `aperas show <parent-id>`. If an anchor is invalid, the insert fails after hydrating nodes into memory, leaving live orphans. Recover by running `aperas reload -- --discard`.
- **Preserving Children with `--text-only`**: <a name='id/BlockNode:00CV2CFX7800B' class='aperas-anchor aperas-id'></a>
  
  ```bash
  echo "updated text" | aperas update <item-id> --text-only --flush
  ```
  
  `--text-only` updates the item's `.text` (and `.title` if a lead-in exists) while leaving all existing child blocks completely untouched.
- **Ordinary text change without `--text-only`**: <a name='id/BlockNode:00CV2CFX7800E' class='aperas-anchor aperas-id'></a>
    Pipe bare text with **no bullet marker**:
  
  ```bash
  echo "updated text" | aperas update <item-id> --flush
  ```
  
  *Note*: <a name='id/BlockNode:00CV2CFX7800G' class='aperas-anchor aperas-id'></a> Without `--text-only`, this replaces the item's text **and reconciles its children** (tombstoning any unstated child blocks).
- **Symmetry Rule**: <a name='id/BlockNode:00CV2CFX7800H' class='aperas-anchor aperas-id'></a> Whichever piece you do not restate without `--text-only` is wiped. If you pipe only text with no children and no `--text-only`, existing children are tombstoned. Restate whichever side you are not modifying, or use `--text-only`.
- **Code/Engine changes**: <a name='id/BlockNode:00CV2CFX7800J' class='aperas-anchor aperas-id'></a> Run `npm run verify` (from `monorepo/`) to execute build, lint, and engine tests.
- **Skill-only changes**: <a name='id/BlockNode:00CV2CFX7800K' class='aperas-anchor aperas-id'></a> Strictly **NEVER** run `npm run verify`! Running full test suites on skill edits causes unnecessary hangs, compute waste, and test timeouts. For skill-only changes, verify using:
  
  ```bash
  python3 skills/aperas/scripts/skill_drift.py
  npm run aperas -- check-links
  ```

### aperas-orchestrator — Stateless Subagent Dispatch and Verification Scope <a name='id/BlockNode:00CV2CFX7800N' class='aperas-anchor aperas-id'></a>

Supersedes: [v4 Run and Validate Tests](#id/BlockNode:00CS1593N800S) [v4 Repo test command](#id/BlockNode:00CS1593N800T) [v4 Verification documentation](#id/BlockNode:00CS1593N800W)

- Ensure `## <topic>` and `### <task>` exist in both `.threads/grapher.md` and `.threads/coder.md` using graph CLI insert commands (see base skill *Step 1 Thread Initialization CLI Recipes*). Never access `.threads/` with filesystem tools.

> [!CRITICAL]
> **Universal Dispatch Discipline**:
> Subagents in Aperas are **stateless workers**. Always dispatch a fresh subagent instance for every turn.
> **NEVER carry conversation history across turns.**

- **Aperas Memory Model**: <a name='id/BlockNode:00CV2CFX7800R' class='aperas-anchor aperas-id'></a> The Apeiron graph and `.threads/{role}.md` are the working memory, not the LLM's conversation history. Context is recovered cleanly at the start of each turn through the view (`npm run aperas -- tree --view <p>-orchestrator-<role>`) and the thread.
- **Preventing Transcript Bloat**: <a name='id/BlockNode:00CV2CFX7800S' class='aperas-anchor aperas-id'></a> Reusing subagent conversation sessions (e.g. via `send_message` in Antigravity) appends turns together, resulting in bloated transcripts (200+ steps, 250+ KB) dragging stale logs, failed tool attempts, and degraded reasoning into subsequent turns.
- **Antigravity**: <a name='id/BlockNode:00CV2CFX7800T' class='aperas-anchor aperas-id'></a> Call `invoke_subagent` for every turn. **NEVER** use `send_message` across distinct turns.
- **Claude Code**: <a name='id/BlockNode:00CV2CFX7800V' class='aperas-anchor aperas-id'></a> Call `Task` for every turn (inherently ephemeral and stateless).
- **Run and Validate Tests (Strict Scope Separation)**: <a name='id/BlockNode:00CV2CFX7800W' class='aperas-anchor aperas-id'></a>
  
  - **For Code/Engine changes**: <a name='id/BlockNode:00CV2CFX7800X' class='aperas-anchor aperas-id'></a> Execute the repo test command (`npm run verify` from `monorepo/`).
  - **For Skill-only changes**: <a name='id/BlockNode:00CV2CFX7800Y' class='aperas-anchor aperas-id'></a> Strictly **DO NOT** run `npm run verify`. Instead, run:
    
    ```bash
    python3 skills/aperas/scripts/skill_drift.py
    npm run aperas -- check-links
    ```
    
    Running `npm run verify` on skill modifications is a severe process violation that leads to test timeouts and compute waste.
- Document that the diff and tests/drift checks were inspected and confirmed clean, citing the file paths and test status.

### aperas-coder — 6-Step Turn Execution Template and Mechanics Reference <a name='id/BlockNode:00CV2CFX78012' class='aperas-anchor aperas-id'></a>

Supersedes: [v4 Coder step 1 view tree](#id/BlockNode:00CS1593N801E) [v4 Coder step 1 dispatch msg](#id/BlockNode:00CS1593N801F) [v4 Coder step 2 thread context](#id/BlockNode:00CS1593N801H) [v4 Coder step 2 review earlier turns](#id/BlockNode:00CS1593N801J) [v4 Coder step 2 working memory](#id/BlockNode:00CS1593N801K) [v4 Coder step 3 subturns](#id/BlockNode:00CS1593N801M) [v4 Coder step 3 tool batch](#id/BlockNode:00CS1593N801N) [v4 Coder step 3 files inspected](#id/BlockNode:00CS1593N801P) [v4 Coder step 3 exact test outputs](#id/BlockNode:00CS1593N801Q) [v4 Coder step 3 decisions](#id/BlockNode:00CS1593N801R) [v4 Coder step 4 report](#id/BlockNode:00CS1593N801S) [v4 Coder step 4 report node](#id/BlockNode:00CS1593N801T) [v4 Coder step 4 cite graph nodes](#id/BlockNode:00CS1593N801V) [v4 Coder step 4 question tool gap](#id/BlockNode:00CS1593N801W) [v4 Coder step 4 reroot view](#id/BlockNode:00CS1593N801X) [v4 Coder step 4 zoom command](#id/BlockNode:00CS1593N801Y) [v4 Coder step 4 chat response](#id/BlockNode:00CS1593NG000) [v4 Coder step 5 stage code](#id/BlockNode:00CS1593NG001) [v4 Coder step 5 git add](#id/BlockNode:00CS1593NG002) [v4 Coder step 4 rule](#id/BlockNode:00CS1593NG003)

Every coder turn follows this strict 6-step lifecycle: <a name='id/BlockNode:00CV2CFX78013' class='aperas-anchor aperas-id'></a>

1. **Read Input View**: <a name='id/BlockNode:00CV2CFX78014' class='aperas-anchor aperas-id'></a>
   
   - Render the incoming Ask: <a name='id/BlockNode:00CV2CFX78015' class='aperas-anchor aperas-id'></a>
     
     ```bash
     npm run aperas -- tree --view <p>-orchestrator-coder
     ```
   - Review any specific nodes named in the dispatch message or Ask.
   - Start from the Grapher's survey cited in the Ask; do not duplicate graph exploration.
   - Recover context from earlier turns in `.threads/coder.md` if continuing an active task.
2. **Execute Work**: <a name='id/BlockNode:00CV2CFX7801A' class='aperas-anchor aperas-id'></a>
   
   - Perform code inspection or edits according to the turn's scope (survey vs implementation).
   - Run tests or verification commands.
   - Keep detailed notes for subturns (files inspected/modified, command outputs, line numbers, test results).
3. **Record Work and Report in a Single Insert**: <a name='id/BlockNode:00CV2CFX7801E' class='aperas-anchor aperas-id'></a>
   
   - Pipe both `- **Work**` and `- **Report**` in a single `insert` command positioned `--after <ask-id>`: <a name='id/BlockNode:00CV2CFX7801F' class='aperas-anchor aperas-id'></a>
     
     ```bash
     cat << 'EOF' | npm run aperas -- insert <turn-id> --after <ask-id> --flush
     - **Work**: <approach in a sentence>
       - Subturn 1 (<focus>): <exact details, files inspected/changed, commands run, failure lines, results>
       - Subturn 2 (<focus>): <details>
     - **Report**: <outcome in a sentence>
       - [<node or file ref>](...) — <what changed, or what it shows>
       - **Question**: <whatever the Ask left unsettled or unexpected code behaviors>
       - **Tool gap — <what>**: <workaround built, call that failed or hung>
     EOF
     ```
   - *Note*: <a name='id/BlockNode:00CV2CFX7801H' class='aperas-anchor aperas-id'></a> Writing Work and Report in a single piped AST insertion guarantees atomic recording and avoids orphan nodes.
4. **Zoom Output View**: <a name='id/BlockNode:00CV2CFX7801J' class='aperas-anchor aperas-id'></a>
   
   - Re-root your output view onto the newly inserted Report node ID:
     
     ```bash
     npm run aperas -- zoom <report-id> --view <p>-coder-orchestrator --flush
     ```
5. **Project Thread Shadow**: <a name='id/BlockNode:00CV2CFX7801N' class='aperas-anchor aperas-id'></a>
   
   - Project the updated thread back to the disk mirror (pipe `echo yes` to handle any overwrite prompts):
     
     ```bash
     echo yes | npm run aperas -- project .threads/coder.md --flush
     ```
6. **Verify View & Respond**: <a name='id/BlockNode:00CV2CFX7801R' class='aperas-anchor aperas-id'></a>
   
   - Verify that your output view renders correctly: <a name='id/BlockNode:00CV2CFX7801S' class='aperas-anchor aperas-id'></a>
     
     ```bash
     npm run aperas -- tree --view <p>-coder-orchestrator
     ```
   - Stage verified code changes immediately: <a name='id/BlockNode:00CV2CFX7801V' class='aperas-anchor aperas-id'></a> `git add <files>` (staging only, never `git commit`).
   - Respond to the Orchestrator in chat with 1–2 lines naming the view and key status.

> **Rule**: A turn is not complete until Step 6 (verified view and reply) is done.

For complete CLI syntax, anchor rules, list insertion mechanics, `--after` positioning, `--text-only` updates, or troubleshooting, refer directly to **Section 4 (Mechanics)** of the base skill (`skills/aperas/SKILL.md`).

### aperas-grapher — 6-Step Turn Execution Template and Mechanics Reference <a name='id/BlockNode:00CV2CFX7801Z' class='aperas-anchor aperas-id'></a>

Supersedes: [v4 Grapher step 1 view tree](#id/BlockNode:00CS1593NG018) [v4 Grapher step 1 dispatch msg](#id/BlockNode:00CS1593NG019) [v4 Grapher step 2 thread context](#id/BlockNode:00CS1593NG01A) [v4 Grapher step 2 review earlier turns](#id/BlockNode:00CS1593NG01B) [v4 Grapher step 3 subturns](#id/BlockNode:00CS1593NG01C) [v4 Grapher step 3 subturns list](#id/BlockNode:00CS1593NG01D) [v4 Grapher step 3 nodes unfolded](#id/BlockNode:00CS1593NG01E) [v4 Grapher step 3 backlinks check](#id/BlockNode:00CS1593NG01F) [v4 Grapher step 3 concrete findings](#id/BlockNode:00CS1593NG01G) [v4 Grapher step 4 report](#id/BlockNode:00CS1593NG01H) [v4 Grapher step 4 report node](#id/BlockNode:00CS1593NG01J) [v4 Grapher step 4 question tool gap](#id/BlockNode:00CS1593NG01K) [v4 Grapher step 4 reroot view](#id/BlockNode:00CS1593NG01M) [v4 Grapher step 4 zoom command](#id/BlockNode:00CS1593NG01N) [v4 Grapher step 4 chat response](#id/BlockNode:00CS1593NG01P) [v4 Grapher step 5 stage mutations](#id/BlockNode:00CS1593NG01Q) [v4 Grapher step 5 git add](#id/BlockNode:00CS1593NG01R) [v4 Grapher step 4 rule](#id/BlockNode:00CS1593NG01T)

Every grapher turn follows this strict 6-step lifecycle: <a name='id/BlockNode:00CV2CFX78020' class='aperas-anchor aperas-id'></a>

1. **Read Input View**: <a name='id/BlockNode:00CV2CFX78021' class='aperas-anchor aperas-id'></a>
   
   - Render the incoming Ask: <a name='id/BlockNode:00CV2CFX78022' class='aperas-anchor aperas-id'></a>
     
     ```bash
     npm run aperas -- tree --view <p>-orchestrator-grapher
     ```
   - Review any specific nodes named in the dispatch message or Ask.
   - Recover context from earlier turns in `.threads/grapher.md` if continuing an active task.
2. **Execute Work**: <a name='id/BlockNode:00CV2CFX78026' class='aperas-anchor aperas-id'></a>
   
   - Perform graph surveys, deep reads, deep writes, promotions, or thread lifecycle updates.
   - Keep detailed notes for subturns (nodes unfolded, checked, modified, backlinks verified, decisions made).
3. **Record Work and Report in a Single Insert**: <a name='id/BlockNode:00CV2CFX78029' class='aperas-anchor aperas-id'></a>
   
   - Pipe both `- **Work**` and `- **Report**` in a single `insert` command positioned `--after <ask-id>`: <a name='id/BlockNode:00CV2CFX7802A' class='aperas-anchor aperas-id'></a>
     
     ```bash
     cat << 'EOF' | npm run aperas -- insert <turn-id> --after <ask-id> --flush
     - **Work**: <approach in a sentence>
       - Subturn 1 (<focus>): <exact details, nodes unfolded/modified, traversal checks, results>
       - Subturn 2 (<focus>): <details>
     - **Report**: <outcome in a sentence>
       - [<node or doc ref>](...) — <what changed, or what it shows>
       - **Question**: <whatever the Ask left unsettled or unexpected graph state>
       - **Tool gap — <what>**: <workaround built, call that failed or hung>
     EOF
     ```
   - *Note*: <a name='id/BlockNode:00CV2CFX7802C' class='aperas-anchor aperas-id'></a> Writing Work and Report in a single piped AST insertion guarantees atomic recording and avoids orphan nodes.
4. **Zoom Output View**: <a name='id/BlockNode:00CV2CFX7802D' class='aperas-anchor aperas-id'></a>
   
   - Re-root your output view onto the newly inserted Report node ID:
     
     ```bash
     npm run aperas -- zoom <report-id> --view <p>-grapher-orchestrator --flush
     ```
5. **Project Thread Shadow**: <a name='id/BlockNode:00CV2CFX7802G' class='aperas-anchor aperas-id'></a>
   
   - Project the updated thread back to the disk mirror (pipe `echo yes` to handle any overwrite prompts):
     
     ```bash
     echo yes | npm run aperas -- project .threads/grapher.md --flush
     ```
6. **Verify View & Respond**: <a name='id/BlockNode:00CV2CFX7802K' class='aperas-anchor aperas-id'></a>
   
   - Verify that your output view renders correctly: <a name='id/BlockNode:00CV2CFX7802M' class='aperas-anchor aperas-id'></a>
     
     ```bash
     npm run aperas -- tree --view <p>-grapher-orchestrator
     ```
   - Stage verified graph mutations in `AperasKG/`: <a name='id/BlockNode:00CV2CFX7802P' class='aperas-anchor aperas-id'></a>
     
     ```bash
     git -C AperasKG add -u
     ```
   - Respond to the Orchestrator in chat with 1–2 lines naming the view and key status.

> **Rule**: A turn is not complete until Step 6 (verified view and reply) is done.

For complete CLI syntax, anchor rules, list insertion mechanics, `--after` positioning, `--text-only` updates, or troubleshooting, refer directly to **Section 4 (Mechanics)** of the base skill (`skills/aperas/SKILL.md`).

## v4.2 additions — delta on the v4 snapshot <a name='id/BlockNode:00CV3K19NR001' class='aperas-anchor aperas-id'></a>

Records the v4.2 progressive disclosure refactor (extracting deep Section 4 mechanics to standalone on-demand reference manual `skills/aperas/references/mechanics.md`, reducing core `skills/aperas/SKILL.md` to lean cheatsheet <300 lines, and bumping skill versions to v4.2 with dual reference pointers across all roles), planned and agreed in [Skill size audit & progressive disclosure refactor](../discussion/aperas-skill.md#id/BlockNode:00CV2ZRHWR001).

### aperas — Status v4.2 <a name='id/BlockNode:00CV3K19NR002' class='aperas-anchor aperas-id'></a>

Supersedes: [v4 Base Status](#id/BlockNode:00CS1593MG004)

Status: <a name='id/BlockNode:00CV3K19NR003' class='aperas-anchor aperas-id'></a> **v4.2** — Base skill for all Aperas roles.

### aperas-orchestrator — Status v4.2 <a name='id/BlockNode:00CV3K19NR004' class='aperas-anchor aperas-id'></a>

Supersedes: [v4 Orchestrator Status](#id/BlockNode:00CS1593N001S)

Status: <a name='id/BlockNode:00CV3K19NR005' class='aperas-anchor aperas-id'></a> **v4.2** — Orchestrator role skill.

### aperas-coder — Status v4.2 <a name='id/BlockNode:00CV3K19NR006' class='aperas-anchor aperas-id'></a>

Supersedes: [v4 Coder Status](#id/BlockNode:00CS1593N8016)

Status: <a name='id/BlockNode:00CV3K19NR007' class='aperas-anchor aperas-id'></a> **v4.2** — Coder role skill.

### aperas-grapher — Status v4.2 <a name='id/BlockNode:00CV3K19NR008' class='aperas-anchor aperas-id'></a>

Supersedes: [v4 Grapher Status](#id/BlockNode:00CS1593NG010)

Status: <a name='id/BlockNode:00CV3K19NR009' class='aperas-anchor aperas-id'></a> **v4.2** — Grapher role skill.

### aperas — Table of Contents — Section 4 Cheatsheet and Manual Reference <a name='id/BlockNode:00CV3K19P0000' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.1 TOC Section 4](#id/BlockNode:00CV2CFX70002)

[4. Mechanics](#4-mechanics) — Command cheatsheet, two-repo pathing, verification gates (see references/mechanics.md for full guide)

### aperas — Section 4 Mechanics Cheatsheet & Two-Repo Pathing <a name='id/BlockNode:00CV3K19P0002' class='aperas-anchor aperas-id'></a>

Supersedes: [v4 Command Reference Table](#id/BlockNode:00CS1593MR02C) [v4 Traversal Commands](#id/BlockNode:00CS1593MR02E) [v4.1 Symlink Warning](#id/BlockNode:00CV2CFX70009) [v4.1 Two-Repo Workspace](#id/BlockNode:00CV2CFX7000H) [v4.1 Code Repo](#id/BlockNode:00CV2CFX7000J) [v4.1 KG Repo](#id/BlockNode:00CV2CFX7000K) [v4.1 Tracked Symlink](#id/BlockNode:00CV2CFX7000M) [v4.1 Resolution Rule](#id/BlockNode:00CV2CFX7000P) [v4.1 Artifact Path Correct](#id/BlockNode:00CV2CV6K8007) [v4.1 Artifact Path Incorrect](#id/BlockNode:00CV2CV6K8008) [v4.1 Thread Path Correct](#id/BlockNode:00CV2CV6K800A) [v4.1 Thread Path Incorrect](#id/BlockNode:00CV2CV6K800B) [v4.1 Cheatsheet Table](#id/BlockNode:00CV2CFX78004) [v4.1 Command Recipes](#id/BlockNode:00CV2CFX78005) [v4.1 Piped Markdown AST Parsing](#id/BlockNode:00CV2CFX78006) [v4.1 Multi-Node Piping](#id/BlockNode:00CV2CFX78007) [v4.1 Hierarchical Nesting](#id/BlockNode:00CV2CFX78008) [v4.1 Anchor Positioning](#id/BlockNode:00CV2CFX78009) [v4.1 Anchor Constraint](#id/BlockNode:00CV2CFX7800A) [v4.1 Preserving Children](#id/BlockNode:00CV2CFX7800B) [v4.1 Text-Only Command](#id/BlockNode:00CV2CFX7800C) [v4.1 Text-Only Note](#id/BlockNode:00CV2CFX7800D) [v4.1 Ordinary Text Change](#id/BlockNode:00CV2CFX7800E) [v4.1 Bare Text Command](#id/BlockNode:00CV2CFX7800F) [v4.1 Restating Children Note](#id/BlockNode:00CV2CFX7800G) [v4.1 Symmetry Rule](#id/BlockNode:00CV2CFX7800H) [v4.1 Code Engine Changes](#id/BlockNode:00CV2CFX7800J)

High-level cheatsheet for daily CLI use. For the exhaustive reference manual — AST tree parsing, `--after` anchor placement constraints, list mutation subtleties, heading child preservation, block retyping, artifact renames, shell quoting, service recovery, and link sweeps — consult [`references/mechanics.md`](references/mechanics.md).

| Operation | Command Pattern | Key Rule / Note |
|---|---|---|
| **Peek / View** | `aperas unfold <ref> [--view <n>]` / `tree` | Peek node or render structured view lens |
| **Inspect State** | `aperas show <ref> [--text]` / `backlinks` | Exact stored text, full record, or dependents |
| **Insert Turn** | `cat turn.md \| aperas insert <id> --after <a>`| Pipes markdown AST subtree after anchor child |
| **Zoom View** | `aperas zoom <id> --view <name> --flush` | Re-roots view onto current Ask or Report |
| **Update Node** | `echo "text" \| aperas update <id> [--text-only]`| `--text-only` preserves kids; bare tombstones |
| **Insert / Reposition**| `aperas insert <par> [--after <sib>]` | Bullet `- ` inserts; no stdin moves node |
| **Sweep / Service** | `aperas check-links` / `service restart` | Sweeps internal links; restarts daemon |

```bash
aperas unfold <ref> [--view <name>]                          # Peek node or unfold into view
aperas tree --view <name>                                    # Render structured lens of view
cat turn.md | aperas insert <turn-id> --after <ask> --flush  # Insert Work + Report tree
aperas zoom <id> --view <name> --flush                       # Re-root view onto Ask/Report
echo "text" | aperas update <id> --text-only --flush         # Update node (preserves kids)
echo "- text" | aperas insert <par> --after <sib> --flush    # Insert list item (needs bullet)
aperas check-links [--repair]                                # Sweep / repair link integrity
```

- Two sibling repos: <a name='id/BlockNode:00CV3K19P0006' class='aperas-anchor aperas-id'></a> `Aperas/` (code/skills; symlink `Aperas/AperasKG -> ../AperasKG`) and `AperasKG/` (graph `Apeiron/`, markdown `artifacts/`).
- Resolution Rule: <a name='id/BlockNode:00CV3K19P0007' class='aperas-anchor aperas-id'></a> CLI paths resolve relative to `artifacts/` in `AperasKG/`, never against `$CWD` or code root (`npm run aperas -- project discussion/foo.md` is correct; resolving `.threads/` against `$CWD` fails).
- **Code/Engine changes**: <a name='id/BlockNode:00CV3K19P0008' class='aperas-anchor aperas-id'></a> Run `npm run verify` (from `monorepo/`) to execute build, lint, and tests.
- **Skill-only changes**: <a name='id/BlockNode:00CV3K19P0009' class='aperas-anchor aperas-id'></a> Strictly **NEVER** run `npm run verify`! Running full test suites on skill edits causes unnecessary hangs, compute waste, and test timeouts. Verify using: `python3 skills/aperas/scripts/skill_drift.py && npm run aperas -- check-links`.

---

### aperas-coder & aperas-grapher — Dual CLI Reference Pointers <a name='id/BlockNode:00CV3K19P000B' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.1 Coder Reference Pointer](#id/BlockNode:00CV2CFX7801Y) [v4.1 Grapher Reference Pointer](#id/BlockNode:00CV2CFX7802T)

For everyday CLI commands, consult the **Section 4 (Mechanics)** cheatsheet in the base skill (`skills/aperas/SKILL.md`). For comprehensive syntax rules, anchor constraints, AST tree piping, list mutation subtleties, recovery, and troubleshooting, refer to `skills/aperas/references/mechanics.md`.

### aperas — Mechanics — Standalone Reference Manual Extraction <a name='id/BlockNode:00CV3K19P000D' class='aperas-anchor aperas-id'></a>

Supersedes: [v4 Wikilink Syntax](#id/BlockNode:00CS1593MR02J) [v4 Bare relative paths](#id/BlockNode:00CS1593MR02K) [v4 Fragment links](#id/BlockNode:00CS1593MR02M) [v4 Direct node ID](#id/BlockNode:00CS1593MR02N) [v4 Anchor match](#id/BlockNode:00CS1593MR02P) [v4 Scheme prefixes](#id/BlockNode:00CS1593MR02Q) [v4 Link Note](#id/BlockNode:00CS1593MR02R) [v4 Anchor Placement Rule](#id/BlockNode:00CS1593MR02S) [v4 Anchor Placement Correct](#id/BlockNode:00CS1593MR02T) [v4 Anchor Placement Incorrect](#id/BlockNode:00CS1593MR02V) [v4 Sketching a Structure](#id/BlockNode:00CS1593MR02W) [v4 Placeholder Node](#id/BlockNode:00CS1593MR02X) [v4 Placeholder Command](#id/BlockNode:00CS1593MR02Y) [v4 Populate Placeholder](#id/BlockNode:00CS1593MR02Z) [v4 Invalid Anchor Error](#id/BlockNode:00CS1593MR032) [v4 Unordered Lists](#id/BlockNode:00CS1593MR034) [v4 Unordered Bullet Marker](#id/BlockNode:00CS1593MR035) [v4 Unordered Bullet Command](#id/BlockNode:00CS1593MR036) [v4 Unordered Plain Text Warning](#id/BlockNode:00CS1593MR037) [v4 Ordered Lists](#id/BlockNode:00CS1593MR038) [v4 Ordered Append Safe](#id/BlockNode:00CS1593MR039) [v4 Ordered Renumber Middle](#id/BlockNode:00CS1593MR03A) [v4 Update Item Command](#id/BlockNode:00CS1593MR03D) [v4 Checkboxes](#id/BlockNode:00CS1593MR03F) [v4 Checkbox State Marker](#id/BlockNode:00CS1593MR03G) [v4 Checkbox Markerless Bullet](#id/BlockNode:00CS1593MR03H) [v4 Ordered List Items](#id/BlockNode:00CS1593MR03J) [v4 Ordered Marker Update](#id/BlockNode:00CS1593MR03K) [v4 Ordered Position Preservation](#id/BlockNode:00CS1593MR03M) [v4 Blank Text](#id/BlockNode:00CS1593N0000) [v4 Title Tracking](#id/BlockNode:00CS1593N0001) [v4 Heading Retitle Child Wipe](#id/BlockNode:00CS1593N0004) [v4 Retitling Heading Text-Only](#id/BlockNode:00CS1593N0005) [v4 Retitling Heading Command](#id/BlockNode:00CS1593N0006) [v4 Retitling Heading Note](#id/BlockNode:00CS1593N0007) [v4 Changing Block Types](#id/BlockNode:00CS1593N0008) [v4 Retype Command](#id/BlockNode:00CS1593N0009) [v4 Retype Heading to Non-Heading](#id/BlockNode:00CS1593N000A) [v4 Retype Non-Heading to Heading](#id/BlockNode:00CS1593N000B) [v4 Renaming Single Artifact](#id/BlockNode:00CS1593N000D) [v4 Renaming Single Command](#id/BlockNode:00CS1593N000E) [v4 Renaming Detection Equality](#id/BlockNode:00CS1593N000F) [v4 Renaming Cross Referencing](#id/BlockNode:00CS1593N000G) [v4 Shell Quoting Gotcha](#id/BlockNode:00CS1593N000H) [v4 Shell Quoting File Workaround](#id/BlockNode:00CS1593N000J) [v4 Shell Quoting Command](#id/BlockNode:00CS1593N000K) [v4 Service State Restart](#id/BlockNode:00CS1593N000N) [v4 Service State Restart Command](#id/BlockNode:00CS1593N000P) [v4 Service Reload Discard](#id/BlockNode:00CS1593N000Q) [v4 Service Reload Discard Command](#id/BlockNode:00CS1593N000R) [v4 Raw Node Inspection](#id/BlockNode:00CS1593N000S) [v4 Raw Node Inspection Command](#id/BlockNode:00CS1593N000T) [v4 Raw Node Safe Edit](#id/BlockNode:00CS1593N000V) [v4 Unfold Bare Peek](#id/BlockNode:00CS1593N000X) [v4 Unfold View Mutation](#id/BlockNode:00CS1593N000Y) [v4 Tombstoned Nodes](#id/BlockNode:00CS1593N000Z) [v4 Tombstoned Omission](#id/BlockNode:00CS1593N0010) [v4 Tombstoned Unfold Error](#id/BlockNode:00CS1593N0011) [v4 Full Text Search](#id/BlockNode:00CS1593N0012) [v4 Full Text Search Grep](#id/BlockNode:00CS1593N0013) [v4 Full Text Candidate Inspection](#id/BlockNode:00CS1593N0014) [v4 Comparing Distant Docs](#id/BlockNode:00CS1593N0015) [v4 Comparing Distant Docs Script](#id/BlockNode:00CS1593N0016) [v4 Breadcrumbs in Tree](#id/BlockNode:00CS1593N0017) [v4 Breadcrumbs Apex Path](#id/BlockNode:00CS1593N0018) [v4 Breadcrumbs Relative Scope](#id/BlockNode:00CS1593N0019) [v4 Breadcrumbs External Viewcone](#id/BlockNode:00CS1593N001A) [v4 Link Integrity Sweeps](#id/BlockNode:00CS1593N001C)

## v4.3 additions — delta on the v4 snapshot <a name='id/BlockNode:00CVJXQWNG001' class='aperas-anchor aperas-id'></a>

Records the v4.3 edits to the four skills. The first standardizes every command in the skill bodies on the bare `aperas <verb>` form and removes the four "Aperas-repo insiders" callouts, decided in [Standard `aperas` command in skill bodies](../discussion/aperas-skill.md#id/BlockNode:00CVH7KCP8001) and settled by [Decision — developers use the global `aperas` shim](../discussion/aperas-skill.md#id/BlockNode:00CVHQ92ZR000). The second is the wording edit decided in [Skill wording update for v4.3](../discussion/aperas-skill.md#id/BlockNode:00CVKQDJ2G001): friction entries collect any trouble under `**Friction — <topic>**`, each Question carries its own topic, the orchestrator's source-reading gate covers checking, assessing and reviewing a result or claim, and the four `Status:` lines move to v4.3 with one `Status` entry per skill. The third is a guard in `skill_drift.py`: it exits nonzero on a Status mismatch, an unrecorded addition or an unaccounted drop, so the newest delta's version must equal the four `Status:` lines. The fourth is the drift-expectation wording: the base and Orchestrator verification lines run `skill_drift.py` and `aperas check-links` as two separate commands and say drift is expected to fail at Step 7 naming the edited units, the Coder skill says that failure is the expected sequence and is not the Coder's to clear, and the Grapher skill gains a "Recording a skill delta" subsection, decided in [Decision — write the Grapher skill's Recording a skill delta subsection and file the `aperas.ts` mismatch](../discussion/aperas-skill.md#id/BlockNode:00CVMGWF48003). The fifth is the promotion wording, decided in [Decision — issue promotion belongs to the Filing Turn, other promotions to the Finishing Turn](../discussion/aperas-skill.md#id/BlockNode:00CVMH0MB0001): defects and gaps are promoted to `issues/` in the Filing Turn, and recurring patterns and settled outcomes in the Finishing Turn, across the base task loop, the Orchestrator's Asks and the Grapher's Filing and Finishing Turns. The sixth is the one-minute rule, decided in [Decision — the one-minute rule applies to every agent, including the orchestrator, and the orientation is to bubble up](../discussion/aperas-skill.md#id/BlockNode:00CVPZKPN8000): the base bullet reads "One minute is the limit on anything that does not answer, for every role", the Coder and Grapher skills restate the subagent half, and the Orchestrator skill gains the callout "Stuck Things Go to the User". Each entry that rewrites recorded text carries a `Supersedes:` line naming the v4, v4.1 or v4.2 block it replaces; entries with no new text only retire blocks. Entries first written for an earlier edit in this delta were updated in place rather than superseded ([Default — the v4.3 delta entries already recorded are updated in place](../discussion/aperas-skill.md#id/BlockNode:00CVKV9DPG005)).

### All four skills — "Aperas-repo insiders" callouts removed <a name='id/BlockNode:00CVJXQWNG002' class='aperas-anchor aperas-id'></a>

Supersedes: [v4 Base Insiders Callout](#id/BlockNode:00CS1593MG006) [v4 Orchestrator Insiders Callout](#id/BlockNode:00CS1593N001W) [v4 Coder Insiders Callout](#id/BlockNode:00CS1593N8019) [v4 Grapher Insiders Callout](#id/BlockNode:00CS1593NG013)

### aperas-coder & aperas-grapher — Read Input View uses the bare command <a name='id/BlockNode:00CVJXQWNG003' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.1 Coder Render Ask Command](#id/BlockNode:00CV2CFX78016) [v4.1 Grapher Render Ask Command](#id/BlockNode:00CV2CFX78023)

### aperas — Task Loop step 7, Orchestrator Verification <a name='id/BlockNode:00CVJXQWNG004' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.1 Orchestrator Verification](#id/BlockNode:00CV2CFX7000C)

- **Orchestrator Verification**: <a name='id/BlockNode:00CVJXQWNG005' class='aperas-anchor aperas-id'></a> Orchestrator checks the diff and test output directly, reading source, diffs and tests as needed to assess the result (`npm run verify` for code/engine changes; for skill-only tasks, strictly run `python3 skills/aperas/scripts/skill_drift.py` and `aperas check-links` as two separate commands, expecting drift to fail here naming the edited units until the Grapher records the delta at Step 8 — never run `npm run verify` on skill tasks).

### aperas — Thread Structure, `.threads/` graph-path callout <a name='id/BlockNode:00CVJXQWNG006' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.1 Threads Callout](#id/BlockNode:00CV2CFX7000D)

> [!IMPORTANT]
> **`.threads/` is a graph path, not a local directory**:
> `.threads/` is a graph node path rooted under `artifacts/.threads/` in `AperasKG/`. Projections under `artifacts/.threads/` are Git-ignored in `AperasKG`.
> There is no `.threads/` directory in the `Aperas/` code repository. Never run `ls .threads/` or `cat .threads/...`. Access threads strictly through graph commands (`aperas tree .threads/grapher.md`, `aperas show .threads/grapher.md`).

### aperas — Step 1 Thread Initialization CLI Recipes <a name='id/BlockNode:00CVJXQWNR001' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.1 Thread Initialization Recipes](#id/BlockNode:00CV2CFX7000F)

```bash
# 1. Inspect existing thread tree to locate the topic or root ID:
aperas tree .threads/grapher.md
# (To resolve the ArtifactNode ID if starting fresh: aperas show .threads/grapher.md)

# 2. Insert ## <topic> heading if it does not yet exist:
echo "## <topic-name>" | aperas insert <thread-root-id> --flush

# 3. Insert ### <task> heading under the topic:
echo "### <task-name>" | aperas insert <topic-heading-id> --flush

# 4. Insert #### Turn 1 heading under the task:
echo "#### Turn 1" | aperas insert <task-heading-id> --flush

# 5. Insert initial **Ask** with Freeflow citation under the turn heading:
cat << 'EOF' | aperas insert <turn-heading-id> --flush
- **Ask**: <what is wanted, in a sentence>
  - [<Freeflow decision>](../discussion/<topic>.md#id/BlockNode:<ID>) — why it matters here
EOF

# 6. Repeat for .threads/coder.md when opening coder turns.
```

### aperas — Path Resolution Rule <a name='id/BlockNode:00CVJXQWNR003' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.2 Resolution Rule](#id/BlockNode:00CV3K19P0007)

- Resolution Rule: <a name='id/BlockNode:00CVJXQWNR004' class='aperas-anchor aperas-id'></a> CLI paths resolve relative to `artifacts/` in `AperasKG/`, never against `$CWD` or code root (`aperas project discussion/foo.md` is correct; resolving `.threads/` against `$CWD` fails).

### aperas — Verification Scope, Skill-only changes <a name='id/BlockNode:00CVJXQWNR005' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.2 Skill-only changes](#id/BlockNode:00CV3K19P0009) [v4.1 Skill-only changes](#id/BlockNode:00CV2CFX7800K) [v4.1 Skill-only verify commands](#id/BlockNode:00CV2CFX7800M)

- **Skill-only changes**: <a name='id/BlockNode:00CVJXQWNR006' class='aperas-anchor aperas-id'></a> Strictly **NEVER** run `npm run verify`! Running full test suites on skill edits causes unnecessary hangs, compute waste, and test timeouts. Verify by running the two checks as separate commands:
  
  ```bash
  python3 skills/aperas/scripts/skill_drift.py   # expected to fail at Step 7, naming the edited units; passes after the Grapher's Step 8 records the delta
  aperas check-links
  ```

---

### aperas-coder — Every Invocation, bare commands in steps 3 to 6 <a name='id/BlockNode:00CVJXQWNR007' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.1 Coder Pipe Item](#id/BlockNode:00CV2CFX7801F) [v4.1 Coder Pipe Command](#id/BlockNode:00CV2CFX7801G) [v4.1 Coder Zoom Item](#id/BlockNode:00CV2CFX7801K) [v4.1 Coder Zoom Command](#id/BlockNode:00CV2CFX7801M) [v4.1 Coder Project Item](#id/BlockNode:00CV2CFX7801P) [v4.1 Coder Project Command](#id/BlockNode:00CV2CFX7801Q) [v4.1 Coder Verify Item](#id/BlockNode:00CV2CFX7801S) [v4.1 Coder Verify Command](#id/BlockNode:00CV2CFX7801T)

- Pipe both `- **Work**` and `- **Report**` in a single `insert` command positioned `--after <ask-id>`: <a name='id/BlockNode:00CVJXQWNR008' class='aperas-anchor aperas-id'></a>
  
  ```bash
  cat << 'EOF' | aperas insert <turn-id> --after <ask-id> --flush
  - **Work**: <approach in a sentence>
    - Subturn 1 (<focus>): <exact details, files inspected/changed, commands run, failure lines, results>
    - Subturn 2 (<focus>): <details>
  - **Report**: <outcome in a sentence>
    - [<node or file ref>](...) — <what changed, or what it shows>
    - **Question — <topic>**: <whatever the Ask left unsettled or unexpected code behaviors>
    - **Friction — <topic>**: <a mistake of your own, a tool-use problem, or a tool gap: workaround built, call that failed or hung>
  EOF
  ```
- Re-root your output view onto the newly inserted Report node ID:
  
  ```bash
  aperas zoom <report-id> --view <p>-coder-orchestrator --flush
  ```
- Project the updated thread back to the disk mirror (pipe `echo yes` to handle any overwrite prompts):
  
  ```bash
  echo yes | aperas project .threads/coder.md --flush
  ```
- Verify that your output view renders correctly: <a name='id/BlockNode:00CVJXQWNR00E' class='aperas-anchor aperas-id'></a>
  
  ```bash
  aperas tree --view <p>-coder-orchestrator
  ```

### aperas-grapher — Every Invocation, bare commands in steps 3 to 6 <a name='id/BlockNode:00CVJXQWNR00G' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.1 Grapher Pipe Item](#id/BlockNode:00CV2CFX7802A) [v4.1 Grapher Pipe Command](#id/BlockNode:00CV2CFX7802B) [v4.1 Grapher Zoom Item](#id/BlockNode:00CV2CFX7802E) [v4.1 Grapher Zoom Command](#id/BlockNode:00CV2CFX7802F) [v4.1 Grapher Project Item](#id/BlockNode:00CV2CFX7802H) [v4.1 Grapher Project Command](#id/BlockNode:00CV2CFX7802J) [v4.1 Grapher Verify Item](#id/BlockNode:00CV2CFX7802M) [v4.1 Grapher Verify Command](#id/BlockNode:00CV2CFX7802N)

- Pipe both `- **Work**` and `- **Report**` in a single `insert` command positioned `--after <ask-id>`: <a name='id/BlockNode:00CVJXQWNR00H' class='aperas-anchor aperas-id'></a>
  
  ```bash
  cat << 'EOF' | aperas insert <turn-id> --after <ask-id> --flush
  - **Work**: <approach in a sentence>
    - Subturn 1 (<focus>): <exact details, nodes unfolded/modified, traversal checks, results>
    - Subturn 2 (<focus>): <details>
  - **Report**: <outcome in a sentence>
    - [<node or doc ref>](...) — <what changed, or what it shows>
    - **Question — <topic>**: <whatever the Ask left unsettled or unexpected graph state>
    - **Friction — <topic>**: <a mistake of your own, a tool-use problem, or a tool gap: workaround built, call that failed or hung>
  EOF
  ```
- Re-root your output view onto the newly inserted Report node ID:
  
  ```bash
  aperas zoom <report-id> --view <p>-grapher-orchestrator --flush
  ```
- Project the updated thread back to the disk mirror (pipe `echo yes` to handle any overwrite prompts):
  
  ```bash
  echo yes | aperas project .threads/grapher.md --flush
  ```
- Verify that your output view renders correctly: <a name='id/BlockNode:00CVJXQWNR00Q' class='aperas-anchor aperas-id'></a>
  
  ```bash
  aperas tree --view <p>-grapher-orchestrator
  ```

### aperas-orchestrator — Aperas Memory Model <a name='id/BlockNode:00CVJXQWNR00S' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.1 Aperas Memory Model](#id/BlockNode:00CV2CFX7800R)

- **Aperas Memory Model**: <a name='id/BlockNode:00CVJXQWNR00T' class='aperas-anchor aperas-id'></a> The Apeiron graph and `.threads/{role}.md` are the working memory, not the LLM's conversation history. Context is recovered cleanly at the start of each turn through the view (`aperas tree --view <p>-orchestrator-<role>`) and the thread.

### aperas-orchestrator — Verification Protocol, Skill-only changes <a name='id/BlockNode:00CVJXQWNR00V' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.1 Orchestrator Skill-only changes](#id/BlockNode:00CV2CFX7800Y) [v4.1 Orchestrator Skill-only verify commands](#id/BlockNode:00CV2CFX7800Z)

- **For Skill-only changes**: <a name='id/BlockNode:00CVJXQWNR00W' class='aperas-anchor aperas-id'></a> Strictly **DO NOT** run `npm run verify`. Instead, run:
  
  ```bash
  python3 skills/aperas/scripts/skill_drift.py
  aperas check-links
  ```
  
  Run them as two commands. `skill_drift.py` is expected to fail at Step 7, naming the edited units, because the Grapher has not yet recorded the delta; it is expected to pass after the Grapher's Step 8. Do not treat that failure as a Coder defect. Running `npm run verify` on skill modifications is a severe process violation that leads to test timeouts and compute waste.

### aperas — Status v4.3 <a name='id/BlockNode:00CVM2MEX8001' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.2 Base Status](#id/BlockNode:00CV3K19NR003)

Status: <a name='id/BlockNode:00CVM2MEX8002' class='aperas-anchor aperas-id'></a> **v4.3** — Base skill for all Aperas roles.

### aperas-orchestrator — Status v4.3 <a name='id/BlockNode:00CVM2MEX8003' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.2 Orchestrator Status](#id/BlockNode:00CV3K19NR005)

Status: <a name='id/BlockNode:00CVM2MEX8004' class='aperas-anchor aperas-id'></a> **v4.3** — Orchestrator role skill.

### aperas-coder — Status v4.3 <a name='id/BlockNode:00CVM2MEX8005' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.2 Coder Status](#id/BlockNode:00CV3K19NR007)

Status: <a name='id/BlockNode:00CVM2MEX8006' class='aperas-anchor aperas-id'></a> **v4.3** — Coder role skill.

### aperas-grapher — Status v4.3 <a name='id/BlockNode:00CVM2MEX8007' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.2 Grapher Status](#id/BlockNode:00CV3K19NR009)

Status: <a name='id/BlockNode:00CVM2MEX8008' class='aperas-anchor aperas-id'></a> **v4.3** — Grapher role skill.

### aperas — Three Roles table, Orchestrator Reads cell <a name='id/BlockNode:00CVM2MEX8009' class='aperas-anchor aperas-id'></a>

Supersedes: [v4 Three Roles table](#id/BlockNode:00CS1593MR012)

| Role | Runs As | Writes | Reads |
|---|---|---|---|
| **Orchestrator** | Active session | `discussion` Freeflow, thread `**Ask**` nodes | Graph, threads, **and source code/diffs/tests to check, assess or review a result or claim** |
| **Grapher** | Subagent | Everything else in graph (deep read/write, promotions, thread lifecycle) | Graph, thread reports |
| **Coder** | Subagent | Source code, `.threads/coder.md` | Source code, graph context |

### aperas — Orchestrator Role Gate <a name='id/BlockNode:00CVM2MEX800B' class='aperas-anchor aperas-id'></a>

Supersedes: [v4 Base Orchestrator Role Gate](#id/BlockNode:00CS1593MR013)

> [!CRITICAL]
> **Orchestrator Role Gate**:
> **NEVER START WITH** surveying or modifying source code when a task begins. Always delegate initial graph and code surveys to the Grapher and Coder subagents.
> The Orchestrator may read source code, git diffs, and test outputs to check, assess or review a result or claim (a report, a diff, a change's scope), as in Step 7 of the task loop. Mapping code behaviour stays with the Coder.

### aperas — Thread Structure template, Question and Friction lead-ins <a name='id/BlockNode:00CVM2MEX800D' class='aperas-anchor aperas-id'></a>

Supersedes: [v4 Thread Structure template](#id/BlockNode:00CS1593MR01G)

```markdown
# Grapher thread                              ← H1: role thread root (in fresh thread)
## <topic>                                   ← H2: named by the user
### <task>                                   ← H3: set by the orchestrator
#### Turn <n>                                ← H4: one exchange with the orchestrator
- **Ask**: <what is wanted, in a sentence>   ← orchestrator; root of <p>-orchestrator-grapher
  - [<argument>](../design/x.md#id/BlockNode:…) — why it matters here
- **Work**: <the approach, in a line>        ← subagent; subturns nested under it
  - <subturn 1: batch progress and exact tool results>
  - <subturn 2: files inspected, lines, failure output>
- **Report**: <the outcome, in a sentence>   ← subagent; root of <p>-grapher-orchestrator
  - [<changed or found node>](…) — what changed, or what it shows
  - **Question — <topic>**: <whatever the Ask left unsettled>
  - **Question — <other topic>**: <a second one, if the Ask left more than one open>
  - **Friction — <topic>**: <a mistake of your own, a tool-use problem, or a tool gap: a workaround built, a call that failed or hung>
  - **Friction — <other topic>**: <a second one, if the turn hit more than one>
```

### aperas — Core Thread Disciplines, Record friction and Ask back <a name='id/BlockNode:00CVM2MEX800F' class='aperas-anchor aperas-id'></a>

Supersedes: [v4 Record friction](#id/BlockNode:00CS1593MR01M) [v4 Ask back instead of guessing](#id/BlockNode:00CS1593MR01N)

- **Record friction**: <a name='id/BlockNode:00CVM2MEX800G' class='aperas-anchor aperas-id'></a> Record any trouble the turn meets (your own mistakes, tool-use problems, tool gaps, workarounds, retries, failed calls) under `**Friction — <topic>**` lead-ins. A Report with more than one Question or Friction entry gives each its own topic, because identical lead-ins collide on slug generation.
- **Ask back instead of guessing**: <a name='id/BlockNode:00CVM2MEX800H' class='aperas-anchor aperas-id'></a> Not only against the Ask, but for **anything unsure during execution** — unexpected code behaviors, conflicting requirements or evidence, missing schemas/dependencies, architectural trade-offs, or unexpected tool failures — the subagent **must stop and ask back** via a `**Question — <topic>**` in its Report rather than making speculative assumptions. Guessing wastes full round trips and creates technical debt.

### aperas-orchestrator — Orchestrator Role Gate <a name='id/BlockNode:00CVM2MEX800J' class='aperas-anchor aperas-id'></a>

Supersedes: [v4 Orchestrator Role Gate](#id/BlockNode:00CS1593N0024)

> [!CRITICAL]
> **Orchestrator Role Gate**:
> **NEVER START WITH** surveying or modifying source code when a task begins.
> When the user asks to fix a bug, explore an issue, or write code, **DO NOT** inspect files or run tests yourself.
> Immediately route the survey and changes to the **Grapher** and **Coder** subagents.
> You may read source code, git diffs, and test outputs to check, assess or review a result or claim (a report, a diff, a change's scope), as in Step 7 of the task loop. Mapping code behaviour stays with the Coder.

### aperas-orchestrator — Recording User Exchanges, own trouble <a name='id/BlockNode:00CVM2MEX800M' class='aperas-anchor aperas-id'></a>

Supersedes: [v4 Record any friction yourself](#id/BlockNode:00CS1593N002P)

- Record any trouble you meet yourself (your own mistakes, tool-use problems, tool gaps) into Freeflow as well.

### aperas-orchestrator — Task Loop step 7, reading to check <a name='id/BlockNode:00CVM2MEX800P' class='aperas-anchor aperas-id'></a>

Supersedes: [v4 Execute the verification protocol](#id/BlockNode:00CS1593N8007)

- Execute the verification protocol (see section below), reading the diff, source and tests as needed to check the result.

### aperas-orchestrator — Verification Protocol, reading to check <a name='id/BlockNode:00CVM2MEX800R' class='aperas-anchor aperas-id'></a>

Supersedes: [v4 Step 7 verifying the Coder's work](#id/BlockNode:00CS1593N800P)

In Step 7, verifying the Coder's work is the Orchestrator's responsibility. You may read source code, diffs and tests to check, assess or review a result or claim (a report, a diff, a change's scope):

### aperas-coder — Ask Back When Unsure, Question lead-in carries a topic <a name='id/BlockNode:00CVM2Q9Z8001' class='aperas-anchor aperas-id'></a>

Supersedes: [v4 Stop and formulate a Question](#id/BlockNode:00CS1593NG00C) [v4 Report Format for Questions](#id/BlockNode:00CS1593NG00K)

Stop and formulate a `**Question — <topic>**` in your Report rather than making assumptions if:

```markdown
- **Report**: <Summary of progress so far>
  - **Question — <topic>**: <What you found, why it blocks, and the options considered>
```

End the turn with completed subturns recorded and staged. Never proceed with a speculative choice "to save a turn."

### aperas-coder — Operational Invariants, Never omit subturns <a name='id/BlockNode:00CVM2Q9Z8005' class='aperas-anchor aperas-id'></a>

Supersedes: [v4 Never omit subturns](#id/BlockNode:00CS1593NG00X)

- **Never omit subturns**: <a name='id/BlockNode:00CVM2Q9Z8006' class='aperas-anchor aperas-id'></a> Results and friction (your own mistakes, tool-use problems, tool gaps) not captured in subturns are permanently lost to subsequent turns.

### aperas-grapher — Filing Turn, tool gaps versus own friction <a name='id/BlockNode:00CVM2Q9Z8007' class='aperas-anchor aperas-id'></a>

Supersedes: [v4 File every tool gap](#id/BlockNode:00CS1593NG028)

- File each real tool gap reported by either role under the appropriate tool issue; own mistakes and tool-use problems stay in the task's Freeflow.

### aperas-grapher — Skill Drift Verification, Status entries and the guard <a name='id/BlockNode:00CVM2Q9Z8009' class='aperas-anchor aperas-id'></a>

A delta titled vN needs one `Status` entry per skill whose `Status:` line moved, `skill_drift.py` fails when the newest delta's version differs from the `Status:` lines, and a mismatch is a Question to the orchestrator.

### aperas — Task Loop steps 5, 8 and 9, promotion timing <a name='id/BlockNode:00CVMNK1CR001' class='aperas-anchor aperas-id'></a>

Supersedes: [v4 Grapher Files Survey](#id/BlockNode:00CS1593MR019) [v4 Grapher Files Result](#id/BlockNode:00CS1593MR01C) [v4 Finishing Turn](#id/BlockNode:00CS1593MR01D)

- **Grapher Files Survey**: <a name='id/BlockNode:00CVMNK1CR002' class='aperas-anchor aperas-id'></a> Grapher records Coder findings into graph, promoting defects and gaps to `issues/` in the same Filing Turn.
- **Grapher Files Result**: <a name='id/BlockNode:00CVMNK1CR003' class='aperas-anchor aperas-id'></a> Grapher records the result, promotes defects and gaps to `issues/`, marks issues resolved.
- **Finishing Turn**: <a name='id/BlockNode:00CVMNK1CR004' class='aperas-anchor aperas-id'></a> Repeat steps 6–8 as needed, then Grapher executes the finishing turn (recurring patterns to `concepts.md`, settled outcomes to design and history).

### aperas-coder — Operational Invariants, skill edits make drift fail <a name='id/BlockNode:00CVMNK1CR005' class='aperas-anchor aperas-id'></a>

- **Skill edits make `skill_drift.py` fail until the Grapher records the delta**: <a name='id/BlockNode:00CVMNK1CR006' class='aperas-anchor aperas-id'></a> after you edit skill files, `python3 skills/aperas/scripts/skill_drift.py` fails naming the added and dropped units. That is the expected sequence. Report which findings it names and do not try to clear it; recording the delta is the Grapher's work.

### aperas-grapher — Filing Turn, defects and gaps promoted in the turn <a name='id/BlockNode:00CVMNK1CR007' class='aperas-anchor aperas-id'></a>

Supersedes: [v4 Filing Turn record](#id/BlockNode:00CS1593NG025)

- Record findings into the task's `discussion` Freeflow. Promote a finding that is a defect or a gap to an `issues/` entry in this turn; promoting recurring patterns and settled outcomes waits for the Finishing Turn.

### aperas-grapher — Finishing Turn, Promote <a name='id/BlockNode:00CVMNK1CR009' class='aperas-anchor aperas-id'></a>

Supersedes: [v4 Promote](#id/BlockNode:00CS1593NR001)

- **Promote**: <a name='id/BlockNode:00CVMNK1CR00A' class='aperas-anchor aperas-id'></a> Move recurring patterns to `concepts.md` and settled outcomes to design and history with provenance at the origin (defects and gaps were already promoted to `issues/` in the Filing Turn).

### aperas-grapher — Recording a skill delta <a name='id/BlockNode:00CVMNK1CR00B' class='aperas-anchor aperas-id'></a>

- **Entry shape**: <a name='id/BlockNode:00CVMNK1CR00C' class='aperas-anchor aperas-id'></a> Each entry is a block holding the new skill text in full. The checker looks for each skill unit as a substring of the recorded text, and the delta root's own text is commentary that is never compared.
- **Replacing a unit**: <a name='id/BlockNode:00CVMNK1CR00D' class='aperas-anchor aperas-id'></a> Add a `Supersedes: [title](#id/BlockNode:…)` line to the entry. The checker strips that line before comparing and reads its `#id/` ids; one entry may name several ids. A block made only of `Supersedes:` lines removes a unit with no replacement.
- **Version label**: <a name='id/BlockNode:00CVMNK1CR00E' class='aperas-anchor aperas-id'></a> It is the first `vN.N` in the delta's title.
- **40-character limit**: <a name='id/BlockNode:00CVMNK1CR00F' class='aperas-anchor aperas-id'></a> Skill units of 40 characters or fewer are skipped, so they can be neither recorded nor checked; the `Status:` guard covers the `Status:` lines separately.
- **Order of work**: <a name='id/BlockNode:00CVMNK1CR00G' class='aperas-anchor aperas-id'></a> The Coder edits the file and drift fails, listing the added and dropped units (truncated to 100 and 80 characters). Match each added unit to the dropped unit it replaces, record the delta, and re-run until the exit status is 0 with 0 Status, 0 added and 0 dropped findings.
- **Unreleased or released**: <a name='id/BlockNode:00CVMNK1CR00H' class='aperas-anchor aperas-id'></a> Update the entries of an unreleased delta in place; supersede the entries of a released delta.

### aperas-orchestrator — Task Loop steps 5, 8 and 9 <a name='id/BlockNode:00CVMNK1CR00J' class='aperas-anchor aperas-id'></a>

Supersedes: [v4 Step 5 Ask](#id/BlockNode:00CS1593N8001) [v4 Step 8 Ask](#id/BlockNode:00CS1593N8009) [v4 Step 9 dispatch](#id/BlockNode:00CS1593N800D)

- Write an **Ask** in `.threads/grapher.md` to file the Coder's survey findings into the graph (defects and gaps become `issues/` entries in that Filing Turn).
- Write an **Ask** in `.threads/grapher.md` to record the result, promote defects and gaps to `issues/`, record the resolved issue, update backlinks, and project docs.
- Dispatch `aperas-grapher` for the finishing turn (promoting recurring patterns to `concepts.md` and settled outcomes to design and history, dashboard update, link checks, staging).

### aperas-orchestrator — Verification Protocol, Record Verification Findings <a name='id/BlockNode:00CVMNK1CR00P' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.1 Document that the diff and tests were inspected](#id/BlockNode:00CV2CFX78011)

- Document that you inspected the diff and the checks and that the results match expectations (for a skill-only task, `skill_drift.py` names exactly the edited units and `aperas check-links` is clean), citing the file paths and check status.

### aperas — Core Thread Disciplines, One minute is the limit <a name='id/BlockNode:00CVPXK90G001' class='aperas-anchor aperas-id'></a>

- **One minute is the limit on anything that does not answer, for every role**: <a name='id/BlockNode:00CVPXK90G002' class='aperas-anchor aperas-id'></a> No agent waits, polls or retries more than one minute in total on a command, service or process that is not answering. After that minute it stops trying harder and reports to its upline: a subagent records the trouble as a `**Friction — <topic>**` entry and ends its turn with a `**Question — <topic>**` to the orchestrator; the orchestrator reports to the user, and may keep waiting only after telling the user. The orientation is to not try hard on something that seems stuck and to bubble it up. A subagent that finds the service down ends its turn and does not restart it, because the orchestrator owns the service; a restart or kill of the service is for the user to approve.

### aperas-coder — Operational Invariants, Never wait on a silent command <a name='id/BlockNode:00CVPXK90G003' class='aperas-anchor aperas-id'></a>

- **Never wait on a silent command beyond one minute**: <a name='id/BlockNode:00CVPXK90G004' class='aperas-anchor aperas-id'></a> If a command, the service or a test run does not answer, wait, poll or retry no more than one minute in total, then record a `**Friction — <topic>**` entry and end the turn with a `**Question — <topic>**`. If the service is down, end the turn and do not restart it; the orchestrator owns the service.

### aperas-grapher — Every Invocation, Never wait on a silent command <a name='id/BlockNode:00CVPXK90R000' class='aperas-anchor aperas-id'></a>

> **Rule**: Never wait on a silent command beyond one minute. If a graph command, the service or a projection does not answer, wait, poll or retry no more than one minute in total, then record a `**Friction — <topic>**` entry and end the turn with a `**Question — <topic>**`. If the service is down, end the turn and do not restart it; the orchestrator owns the service.

### aperas-orchestrator — What You Do NOT Do Initially, Stuck Things Go to the User <a name='id/BlockNode:00CVQ4MKH0001' class='aperas-anchor aperas-id'></a>

> [!IMPORTANT]
> **Stuck Things Go to the User**:
> Your upline is the user. When a subagent hand-off, command, service or test run has not answered after one minute, stop trying harder and report it to the user. You may keep waiting only after telling the user, and a restart or kill of the service is for the user to approve.

### aperas-orchestrator — Why Stateless Dispatch is Mandatory, Preventing Transcript Bloat <a name='id/BlockNode:00CVRWHQ8G001' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.1 Preventing Transcript Bloat](#id/BlockNode:00CV2CFX7800S)

- **Preventing Transcript Bloat**: <a name='id/BlockNode:00CVRWHQ8G002' class='aperas-anchor aperas-id'></a> Reusing subagent conversation sessions (e.g. via `send_message` in Antigravity or `SendMessage` in Claude Code) appends turns together, resulting in bloated transcripts (200+ steps, 250+ KB) dragging stale logs, failed tool attempts, and degraded reasoning into subsequent turns.

### aperas-orchestrator — Harness Tool Mappings, Claude Code <a name='id/BlockNode:00CVRWHQ8R000' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.1 Claude Code Task mapping](#id/BlockNode:00CV2CFX7800V)

- **Claude Code**: <a name='id/BlockNode:00CVRWHQ8R001' class='aperas-anchor aperas-id'></a> Call `Agent` (the tool formerly named `Task`) for every turn. **NEVER** use `SendMessage` across distinct turns: it resumes a finished subagent with its whole conversation, which is what Antigravity's `send_message` does. A note to a running subagent within the same turn is fine and reaches it between its tool calls.

## v4.4 additions — delta on the v4 snapshot <a name='id/BlockNode:00D1DA0Q18001' class='aperas-anchor aperas-id'></a>

Records the v4.4 edits to the four skills: the verification text that follows the new test structure, requested in [the user's request for the threshold rule](../discussion/aperas-skill.md#id/BlockNode:00D1B662PR001), settled in [the settled design](../discussion/aperas-skill.md#id/BlockNode:00D1D2MKVR001) and checked in [the skill verification and what drift shows](../discussion/aperas-skill.md#id/BlockNode:00D1D8WCV0001). A code task runs the `commit` suite through `npm run verify`, the tests of a change through `--group` and `--suite essential`, and never the legacy suite unless the user asks; the base skill states it in Step 7 and in Verification Scope, the Orchestrator and Coder skills restate it, the Coder skill adds the rule for new tests, and the four `Status:` lines move to v4.4 with one `Status` entry per skill. Each entry that rewrites recorded text carries a `Supersedes:` line naming the block it replaces; the two Coder bullets that state new rules replace nothing.

### aperas — Status v4.4 <a name='id/BlockNode:00D1DA0Q18002' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.3 Base Status](#id/BlockNode:00CVM2MEX8002)

Status: <a name='id/BlockNode:00D1DA0Q18003' class='aperas-anchor aperas-id'></a> **v4.4** — Base skill for all Aperas roles.

### aperas-orchestrator — Status v4.4 <a name='id/BlockNode:00D1DA0Q18004' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.3 Orchestrator Status](#id/BlockNode:00CVM2MEX8004)

Status: <a name='id/BlockNode:00D1DA0Q18005' class='aperas-anchor aperas-id'></a> **v4.4** — Orchestrator role skill.

### aperas-coder — Status v4.4 <a name='id/BlockNode:00D1DA0Q18006' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.3 Coder Status](#id/BlockNode:00CVM2MEX8006)

Status: <a name='id/BlockNode:00D1DA0Q18007' class='aperas-anchor aperas-id'></a> **v4.4** — Coder role skill.

### aperas-grapher — Status v4.4 <a name='id/BlockNode:00D1DA0Q18008' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.3 Grapher Status](#id/BlockNode:00CVM2MEX8008)

Status: <a name='id/BlockNode:00D1DA0Q18009' class='aperas-anchor aperas-id'></a> **v4.4** — Grapher role skill.

### aperas — Task Loop step 7, Orchestrator Verification <a name='id/BlockNode:00D1DA0Q1800A' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.3 Orchestrator Verification](#id/BlockNode:00CVJXQWNG005)

- **Orchestrator Verification**: <a name='id/BlockNode:00D1DA75SG001' class='aperas-anchor aperas-id'></a> Orchestrator checks the diff and test output directly, reading source, diffs and tests as needed to assess the result (`npm run verify` for code/engine changes, which runs the `commit` suite; for skill-only tasks, strictly run `python3 skills/aperas/scripts/skill_drift.py` and `aperas check-links` as two separate commands, expecting drift to fail here naming the edited units until the Grapher records the delta at Step 8 — never run `npm run verify` on skill tasks).

### aperas — Verification Scope, Code/Engine changes <a name='id/BlockNode:00D1DA0Q1800D' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.2 Code/Engine changes](#id/BlockNode:00CV3K19P0008)

- **Code/Engine changes** (run from `monorepo/`): <a name='id/BlockNode:00D1DA0Q1800E' class='aperas-anchor aperas-id'></a>
  
  - After an edit, run the tests of what you changed with `npm run verify -- --group <area>` and `npm run verify -- --suite essential` (seconds).
  - Before handing a code change back, and at Step 7, run `npm run verify`, which runs the `commit` suite and is expected to finish in under a minute; the reporter prints a warning once the run is past a minute.
  - If the `commit` suite passes a minute, stop and report to the user: the suite has outgrown its budget and needs a split. Do not keep waiting.
  - Never run `npm run verify:legacy` or `verify:legacy:slow` unless the user asks for it: <a name='id/BlockNode:00D1DA0Q1800J' class='aperas-anchor aperas-id'></a> it runs the old one-function suite against a real-size store in one process and takes about 24 minutes.
  - A new test is a standalone `<name>.test.ts` file in a group directory under `monorepo/packages/cli/src/tests/`, named in a suite under `suites/`, never added to the legacy files.

### aperas-orchestrator — Verification Protocol, Code/Engine changes <a name='id/BlockNode:00D1DA0Q1800M' class='aperas-anchor aperas-id'></a>

Supersedes: [v4 For Code/Engine changes](#id/BlockNode:00CV2CFX7800X)

- **For Code/Engine changes**: <a name='id/BlockNode:00D1DA0Q1800N' class='aperas-anchor aperas-id'></a> Execute `npm run verify` from `monorepo/`, which runs the `commit` suite and is expected to finish in under a minute; the reporter prints a warning once the run is past a minute.
    If the `commit` suite passes a minute, stop and report to the user: the suite has outgrown its budget and needs a split. Do not keep waiting.
    Never run `npm run verify:legacy` or `verify:legacy:slow` unless the user asks for it: it takes about 24 minutes.

### aperas-coder — Every Invocation, Execute Work verification <a name='id/BlockNode:00D1DA0Q1800P' class='aperas-anchor aperas-id'></a>

Supersedes: [v4 Run tests or verification commands](#id/BlockNode:00CV2CFX7801C)

- Run tests or verification commands: <a name='id/BlockNode:00D1DA0Q1800Q' class='aperas-anchor aperas-id'></a> after an edit, `npm run verify -- --group <area>` and `npm run verify -- --suite essential` (from `monorepo/`, seconds); before handing a code change back, `npm run verify`, which runs the `commit` suite (see *Operational Invariants*).

### aperas-coder — Operational Invariants, Verify before handing back and New tests <a name='id/BlockNode:00D1DA0Q1800R' class='aperas-anchor aperas-id'></a>

- **Verify before handing back, never the legacy suite**: <a name='id/BlockNode:00D1DA0Q1800S' class='aperas-anchor aperas-id'></a> Run `npm run verify` (from `monorepo/`) before handing a code change back; it runs the `commit` suite and is expected to finish in under a minute, and the reporter prints a warning once the run is past a minute. If the `commit` suite passes a minute, stop and report to the user with a `**Question — <topic>**`: the suite has outgrown its budget and needs a split. Never run `npm run verify:legacy` or `verify:legacy:slow` unless the user asks for it; it takes about 24 minutes.
- **New tests**: <a name='id/BlockNode:00D1DA0Q1800T' class='aperas-anchor aperas-id'></a> A new test is a standalone `<name>.test.ts` file in a group directory under `monorepo/packages/cli/src/tests/`, named in a suite under `suites/`, never added to the legacy files.

## v4.5 additions — delta on the v4 snapshot <a name='id/BlockNode:00D1EDH18G001' class='aperas-anchor aperas-id'></a>

Records the v4.5 edits to the four skills: the verification text that follows the built suites, requested in [the verification and the end of the emergency](../discussion/aperas-skill.md#id/BlockNode:00D1EC4X6R001), with the built facts and measured times in [the batch 3 verification](../discussion/aperas-skill.md#id/BlockNode:00D1E46B40000), [the adjustments](../discussion/aperas-skill.md#id/BlockNode:00D1E7VPB0001) and [the round trip split](../discussion/aperas-skill.md#id/BlockNode:00D1EAZSRG001). A code task runs the `commit` suite through `npm run verify` (a budget of 60 seconds), the tests of a change through `--group` and `--suite essential` (a budget of 5 seconds), and the `demand` suite only when the user asks; the legacy suite is gone from the text. The base skill states it in Verification Scope, the Orchestrator and Coder skills restate it, and the four `Status:` lines move to v4.5 with one `Status` entry per skill. Each entry that rewrites text recorded in [the v4.4 delta](#id/BlockNode:00D1DA0Q18001) carries a `Supersedes:` line naming the blocks it replaces.

### aperas — Status v4.5 <a name='id/BlockNode:00D1EDH18G002' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.4 Base Status](#id/BlockNode:00D1DA0Q18003)

Status: <a name='id/BlockNode:00D1EDH18G003' class='aperas-anchor aperas-id'></a> **v4.5** — Base skill for all Aperas roles.

### aperas-orchestrator — Status v4.5 <a name='id/BlockNode:00D1EDH18G004' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.4 Orchestrator Status](#id/BlockNode:00D1DA0Q18005)

Status: <a name='id/BlockNode:00D1EDH18G005' class='aperas-anchor aperas-id'></a> **v4.5** — Orchestrator role skill.

### aperas-coder — Status v4.5 <a name='id/BlockNode:00D1EDH18G006' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.4 Coder Status](#id/BlockNode:00D1DA0Q18007)

Status: <a name='id/BlockNode:00D1EDH18G007' class='aperas-anchor aperas-id'></a> **v4.5** — Coder role skill.

### aperas-grapher — Status v4.5 <a name='id/BlockNode:00D1EDH18G008' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.4 Grapher Status](#id/BlockNode:00D1DA0Q18009)

Status: <a name='id/BlockNode:00D1EDH18G009' class='aperas-anchor aperas-id'></a> **v4.5** — Grapher role skill.

### aperas — Verification Scope, Code/Engine changes <a name='id/BlockNode:00D1EDH18R000' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.4 After an edit](#id/BlockNode:00D1DA0Q1800F), [v4.4 Before handing a code change back](#id/BlockNode:00D1DA0Q1800G), [v4.4 If the commit suite passes a minute](#id/BlockNode:00D1DA0Q1800H), [v4.4 Never run the legacy suite](#id/BlockNode:00D1DA0Q1800J), [v4.4 A new test](#id/BlockNode:00D1DA0Q1800K)

- **Code/Engine changes** (run from `monorepo/`): <a name='id/BlockNode:00D1EDH18R001' class='aperas-anchor aperas-id'></a>
  
  - After an edit, run the tests of what you changed with `npm run verify -- --group <area>` and `npm run verify -- --suite essential` (a budget of 5 seconds).
  - Before handing a code change back, and at Step 7, run `npm run verify`, which runs the `commit` suite (a budget of 60 seconds); the reporter prints a warning once a run is past its suite's budget.
  - If the `commit` suite passes its budget, stop and report to the user: the suite has outgrown its budget and needs a split. Do not keep waiting.
  - `npm run verify -- --suite demand` runs the corpus checks on a copy of the real mirror; it takes more than a minute, has no budget and prints no warning, so run it only when the user asks for it.
  - A new test is a standalone `<name>.test.ts` file in a group directory under `monorepo/packages/cli/src/tests/`, named in a suite under `suites/`.

### aperas-orchestrator — Verification Protocol, Code/Engine changes <a name='id/BlockNode:00D1EDH18R007' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.4 For Code/Engine changes](#id/BlockNode:00D1DA0Q1800N)

- **For Code/Engine changes**: <a name='id/BlockNode:00D1EDH18R008' class='aperas-anchor aperas-id'></a> Execute `npm run verify` from `monorepo/`, which runs the `commit` suite (a budget of 60 seconds); the reporter prints a warning once a run is past its suite's budget.
      If the `commit` suite passes its budget, stop and report to the user: the suite has outgrown its budget and needs a split. Do not keep waiting.
      `npm run verify -- --suite demand` runs the corpus checks on a copy of the real mirror and takes more than a minute, with no budget and no warning; run it only when the user asks for it.

### aperas-coder — Every Invocation, Execute Work verification <a name='id/BlockNode:00D1EDH18R009' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.4 Run tests or verification commands](#id/BlockNode:00D1DA0Q1800Q)

- Run tests or verification commands: <a name='id/BlockNode:00D1EDH18R00A' class='aperas-anchor aperas-id'></a> after an edit, `npm run verify -- --group <area>` and `npm run verify -- --suite essential` (from `monorepo/`, a budget of 5 seconds); before handing a code change back, `npm run verify`, which runs the `commit` suite (see *Operational Invariants*).

### aperas-coder — Operational Invariants, Verify before handing back and New tests <a name='id/BlockNode:00D1EDH18R00B' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.4 Verify before handing back, never the legacy suite](#id/BlockNode:00D1DA0Q1800S), [v4.4 New tests](#id/BlockNode:00D1DA0Q1800T)

- **Verify before handing back**: <a name='id/BlockNode:00D1EDH18R00C' class='aperas-anchor aperas-id'></a> Run `npm run verify` (from `monorepo/`) before handing a code change back; it runs the `commit` suite (a budget of 60 seconds), and the reporter prints a warning once a run is past its suite's budget. If the `commit` suite passes its budget, stop and report to the user with a `**Question — <topic>**`: the suite has outgrown its budget and needs a split. `npm run verify -- --suite demand` runs the corpus checks on a copy of the real mirror and takes more than a minute, with no budget and no warning; run it only when the user asks for it.
- **New tests**: <a name='id/BlockNode:00D1EDH18R00D' class='aperas-anchor aperas-id'></a> A new test is a standalone `<name>.test.ts` file in a group directory under `monorepo/packages/cli/src/tests/`, named in a suite under `suites/`.

## v4.6 additions — delta on the v4 snapshot <a name='id/BlockNode:00D1FJW728001' class='aperas-anchor aperas-id'></a>

Records the v4.6 edits to the skills: the rule that every Work begins with a subturn recording the path of the agent's own transcript, decided in [the user's decision to raise the thread cap and record the transcript path](../discussion/aperas-skill.md#id/BlockNode:00D1FFV2FR001) and checked in [the verification of the thread cap and the transcript-path rule](../discussion/aperas-skill.md#id/BlockNode:00D1FHX5MG001). The base skill states the rule in the thread-structure template and in Core Thread Disciplines, with the Claude Code method (an `echo` of a unique marker in one call, then a `grep -lF` for it in the next) and an Antigravity line that says no method is recorded yet; the Coder and Grapher skills add one `**Transcript**` line to their turn templates. The `Status:` lines of all four skills (the base, Orchestrator, Coder and Grapher skills) move to v4.6, with four `Status` entries, one per skill; the Orchestrator skill's `Status:` line moved with no other change in its text, because the base rule covers how a later agent reads a transcript. Each entry that rewrites text recorded in an earlier delta carries a `Supersedes:` line naming the blocks it replaces.

### aperas — Status v4.6 <a name='id/BlockNode:00D1FJZBM0001' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.5 Base Status](#id/BlockNode:00D1EDH18G003)

Status: <a name='id/BlockNode:00D1FJZBM0002' class='aperas-anchor aperas-id'></a> **v4.6** — Base skill for all Aperas roles.

### aperas-coder — Status v4.6 <a name='id/BlockNode:00D1FK2RD8001' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.5 Coder Status](#id/BlockNode:00D1EDH18G007)

Status: <a name='id/BlockNode:00D1FK2RD8002' class='aperas-anchor aperas-id'></a> **v4.6** — Coder role skill.

### aperas-grapher — Status v4.6 <a name='id/BlockNode:00D1FKJDRR001' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.5 Grapher Status](#id/BlockNode:00D1EDH18G009)

Status: <a name='id/BlockNode:00D1FKJDRR002' class='aperas-anchor aperas-id'></a> **v4.6** — Grapher role skill.

### aperas-orchestrator — Status v4.6 <a name='id/BlockNode:00D1FQQB0R001' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.5 Orchestrator Status](#id/BlockNode:00D1EDH18G005)

Status: <a name='id/BlockNode:00D1FQQB0R002' class='aperas-anchor aperas-id'></a> **v4.6** — Orchestrator role skill.

### aperas — Thread Structure template, Transcript subturn <a name='id/BlockNode:00D1FM50K8001' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.3 Thread Structure template](#id/BlockNode:00CVM2MEX800E)

```markdown
# Grapher thread                              ← H1: role thread root (in fresh thread)
## <topic>                                   ← H2: named by the user
### <task>                                   ← H3: set by the orchestrator
#### Turn <n>                                ← H4: one exchange with the orchestrator
- **Ask**: <what is wanted, in a sentence>   ← orchestrator; root of <p>-orchestrator-grapher
  - [<argument>](../design/x.md#id/BlockNode:…) — why it matters here
- **Work**: <the approach, in a line>        ← subagent; subturns nested under it
  - **Transcript**: <harness>: <path>         ← first subturn: the path of your own transcript
  - <subturn 1: batch progress and exact tool results>
  - <subturn 2: files inspected, lines, failure output>
- **Report**: <the outcome, in a sentence>   ← subagent; root of <p>-grapher-orchestrator
  - [<changed or found node>](…) — what changed, or what it shows
  - **Question — <topic>**: <whatever the Ask left unsettled>
  - **Question — <other topic>**: <a second one, if the Ask left more than one open>
  - **Friction — <topic>**: <a mistake of your own, a tool-use problem, or a tool gap: a workaround built, a call that failed or hung>
  - **Friction — <other topic>**: <a second one, if the turn hit more than one>
```

### aperas — Core Thread Disciplines, Record your transcript first <a name='id/BlockNode:00D1FM8NJ0001' class='aperas-anchor aperas-id'></a>

- **Record your transcript first**: <a name='id/BlockNode:00D1FM8NJ0002' class='aperas-anchor aperas-id'></a> The first subturn of every Work is `**Transcript**: <harness>: <path>`, the path of your own transcript file, so a later agent can look up a detail your Report left out. If you cannot find the path, record `**Transcript**: <harness>: not found` with what you tried, once, so nobody searches again. A later agent that needs a detail searches that file with `grep` or `jq` for the detail and never reads the whole file: a transcript is large and can overflow the context.
  
  - **Claude Code**: <a name='id/BlockNode:00D1FM8NJ0003' class='aperas-anchor aperas-id'></a> Run `echo "TRANSCRIPT_$(date +%s%N)"` in one tool call, then in the next call run `grep -lF <the printed marker> ~/.claude/projects/*/"$CLAUDE_CODE_SESSION_ID"/subagents/*.jsonl`; the one file it names is yours, because only your transcript holds your marker. `CLAUDE_CODE_SESSION_ID` names the session that dispatched you, not you, and the file name `agent-<id>.jsonl` is not in any environment variable, so the marker is how you find it. The newest file by modification time is not reliable with several subagents running. The main session's transcript is `~/.claude/projects/*/"$CLAUDE_CODE_SESSION_ID".jsonl`.
  - **Antigravity**: <a name='id/BlockNode:00D1FM8NJ0004' class='aperas-anchor aperas-id'></a> No method is recorded yet; try what the harness offers once and record the result.

### aperas-coder — Every Invocation, Transcript line in the Work and Report template <a name='id/BlockNode:00D1FMCWF8001' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.3 Coder Pipe Work and Report block](#id/BlockNode:00CVJXQWNR009)

- Pipe both `- **Work**` and `- **Report**` in a single `insert` command positioned `--after <ask-id>`: <a name='id/BlockNode:00D1FMCWF8002' class='aperas-anchor aperas-id'></a>
  
  ```bash
  cat << 'EOF' | aperas insert <turn-id> --after <ask-id> --flush
  - **Work**: <approach in a sentence>
    - **Transcript**: <harness>: <path of your own transcript, or `not found` with what you tried>
    - Subturn 1 (<focus>): <exact details, files inspected/changed, commands run, failure lines, results>
    - Subturn 2 (<focus>): <details>
  - **Report**: <outcome in a sentence>
    - [<node or file ref>](...) — <what changed, or what it shows>
    - **Question — <topic>**: <whatever the Ask left unsettled or unexpected code behaviors>
    - **Friction — <topic>**: <a mistake of your own, a tool-use problem, or a tool gap: workaround built, call that failed or hung>
  EOF
  ```

### aperas-grapher — Every Invocation, Transcript line in the Work and Report template <a name='id/BlockNode:00D1FMGCFG001' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.3 Grapher Pipe Work and Report block](#id/BlockNode:00CVJXQWNR00J)

- Pipe both `- **Work**` and `- **Report**` in a single `insert` command positioned `--after <ask-id>`: <a name='id/BlockNode:00D1FMGCFG002' class='aperas-anchor aperas-id'></a>
  
  ```bash
  cat << 'EOF' | aperas insert <turn-id> --after <ask-id> --flush
  - **Work**: <approach in a sentence>
    - **Transcript**: <harness>: <path of your own transcript, or `not found` with what you tried>
    - Subturn 1 (<focus>): <exact details, nodes unfolded/modified, traversal checks, results>
    - Subturn 2 (<focus>): <details>
  - **Report**: <outcome in a sentence>
    - [<node or doc ref>](...) — <what changed, or what it shows>
    - **Question — <topic>**: <whatever the Ask left unsettled or unexpected graph state>
    - **Friction — <topic>**: <a mistake of your own, a tool-use problem, or a tool gap: workaround built, call that failed or hung>
  EOF
  ```

## v4.7 additions — delta on the v4 snapshot <a name='id/BlockNode:00D4PMGJJR001' class='aperas-anchor aperas-id'></a>

Records the v4.7 edits to the skills: the stopgap for [the move's stdin hang, a third time](../discussion/core.md#id/BlockNode:00D4PDAWZ8001), decided by the user, with [the coder's three questions, decided](../discussion/core.md#id/BlockNode:00D4PHZBV8001), against [the move that waits on standard input](../issues/core.md#id/BlockNode:00D2PVVMWG001). Every move recipe ends in `< /dev/null`, with the reason: a move reads standard input to its end, and a harness can leave it open. The base skill carries it in its quick-reference row and in a new move line in its command patterns, and the Grapher skill in its two move recipes (step 3 of the edit loop and *Move nodes cleanly*). The `Status:` lines of all four skills (the base, Orchestrator, Coder and Grapher skills) move to v4.7, with four `Status` entries, one per skill; the Coder and Orchestrator skills have no move recipe, so only their `Status:` lines moved. `skills/aperas/references/mechanics.md` goes from v4.2 to v4.7, the skill release it ships with, and gains a section, *Moving a Node (`insert` with No Body)*. The drift check reads only the `SKILL.md` files, and a recorded block absent from them reads as dropped, so the reference's text is recorded here, in the delta's commentary, as it has been since its extraction in v4.2: `aperas insert <node-id> --after <anchor-id>` (or `--before <anchor-id>`) with no body moves the existing node next to the anchor, keeping its ID, backlinks and history, and the anchor's parent becomes the node's new parent; the recipe is `aperas insert <node-id> --after <anchor-id> --flush < /dev/null`; and its one rule, **Close standard input**, says that a move reads standard input to its end before acting, and a harness can leave standard input open, so a move without `< /dev/null` can wait on it indefinitely. No in-place promote recipe appears in the skills or the reference, so none changed. Each entry that rewrites text recorded in an earlier delta or the v4 snapshot carries a `Supersedes:` line naming the blocks it replaces.

### aperas — Status v4.7 <a name='id/BlockNode:00D4PMGJJR002' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.6 Base Status](#id/BlockNode:00D1FJZBM0002)

Status: <a name='id/BlockNode:00D4PMGJJR003' class='aperas-anchor aperas-id'></a> **v4.7** — Base skill for all Aperas roles.

### aperas-coder — Status v4.7 <a name='id/BlockNode:00D4PMGJJR004' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.6 Coder Status](#id/BlockNode:00D1FK2RD8002)

Status: <a name='id/BlockNode:00D4PMGJJR005' class='aperas-anchor aperas-id'></a> **v4.7** — Coder role skill.

### aperas-grapher — Status v4.7 <a name='id/BlockNode:00D4PMGJJR006' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.6 Grapher Status](#id/BlockNode:00D1FKJDRR002)

Status: <a name='id/BlockNode:00D4PMGJJR007' class='aperas-anchor aperas-id'></a> **v4.7** — Grapher role skill.

### aperas-orchestrator — Status v4.7 <a name='id/BlockNode:00D4PMGJJR008' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.6 Orchestrator Status](#id/BlockNode:00D1FQQB0R002)

Status: <a name='id/BlockNode:00D4PMGJJR009' class='aperas-anchor aperas-id'></a> **v4.7** — Orchestrator role skill.

### aperas — Quick Syntax & Command Reference, the move row <a name='id/BlockNode:00D4PMGJJR00A' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.2 Quick Syntax table](#id/BlockNode:00CV3K19P0004)

| Operation | Command Pattern | Key Rule / Note |
|---|---|---|
| **Peek / View** | `aperas unfold <ref> [--view <n>]` / `tree` | Peek node or render structured view lens |
| **Inspect State** | `aperas show <ref> [--text]` / `backlinks` | Exact stored text, full record, or dependents |
| **Insert Turn** | `cat turn.md \| aperas insert <id> --after <a>`| Pipes markdown AST subtree after anchor child |
| **Zoom View** | `aperas zoom <id> --view <name> --flush` | Re-roots view onto current Ask or Report |
| **Update Node** | `echo "text" \| aperas update <id> [--text-only]`| `--text-only` preserves kids; bare tombstones |
| **Insert / Reposition**| `aperas insert <par> [--after <sib>]` | Bullet `- ` inserts; no body and `< /dev/null` moves node |
| **Sweep / Service** | `aperas check-links` / `service restart` | Sweeps internal links; restarts daemon |

### aperas — Common Command Patterns, the move line <a name='id/BlockNode:00D4PMGJJR00C' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.2 Common Command Patterns](#id/BlockNode:00CV3K19P0005)

```bash
aperas unfold <ref> [--view <name>]                          # Peek node or unfold into view
aperas tree --view <name>                                    # Render structured lens of view
cat turn.md | aperas insert <turn-id> --after <ask> --flush  # Insert Work + Report tree
aperas zoom <id> --view <name> --flush                       # Re-root view onto Ask/Report
echo "text" | aperas update <id> --text-only --flush         # Update node (preserves kids)
echo "- text" | aperas insert <par> --after <sib> --flush    # Insert list item (needs bullet)
aperas insert <id> --after <sib> --flush < /dev/null         # Move node (a move reads stdin to its end; a harness can leave it open)
aperas check-links [--repair]                                # Sweep / repair link integrity
```

### aperas-grapher — Writing the Graph, step 3, the move recipe <a name='id/BlockNode:00D4PMGJJR00E' class='aperas-anchor aperas-id'></a>

Supersedes: [v4 Reposition node without reminting](#id/BlockNode:00CS1593NR00H)

- Reposition node without reminting: <a name='id/BlockNode:00D4PMGJJR00F' class='aperas-anchor aperas-id'></a> `aperas insert <node-id> --after <anchor-id> --flush < /dev/null` (no body, standard input closed: a harness can leave standard input open, and a move reads it to its end).

### aperas-grapher — Preserving Node Identity, Move nodes cleanly <a name='id/BlockNode:00D4PMGJJR00G' class='aperas-anchor aperas-id'></a>

Supersedes: [v4 Move nodes cleanly](#id/BlockNode:00CS1593NR011)

- **Move nodes cleanly**: <a name='id/BlockNode:00D4PMGJJR00H' class='aperas-anchor aperas-id'></a> Use `aperas insert <node-id> --after <anchor-id> --flush < /dev/null`, with **no body** and standard input closed.

## v4.8 additions — delta on the v4 snapshot <a name='id/BlockNode:00D6HJWKQG001' class='aperas-anchor aperas-id'></a>

Records the v4.8 edits to the skills: [the user's decision](../discussion/core.md#id/BlockNode:00D6H8QJXR001) that `< /dev/null` is for a move only, and [the Orchestrator's check of the diff](../discussion/core.md#id/BlockNode:00D6HA6M7G001), against [the issue that the skills give `< /dev/null` as the recipe of a move without saying it belongs to a move only](../issues/aperas-skill.md#id/BlockNode:00D6HAJNRR001). A Coder wrote `cat file | aperas insert <id> </dev/null`: the redirect replaced the pipe, the body was empty and the CLI took the insert for a move. The rule now stands next to every move recipe: `< /dev/null` is for a move (an insert with no body) only, never for an insert that has a body or a pipe, because the redirect replaces the pipe and the CLI takes the insert for a move. The base skill carries it in its quick-reference row and in its move line of the command patterns, the Grapher skill in its two move recipes (step 3 of the edit loop and *Move nodes cleanly*), and the Coder skill in a new note under the Work and Report insert of *Every Invocation*, since the Coder writes inserts with a body and has no move recipe. The `Status:` lines of all four skills move to v4.8, with four `Status` entries, one per skill; the Orchestrator skill has no move recipe and no insert recipe of this kind, so only its `Status:` line moved. `skills/aperas/references/mechanics.md` goes from v4.7 to v4.8, the skill release it ships with, and its section *Moving a Node (`insert` with No Body)* gains a second rule. The drift check reads only the `SKILL.md` files, and a recorded block absent from them reads as dropped, so the reference's text is recorded here, in the delta's commentary, as it has been since its extraction in v4.2: the rule **`< /dev/null` is for a move only** says never to put the redirect on an insert that has a body or a pipe, because the redirect replaces the pipe, the body is empty and the CLI takes the insert for a move, so the content is never inserted; and it shows the wrong form, `cat file | aperas insert <id> </dev/null` (the redirect replaces the pipe; this is a move of `<id>` and the file's content is lost), and the right one, `cat file | aperas insert <id> --flush` (an insert with a body takes the pipe and no redirect). The move recipes of v4.7 stay as they were; v4.8 adds the sentence to each. Each entry that rewrites text recorded in an earlier delta or the v4 snapshot carries a `Supersedes:` line naming the blocks it replaces.

### aperas — Status v4.8 <a name='id/BlockNode:00D6HJWKQG002' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.7 Base Status](#id/BlockNode:00D4PMGJJR003)

Status: <a name='id/BlockNode:00D6HJWKQG003' class='aperas-anchor aperas-id'></a> **v4.8** — Base skill for all Aperas roles.

### aperas-coder — Status v4.8 <a name='id/BlockNode:00D6HJWKQG004' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.7 Coder Status](#id/BlockNode:00D4PMGJJR005)

Status: <a name='id/BlockNode:00D6HJWKQG005' class='aperas-anchor aperas-id'></a> **v4.8** — Coder role skill.

### aperas-grapher — Status v4.8 <a name='id/BlockNode:00D6HJWKQG006' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.7 Grapher Status](#id/BlockNode:00D4PMGJJR007)

Status: <a name='id/BlockNode:00D6HJWKQG007' class='aperas-anchor aperas-id'></a> **v4.8** — Grapher role skill.

### aperas-orchestrator — Status v4.8 <a name='id/BlockNode:00D6HJWKQG008' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.7 Orchestrator Status](#id/BlockNode:00D4PMGJJR009)

Status: <a name='id/BlockNode:00D6HJWKQG009' class='aperas-anchor aperas-id'></a> **v4.8** — Orchestrator role skill.

### aperas — Quick Syntax & Command Reference, the move row <a name='id/BlockNode:00D6HJWKQG00A' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.7 Quick Syntax table](#id/BlockNode:00D4PMGJJR00B)

| Operation | Command Pattern | Key Rule / Note |
|---|---|---|
| **Peek / View** | `aperas unfold <ref> [--view <n>]` / `tree` | Peek node or render structured view lens |
| **Inspect State** | `aperas show <ref> [--text]` / `backlinks` | Exact stored text, full record, or dependents |
| **Insert Turn** | `cat turn.md \| aperas insert <id> --after <a>`| Pipes markdown AST subtree after anchor child |
| **Zoom View** | `aperas zoom <id> --view <name> --flush` | Re-roots view onto current Ask or Report |
| **Update Node** | `echo "text" \| aperas update <id> [--text-only]`| `--text-only` preserves kids; bare tombstones |
| **Insert / Reposition**| `aperas insert <par> [--after <sib>]` | Bullet `- ` inserts; no body and `< /dev/null` moves node; never `< /dev/null` on an insert with a body or pipe (it replaces the pipe, so the CLI takes it for a move) |
| **Sweep / Service** | `aperas check-links` / `service restart` | Sweeps internal links; restarts daemon |

### aperas — Common Command Patterns, the move line <a name='id/BlockNode:00D6HJWKQG00C' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.7 Common Command Patterns move line](#id/BlockNode:00D4PMGJJR00D)

```bash
aperas unfold <ref> [--view <name>]                          # Peek node or unfold into view
aperas tree --view <name>                                    # Render structured lens of view
cat turn.md | aperas insert <turn-id> --after <ask> --flush  # Insert Work + Report tree
aperas zoom <id> --view <name> --flush                       # Re-root view onto Ask/Report
echo "text" | aperas update <id> --text-only --flush         # Update node (preserves kids)
echo "- text" | aperas insert <par> --after <sib> --flush    # Insert list item (needs bullet)
aperas insert <id> --after <sib> --flush < /dev/null         # Move node, no body (a move reads stdin to its end; a harness can leave it open). Move only: never on an insert with a body or pipe, because the redirect replaces the pipe and the CLI takes it for a move
aperas check-links [--repair]                                # Sweep / repair link integrity
```

### aperas-coder — Every Invocation, the note that an insert with a body takes no `< /dev/null` <a name='id/BlockNode:00D6HJWKQG00E' class='aperas-anchor aperas-id'></a>

- *Note*: <a name='id/BlockNode:00D6HJWKQG00F' class='aperas-anchor aperas-id'></a> This insert has a body, so it takes the pipe and no `< /dev/null`: that redirect belongs to a move only, and on an insert it replaces the pipe, leaving an empty body that the CLI takes for a move.

### aperas-grapher — Writing the Graph, step 3, the move recipe <a name='id/BlockNode:00D6HJWKQG00G' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.7 Reposition node without reminting](#id/BlockNode:00D4PMGJJR00F)

- Reposition node without reminting: <a name='id/BlockNode:00D6HJWKQG00H' class='aperas-anchor aperas-id'></a> `aperas insert <node-id> --after <anchor-id> --flush < /dev/null` (no body, standard input closed: a harness can leave standard input open, and a move reads it to its end). `< /dev/null` is for a move only: never on an insert that has a body or a pipe, because the redirect replaces the pipe and the CLI takes the insert for a move.

### aperas-grapher — Preserving Node Identity, Move nodes cleanly <a name='id/BlockNode:00D6HJWKQG00J' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.7 Move nodes cleanly](#id/BlockNode:00D4PMGJJR00H)

- **Move nodes cleanly**: <a name='id/BlockNode:00D6HJWKQG00K' class='aperas-anchor aperas-id'></a> Use `aperas insert <node-id> --after <anchor-id> --flush < /dev/null`, with **no body** and standard input closed. `< /dev/null` belongs to a move only; an insert with a body is piped and takes no redirect, because the redirect replaces the pipe, the body is empty and the CLI takes it for a move.

## v4.9 additions — delta on the v4 snapshot <a name='id/BlockNode:00E5KGFK98001' class='aperas-anchor aperas-id'></a>

### aperas — added units, v4.9 <a name='id/BlockNode:00E5KGFK98002' class='aperas-anchor aperas-id'></a>

```
Status: **v4.9.0** — Base skill for all Aperas roles.
```

```
[4. Mechanics](#4-mechanics) — Command cheatsheet, where the graph is found, the service rule, verification gates (see references/mechanics.md for full guide)
```

```
[5. Reference](#5-reference) — Canonical specifications, the references shipped with the skills and open tool gaps
```

```
**Native harness artifacts are for human communication only**: Harness-native artifacts (an Antigravity `other` artifact, a Claude Code doc or artifact) exist solely for presenting proposals, alternatives, or visual designs to the human user; the `aperas-orchestrator` skill says which tool to use and where they are kept. They are never a substrate for task planning, execution tracking, or agent coordination; all task state, implementation tracking, and working memory live exclusively in Apeiron and thread files.
```

```
The task loop assumes separate contexts for the three roles, so check first whether you can dispatch subagents.
```

```
**When you can**: Go on with the loop below.
```

```
**When you cannot** (as in the Antigravity IDE): Stop and ask the user for a decision. Never carry the whole loop alone in one context.
```

```
Every recipe writes the command as `aperas <verb>`, and the default caller is the global bare `aperas`.
```

```
**A project with an executable `./aperas` in its root**: It has a local install, and `./aperas` is the caller of that project instead. The recipes are the same and only the command name differs.
```

```
**Everywhere else**: The bare `aperas` applies, and so it does in this repository, where it is the built copy of the service (the `aperas-src` command runs the checkout's source; see *Working on the Aperas checkout* in [`references/mechanics.md`](references/mechanics.md)).
```

```
**The caller's directory**: A command starts from the caller's directory (`APERAS_CWD` when set, else the working directory) and walks up to the nearest `aperas.config.json`, which is the project. The wrapper and the shims keep the directory they were called from, and no recipe sets `APERAS_APEIRON_ROOT` or `APERAS_ARTIFACTS_ROOT`.
```

```
**A wrong caller**: The service refuses a client of another project (the handshake), so the worst a wrong caller does is show a staleness note.
```

```
**`<skills-dir>`**: The directory that holds the installed skills (`.agents/skills`, `.claude/skills` or `skills`). The recipes below write the script paths under it.
```

```
Grep a concrete symbol, filename, or error string in the raw store:
```

```
grep -n -C3 '<identifier>' <apeiron>/BlockNode.jsonld
```

```
`<apeiron>` is the `apeiron` path of the first record of `graphs` in `aperas.config.json` (the config's own directory is the base of the path); where there is no config entry to read, the standard layout is `AperasKG/Apeiron`. `-C3` context is essential to capture the `@id` line and surrounding fields (which vary in position). > [!WARNING] > **Grep on symlinks (`git grep` and `grep -r` skip a symlinked graph)**: > `git grep` and standard `grep -r` (lowercase `-r`) do **not** follow symlinks. In this repository `AperasKG` is a symlink to `../AperasKG`, so they silently skip it when run from the code repo root. Always use `grep -R` (uppercase `-R`) to follow symlinks when searching across repos, or target `<apeiron>/BlockNode.jsonld` directly (here `AperasKG/Apeiron/BlockNode.jsonld`, and `../AperasKG/Apeiron/BlockNode.jsonld` from `monorepo/`).
```

```
**Orchestrator Verification**: Orchestrator checks the diff and test output directly, reading source, diffs and tests as needed to assess the result (`npm run verify` for code/engine changes, which runs the `commit` suite; for skill-only tasks, strictly run `python3 <skills-dir>/aperas/scripts/skill_drift.py` and `aperas check-links` as two separate commands, expecting drift to fail here naming the edited units until the Grapher records the delta at Step 8 — never run `npm run verify` on skill tasks).
```

```
> [!IMPORTANT] > **`.threads/` is a graph path, not a local directory**: > `.threads/` is a graph node path in the project's threads graph. Its mirror is `.threads/Apeiron/` and its projections are `.threads/artifacts/`, both in the project root and Git-ignored (the entries `aperas init` writes to `.gitignore`). > Never run `ls .threads/` or `cat .threads/...` for a thread. Access threads strictly through graph commands (`aperas tree .threads/grapher.md`, `aperas show .threads/grapher.md`).
```

```
[<argument>](aperas://id/BlockNode:<ID>) — why it matters here
```

```
[<changed or found node>](aperas://id/BlockNode:<ID>) — what changed, or what it shows
```

```
[<Freeflow decision>](aperas://id/BlockNode:<ID>) — why it matters here EOF
```

```
**Antigravity**: Read `App Data Directory` (`<appDataDir>`) and `Conversation ID` (`<conversation-id>`) from the injected `<user_information>` block and record `<appDataDir>/brain/<conversation-id>/.system_generated/logs/transcript.jsonl` (or `<appDataDir>/conversations/<conversation-id>.db` if the JSONL log is not yet materialized on disk).
```

```
**One minute is the limit on anything that does not answer, for every role**: No agent waits, polls or retries more than one minute in total on a command, service or process that is not answering. After that minute it stops trying harder and reports to its upline: a subagent records the trouble as a `**Friction — <topic>**` entry and ends its turn with a `**Question — <topic>**` to the orchestrator; the orchestrator reports to the user, and may keep waiting only after telling the user. The orientation is to not try hard on something that seems stuck and to bubble it up. A subagent that finds the service down ends its turn and does not start or restart it, because the orchestrator owns the service (the graded rule is *The service rule* in Mechanics).
```

```
**A wait you start has a time limit**: Every wait a command, test or background process begins ends at a stated limit, never open.
```

```
**Bound**: End every wait with `timeout` or a counter, with the limit set from the expected duration plus a margin. A test known to be long may have a longer limit, never an open one.
```

```
**Check by pid**: Test the process by its pid (`kill -0 <pid>`) or with `wait`. Never use `pgrep -f` with a pattern that also appears in the waiting command, because it matches its own shell and never ends.
```

```
**At the limit**: Stop waiting and report to the upline, as the one-minute rule says.
```

```
Graph mutations in the project's graph, `<apeiron>` and `<artifacts>` from `aperas.config.json`: `git add <apeiron> <artifacts>` when the graph is in the project's repository, and in this repository `git -C AperasKG add -u`, since `AperasKG/` is a repository of its own.
```

```
| Operation | Command Pattern | Key Rule / Note | |---|---|---| | **Peek / View** | `aperas unfold <ref> [--view <n>]` / `tree` | Peek node or render structured view lens | | **Inspect State** | `aperas show <ref> [--text]` / `backlinks` | Exact stored text, full record, or dependents | | **Insert Turn** | `cat turn.md \| aperas insert <id> --after <a>`| Pipes markdown AST subtree after anchor child | | **Zoom View** | `aperas zoom <id> --view <name> --flush` | Re-roots view onto current Ask or Report | | **Update Node** | `echo "text" \| aperas update <id> [--text-only]`| `--text-only` preserves kids; bare tombstones | | **Insert / Reposition**| `aperas insert <par> [--after <sib>]` | Bullet `- ` inserts; no body and `< /dev/null` moves node; never `< /dev/null` on an insert with a body or pipe (it replaces the pipe, so the CLI takes it for a move) | | **Sweep / Service** | `aperas check-links` / `service status` | Sweeps internal links; reads the service without touching it (a restart is the user's to approve) | | **Link** | `[title](aperas://id/<ID>)` | The stored form of an internal reference, with `<ID>` the full `Kind:snowflake` id (`BlockNode:00E5…`); write it through `insert` and `update` and read it with `show --text` | | **Version** | `aperas --version` | Prints the version of the CLI and does not touch the service |
```

```
**The project**: `aperas.config.json`, found by the walk-up from the caller's directory, names the project (`projectId`) and its graphs (`graphs`, each `{ "apeiron": ..., "artifacts": ... }`, paths relative to the config). The threads graph (`.threads/`) and the views graph (`.views/`) of the project are kept apart from them.
```

```
**This repository**: Its config names one graph, `AperasKG/Apeiron` and `AperasKG/artifacts`, through the symlink `Aperas/AperasKG -> ../AperasKG` (the graph is a repository of its own, beside the checkout).
```

```
**Resolution Rule**: CLI paths resolve relative to the `artifacts/` of the project's graph, never against `$CWD` or the code root (`aperas project discussion/foo.md` is correct). A path of the threads graph starts at `.threads/`.
```

```
**No graph**: A command that needs a graph and finds no config refuses and says where it looked; `aperas init` in the project directory writes the config, an empty graph and the empty Coder and Grapher threads.
```

```
The service is the orchestrator's, and its authority is graded by what it finds.
```

```
**Stopped by its idle timer** (state `stopped`, no process): Start it at once with `aperas service start`, without asking. A subagent never does: it ends its turn.
```

```
**Busy or not answering**: Read it with `aperas service status` and report it to the user; wait for the user's answer. The lock reads `starting` until the service answers and `ready` after, and the exit status of `status` says which (ready 0; starting or busy 1; stopped 3).
```

```
**Hung** (`busy` or `starting` without an answer for 15 continuous minutes, measured by repeated `aperas service status`): When the user has not answered by then, stop it with `aperas service stop`, or kill it by pid after checking that the command line of that pid is the service's, and report the protective shutdown.
```

```
**A service that answers**: Never kill it. A restart or kill of one is for the user to approve.
```

```
**`pkill -f`**: Never. It matches any process whose command line holds the pattern.
```

```
Before handing a code change back, and at Step 7, run `npm run verify`, which runs the `commit` suite and then the `processes` suite, each against its own budget (60 and 30 seconds); the reporter prints a warning once a run is past its suite's budget. `npm run verify:processes` runs the second alone.
```

```
If a suite passes its budget, stop and report to the user: the suite has outgrown its budget and needs a split. Do not keep waiting.
```

```
The real service runs from the built copy, so a verified change reaches it by `npm run refresh:built` (a build that fails changes nothing) and then a restart that the user approves; the workflow is in *Working on the Aperas checkout* of `references/mechanics.md`.
```

```
**Skill-only changes**: Strictly **NEVER** run `npm run verify`! Running full test suites on skill edits causes unnecessary hangs, compute waste, and test timeouts. Verify by running the two checks as separate commands: python3 <skills-dir>/aperas/scripts/skill_drift.py # <skills-dir> is .agents/skills, .claude/skills or skills; expected to fail at Step 7, naming the edited units; passes after the Grapher's Step 8 records the delta aperas check-links
```

```
These are the design documents of the Aperas project's own graph (`AperasKG/artifacts/design/` of the repository that develops Aperas, which a project that merely installs Aperas does not hold):
```

```
`design/linking.md` — Canonical spec for addressing, anchors, and link syntax.
```

```
`design/documentation.md` — Concern taxonomy and Freeflow document structures.
```

```
`design/aperas-skill.md` — The four-level architecture, citation directions, and promotion lifecycle.
```

```
**Orchestrator Verification**: Orchestrator checks the diff and test output directly, reading source, diffs and tests as needed to assess the result (`npm run verify` for code/engine changes, which runs the `commit` suite; for skill-only tasks, strictly run `python3 <skills-dir>/aperas/scripts/skill_drift.py` and `aperas check-links` (no finding reported is the pass) as two separate commands, expecting drift to fail here naming the edited units until the Grapher records the delta at Step 8 — never run `npm run verify` on skill tasks).
```

```
| Operation | Command Pattern | Key Rule / Note | |---|---|---| | **Peek / View** | `aperas unfold <ref> [--view <n>]` / `tree` | Peek node or render structured view lens | | **Inspect State** | `aperas show <ref> [--text]` / `backlinks` | Exact stored text, full record, or dependents | | **Insert Turn** | `cat turn.md \| aperas insert <id> --after <a>`| Pipes markdown AST subtree after anchor child | | **Zoom View** | `aperas zoom <id> --view <name> --flush` | Re-roots view onto current Ask or Report | | **Update Node** | `echo "text" \| aperas update <id> [--text-only]`| `--text-only` preserves kids; bare tombstones | | **Insert / Reposition**| `aperas insert <par> [--after <sib>]` | Bullet `- ` inserts; no body and `< /dev/null` moves node; never `< /dev/null` on an insert with a body or pipe (it replaces the pipe, so the CLI takes it for a move) | | **Sweep / Service** | `aperas check-links` / `service status` | Sweeps internal links (about 2.4 s; every write already reports link breakage itself, so the sweep is the net, run by the Grapher at its finishing turn; it reports nothing on a clean graph, so a finding is new); reads the service without touching it (a restart is the user's to approve) | | **Link** | `[title](aperas://id/<ID>)` | The stored form of an internal reference, with `<ID>` the full `Kind:snowflake` id (`BlockNode:00E5…`); write it through `insert` and `update` and read it with `show --text` | | **Version** | `aperas --version` | Prints the version of the CLI and does not touch the service |
```

```
**Skill-only changes**: Strictly **NEVER** run `npm run verify`! Running full test suites on skill edits causes unnecessary hangs, compute waste, and test timeouts. Verify by running the two checks as separate commands: python3 <skills-dir>/aperas/scripts/skill_drift.py # <skills-dir> is .agents/skills, .claude/skills or skills; expected to fail at Step 7, naming the edited units; passes after the Grapher's Step 8 records the delta aperas check-links # no finding reported is the pass
```

### aperas-coder — added units, v4.9 <a name='id/BlockNode:00E5KGFK9801J' class='aperas-anchor aperas-id'></a>

```
[<node or file ref>](aperas://id/BlockNode:<ID>) — <what changed, or what it shows>
```

```
# 1. Grep the raw store for the relevant filename or symbol (<apeiron> is the graph's path in aperas.config.json, here AperasKG/Apeiron): grep -n -C3 '<filename.ts>' <apeiron>/BlockNode.jsonld
```

```
**Never wait on a silent command beyond one minute**: If a command, the service or a test run does not answer, wait, poll or retry no more than one minute in total, then record a `**Friction — <topic>**` entry and end the turn with a `**Question — <topic>**`. If the service is down, end the turn and do not start or restart it; the orchestrator owns the service (the base skill's *The Service Rule*).
```

```
**Every wait has a limit**: End a wait you start with `timeout` or a counter, and test a process by its pid (`kill -0`), never with a `pgrep -f` whose pattern also appears in the waiting command.
```

```
**Try recipes against the code, not from memory**: A recipe you write or a command you report is tried first against the code, in a scratch project with `aperas-src` (the source) or read-only against the real service, and the Work says which you tried. The bare `aperas` is the built copy the real service runs; a change reaches it by `npm run refresh:built` and a restart that the user approves.
```

```
**Verify before handing back**: Run `npm run verify` (from `monorepo/`) before handing a code change back; it runs the `commit` suite and then the `processes` suite (budgets of 60 and 30 seconds), and the reporter prints a warning once a run is past its suite's budget. If a suite passes its budget, stop and report to the user with a `**Question — <topic>**`: the suite has outgrown its budget and needs a split. `npm run verify -- --suite demand` runs the corpus checks on a copy of the real mirror and takes more than a minute, with no budget and no warning; run it only when the user asks for it.
```

```
**Skill edits make `skill_drift.py` fail until the Grapher records the delta**: after you edit skill files, `python3 <skills-dir>/aperas/scripts/skill_drift.py` (where `<skills-dir>` is `.agents/skills`, `.claude/skills` or `skills`) fails naming the added and dropped units. That is the expected sequence. Report which findings it names and do not try to clear it; recording the delta is the Grapher's work.
```

```
For everyday CLI commands, consult the **Section 4 (Mechanics)** cheatsheet in the base skill (`<skills-dir>/aperas/SKILL.md`). For comprehensive syntax rules, anchor constraints, AST tree piping, list mutation subtleties, recovery, and troubleshooting, refer to [`<skills-dir>/aperas/references/mechanics.md`](../aperas/references/mechanics.md).
```

### aperas-grapher — added units, v4.9 <a name='id/BlockNode:00E5KGFK9801V' class='aperas-anchor aperas-id'></a>

```
Stage verified graph mutations in the project's graph, `<apeiron>` and `<artifacts>` from `aperas.config.json`:
```

```
git add <apeiron> <artifacts> # the graph is in the project's repository git -C AperasKG add -u # this repository: AperasKG/ is a repository of its own
```

```
**Topic and form**: Put findings under the task's `### <topic>` heading and use the form of the Freeflow, as the `aperas-orchestrator` skill sets out in "Freeflow Topics" and "Form of the Freeflow".
```

```
**Defects and gaps**: Promote each one to an `issues/` entry in this turn.
```

```
**Recurring patterns and settled outcomes**: Their promotion waits for the Finishing Turn.
```

```
File each real tool gap reported by either role under the appropriate tool issue.
```

```
**Own mistakes and tool-use problems**: They stay in the task's Freeflow.
```

```
**Promote**: Move the Freeflow's finished content up, with provenance at the origin.
```

```
**Recurring patterns**: They go to `concepts.md`.
```

```
**Settled outcomes**: They go to design and history.
```

```
**Defects and gaps**: They were already promoted to `issues/` in the Filing Turn.
```

```
**Project & Stage**: Project modified docs (`aperas project <path> --flush`) and stage the project's graph (`<apeiron>` and `<artifacts>`, or `AperasKG/` in this repository).
```

```
**Prune**: If the thread warned of reaching its size cap, tombstone finished tasks with `aperas remove`.
```

```
Reposition node without reminting: `aperas insert <node-id> --after <anchor-id> --flush < /dev/null`.
```

```
**No body, standard input closed**: A harness can leave standard input open, and a move reads it to its end.
```

```
**Move only**: Never use `< /dev/null` on an insert that has a body or a pipe, because the redirect replaces the pipe and the CLI takes the insert for a move.
```

```
**Links**: Write an internal reference as `[title](aperas://id/<ID>)`, the canonical form, with the full `Kind:snowflake` id; the other forms are converted where they resolve, and an `aperas://tree/<path>` to a path that does not exist creates a placeholder (see `references/mechanics.md`).
```

```
Stage: `git add <apeiron> <artifacts>/<path>` (or `git -C AperasKG add <path>` in this repository)
```

```
Text you write from scratch, or promote from a Freeflow item, is read by a human, so it follows this form:
```

```
**Paragraph length**: A paragraph has at most 3 sentences.
```

```
**One idea per sentence**: A sentence carries one idea, with no nested explanations and no chains of em-dashes.
```

```
**Lead-in parts**: Parts with a bold lead-in term, and enumerations, are sub-items under a parent that summarizes them.
```

```
**Items are topics**: An item should have a lead-in term that stands for its topic, and a single sentence is usually not a topic. A short chain of sentences stays a paragraph of at most 3 sentences, with its connectives, and is not cut into one item per sentence. The items of a simple list (names, short enumerations, fields, steps) need no term.
```

```
**Task items with children**: A list item with the `checked` property must project its children at the marker width. A service that indents them at the checkbox width makes them read as an indented code block, so project a throwaway task item with a child once; if the child reads as a code block, write the checkbox as the text `[x] ` or `[ ] ` at the start of an item that has children and never set `checked` on it.
```

```
**Status after the colon**: The lead-in is a short term that names the subject. The status goes after the colon, and so does any claim, number or condition that would turn the lead-in into a sentence.
```

```
**Tables**: A table is for small cells in large numbers.
```

```
**Large cell**: Its content moves to a block of its own, and the cell only references that block.
```

```
**Many large items**: A block of them is rendered as a subtree and not as a table.
```

```
**Status example**:
```

```
Before: - **Settled, implemented (2026-11-05) — One adapter per provider**: the call is...
```

```
After: - **One adapter per provider**: Settled, implemented (2026-11-05). The call is...
```

```
Before: - **Path-based wikilinks fail to persist on aperas insert (runInsert resolves links before attaching new blocks to parent)**: In runInsert...
```

```
After: - **Path-based wikilinks are lost on insert**: They are resolved before the new blocks are attached to their parent. In runInsert...
```

```
**Example**:
```

```
Before: This option, which is proposed in the discussion as the first candidate — the most valuable choice we can make — to implement, must be reconsidered now, due to its problematic behavior (unstable performance, high resource consumption, etc.) at runtime.
```

```
After: We must reconsider this option due to its unstable performance and high resource consumption at runtime. It was originally proposed as our top candidate because it was the most valuable choice we can make.
```

```
**Move nodes cleanly**: Use `aperas insert <node-id> --after <anchor-id> --flush < /dev/null`.
```

```
**No body, standard input closed**: A move has no body and reads standard input to its end.
```

```
**Move only**: `< /dev/null` belongs to a move only; an insert with a body is piped and takes no redirect, because the redirect replaces the pipe, the body is empty and the CLI takes it for a move.
```

```
**Solution**: Add the link at the **origin**, which is the discussion node:
```

```
Promoted to [Title](aperas://id/BlockNode:00XXXXXXXX000)
```

```
When modifying skill files, verify consistency with the graph record:
```

```
# <skills-dir> is .agents/skills, .claude/skills or skills: python3 <skills-dir>/aperas/scripts/skill_drift.py # Check both added and dropped python3 <skills-dir>/aperas/scripts/skill_drift.py --added # Units in file not in graph python3 <skills-dir>/aperas/scripts/skill_drift.py --dropped # Units in graph not in file
```

```
**Replacing a unit**: Add a `Supersedes: [title](aperas://id/BlockNode:…)` line to the entry. The checker strips that line before comparing and reads its ids, in the canonical form `aperas://id/<ID>` and in the older `#id/<ID>` form; one entry may name several ids. A block made only of `Supersedes:` lines removes a unit with no replacement.
```

```
For everyday CLI commands, consult the **Section 4 (Mechanics)** cheatsheet in the base skill (`<skills-dir>/aperas/SKILL.md`). For comprehensive syntax rules, anchor constraints, AST tree piping, list mutation subtleties, recovery, and troubleshooting, refer to [`<skills-dir>/aperas/references/mechanics.md`](../aperas/references/mechanics.md).
```

```
**Check Links**: Run `aperas check-links` over the whole corpus and fix any finding the turn caused. Every write reports link breakage itself, so that write check is the primary check and the sweep (about 2.4 s) is the net. The sweep reports nothing on a clean graph, so a finding means a new one.
```

```
aperas check-links # The net at the finishing turn: reports nothing on a clean graph, so a finding is new aperas check-links --repair # Re-resolve and persist repairs
```

### aperas-orchestrator — added units, v4.9 <a name='id/BlockNode:00E5KGFK98039' class='aperas-anchor aperas-id'></a>

```
Status: **v4.9.0** — Orchestrator role skill.
```

```
Stage each write in the project's graph as it lands: `git add <apeiron> <artifacts>` (the paths of `graphs` in `aperas.config.json`) when the graph is in the project's repository, and `git add AperasKG/` in this repository, where the graph is a repository of its own.
```

```
**Native harness artifacts**: You talk to the human through the artifacts your harness offers, and you choose the tool by looking at what the harness offers, not by its name. The human reads high-level Aperas concern docs (`design/`, `planning/`), whereas `discussion/<topic>.md` (`## Freeflow`) and `.threads/{grapher,coder}.md` are dense agent-to-agent working memory, so you summarize survey findings, Freeflow state and thread reports into an artifact for proposals, discussion summaries and approval gates.
```

```
**Antigravity**: Use `other` artifacts (for discussion, tables and code blocks) and `implementation_plan.md` with `RequestFeedback: true` (execution approval through the built-in `Proceed` button). Both support in-context inline commenting on selections.
```

```
**Claude Code**: Use its native artifact (a Claude doc or artifact, where the tool is available), and otherwise the chat and the `## Dashboard`.
```

```
**Where they are kept**: Anything the human reads that is not graph state (summaries, proposals, approval gates) lives in the harness's own folder. For Claude Code that is `~/.claude/projects/<project>/<session hash>/artifacts/`, where `<project>` is the harness's slug of the working directory (for example `-home-will-source-Aperas`) and `<session hash>` is the environment variable `CLAUDE_CODE_SESSION_ID`; create the folder if it is not there. For Antigravity it is its own conversation artifacts folder, `<appDataDir>/brain/<conversation-id>/`, where `other` and `implementation_plan.md` live.
```

```
**Never there**: Never `/tmp`, never a scratch directory, and never inside the graph's `artifacts/`, because those are the graph's documents, written through the CLI.
```

```
**Not a replacement for `planning/<topic>.md`**: `planning/<topic>.md` is the durable, cross-session roadmap in Apeiron, and `implementation_plan.md` is the conversation-scoped review and approval gate whose inline comments and approval are recorded back into `## Freeflow` and promoted upward by the Grapher.
```

```
**Never for tracking**: Never use native harness artifacts for implementation tracking, execution task lists or subagent dispatch, because all task state lives in `.threads/` and Apeiron.
```

```
> [!IMPORTANT] > **Stuck Things Go to the User**: > Your upline is the user. When a subagent hand-off, command, service or test run has not answered after one minute, stop trying harder and report it to the user. You may keep waiting only after telling the user. > The service is yours, and the base skill's *The Service Rule* grades what you may do: start an idle-stopped one at once, report a busy or hung one with `aperas service status` and wait for the user, stop or kill by pid (after checking its command line) only after 15 continuous minutes without an answer, never kill one that answers, never `pkill -f`.
```

```
Before the first dispatch in a project, the agents and the views of your harness (`<p>` is its handle, `claude` for Claude Code and `antigravity` for Antigravity) must exist.
```

```
**The agent definitions**: `aperas skill install --host claude` (or `--host agents` for Antigravity) installs the skills and the definitions of `aperas-coder` and `aperas-grapher` into `.claude/agents/` (or `.agents/agents/`); you are the main session and have none. Each definition names the agent's profile (`<p>-coder`, `<p>-grapher`), its thread and its two views.
```

```
**The profiles**: Create `<p>` (yours), `<p>-grapher` and `<p>-coder` when they are missing: `aperas profile create <handle> --kind agent --flush`. Check with `aperas profile list`.
```

```
**The views**: A view belongs to the profile of its owner in the table of *Hand-Off Views & Zooming* of the base skill. You create all of them, each with `aperas profile create-view <name> --profile <owner> --flush`: `<p>-orchestrator-grapher` and `<p>-orchestrator-coder` under `<p>`, `<p>-grapher-orchestrator` under `<p>-grapher`, `<p>-coder-orchestrator` under `<p>-coder`, and `<p>-<topic>` under your own profile.
```

```
Each exchange is filed under a `### <topic>` heading directly under `## Freeflow`, as threads are grouped by topic.
```

```
**New topic**: Create its heading before the first entry of the topic.
```

```
**Order**: Entries stay in time order inside their topic.
```

```
**History**: Older entries sit in the `### History` group.
```

```
**Recipe**: Insert the heading under the `## Freeflow` heading id, with `--after <previous-topic-heading-id>` to place it. echo "### <topic>" | aperas insert <freeflow-heading-id> --flush
```

```
A human reads the Freeflow, so an entry is written in this form:
```

```
**Lead-in term**: Write the bold lead-in term, then a colon, never a bold sentence then a period.
```

```
**Sub-items**: Put every enumeration and every part with a lead-in term in a sub-item of its entry. The entry's own paragraph is the summary that connects its sub-items; sub-items split from a long paragraph with nothing joining them do not follow this rule.
```

```
**Long paragraphs**: A long paragraph is allowed, but never as a wall that concatenates an enumeration or lead-in parts.
```

```
**Status after the colon**: The lead-in is a short term that names the subject. The status goes after the colon, and so does any claim, number or condition that would turn the lead-in into a sentence.
```

```
**Tables**: A table is for small cells in large numbers.
```

```
**Large cell**: Its content moves to a block of its own, and the cell only references that block.
```

```
**Many large items**: A block of them is rendered as a subtree and not as a table.
```

```
**Gemini family**: Gemini is one family with two providers, gemini (the Gemini Developer API, authenticated by a key) and vertex (Google's agent platform, authenticated by a service-account credentials file); both are called through the native generateContent API, and a client caps a reply at a fixed 16384 output tokens.
```

```
**Gemini family**: One family with two providers that share the native `generateContent` API and the output cap.
```

```
**Providers**: `gemini` (the Gemini Developer API, authenticated by a key) and `vertex` (Google's agent platform, authenticated by a service-account credentials file).
```

```
**Output cap**: A fixed 16384 output tokens per reply.
```

```
**Cite, don't retype**: Point to the Report, filed entry, or design block with a link in the canonical form, `[title](aperas://id/<ID>)`; do not duplicate prose in the Ask or chat.
```

```
**For Code/Engine changes**: Execute `npm run verify` from `monorepo/`, which runs the `commit` suite and then the `processes` suite, each against its own budget (60 and 30 seconds); the reporter prints a warning once a run is past its suite's budget. If a suite passes its budget, stop and report to the user: the suite has outgrown its budget and needs a split. Do not keep waiting. `npm run verify -- --suite demand` runs the corpus checks on a copy of the real mirror and takes more than a minute, with no budget and no warning; run it only when the user asks for it.
```

```
**For Skill-only changes**: Strictly **DO NOT** run `npm run verify`. Instead, run:
```

```
python3 <skills-dir>/aperas/scripts/skill_drift.py # <skills-dir> is .agents/skills, .claude/skills or skills aperas check-links
```

```
Run them as two commands. `skill_drift.py` is expected to fail at Step 7, naming the edited units, because the Grapher has not yet recorded the delta; it is expected to pass after the Grapher's Step 8. Do not treat that failure as a Coder defect. Running `npm run verify` on skill modifications is a severe process violation that leads to test timeouts and compute waste.
```

```
**`aperas check-links` in code work**: The orchestrator does not run it as routine. Every write reports link breakage itself, and the Grapher runs the sweep at its finishing turn. Run it once only when a report's claim is doubtful, or to confirm a fix on the real service after a refresh and restart, and record the result.
```

```
**For Skill-only changes**: Strictly **DO NOT** run `npm run verify`. Instead, run:
```

```
python3 <skills-dir>/aperas/scripts/skill_drift.py   # <skills-dir> is .agents/skills, .claude/skills or skills
aperas check-links
```

```
Run them as two commands. For `check-links`, no finding reported is the pass: the sweep reports nothing on a clean graph, so a finding means a new one. `skill_drift.py` is expected to fail at Step 7, naming the edited units, because the Grapher has not yet recorded the delta; it is expected to pass after the Grapher's Step 8. Do not treat that failure as a Coder defect.
Running `npm run verify` on skill modifications is a severe process violation that leads to test timeouts and compute waste.
```

```
Document that you inspected the diff and the checks and that the results match expectations (for a skill-only task, `skill_drift.py` names exactly the edited units and `aperas check-links` reports no finding), citing the file paths and check status.
```

### Superseded units, v4.9 <a name='id/BlockNode:00E5KGFK9804E' class='aperas-anchor aperas-id'></a>

Supersedes: [dropped unit](#id/BlockNode:00CS1593MR00K)
Supersedes: [dropped unit](#id/BlockNode:00CS1593MR026)
Supersedes: [dropped unit](#id/BlockNode:00CS1593N001F)
Supersedes: [dropped unit](#id/BlockNode:00CS1593N001G)
Supersedes: [dropped unit](#id/BlockNode:00CS1593N001H)
Supersedes: [dropped unit](#id/BlockNode:00CS1593N0022)
Supersedes: [dropped unit](#id/BlockNode:00CS1593N800K)
Supersedes: [dropped unit](#id/BlockNode:00CS1593NG00Q)
Supersedes: [dropped unit](#id/BlockNode:00CS1593NR004)
Supersedes: [dropped unit](#id/BlockNode:00CS1593NR005)
Supersedes: [dropped unit](#id/BlockNode:00CS1593NR00T)
Supersedes: [dropped unit](#id/BlockNode:00CS1593NR017)
Supersedes: [dropped unit](#id/BlockNode:00CS1593NR018)
Supersedes: [dropped unit](#id/BlockNode:00CS1593NR01D)
Supersedes: [dropped unit](#id/BlockNode:00CTTFFW0G001)
Supersedes: [dropped unit](#id/BlockNode:00CTTFFW0G00A)
Supersedes: [dropped unit](#id/BlockNode:00CV2CFX70003)
Supersedes: [dropped unit](#id/BlockNode:00CV2CFX70006)
Supersedes: [dropped unit](#id/BlockNode:00CV2CFX70008)
Supersedes: [dropped unit](#id/BlockNode:00CV2CFX7802P)
Supersedes: [dropped unit](#id/BlockNode:00CV3K19P0001)
Supersedes: [dropped unit](#id/BlockNode:00CV3K19P0006)
Supersedes: [dropped unit](#id/BlockNode:00CV3K19P000C)
Supersedes: [dropped unit](#id/BlockNode:00CVJXQWNR000)
Supersedes: [dropped unit](#id/BlockNode:00CVJXQWNR004)
Supersedes: [dropped unit](#id/BlockNode:00CVMNA1VR001)
Supersedes: [dropped unit](#id/BlockNode:00CVJXQWNR00X)
Supersedes: [dropped unit](#id/BlockNode:00CVM2Q9Z8008)
Supersedes: [dropped unit](#id/BlockNode:00CVMNK1CR006)
Supersedes: [dropped unit](#id/BlockNode:00CVMNK1CR008)
Supersedes: [dropped unit](#id/BlockNode:00CVMNK1CR00A)
Supersedes: [dropped unit](#id/BlockNode:00CVMNK1CR00D)
Supersedes: [dropped unit](#id/BlockNode:00D1EDH18R003)
Supersedes: [dropped unit](#id/BlockNode:00D1EDH18R004)
Supersedes: [dropped unit](#id/BlockNode:00D1EDH18R008)
Supersedes: [dropped unit](#id/BlockNode:00D1FM8NJ0004)
Supersedes: [dropped unit](#id/BlockNode:00D6HJWKQG003)
Supersedes: [dropped unit](#id/BlockNode:00D6HJWKQG005)
Supersedes: [dropped unit](#id/BlockNode:00D6HJWKQG007)
Supersedes: [dropped unit](#id/BlockNode:00D6HJWKQG009)
Supersedes: [dropped unit](#id/BlockNode:00D6HJWKQG00H)
Supersedes: [dropped unit](#id/BlockNode:00D6HJWKQG00K)

Supersedes: <a name='id/BlockNode:00E7GJFC9R001' class='aperas-anchor aperas-id'></a> [dropped unit](#id/BlockNode:00CS1593NR003)
Supersedes: [dropped unit](#id/BlockNode:00CS1593NR01F)
Supersedes: [dropped unit](#id/BlockNode:00CVJXQWNR00Y)
Supersedes: [dropped unit](#id/BlockNode:00E5KGFK9804D)

## v4.10 additions — delta on the v4 snapshot <a name='id/BlockNode:00E8KPJJE8001' class='aperas-anchor aperas-id'></a>

The delta of the skills' v4.10 release. It adds the references of the base skill to what `skill_drift.py` reads, so `references/mechanics.md` is recorded here like a `SKILL.md`.

### aperas — added units, v4.10 <a name='id/BlockNode:00E8KPJJE8002' class='aperas-anchor aperas-id'></a>

```
Status: **v4.10.0** — Base skill for all Aperas roles.
```

### aperas-grapher — added units, v4.10 <a name='id/BlockNode:00E8KPJJE8003' class='aperas-anchor aperas-id'></a>

```
Status: **v4.10.0** — Grapher role skill.
```

```
**Undo**: `aperas revive <id>` brings a tombstoned block back alone; removing the last child of an item tombstones the item too.
```

```
**Prose with a code fence**: Record a unit that joins prose and a code fence as consecutive blocks (text, code, text), because the dropped-unit side compares the raw file text with its fence tags and one joined item never matches.
```

### aperas-coder — added units, v4.10 <a name='id/BlockNode:00E8KPJJE8004' class='aperas-anchor aperas-id'></a>

```
**Measure only in a scratch project**: Every shell call that reaches a scratch service sets the scratch variables itself (`APERAS_CWD`, `XDG_CACHE_HOME`, `APERAS_RUNTIME_DIR`), and its output is read whole, never through `tail`; a bench or scratch-driver script calls `bindScratchProject` first (*Working on the Aperas Checkout* in `references/mechanics.md`).
```

### aperas-orchestrator — added units, v4.10 <a name='id/BlockNode:00E8KPJJE8005' class='aperas-anchor aperas-id'></a>

```
Status: **v4.10.0** — Orchestrator role skill.
```

### aperas/references/mechanics — added units, v4.10 <a name='id/BlockNode:00E8KPJJE8006' class='aperas-anchor aperas-id'></a>

```
Status: **v4.10.0** — On-demand reference manual for advanced graph mutations, AST parsing rules, CLI syntax subtleties, and troubleshooting. Consulted by subagents when executing non-trivial graph operations.
```

```
[Wikilink & Link Syntax](#wikilink--link-syntax)
```

```
[Anchor Placement — The Bold-Colon Rule](#anchor-placement--the-bold-colon-rule)
```

```
[Sketching a Structure](#sketching-a-structure)
```

```
[Markdown Subtree AST Parsing & Multi-Node Piping](#markdown-subtree-ast-parsing--multi-node-piping)
```

```
[Moving a Node (`insert` with No Body)](#moving-a-node-insert-with-no-body)
```

```
[Inserting into Lists](#inserting-into-lists)
```

```
[Updating an Existing List Item (`aperas update <item-id>`)](#updating-an-existing-list-item-aperas-update-item-id)
```

```
[Updating a Heading (`--text-only`)](#updating-a-heading---text-only)
```

```
[Changing Block Types (`aperas retype`)](#changing-block-types-aperas-retype)
```

```
[Renaming Artifacts](#renaming-artifacts)
```

```
[Shell Quoting Gotcha](#shell-quoting-gotcha)
```

```
[Service State & Recovery](#service-state--recovery)
```

```
[Working on the Aperas Checkout](#working-on-the-aperas-checkout)
```

```
[Upgrading a Project's Stored Data](#upgrading-a-projects-stored-data)
```

```
[Raw Node State Inspection](#raw-node-state-inspection)
```

```
[`aperas unfold` — Bare vs. `--view`](#aperas-unfold--bare-vs---view)
```

```
[Full-Text Search via Raw Store](#full-text-search-via-raw-store)
```

```
[Comparing Distant Docs (View as a Lens)](#comparing-distant-docs-view-as-a-lens)
```

```
[Breadcrumbs in `aperas tree`](#breadcrumbs-in-aperas-tree)
```

```
[Link Integrity Sweeps](#link-integrity-sweeps)
```

```
The stored form of every internal reference is `[title](aperas://id/<ID>)`, with `<ID>` the full `Kind:snowflake` id of the target, for example `[the rule](aperas://id/BlockNode:00E5KCY8T8002)` or `[the document](aperas://id/ArtifactNode:00E5KCY580000)`.
```

```
**Write the canonical form**: Put `aperas://id/<ID>` in the text you pipe to `insert` and `update`, and read links in the same form from `show --text`, `tree` and `unfold`. No agent computes a relative path or an anchor.
```

```
**The compatible form is for browsing a projected file**: `aperas project` writes `[title](../folder/file.md#id/BlockNode:<ID>)` into the Markdown on disk from the target's current location, so that a browser can follow it. It is never the form to write or to copy back from a projected file.
```

```
**Other input forms are converted**: `insert`, `update` and `ingest` turn a relative path with an `#id/` fragment, a relative path to a whole document, and `aperas://tree/<path>` into the canonical form where they resolve, and the line `Links: N resolved, M dangling, K changed.` reports it. Do not rely on this: an anchor-only fragment (`file.md#heading`) is kept as written.
```

```
**A path to a node that does not exist is not dangling**: An `aperas://tree/<path>` whose segments do not exist creates a placeholder (holder) node chain at that path and links to it, and a document with a placeholder in its subtree refuses `aperas project`. Use the id of an existing node.
```

```
**A link to an id that names no node is refused**: The whole command is refused (`Refusing to store N link(s) that cannot point anywhere`) and nothing is stored.
```

```
**Verify**: `aperas backlinks <id> --text` on the target shows the link, and every write reports link breakage itself; `aperas check-links` sweeps the stored links against the ids as the net (about 2.4 s, nothing reported on a clean graph, so a finding is new).
```

```
**Anchor constraint**: The anchor node must be a **direct child** of `<parent-id>`, not a descendant. Check tree structure first via `aperas tree` or `aperas show <parent-id>`. A refused insert (an anchor that is not a child, a link that points nowhere) leaves nothing behind: no node is created and the tree is as it was.
```

```
`aperas insert <node-id> --after <anchor-id>` (or `--before <anchor-id>`) with no body moves the existing node next to the anchor, keeping its ID, backlinks and history; the anchor's parent becomes the node's new parent: aperas insert <node-id> --after <anchor-id> --flush < /dev/null
```

```
**Close standard input**: A move reads standard input to its end before acting, and a harness can leave standard input open, so a move without `< /dev/null` can wait on it indefinitely.
```

```
**`< /dev/null` is for a move only**: Never put it on an insert that has a body or a pipe. The redirect replaces the pipe, the body is empty and the CLI takes the insert for a move, so the content is never inserted: # WRONG: the redirect replaces the pipe; this is a move of <id>, and the file's content is lost cat file | aperas insert <id> </dev/null
```

```
# RIGHT: an insert with a body takes the pipe and no redirect cat file | aperas insert <id> --flush
```

```
Read the service before touching it; the rule for who may start, stop or kill it is *The Service Rule* in the base skill. aperas --version # the version of the CLI; does not touch the service aperas service status # one state word and its details; starts, stops and clears nothing aperas service status --json # the same as one JSON object on one line
```

```
**The state words**: `ready` (exit 0), `starting` (a process lives and its lock says it is starting; exit 1), `busy` (a process lives and does not answer; exit 1), `stopped` (no lock, or a stale lock, which is reported and left in place; exit 3) and `other` (the run directory's service serves another project than this command resolved; exit 1). The lock reads `starting` until the service has loaded the graphs and answers, and `ready` after that.
```

```
**Start**: `aperas service start` binds the service to the project of the caller's directory and is a no-op when one of the same project runs. It refuses, creating nothing, when no config is found or a mirror directory it names does not exist; run `aperas init` first.
```

```
**`--start-anyway`** (`start`, `restart` and `reload`): Without it the service refuses to start when the load did not read the mirror in full (an id carried by more than one document, or a document the engine refused), and its log names the files and ids. With it the service works on the unaffected parts and copies the documents it skipped to a side file next to their file (`<file>.rejected-<stamp>.json`). Use it only as the user decides.
```

```
**Restart**: `aperas service restart` stops and starts the service and re-resolves the project from the caller's directory; it is the way a source-code change or a project switch takes effect, and it is for the user to approve while a service answers.
```

```
**Refused commands leave nothing behind**: A command the engine refuses (a link to nothing, a bad anchor, a no-graph project) writes nothing, so there is nothing to clean up.
```

```
**Flush conflict**: When the disk diverged since the service last read it, a reload stays stuck until `aperas reload --discard` drops the pending local mutation and takes the disk as it is.
```

```
**Never `pkill -f`**: It matches any process whose command line holds the pattern; find the pid with `aperas service status` and check its command line.
```

```
Only in the repository that develops Aperas (the checkout, `monorepo/`); a project that installs Aperas does not have this.
```

```
**Two commands**: The bare `aperas` is the shim of the built copy, which runs `monorepo/.built/current/aperas.js` (with `refresh:built` it is the code the real service runs), and `aperas-src` is the shim of the source, which runs `monorepo/packages/cli/src/aperas.ts` through `tsx` so that every edit is live on the next command. Both keep the caller's directory in `APERAS_CWD`. Use `aperas-src` to try a recipe against the code under change, in a scratch project (`aperas init` in a new directory, with its own `httpPort` and `runtimeDir` turned on in its config, so that its service does not meet the real one).
```

```
**The workflow of a change**: Verify with `npm run verify` (the `commit` suite and then the `processes` suite), then `npm run refresh:built` in `monorepo/` to build the change into the built copy, then `aperas service restart`, which the user approves. A refresh whose build or smoke test fails changes nothing, and it never changes the running service, which holds its bundle open.
```

```
**Prefix**: Where the host exports a `LD_LIBRARY_PATH` of its own libraries, a bare `npm` or `node` call fails with an OpenSSL error; run them as `env -u LD_LIBRARY_PATH npm ...`. The shims do this themselves.
```

```
`aperas migrate` brings the stored data of the project's graphs to stored shape 2 (links in the form `[title](aperas://id/<ID>)`, no stored path, `formerParent` on tombstones, the root of each graph marked) and stamps each mirror. aperas migrate # a dry run: reports what it would change, changes nothing aperas migrate --apply --backup <dir> # writes; <dir> must be empty or new
```

```
**Once per project**: A project that is already of shape 2 answers `Nothing to do`.
```

```
**Stop the service first**: `--apply` works offline, and stopping a service that answers is for the user to approve.
```

```
**Back up**: `--backup <dir>` copies the files that change (and each `aperas.graph.json`) under `<dir>/<graph id>/` first, and a write that fails is put back.
```

```
**The layout before the data**: The threads and views graphs and the config of an older project are migrated first by `monorepo/scripts/migrate-project-graphs.py`.
```

```
Grep the JSON-LD mirror directly for fast, untruncated content search, where `<apeiron>` is the `apeiron` path of a graph in the `graphs` of `aperas.config.json` (here `AperasKG/Apeiron`): grep -n -C3 '<pattern>' <apeiron>/BlockNode.jsonld Matches are candidate IDs. Always inspect live status via `aperas show <id>`.
```

```
aperas check-links # Net sweep for unresolved internal links (grapher's finishing turn; orchestrator only when a claim is doubtful or to confirm a fix on the real service) aperas check-links --repair # Re-resolve and persist repairs to store (--fix is the same); a stored link whose target names no node is never changed The sweep compares each stored link with its live block text and checks each id. A clean run prints `Clean pass: 0 link integrity discrepancies found.`; otherwise it prints a warning for each kind of finding and still exits 0, so read the output and not the exit status:
```

```
**A stored link or reference to an id that names no node**: `--repair` leaves it alone.
```

```
**A reference stored in a form other than `aperas://id/<ID>`**: `--repair` leaves it alone; rewrite it with `update`.
```

```
**A placeholder that nothing has replaced**: Promote it or remove it.
```

```
**A link integrity discrepancy**: A link in a block's text that the store does not hold; `--repair` persists it.
```

```
**Preserving Children with `--text-only`**:
```

```
echo "updated text" | aperas update <item-id> --text-only --flush
```

```
`--text-only` updates the item's `.text` (and `.title` if a lead-in exists) while leaving all existing child blocks completely untouched. > [!WARNING] > **Pipe the item's text alone**: `--text-only` takes the first line as the text and prepends any overflow raw, so a piped list (or any further blocks) as the text makes new children and leaves the item with no text. A tombstoned block comes back with `aperas revive <id> [--after <sibling>]`, which restores that block alone (its tombstoned children stay so).
```

```
For content with quotes, write to a temporary file first and pipe via `cat`:
```

```
cat <temp-file>.md | aperas update <id> --flush
```

```
**Scratch variables in every call**: Every shell call that reaches a scratch service sets its own `APERAS_CWD` (and `XDG_CACHE_HOME` and `APERAS_RUNTIME_DIR`), because exports do not carry from one call to the next and a call without them reaches the real project; read the output of a scratch run whole, never through `tail`.
```

```
**A bench or scratch-driver script binds itself**: Its first call is `bindScratchProject(<dir>)` from `monorepo/packages/cli/src/tests/support/scratchGuard.ts`, which sets those variables in the process and refuses to run unless the project it resolves is the scratch one, sharing no config, `projectId`, mirror, run directory or port with the checkout's project.
```

### Superseded units, v4.10 <a name='id/BlockNode:00E8KPJJE8007' class='aperas-anchor aperas-id'></a>

Supersedes: <a name='id/BlockNode:00E8KQ3MT8001' class='aperas-anchor aperas-id'></a> [dropped unit](#id/BlockNode:00E5KGFK98003)
Supersedes: [dropped unit](#id/BlockNode:00E5KGFK9803A)

## v4.11 additions — delta on the v4 snapshot <a name='id/BlockNode:00E8TFRMC8001' class='aperas-anchor aperas-id'></a>

### aperas-orchestrator — added units, v4.11 <a name='id/BlockNode:00E8TFRMC8002' class='aperas-anchor aperas-id'></a>

```
Status: **v4.11.0** — Orchestrator role skill.
```

```
**Where they are kept**: Anything the human reads that is not graph state (summaries, proposals, approval gates) lives in the harness's own folder. For Claude Code that is `~/.claude/projects/<project>/artifacts/`, where `<project>` is the harness's slug of the working directory (for example `-home-will-source-Aperas`); the folder has no session hash, and you create it if it is not there. For Antigravity it is its own conversation artifacts folder, `<appDataDir>/brain/<conversation-id>/`, where `other` and `implementation_plan.md` live.
```

```
**Shown online**: A markdown file in that folder is the source. To show it online, convert it to an HTML artifact page and publish that; the page is regenerated whole from the markdown whenever it changes and is never edited by hand. Convert it with `skills/aperas/scripts/md_to_html.py` (`--title`, `--search`, `--out` and the markdown files), which adds the `<!DOCTYPE html>` and the `claude:search` meta itself.
```

> [!IMPORTANT]
> **Reload After a Compaction or a Skill Edit**:
> A compaction keeps the latest loaded copy of a skill but can cut it short at the tail, and a long session holds the copy it loaded. After a compaction, and after a verified skill edit, call the `Skill` tool for `aperas` and `aperas-orchestrator` (the tool reads the file on disk) before the first graph write.

**For Skill-only changes**: <a name='id/BlockNode:00E9ADK9E0002' class='aperas-anchor aperas-id'></a> Strictly **DO NOT** run `npm run verify`. Instead, run:

```bash
python3 <skills-dir>/aperas/scripts/skill_drift.py   # <skills-dir> is .agents/skills, .claude/skills or skills
aperas check-links
```

Run them as two commands. For `check-links`, no finding reported is the pass: the sweep reports nothing on a clean graph, so a finding means a new one. `skill_drift.py` is expected to fail at Step 7, naming the edited units, because the Grapher has not yet recorded the delta; it is expected to pass after the Grapher's Step 8. Do not treat that failure as a Coder defect.
Running `npm run verify` on skill modifications is a severe process violation that leads to test timeouts and compute waste.
**After the checks pass**: Tell the user that the skills changed and that a new session reads them fresh, because this session holds the old copy until it reloads.

```
**Replies to old comment threads**: The page's "send all new comments" option carries only new comments, and a reply with a mention of Claude reaches the session at once but the user batches replies, so the only way to find a reply on an old thread is to compare the page's comment threads with a baseline you keep by hand.
**Baseline**: After each read of the threads, write for each thread its id, comment count and last-comment time to `comments-seen.json`, a small file next to the page's markdown source in the harness artifacts folder.
**Comparison**: At the start of every turn that touches the page, and again just before saying a round is done, list the threads and compare them with `comments-seen.json`. Read in full every thread whose count or last-comment time differs from the file, resolved threads included, and answer a new reply from the user as a new comment. Update the file after the read.
```

### aperas — added units, v4.11 <a name='id/BlockNode:00E8THB95R001' class='aperas-anchor aperas-id'></a>

```
Status: **v4.11.0** — Base skill for all Aperas roles.
```

Supersedes: <a name='id/BlockNode:00E8THB95R003' class='aperas-anchor aperas-id'></a> [v4.10 Status line](#id/BlockNode:00E8KPTDKR001)

### aperas-grapher — added units, v4.11 <a name='id/BlockNode:00E8THB95R004' class='aperas-anchor aperas-id'></a>

```
Status: **v4.11.0** — Grapher role skill.
```

Supersedes: <a name='id/BlockNode:00E8THB95R006' class='aperas-anchor aperas-id'></a> [v4.10 Status line](#id/BlockNode:00E8KPTGR0001)

### aperas/references/mechanics — added units, v4.11 <a name='id/BlockNode:00E8THB95R007' class='aperas-anchor aperas-id'></a>

```
Status: **v4.11.0** — On-demand reference manual for advanced graph mutations, AST parsing rules, CLI syntax subtleties, and troubleshooting. Consulted by subagents when executing non-trivial graph operations.
```

Supersedes: <a name='id/BlockNode:00E8THB95R009' class='aperas-anchor aperas-id'></a> [v4.10 Status line](#id/BlockNode:00E8KPTJPG001)

### Superseded units, v4.11 <a name='id/BlockNode:00E8TFRMC8006' class='aperas-anchor aperas-id'></a>

Supersedes: [old Status line](#id/BlockNode:00E8KPTF50000)
Supersedes: [old Where they are kept](#id/BlockNode:00E5KGFK9803F)

Supersedes: <a name='id/BlockNode:00E9ADMKM8001' class='aperas-anchor aperas-id'></a> [old Skill-only verification unit](#id/BlockNode:00E7GJHN00002)

### Flush rule — added and superseded units, v4.11 <a name='id/BlockNode:00E9EC0VPG001' class='aperas-anchor aperas-id'></a>

```
**Manage views**:
```

```
aperas profile create-view <name> --profile <handle> aperas unfold <ref> --view <name> aperas fold <ref> --view <name>
```

```
Grep a concrete symbol, filename, or error string in the raw store (run `aperas flush` first: the mirror is stale until a flush):
```

```
aperas flush grep -n -C3 '<identifier>' <apeiron>/BlockNode.jsonld
```

```
`<apeiron>` is the `apeiron` path of the first record of `graphs` in `aperas.config.json` (the config's own directory is the base of the path); where there is no config entry to read, the standard layout is `AperasKG/Apeiron`. `-C3` context is essential to capture the `@id` line and surrounding fields (which vary in position). > [!WARNING] > **Grep on symlinks (`git grep` and `grep -r` skip a symlinked graph)**: > `git grep` and standard `grep -r` (lowercase `-r`) do **not** follow symlinks. In this repository `AperasKG` is a symlink to `../AperasKG`, so they silently skip it when run from the code repo root. Always use `grep -R` (uppercase `-R`) to follow symlinks when searching across repos, or target `<apeiron>/BlockNode.jsonld` directly (here `AperasKG/Apeiron/BlockNode.jsonld`, and `../AperasKG/Apeiron/BlockNode.jsonld` from `monorepo/`).
```

```
**Zooming Rule**: On every hand-off, zoom the view onto the current turn's root (`**Ask**` or `**Report**`):
```

```
aperas zoom <turn-node-id> --view <view-name>
```

```
The receiver always reads `aperas tree --view <sender-view>` before doing any work.
```

```
Graph mutations: run `aperas flush` once first, then stage. A write changes the graph in the service's memory and the mirror on disk is written later, so `git add` before a flush stages the old mirror. Do not put `--flush` on each write.
```

```
**When to `aperas flush`**: Once before `git add`; before the mirror is searched with `grep` (`<apeiron>/BlockNode.jsonld` is stale until a flush); and at the end of a turn, after the last write (the Report and its zoom). The service also flushes on its own, each content mirror every 10 seconds and the threads graph and the views graph every 3 seconds, and when it stops, but a command that reads the mirror does not wait for the timer.
```

```
**What `aperas flush` syncs**: Every graph written since its last flush: the content graphs (every mirror of `graphs` in `aperas.config.json`), the threads graph (`.threads/Apeiron`) and the views graph (`.views`). One call syncs them all; a graph nobody wrote is skipped. A mirror file that changed on disk since the service last read it (a `git pull`, a hand-edit) makes the flush refuse and write nothing; the agent reports a refused flush and never retries it or reaches for `--clobber`: it stops and reports to its upline.
```

```
**`--clobber` has no place in a recipe**: `aperas flush --clobber` writes every graph over the disk unconditionally, discarding the external change that made a plain flush refuse. Use it only when the user has decided to keep the service's state over the disk's. The counterpart `aperas reload --discard` keeps the disk's.
```

```
**`--flush` on a write**: Every mutating command accepts `--flush`, and all it does is the same sync, run for the call. It has no other effect on the write, the view or the projection, so a recipe leaves it out.
```

```
| Operation | Command Pattern | Key Rule / Note | |---|---|---| | **Peek / View** | `aperas unfold <ref> [--view <n>]` / `tree` | Peek node or render structured view lens | | **Inspect State** | `aperas show <ref> [--text]` / `backlinks` | Exact stored text, full record, or dependents | | **Insert Turn** | `cat turn.md \| aperas insert <id> --after <a>`| Pipes markdown AST subtree after anchor child | | **Zoom View** | `aperas zoom <id> --view <name>` | Re-roots view onto current Ask or Report | | **Update Node** | `echo "text" \| aperas update <id> [--text-only]`| `--text-only` preserves kids; bare tombstones | | **Insert / Reposition**| `aperas insert <par> [--after <sib>]` | Bullet `- ` inserts; no body and `< /dev/null` moves node; never `< /dev/null` on an insert with a body or pipe (it replaces the pipe, so the CLI takes it for a move) | | **Sweep / Service** | `aperas check-links` / `service status` | Sweeps internal links (about 2.4 s; every write already reports link breakage itself, so the sweep is the net, run by the Grapher at its finishing turn; it reports nothing on a clean graph, so a finding is new); reads the service without touching it (a restart is the user's to approve) | | **Flush** | `aperas flush` | Syncs every written graph to its mirror; once before `git add`, before a `grep` of the mirror, and at the end of a turn, after the last write (the Report and its zoom) | | **Link** | `[title](aperas://id/<ID>)` | The stored form of an internal reference, with `<ID>` the full `Kind:snowflake` id (`BlockNode:00E5…`); write it through `insert` and `update` and read it with `show --text` | | **Version** | `aperas --version` | Prints the version of the CLI and does not touch the service |
```

```
aperas unfold <ref> [--view <name>] # Peek node or unfold into view aperas tree --view <name> # Render structured lens of view cat turn.md | aperas insert <turn-id> --after <ask> # Insert Work + Report tree aperas zoom <id> --view <name> # Re-root view onto Ask/Report echo "text" | aperas update <id> --text-only # Update node (preserves kids) echo "- text" | aperas insert <par> --after <sib> # Insert list item (needs bullet) aperas insert <id> --after <sib> < /dev/null # Move node, no body (a move reads stdin to its end; a harness can leave it open). Move only: never on an insert with a body or pipe, because the redirect replaces the pipe and the CLI takes it for a move aperas check-links [--repair] # Sweep / repair link integrity
```

```
Run `aperas flush` once at the end of the turn, after the last write (the Report and its zoom; the graphs sync on a timer too), and before any `grep` of `<apeiron>/BlockNode.jsonld`, which is stale until a flush.
```

```
# 1. Sync the mirror, then grep the raw store for the relevant filename or symbol (<apeiron> is the graph's path in aperas.config.json, here AperasKG/Apeiron): aperas flush grep -n -C3 '<filename.ts>' <apeiron>/BlockNode.jsonld
```

```
Run `aperas flush` once, then stage verified graph mutations in the project's graph, `<apeiron>` and `<artifacts>` from `aperas.config.json`:
```

```
aperas flush git add <apeiron> <artifacts> # the graph is in the project's repository git -C AperasKG add -u # this repository: AperasKG/ is a repository of its own
```

```
**Project & Stage**: Project modified docs (`aperas project <path>`) run `aperas flush` once, and stage the project's graph (`<apeiron>` and `<artifacts>`, or `AperasKG/` in this repository).
```

```
Update existing node: `echo "content" | aperas update <id>`
```

```
Insert new node: `echo "- item" | aperas insert <parent-id>`
```

```
Reposition node without reminting: `aperas insert <node-id> --after <anchor-id> < /dev/null`.
```

```
Flush once with `aperas flush`, then stage: `git add <apeiron> <artifacts>/<path>` (or `git -C AperasKG add <path>` in this repository)
```

```
**Move nodes cleanly**: Use `aperas insert <node-id> --after <anchor-id> < /dev/null`.
```

```
Stage each write in the project's graph as it lands, after one `aperas flush` (a write reaches the mirror on a timer, so `git add` before a flush stages the old mirror): `git add <apeiron> <artifacts>` (the paths of `graphs` in `aperas.config.json`) when the graph is in the project's repository, and `git add AperasKG/` in this repository, where the graph is a repository of its own.
```

```
**The profiles**: Create `<p>` (yours), `<p>-grapher` and `<p>-coder` when they are missing: `aperas profile create <handle> --kind agent`. Check with `aperas profile list`.
```

```
**The views**: A view belongs to the profile of its owner in the table of *Hand-Off Views & Zooming* of the base skill. You create all of them, each with `aperas profile create-view <name> --profile <owner>`: `<p>-orchestrator-grapher` and `<p>-orchestrator-coder` under `<p>`, `<p>-grapher-orchestrator` under `<p>-grapher`, `<p>-coder-orchestrator` under `<p>-coder`, and `<p>-<topic>` under your own profile.
```

```
`aperas insert <node-id> --after <anchor-id>` (or `--before <anchor-id>`) with no body moves the existing node next to the anchor, keeping its ID, backlinks and history; the anchor's parent becomes the node's new parent:
```

```
aperas insert <node-id> --after <anchor-id> < /dev/null
```

```
**Preserving Children with `--text-only`**:
```

```
echo "updated text" | aperas update <item-id> --text-only
```

```
`--text-only` updates the item's `.text` (and `.title` if a lead-in exists) while leaving all existing child blocks completely untouched. > [!WARNING] > **Pipe the item's text alone**: `--text-only` takes the first line as the text and prepends any overflow raw, so a piped list (or any further blocks) as the text makes new children and leaves the item with no text. A tombstoned block comes back with `aperas revive <id> [--after <sibling>]`, which restores that block alone (its tombstoned children stay so).
```

```
**Ordinary text change without `--text-only`**: Pipe bare text with **no bullet marker**:
```

```
echo "updated text" | aperas update <item-id>
```

```
*Note*: Without `--text-only`, this replaces the item's text **and reconciles its children** (tombstoning any unstated child blocks).
```

```
Use `n.` marker when updating an ordered item (e.g. `echo "1. updated text" | aperas update <item-id>`).
```

```
**Always use `--text-only`** when retitling headings:
```

```
echo "## Corrected Heading" | aperas update <heading-id> --text-only
```

```
`--text-only` updates `.title` and `.text` while leaving child blocks completely untouched.
```

```
**Single Artifact**:
```

```
git mv old.md new.md aperas ingest <new-path> --track
```

```
Rename detection matches by abstract-text equality against tracked nodes whose old path vanished.
```

```
Preview commands (`tree`, `unfold`, `backlinks`) display truncated abstracts. To inspect exact stored state:
```

```
aperas show <ref> # Full record: props, tombstonedAt, parent, children, links, text aperas show <ref> --text # Exact stored text only, undecorated
```

```
To edit safely: dump `aperas show <ref> --text > edit.txt`, modify what is needed, and `cat edit.txt | aperas update <ref>`.
```

```
`aperas unfold <ref> --view <name>`: Adds `<ref>` to `<name>`'s `unfolds` set for persistent rendering in `aperas tree --view <name>`.
```

```
Grep the JSON-LD mirror directly for fast, untruncated content search, where `<apeiron>` is the `apeiron` path of a graph in the `graphs` of `aperas.config.json` (here `AperasKG/Apeiron`):
```

```
aperas flush # the mirror is stale until a flush grep -n -C3 '<pattern>' <apeiron>/BlockNode.jsonld
```

```
Matches are candidate IDs. Always inspect live status via `aperas show <id>`.
```

```
Use `--view` to bring distant parts of the tree together side by side:
```

```
for doc in issues/a.md discussion/b.md design/c.md; do aperas unfold "$doc" --view comparison-lens done aperas tree --view comparison-lens
```

Supersedes: <a name='id/BlockNode:00E9EC0VPR01D' class='aperas-anchor aperas-id'></a> [Grep a concrete symbol, filename, or err…](#id/BlockNode:00CS1593MR00J)
Supersedes: [aperas profile create-view <name> --prof…](#id/BlockNode:00CS1593MR00X)
Supersedes: [aperas zoom <turn-node-id> --view <view-…](#id/BlockNode:00CS1593MR01S)
Supersedes: [Update existing node: `echo "content" | …](aperas://id/BlockNode:00CS1593NR00F)
Supersedes: [Insert new node: `echo "- item" | aperas…](#id/BlockNode:00CS1593NR00G)
Supersedes: [Project: `aperas project <path> --flush`…](#id/BlockNode:00CS1593NR00S)
Supersedes: [aperas profile create-view <name> --prof…](#id/BlockNode:00CTTFFW0G007)
Supersedes: [Grep a concrete symbol, filename, or err…](#id/BlockNode:00CV2CFX70005)
Supersedes: [aperas zoom <report-id> --view <p>-coder…](#id/BlockNode:00CVJXQWNR00B)
Supersedes: [echo yes | aperas project .threads/coder…](#id/BlockNode:00CVJXQWNR00D)
Supersedes: [aperas zoom <report-id> --view <p>-graph…](#id/BlockNode:00CVJXQWNR00M)
Supersedes: [echo yes | aperas project .threads/graph…](#id/BlockNode:00CVJXQWNR00P)
Supersedes: [cat << 'EOF' | aperas insert <turn-id> -…](#id/BlockNode:00D1FMCWF8003)
Supersedes: [cat << 'EOF' | aperas insert <turn-id> -…](#id/BlockNode:00D1FMGCFG003)
Supersedes: [Grep a concrete symbol, filename, or err…](#id/BlockNode:00E5KGFK9800G)
Supersedes: [# 1. Grep the raw store for the relevant…](#id/BlockNode:00E5KGFK9801M)
Supersedes: [Stage verified graph mutations in the pr…](#id/BlockNode:00E5KGFK9801W)
Supersedes: [**Project & Stage**: Project modified do…](#id/BlockNode:00E5KGFK98027)
Supersedes: [Reposition node without reminting: `aper…](aperas://id/BlockNode:00E5KGFK98029)
Supersedes: [Stage: `git add <apeiron> <artifacts>/<p…](#id/BlockNode:00E5KGFK9802D)
Supersedes: [**Move nodes cleanly**: Use `aperas inse…](#id/BlockNode:00E5KGFK98030)
Supersedes: [Stage each write in the project's graph …](#id/BlockNode:00E5KGFK9803B)
Supersedes: [# RIGHT: an insert with a body takes the…](#id/BlockNode:00E8KPTJPR004)
Supersedes: [echo "updated text" | aperas update <ite…](#id/BlockNode:00E8KPZSN0002)
Supersedes: [cat <temp-file>.md | aperas update <id> …](#id/BlockNode:00E8KPZSN0005)

### The bare `aperas` as the Rust binary — added and superseded units, v4.11 <a name='id/BlockNode:00EBSVEYR0001' class='aperas-anchor aperas-id'></a>

```
**Everywhere else**: The bare `aperas` applies, and so it does in this repository, where it is the Rust binary that talks to the built copy of the service (the `aperas-src` command runs the checkout's source; see *Working on the Aperas checkout* in [`references/mechanics.md`](references/mechanics.md)).
```

```
**The caller's directory**: A command starts from the caller's directory (`APERAS_CWD` when set, else the working directory) and walks up to the nearest `aperas.config.json`, which is the project. The bare `aperas` (a Rust binary) and the `aperas-src` shim keep the directory they were called from, and no recipe sets `APERAS_APEIRON_ROOT` or `APERAS_ARTIFACTS_ROOT`.
```

```
Before handing a code change back, and at Step 7, run `npm run verify`, which runs the `commit`, `graphops`, `processes`, `caches` and `client` suites in that order, each against its own budget; the reporter prints a warning once a run is past its suite's budget. `npm run verify:processes` runs the `processes` suite alone.
```

```
**Verify before handing back**: Run `npm run verify` (from `monorepo/`) before handing a code change back; it runs the `commit`, `graphops`, `processes`, `caches` and `client` suites in that order (each against its own budget), and the reporter prints a warning once a run is past its suite's budget. If a suite passes its budget, stop and report to the user with a `**Question — <topic>**`: the suite has outgrown its budget and needs a split. `npm run verify -- --suite demand` runs the corpus checks on a copy of the real mirror and takes more than a minute, with no budget and no warning; run it only when the user asks for it.
```

```
**For Code/Engine changes**: Execute `npm run verify` from `monorepo/`, which runs the `commit`, `graphops`, `processes`, `caches` and `client` suites in that order, each against its own budget; the reporter prints a warning once a run is past its suite's budget.
If a suite passes its budget, stop and report to the user: the suite has outgrown its budget and needs a split. Do not keep waiting.
`npm run verify -- --suite demand` runs the corpus checks on a copy of the real mirror and takes more than a minute, with no budget and no warning; run it only when the user asks for it.
```

```
**Two commands**: The bare `aperas` is a Rust binary (installed at `~/.local/bin/aperas`, a link to `monorepo/.built/current/aperas`) that talks to the service, and the service runs the built copy (with `refresh:built` it is the code the real service runs), and `aperas-src` is the shim of the source, which runs `monorepo/packages/cli/src/aperas.ts` through `tsx` so that every edit is live on the next command. Both keep the caller's directory in `APERAS_CWD`. Use `aperas-src` to try a recipe against the code under change, in a scratch project (`aperas init` in a new directory, with its own `httpPort` and `runtimeDir` turned on in its config, so that its service does not meet the real one).
```

```
**The workflow of a change**: Verify with `npm run verify` (the `commit`, `graphops`, `processes`, `caches` and `client` suites, in that order), then `npm run refresh:built` in `monorepo/` to build the change into the built copy, then `aperas service restart`, which the user approves. A refresh whose build or smoke test fails changes nothing, and it never changes the running service, which holds its bundle open.
```

```
**Prefix**: Where the host exports a `LD_LIBRARY_PATH` of its own libraries, a bare `npm` or `node` call fails with an OpenSSL error; run them as `env -u LD_LIBRARY_PATH npm ...`. The bare `aperas` needs no prefix, and the `aperas-src` shim sets it itself.
```

Supersedes: <a name='id/BlockNode:00EBSVEYR000A' class='aperas-anchor aperas-id'></a> [dropped unit](#id/BlockNode:00E5KGFK9800C)
Supersedes: [dropped unit](#id/BlockNode:00E5KGFK9800D)
Supersedes: [dropped unit](#id/BlockNode:00E5KGFK9801A)
Supersedes: [dropped unit](#id/BlockNode:00E5KGFK9801R)
Supersedes: [dropped unit](#id/BlockNode:00E5KGFK9804A)
Supersedes: [dropped unit](#id/BlockNode:00E8KPTJPR00G)
Supersedes: [dropped unit](#id/BlockNode:00E8KPTJPR00H)
Supersedes: [dropped unit](#id/BlockNode:00E8KPTJPR00J)

## v4.12 additions — delta on the v4 snapshot <a name='id/BlockNode:00EBTEN7FR001' class='aperas-anchor aperas-id'></a>

### aperas — added units, v4.12 <a name='id/BlockNode:00EBTEN7FR002' class='aperas-anchor aperas-id'></a>

```
Status: **v4.12.0** — Base skill for all Aperas roles.
```

Supersedes: <a name='id/BlockNode:00EBTEN7G0000' class='aperas-anchor aperas-id'></a> [v4.11 Status line](#id/BlockNode:00E8THB95R002)

### aperas-grapher — added units, v4.12 <a name='id/BlockNode:00EBTEN7G0001' class='aperas-anchor aperas-id'></a>

```
Status: **v4.12.0** — Grapher role skill.
```

Supersedes: <a name='id/BlockNode:00EBTEN7G0003' class='aperas-anchor aperas-id'></a> [v4.11 Status line](#id/BlockNode:00E8THB95R005)

### aperas-orchestrator — added units, v4.12 <a name='id/BlockNode:00EBTEN7G0004' class='aperas-anchor aperas-id'></a>

```
Status: **v4.12.0** — Orchestrator role skill.
```

Supersedes: <a name='id/BlockNode:00EBTEN7G0006' class='aperas-anchor aperas-id'></a> [v4.11 Status line](#id/BlockNode:00E8TFRMC8003)

### aperas/references/mechanics — added units, v4.12 <a name='id/BlockNode:00EBTEN7G0007' class='aperas-anchor aperas-id'></a>

```
Status: **v4.12.0** — On-demand reference manual for advanced graph mutations, AST parsing rules, CLI syntax subtleties, and troubleshooting. Consulted by subagents when executing non-trivial graph operations.
```

Supersedes: <a name='id/BlockNode:00EBTEN7G0009' class='aperas-anchor aperas-id'></a> [v4.11 Status line](#id/BlockNode:00E8THB95R008)

## v4.13 additions — delta on the v4 snapshot <a name='id/BlockNode:00EBW1Y7WG001' class='aperas-anchor aperas-id'></a>

### aperas — added units, v4.13 <a name='id/BlockNode:00EBW1Y7WG002' class='aperas-anchor aperas-id'></a>

```
Status: **v4.13.0** — Base skill for all Aperas roles.
```

Supersedes: <a name='id/BlockNode:00EBW1Y7WG004' class='aperas-anchor aperas-id'></a> [v4.12 Status line](#id/BlockNode:00EBTEN7FR003)

```
**Finishing Turn**: Repeat steps 6–8 as needed, then Grapher executes the finishing turn (recurring patterns to `concepts.md`, settled outcomes to design and history, then the fold of the task's two threads into the graph, which replaces the prune as the way a thread shrinks).
```

```
**The fold keeps the gradient**: When a task's threads are folded at its finishing turn, every link into the task from the content graph is repointed to the extracted destination before the blocks go, and the origin gets an up link in place of the old one. The stub left in the thread links up to the destinations and the stub unfolds into them.
```

### aperas-coder — added units, v4.13 <a name='id/BlockNode:00EBW1Y7WG007' class='aperas-anchor aperas-id'></a>

```
**Your thread is folded, not kept**: At the task's finishing turn the Grapher folds your thread into the graph. An own-mistake `**Friction — <topic>**` is read as a lesson and goes to `concepts.md`, so state it plainly with its cause.
```

### aperas-grapher — added units, v4.13 <a name='id/BlockNode:00EBW1Y7WG009' class='aperas-anchor aperas-id'></a>

```
Status: **v4.13.0** — Grapher role skill.
```

Supersedes: <a name='id/BlockNode:00EBW1Y7WG00B' class='aperas-anchor aperas-id'></a> [v4.12 Status line](#id/BlockNode:00EBTEN7G0002)

```
**Lessons**: A lesson from the task goes to `Lessons` > `From Aperas` in `artifacts/concepts.md` (`ArtifactNode:00EBW0CE88000`). A role's own-mistake Friction is a lesson and not an issue, because it names no defect in the tool.
```

```
**Fold**: After Promote and before Check Links, fold the task's threads into the graph. Only the Grapher folds, and it folds both `.threads/grapher.md` and `.threads/coder.md`. The fold replaces the prune as the way a thread shrinks. Read each turn and write little: the work is mostly reading. The design is `design/aperas-skill.md`, *Folding*.
```

```
**Extract first**: Extract each turn's lasting content into its destination (design, history, issues, `concepts.md`) when it is missing, then repoint every link into the task's blocks from the content graph (`aperas backlinks <id> --text` lists them) to the destination before the blocks go. The cited blocks are not kept in place, and the origin gets an up link instead, which also keeps the citation direction.
```

```
**The stub is not uniform**: A turn that yields a lesson folds up into a sub-stub of its own, linked to the lesson. A chain of topics that yields nothing leaves no stub at all. Topics that yield something together fold into one stub. The stub unfolds into what was extracted.
```

```
**Scope**: Fold the finished task only, never the current one.
```

```
**Backlog**: Tasks already in the threads fold in order of size, small first, in separate passes: tasks of 100 blocks or fewer first, and each very large task a pass of its own over several turns.
```

### Prune, now a fallback — added and superseded units, v4.13 <a name='id/BlockNode:00EBW1Y7WG00J' class='aperas-anchor aperas-id'></a>

```
**Prune (fallback)**: The fold is the way a thread shrinks. When a thread warned of reaching its size cap and nothing in it is foldable, tombstone finished tasks with `aperas remove`.
```

Supersedes: <a name='id/BlockNode:00EBW1Y7WG00M' class='aperas-anchor aperas-id'></a> [v4 Prune unit](#id/BlockNode:00E5KGFK98028)

### aperas-orchestrator — added units, v4.13 <a name='id/BlockNode:00EBW1Y7WG00N' class='aperas-anchor aperas-id'></a>

```
Status: **v4.13.0** — Orchestrator role skill.
```

Supersedes: <a name='id/BlockNode:00EBW1Y7WG00Q' class='aperas-anchor aperas-id'></a> [v4.12 Status line](#id/BlockNode:00EBTEN7G0005)

```
Dispatch `aperas-grapher` for the finishing turn (promoting recurring patterns to `concepts.md` and settled outcomes to design and history, folding the task's Grapher and Coder threads into the graph, dashboard update, link checks, staging).
```

### aperas/references/mechanics — added units, v4.13 <a name='id/BlockNode:00EBW1Y7WG00S' class='aperas-anchor aperas-id'></a>

```
Status: **v4.13.0** — On-demand reference manual for advanced graph mutations, AST parsing rules, CLI syntax subtleties, and troubleshooting. Consulted by subagents when executing non-trivial graph operations.
```

Supersedes: <a name='id/BlockNode:00EBW1Y7WG00V' class='aperas-anchor aperas-id'></a> [v4.12 Status line](#id/BlockNode:00EBTEN7G0008)

## v4.13.1 additions — delta on the v4 snapshot <a name='id/BlockNode:00EBWBM2C0001' class='aperas-anchor aperas-id'></a>

### aperas — added units, v4.13.1 <a name='id/BlockNode:00EBWBM2C0002' class='aperas-anchor aperas-id'></a>

```
Status: **v4.13.1** — Base skill for all Aperas roles.
```

```
**The fold keeps the gradient**: When a task's threads are folded at its finishing turn, every link into the task from the content graph is repointed to the extracted destination before the blocks go, and the origin gets an up link in place of the old one. Links between tasks folded in the same pass need no repointing, and a link from a task that stays into a folded one is repointed to the stub or its destination. The stub left in the thread keeps the task heading with one list item under it (what was extracted, links to the destinations, the `Transcript` paths), and a turn that yielded a lesson keeps its Turn heading as a sub-stub linked to the lesson; the stub unfolds into the destinations.
```

Supersedes: <a name='id/BlockNode:00EBWBM2C0005' class='aperas-anchor aperas-id'></a> [v4.13 Status line](#id/BlockNode:00EBW1Y7WG003), [v4.13 gradient bullet](#id/BlockNode:00EBW1Y7WG006)

### aperas-coder — added units, v4.13.1 <a name='id/BlockNode:00EBWBM2C0006' class='aperas-anchor aperas-id'></a>

```
Status: **v4.13.1** — Coder role skill.
```

Supersedes: <a name='id/BlockNode:00EBWBM2C0008' class='aperas-anchor aperas-id'></a> [v4.13 Status line](#id/BlockNode:00EBW1Y7WG008)

### aperas-grapher — added units, v4.13.1 <a name='id/BlockNode:00EBWBM2C0009' class='aperas-anchor aperas-id'></a>

```
Status: **v4.13.1** — Grapher role skill.
```

```
**The stub is not uniform**: The stub keeps the task heading with one list item under it: what was extracted, links to the destinations, and the `Transcript` paths. A turn that yielded a lesson keeps its Turn heading as a sub-stub, linked to the lesson. A chain of topics that yields nothing leaves no stub at all. Topics that yield something together fold into one stub. The stub unfolds into what was extracted.
```

```
**Scope**: Fold the finished task only, never the current one. The other tasks of its topic do not block the fold: only the task being folded must be finished.
```

```
**Links between threads**: Links between tasks folded in the same pass need no repointing. A link from a task that stays into a folded one (the coder thread links into the grapher thread and the reverse) is repointed to the stub or its destination before the blocks go.
```

Supersedes: <a name='id/BlockNode:00EBWBM2C000E' class='aperas-anchor aperas-id'></a> [v4.13 Status line](#id/BlockNode:00EBW1Y7WG00A), [v4.13 stub unit](#id/BlockNode:00EBW1Y7WG00F), [v4.13 Scope unit](#id/BlockNode:00EBW1Y7WG00G)

### aperas-orchestrator — added units, v4.13.1 <a name='id/BlockNode:00EBWBM2C000F' class='aperas-anchor aperas-id'></a>

```
Status: **v4.13.1** — Orchestrator role skill.
```

```
Dispatch `aperas-grapher` for the finishing turn (promoting recurring patterns to `concepts.md` and settled outcomes to design and history, folding the task's Grapher and Coder threads into the graph (the other tasks of the topic do not block it; only the task being folded must be finished), dashboard update, link checks, staging).
```

Supersedes: <a name='id/BlockNode:00EBWBM2C000J' class='aperas-anchor aperas-id'></a> [v4.13 Status line](#id/BlockNode:00EBW1Y7WG00P), [v4.13 finishing-turn dispatch](#id/BlockNode:00EBW1Y7WG00R)

### aperas/references/mechanics — added units, v4.13.1 <a name='id/BlockNode:00EBWBM2C000K' class='aperas-anchor aperas-id'></a>

```
Status: **v4.13.1** — On-demand reference manual for advanced graph mutations, AST parsing rules, CLI syntax subtleties, and troubleshooting. Consulted by subagents when executing non-trivial graph operations.
```

Supersedes: <a name='id/BlockNode:00EBWBM2C000N' class='aperas-anchor aperas-id'></a> [v4.13 Status line](#id/BlockNode:00EBW1Y7WG00T)

## v4.14.0 additions — delta on the v4 snapshot <a name='id/BlockNode:00EBX2ASQ0000' class='aperas-anchor aperas-id'></a>

### aperas — added units, v4.14.0 <a name='id/BlockNode:00EBX2ASQ0001' class='aperas-anchor aperas-id'></a>

```
Status: **v4.14.0** — Base skill for all Aperas roles.
```

```
**The fold keeps the gradient**: When a task's threads are folded at its finishing turn, every link into the task from the content graph is repointed to the extracted destination before the blocks go, and the origin gets an up link in place of the old one. Links between tasks folded in the same pass need no repointing, and a link from a task that stays into a folded one is repointed to the stub or its destination. The stub left in the thread keeps the task heading with one list item under it (what was extracted, links to the destinations, the `Transcript` paths), and a turn that yielded a lesson keeps its Turn heading as a sub-stub linked to the lesson; the stub unfolds into the destinations.
```

```
| Operation | Command Pattern | Key Rule / Note |
|---|---|---|
| **Peek / View** | `aperas unfold <ref> [--view <n>]` / `tree` | Peek node or render structured view lens |
| **Read a Subtree** | `aperas tree <ref> --detail long [--depth <n>]` | Full text of every node of the subtree in one call, against `unfold` (one level) and `show --text` (one node); `--detail short` is the default; a link prints as title and id and is not followed |
| **Inspect State** | `aperas show <ref> [--text]` / `backlinks` | Exact stored text, full record, or dependents |
| **Insert Turn** | `cat turn.md \| aperas insert <id> --after <a>`| Pipes markdown AST subtree after anchor child |
| **Zoom View** | `aperas zoom <id> --view <name>` | Re-roots view onto current Ask or Report |
| **Update Node** | `echo "text" \| aperas update <id> [--text-only]`| `--text-only` preserves kids; bare tombstones |
| **Insert / Reposition**| `aperas insert <par> [--after <sib>]` | Bullet `- ` inserts; no body and `< /dev/null` moves node; never `< /dev/null` on an insert with a body or pipe (it replaces the pipe, so the CLI takes it for a move) |
| **Sweep / Service** | `aperas check-links` / `service status` | Sweeps internal links (about 2.4 s; every write already reports link breakage itself, so the sweep is the net, run by the Grapher at its finishing turn; it reports nothing on a clean graph, so a finding is new); reads the service without touching it (a restart is the user's to approve) |
| **Flush** | `aperas flush` | Syncs every written graph to its mirror; once before `git add`, before a `grep` of the mirror, and at the end of a turn, after the last write (the Report and its zoom) |
| **Link** | `[title](aperas://id/<ID>)` | The stored form of an internal reference, with `<ID>` the full `Kind:snowflake` id (`BlockNode:00E5…`); write it through `insert` and `update` and read it with `show --text` |
| **Version** | `aperas --version` | Prints the version of the CLI and does not touch the service |
```

```
aperas unfold <ref> [--view <name>]                          # Peek node or unfold into view
aperas tree --view <name>                                    # Render structured lens of view
aperas tree <ref> --detail long [--depth <n>]                # Full text of a whole subtree in one call
cat turn.md | aperas insert <turn-id> --after <ask>  # Insert Work + Report tree
aperas zoom <id> --view <name>                       # Re-root view onto Ask/Report
echo "text" | aperas update <id> --text-only         # Update node (preserves kids)
echo "- text" | aperas insert <par> --after <sib>    # Insert list item (needs bullet)
aperas insert <id> --after <sib> < /dev/null         # Move node, no body (a move reads stdin to its end; a harness can leave it open). Move only: never on an insert with a body or pipe, because the redirect replaces the pipe and the CLI takes it for a move
aperas check-links [--repair]                                # Sweep / repair link integrity
```

Supersedes: <a name='id/BlockNode:00EBX2ASQ0006' class='aperas-anchor aperas-id'></a> [v4.13.1 Status line](#id/BlockNode:00EBWBM2C0003), [v4.13.1 gradient bullet](#id/BlockNode:00EBWBM2C0004), [v4.11 Quick Syntax table](#id/BlockNode:00E9EC0VPR006), [v4.11 Common Command Patterns](#id/BlockNode:00E9EC0VPR007)

### aperas-coder — added units, v4.14.0 <a name='id/BlockNode:00EBX2ASQ0007' class='aperas-anchor aperas-id'></a>

```
Status: **v4.14.0** — Coder role skill.
```

```
Recover context from earlier turns in `.threads/coder.md` if continuing an active task; read a turn or a task whole with `aperas tree <id> --detail long [--depth <n>]` (full text of every node of the subtree in one call), never a whole thread.
```

Supersedes: <a name='id/BlockNode:00EBX2ASQ000A' class='aperas-anchor aperas-id'></a> [v4.13.1 Status line](#id/BlockNode:00EBWBM2C0007), [v4.4 coder recover-context unit](#id/BlockNode:00CV2CFX78019)

### aperas-grapher — added units, v4.14.0 <a name='id/BlockNode:00EBX2ASQ000B' class='aperas-anchor aperas-id'></a>

```
Status: **v4.14.0** — Grapher role skill.
```

```
**Fold**: After Promote and before Check Links, fold the task's threads into the graph. Only the Grapher folds, and it folds both `.threads/grapher.md` and `.threads/coder.md`. The fold replaces the prune as the way a thread shrinks. Read each turn and write little: the work is mostly reading. Read a task whole with `aperas tree <task-id> --detail long` (one call prints the full text of every node of the subtree; add `--depth <n>` to limit it) before extracting, and never print a whole thread. The design is `design/aperas-skill.md`, *Folding*.
```

```
Unfold content: `aperas unfold <ref>` (one level); read a whole subtree with `aperas tree <ref> --detail long [--depth <n>]`, and one node's exact text with `aperas show <ref> --text`.
```

```
**The stub is not uniform**: The stub keeps the task heading with one list item under it: what was extracted, links to the destinations, and the `Transcript` paths. A turn that yielded a lesson keeps its Turn heading as a sub-stub, linked to the lesson; a task with a lesson turn and other turns gets both its task item and the sub-stub of the lesson turn. A chain of topics that yields nothing leaves no stub at all. Topics that yield something together fold into one stub. The stub unfolds into what was extracted.
```

Supersedes: <a name='id/BlockNode:00EBX2ASQ000F' class='aperas-anchor aperas-id'></a> [v4.13.1 Status line](#id/BlockNode:00EBWBM2C000A), [v4.13 Fold unit](#id/BlockNode:00EBW1Y7WG00D), [v4 Unfold content unit](#id/BlockNode:00CS1593NR009), [v4.13.1 stub unit](#id/BlockNode:00EBWBM2C000B)

### aperas-orchestrator — added units, v4.14.0 <a name='id/BlockNode:00EBX6YDTR001' class='aperas-anchor aperas-id'></a>

```
Status: **v4.14.0** — Orchestrator role skill.
```

Supersedes: <a name='id/BlockNode:00EBX6YDTR003' class='aperas-anchor aperas-id'></a> [v4.13.1 Status line](#id/BlockNode:00EBWBM2C000G)

### aperas/references/mechanics — added units, v4.14.0 <a name='id/BlockNode:00EBX2ASQ000G' class='aperas-anchor aperas-id'></a>

```
Status: **v4.14.0** — On-demand reference manual for advanced graph mutations, AST parsing rules, CLI syntax subtleties, and troubleshooting. Consulted by subagents when executing non-trivial graph operations.
```

```
Preview commands (`tree`, `unfold`, `backlinks`) display truncated abstracts (`aperas tree <ref> --detail long` prints the full text of a whole subtree). To inspect exact stored state:
```

```
aperas show <ref>          # Full record: props, tombstonedAt, parent, children, links, text
aperas show <ref> --text   # Exact stored text only, undecorated
```

```
To edit safely: dump `aperas show <ref> --text > edit.txt`, modify what is needed, and `cat edit.txt | aperas update <ref>`.
```

```
`aperas tree <ref> --detail long [--depth <n>]` prints the full text of every node of the subtree under `<ref>` in one call (`--depth n` limits how many levels). It is for reading a whole subtree, where `aperas unfold <ref>` shows one level and `aperas show <ref> --text` one node.
```

```
**`--detail`**: `short` is the default (the abstracts of the other `tree` renders); `long` is the only other value, and any other value is refused.
```

```
**Links**: A link prints as its title and id and is not followed into its target.
```

```
**HTTP API**: The `tree` op takes `detail` as well.
```

```
**Design**: `design/treeview.md`, *Rendering*, "Text of a subtree".
```

Supersedes: <a name='id/BlockNode:00EBX2ASQ000R' class='aperas-anchor aperas-id'></a> [v4.13.1 Status line](#id/BlockNode:00EBWBM2C000M), [v4.11 Raw Node State unit](#id/BlockNode:00E9EC0VPR014)

## v4.14.1 additions — delta on the v4 snapshot <a name='id/BlockNode:00EBZAQ61G001' class='aperas-anchor aperas-id'></a>

### aperas — added units, v4.14.1 <a name='id/BlockNode:00EBZAQ61G002' class='aperas-anchor aperas-id'></a>

```
Status: **v4.14.1** — Base skill for all Aperas roles.
```

Supersedes: <a name='id/BlockNode:00EBZAQ61R001' class='aperas-anchor aperas-id'></a> [v4.14.0 Status line](#id/BlockNode:00EBX2ASQ0002)

### aperas-coder — added units, v4.14.1 <a name='id/BlockNode:00EBZAQ61R002' class='aperas-anchor aperas-id'></a>

```
Status: **v4.14.1** — Coder role skill.
```

Supersedes: <a name='id/BlockNode:00EBZAQ61R004' class='aperas-anchor aperas-id'></a> [v4.14.0 Status line](#id/BlockNode:00EBX2ASQ0008)

### aperas-grapher — added units, v4.14.1 <a name='id/BlockNode:00EBZAQ61R005' class='aperas-anchor aperas-id'></a>

```
Status: **v4.14.1** — Grapher role skill.
```

Supersedes: <a name='id/BlockNode:00EBZAQ61R007' class='aperas-anchor aperas-id'></a> [v4.14.0 Status line](#id/BlockNode:00EBX2ASQ000C)

### aperas-orchestrator — added units, v4.14.1 <a name='id/BlockNode:00EBZAQ61R008' class='aperas-anchor aperas-id'></a>

```
Status: **v4.14.1** — Orchestrator role skill.
```

```
> [!IMPORTANT]
> **Reload After a Compaction or a Skill Edit**:
> A compaction keeps the latest loaded copy of a skill but can cut it short at the tail, and a long session holds the copy it loaded. When a compaction notice is at the top of the context, the first call of the turn is the `Skill` tool for `aperas` and `aperas-orchestrator` (the tool reads the file on disk), before any reply, read or write, and whatever the compaction summary or the harness note about invoked skills says. The same reload follows a verified skill edit.
```

Supersedes: <a name='id/BlockNode:00EBZAQ61R00B' class='aperas-anchor aperas-id'></a> [v4.14.0 Status line](#id/BlockNode:00EBX6YDTR002), [v4.13 Reload unit](#id/BlockNode:00E9ADK9E0001)

### aperas/references/mechanics — added units, v4.14.1 <a name='id/BlockNode:00EBZAQ61R00C' class='aperas-anchor aperas-id'></a>

```
Status: **v4.14.1** — On-demand reference manual for advanced graph mutations, AST parsing rules, CLI syntax subtleties, and troubleshooting. Consulted by subagents when executing non-trivial graph operations.
```

Supersedes: <a name='id/BlockNode:00EBZAQ61R00E' class='aperas-anchor aperas-id'></a> [v4.14.0 Status line](#id/BlockNode:00EBX2ASQ000H)

## v4.15.0 additions — delta on the v4 snapshot <a name='id/BlockNode:00ECKKB8D0001' class='aperas-anchor aperas-id'></a>

### aperas — added units, v4.15.0 <a name='id/BlockNode:00ECKKB8D0002' class='aperas-anchor aperas-id'></a>

```
Status: **v4.15.0** — Base skill for all Aperas roles.
```

```
**An address is not a path on disk**: A command takes an address or a path inside a graph, never a file of a projection or of a mirror. Side by side:
```

```
| Takes a command | Is a file on disk, which no command takes |
|---|---|
| `.threads/grapher.md` (the alias of the threads graph) | `.threads/artifacts/grapher.md` |
| `aperas://threads.<projectId>/grapher.md` | `docs/graph/.threads/artifacts/grapher.md` (a threads graph that a record of `graphs` puts elsewhere) |
| `aperas://<graphId>/design/core.md`, or `design/core.md` for the default graph | `AperasKG/artifacts/design/core.md` |
```

```
The prefix `aperas://` is part of the address and is required. Never pass an `artifacts/` path to a command, whether it came from a listing, an error message or a mirror: take the part under the graph's `artifacts` folder and name it by its address (`aperas://<graphId>/<that part>`; for the threads graph `.threads/<that part>` too). When a command is given such a path it refuses and names the address.
```

```
> [!CRITICAL]
> **NEVER START WITH** file-reading tools (`view_file`, `cat`, `head`, `grep_search`) on any path under `artifacts/` before inspecting the graph via `aperas`.
> An `artifacts/**.md` path in your hand is a **node reference**, not a file path: name the node by its address (see *An address is not a path on disk* in Philosophy).
```

```
`<apeiron>` is the `apeiron` path of the record of the graph you mean in `graphs` of `aperas.config.json` (the config's own directory is the base of the path; a project has one record for each graph, so pick the one that holds the target: the graph named by `--graph <id>`, the `graph` field of the HTTP API or the `aperas://<graphId>/` of an address, the graph the config's `default` names for a bare path, or the threads graph, whose mirror is `.threads/Apeiron` unless a record of the id `threads.<projectId>` puts it elsewhere). A graph's id is the `graphId` of the `aperas.graph.json` in its apeiron folder, else `tree`. Where there is no config entry to read, the standard layout is `AperasKG/Apeiron`. `-C3` context is essential to capture the `@id` line and surrounding fields (which vary in position).
```

```
> [!IMPORTANT]
> **`.threads/` is a graph path, not a local directory**:
> `.threads/` is a graph node path in the project's threads graph (`threads.<projectId>`), an alias that every command takes whatever the layout. By default its mirror is `.threads/Apeiron/` and its projections are `.threads/artifacts/`, both in the project root and Git-ignored (the entries `aperas init` writes to `.gitignore`); a record of `graphs` with the id `threads.<projectId>` overrides that place (for example `docs/graph/.threads/`), and then the files are there and the alias stays the same.
> Never run `ls .threads/` or `cat .threads/...` for a thread. Access threads strictly through graph commands (`aperas tree .threads/grapher.md`, `aperas show .threads/grapher.md`).
```

```
Graph mutations, one `git add <apeiron> <artifacts>` for the pair of each graph written (the pair of its record in `graphs` of `aperas.config.json`; the threads graph's pair too when it is tracked, since by default it is Git-ignored) when the graph is in the project's repository, and in this repository `git -C AperasKG add -u`, since `AperasKG/` is a repository of its own.
```

```
**The project**: `aperas.config.json`, found by the walk-up from the caller's directory, names the project (`projectId`) and its graphs (`graphs`, each `{ "apeiron": ..., "artifacts": ... }`, paths relative to the config; `default` names the graph a bare path means, and is required with several content graphs). The threads graph (`.threads/`) and the views graph (`.views/`) of the project are the folders beside the config unless a record of `graphs` with the id `threads.<projectId>` or `views.<projectId>` puts them elsewhere.
```

```
**Resolution Rule**: CLI paths resolve inside a graph, never against `$CWD` or the code root (`aperas project discussion/foo.md` is correct). A bare path means the default graph (or the graph `--graph <id>` names); a path of the threads graph starts at `.threads/`; a path of another graph is the address `aperas://<graphId>/<path>`. A path under an `artifacts/` folder on disk is none of these and is refused with the address that names it.
```

Supersedes: <a name='id/BlockNode:00ECKKB8D000D' class='aperas-anchor aperas-id'></a> [v4.14 unit](#id/BlockNode:00EBZAQ61R000), [v4.14 unit](#id/BlockNode:00E5KGFK9800J), [v4.14 unit](#id/BlockNode:00E9EC0VPG006), [v4.14 unit](#id/BlockNode:00E5KGFK9800Y), [v4.14 unit](#id/BlockNode:00E5KGFK98012)

```
- Grep a concrete symbol, filename, or error string in the raw store (run `aperas flush` first: the mirror is stale until a flush):
aperas flush
grep -n -C3 '<identifier>' <apeiron>/BlockNode.jsonld
`<apeiron>` is the `apeiron` path of the record of the graph you mean in `graphs` of `aperas.config.json` (the config's own directory is the base of the path; a project has one record for each graph, so pick the one that holds the target: the graph named by `--graph <id>`, the `graph` field of the HTTP API or the `aperas://<graphId>/` of an address, the graph the config's `default` names for a bare path, or the threads graph, whose mirror is `.threads/Apeiron` unless a record of the id `threads.<projectId>` puts it elsewhere). A graph's id is the `graphId` of the `aperas.graph.json` in its apeiron folder, else `tree`. Where there is no config entry to read, the standard layout is `AperasKG/Apeiron`. `-C3` context is essential to capture the `@id` line and surrounding fields (which vary in position).
> [!WARNING]
> **Grep on symlinks (`git grep` and `grep -r` skip a symlinked graph)**:
> `git grep` and standard `grep -r` (lowercase `-r`) do **not** follow symlinks. In this repository `AperasKG` is a symlink to `../AperasKG`, so they silently skip it when run from the code repo root. Always use `grep -R` (uppercase `-R`) to follow symlinks when searching across repos, or target `<apeiron>/BlockNode.jsonld` directly (here `AperasKG/Apeiron/BlockNode.jsonld`, and `../AperasKG/Apeiron/BlockNode.jsonld` from `monorepo/`).
```

### aperas-coder — added units, v4.15.0 <a name='id/BlockNode:00ECKKB8D000E' class='aperas-anchor aperas-id'></a>

```
Status: **v4.15.0** — Coder role skill.
```

```
# 1. Sync the mirror, then grep the raw store for the relevant filename or symbol (<apeiron> is the apeiron path of the record of the graph you mean in `graphs` of aperas.config.json, here AperasKG/Apeiron; each graph has its own pair):
aperas flush
grep -n -C3 '<filename.ts>' <apeiron>/BlockNode.jsonld

# 2. Unfold matching nodes:
aperas unfold <id>

# 3. Follow forward links up to the governing design tier:
aperas unfold <design-block-id>
```

Supersedes: <a name='id/BlockNode:00ECKKB8D000H' class='aperas-anchor aperas-id'></a> [v4.14 unit](#id/BlockNode:00EBZAQ61R003), [v4.14 unit](#id/BlockNode:00E9EC0VPR009)

### aperas-grapher — added units, v4.15.0 <a name='id/BlockNode:00ECKKB8D000J' class='aperas-anchor aperas-id'></a>

```
Status: **v4.15.0** — Grapher role skill.
```

```
Run `aperas flush` once, then stage verified graph mutations, one `<apeiron>` and `<artifacts>` pair for each graph written (the pair of its record in `graphs` of `aperas.config.json`; the threads graph's pair is `.threads/Apeiron` and `.threads/artifacts` unless a record puts it elsewhere):
```

```
5. **Project & Stage**: Project modified docs (`aperas project <path>`) run `aperas flush` once, and stage the pair of each graph written (`<apeiron>` and `<artifacts>`, or `AperasKG/` in this repository). `aperas project` takes the path inside the graph (`aperas project <path>`, `--graph <id>` for a graph that is not the default, or the address `aperas://<graphId>/<path>`), never a file of a projection.
```

```
Flush once with `aperas flush`, then stage the pair of the graph written: `git add <apeiron> <artifacts>/<path>` (or `git -C AperasKG add <path>` in this repository)
```

Supersedes: <a name='id/BlockNode:00ECKKB8D000Q' class='aperas-anchor aperas-id'></a> [v4.14 unit](#id/BlockNode:00EBZAQ61R006), [v4.14 unit](#id/BlockNode:00E9EC0VPR00A), [v4.14 unit](#id/BlockNode:00E9EC0VPR00C), [v4.14 unit](#id/BlockNode:00E9EC0VPR00G)

```
- Run `aperas flush` once, then stage verified graph mutations, one `<apeiron>` and `<artifacts>` pair for each graph written (the pair of its record in `graphs` of `aperas.config.json`; the threads graph's pair is `.threads/Apeiron` and `.threads/artifacts` unless a record puts it elsewhere):
aperas flush
git add <apeiron> <artifacts>   # the graph is in the project's repository
git -C AperasKG add -u          # this repository: AperasKG/ is a repository of its own
```

### aperas-orchestrator — added units, v4.15.0 <a name='id/BlockNode:00ECKKB8D000R' class='aperas-anchor aperas-id'></a>

```
Status: **v4.15.0** — Orchestrator role skill.
```

```
Stage each write in the project's graph as it lands, after one `aperas flush` (a write reaches the mirror on a timer, so `git add` before a flush stages the old mirror): `git add <apeiron> <artifacts>` for the pair of each graph written (the paths of its record in `graphs` of `aperas.config.json`) when the graph is in the project's repository, and `git add AperasKG/` in this repository, where the graph is a repository of its own.
```

Supersedes: <a name='id/BlockNode:00ECKKB8D000V' class='aperas-anchor aperas-id'></a> [v4.14 unit](#id/BlockNode:00EBZAQ61R009)

### aperas/references/mechanics — added units, v4.15.0 <a name='id/BlockNode:00ECKKB8D000W' class='aperas-anchor aperas-id'></a>

```
Status: **v4.15.0** — On-demand reference manual for advanced graph mutations, AST parsing rules, CLI syntax subtleties, and troubleshooting. Consulted by subagents when executing non-trivial graph operations.
```

```
Grep the JSON-LD mirror directly for fast, untruncated content search, where `<apeiron>` is the `apeiron` path of the record of the graph you mean in the `graphs` of `aperas.config.json` (here `AperasKG/Apeiron`; the threads graph's is `.threads/Apeiron` unless a record of the id `threads.<projectId>` puts it elsewhere, and each graph has its own `<apeiron>` and `<artifacts>` pair):
```

Supersedes: <a name='id/BlockNode:00ECKKB8D000Z' class='aperas-anchor aperas-id'></a> [v4.14 unit](#id/BlockNode:00EBZAQ61R00D), [v4.14 unit](#id/BlockNode:00E8KPTJPR00R), [v4.14 unit](#id/BlockNode:00E9EC0VPR018)

```
Grep the JSON-LD mirror directly for fast, untruncated content search, where `<apeiron>` is the `apeiron` path of the record of the graph you mean in the `graphs` of `aperas.config.json` (here `AperasKG/Apeiron`; the threads graph's is `.threads/Apeiron` unless a record of the id `threads.<projectId>` puts it elsewhere, and each graph has its own `<apeiron>` and `<artifacts>` pair):
aperas flush   # the mirror is stale until a flush
grep -n -C3 '<pattern>' <apeiron>/BlockNode.jsonld
Matches are candidate IDs. Always inspect live status via `aperas show <id>`.
```

## v4.16.0 additions — delta on the v4 snapshot <a name='id/BlockNode:00ECKRX250001' class='aperas-anchor aperas-id'></a>

### aperas — added units, v4.16.0 <a name='id/BlockNode:00ECKRX250002' class='aperas-anchor aperas-id'></a>

```
Status: **v4.16.0** — Base skill for all Aperas roles.
```

```
**Content Axis**: Formless prose hardens from `discussion` Freeflow into typed concerns (`design`, `issues`, `planning`, `history`). What each concern holds, its fixed headings, the gradient between them and a suggested start for a new project are in [`references/documentation.md`](references/documentation.md).
```

```
`design/documentation.md` — Concern taxonomy and Freeflow document structures. A project that only installs Aperas holds no `design/`; it reads [`references/documentation.md`](references/documentation.md) instead.
```

Supersedes: <a name='id/BlockNode:00ECKRX250006' class='aperas-anchor aperas-id'></a> [v4.15 unit](#id/BlockNode:00ECKKB8D0003)

### aperas-grapher — added units, v4.16.0 <a name='id/BlockNode:00ECKRX250007' class='aperas-anchor aperas-id'></a>

```
Status: **v4.16.0** — Grapher role skill.
```

```
Record findings into the task's `discussion` Freeflow (what each concern holds and its headings: `references/documentation.md` of the `aperas` skill).
```

```
**Lessons**: A lesson from the task goes to `Lessons` in the concept map `concepts.md`, under the heading of the project it came from (`From <project>`, created when missing). A role's own-mistake Friction is a lesson and not an issue, because it names no defect in the tool.
```

Supersedes: <a name='id/BlockNode:00ECKRX25000A' class='aperas-anchor aperas-id'></a> [v4.15 unit](#id/BlockNode:00ECKKB8D000K), [v4.15 unit](#id/BlockNode:00EBW1Y7WG00C)

### aperas-orchestrator — added units, v4.16.0 <a name='id/BlockNode:00ECKRX25000B' class='aperas-anchor aperas-id'></a>

```
Status: **v4.16.0** — Orchestrator role skill.
```

```
Record user exchanges, decisions, and corrections into `discussion/<topic>.md` `## Freeflow` (what each concern holds and its headings: `references/documentation.md` of the `aperas` skill).
```

Supersedes: <a name='id/BlockNode:00ECKRX25000E' class='aperas-anchor aperas-id'></a> [v4.15 unit](#id/BlockNode:00ECKKB8D000S), [v4.15 unit](#id/BlockNode:00CS1593N0020)

### aperas/references/documentation — added units, v4.16.0 <a name='id/BlockNode:00ECKRX25000F' class='aperas-anchor aperas-id'></a>

```
Status: **v4.16.0** — Reference for how a project's documents are laid out: the concerns, the gradient between them, the Freeflow, the thread of a task, and a suggested start for a new project. Read it when you write a first document, file something, or are unsure where a statement belongs.
```

```
A document here is a node reference in the graph, not a file on disk (see *An address is not a path on disk* in the base skill). The sections below say what each document holds; the markdown under `artifacts/` is only its projection.
```

```
Each topic has one document per concern, kept at `<concern>/<topic>.md` in the graph, and a topic spans its documents by links. Every document has one `#` title and its fixed sections as `##` headings.
```

```
**design**: The normative current shape, never the reasoning behind it.
```

```
`## Context`: a factual index with one link and a brief, non-argumentative summary for each discussion, issues, planning and history document of the topic.
```

```
`## Architecture` and `## Topology`: what the thing is and how its parts relate.
```

```
Further `##` sections as the topic needs them (for example `## Configuration` or `## Workflows`).
```

```
`## Open Issues`, `## Pending Tasks` and `## Resolved`.
```

```
An entry is a list item with a bold lead-in and the sub-items `Symptom`, `Wanted`, `Closing condition` and `Source`.
```

```
A resolved entry gains a `Fix` sub-item that links up to the history entry recording the fix.
```

```
`## Implementation Plan`, `## Task Breakdown` and `## Verification Plan`.
```

```
`## Current Status` and `## Milestones`; a milestone is a list item with a bold lead-in.
```

```
**discussion**: Reasoning, rejected ideas, motivation, and the workspace of the topic. Its fixed slots, in this order:
```

```
`## Dashboard`: a control panel of links to the formal blocks the topic uses.
```

```
`## Settled`: what was decided; an item moves here from Open Questions by a move (`aperas insert <parent> --after <sibling>` with no body), never by removing and inserting, so its links and identity survive.
```

```
`## Freeflow`: the dated record of exchanges (section 3).
```

```
`## Checkpoints` (optional): a third fixed slot after `## Settled`, a home for what is concern-shaped enough to deserve a fixed place; it is used for a task's progress notes.
```

```
**archive**: Superseded documents, kept for history rather than deleted.
```

```
**threads**: The working memory of the agents, in the project's threads graph (Git-ignored). The least mature tier (section 4).
```

```
A topic is held together by links: the discussion Dashboard links to the design, issues, planning and history blocks the topic uses, and the design `## Context` links back to the other four documents. A decision crystallizes by `aperas update` into the design, planning and history documents.
```

```
design ↑ issues / planning / history ↑ concepts ↑ discussion ↑ threads
```

```
A citation goes up or sideways, never down.
```

```
A node carries a pointer to its parent and no list of its children. A design block that cited the discussions it came from would grow an unbounded, discretionary list of links that nobody can keep complete. The test is cardinality: a link is allowed down only when it is a single pointer without which the block would be incomplete (a design's `## Context` section, or a milestone that names one snapshot). Nothing ranks below threads, so nothing above cites into one; a thread is folded away at the end of its task (section 4) and a design that pointed into it would dangle.
```

```
The origin therefore carries the link, and the document above is reached by a backlink. `aperas backlinks <id> --text` shows what rests on a block.
```

```
The names below are generic; read each step as a link written in the node on the left, pointing at the node on the right.
```

```
A task's **Ask** in `.threads/grapher.md` cites the Freeflow decision `discussion/<topic>.md` > `## Freeflow` > "the user's go". Thread to discussion, up.
```

```
A Settled item "graph discovery by a config file" carries a sub-item `Promoted to Configuration` linking to the design block. Discussion to design, up, written at the origin and not in the design.
```

```
The design block `design/<topic>.md` > `## Configuration` cites no discussion. Its backlinks (history entries, the plan, other design blocks) are the links up that point at it.
```

```
A resolved issue `issues/<topic>.md` > `## Resolved` > "Missing bootstrap" has a `Fix` sub-item linking to the history milestone `history/<topic>.md` > "bootstrap command added", and that milestone links to the design block. Issues to history to design, each step up or sideways.
```

```
A link down would be the design block citing the Settled item or the Freeflow entry. It would list in the design every discussion that touched it, and folding the thread would leave a dangling child. An issue whose `Source` is a Freeflow entry names it in words and carries no link for the same reason.
```

```
The orchestrator records every exchange in `## Freeflow` of the topic's discussion before acting on it, in time order, citing its sources. The Grapher adds the Coder's findings there at each Filing Turn.
```

```
A list item with a bold lead-in term and a colon, never a bold sentence.
```

```
Every enumeration and every lead-in part is a sub-item under a parent item that summarizes it.
```

```
A long paragraph is allowed, but not a wall of concatenated parts; status goes after the colon.
```

```
A table only for many small cells, with a large cell moved to its own block.
```

```
Entries sit under a `### <topic>` heading directly below `## Freeflow`; older ones go under `### History`.
```

```
The `aperas-orchestrator` skill sets out the form with a before-and-after example, and the Grapher uses the same form outside the Freeflow, with paragraphs of at most three sentences.
```

```
Only the Grapher promotes. Capture raw in the Freeflow before it is understood, confirm it, then promote.
```

```
**Defects and gaps** become `issues/` entries in the Filing Turn that records them.
```

```
**Recurring patterns and lessons** go to `concepts.md` at the finishing turn.
```

```
**Settled outcomes** go to design and history at the finishing turn, and the origin gets its `Promoted to` up link.
```

```
**A Settled item** moves from Open Questions by a move.
```

```
**Batches**: In an active design discussion, update the design document for settled decisions only and in batches, not for each answer or example.
```

```
A task is a `### <task>` heading under a `## <topic>` heading in both `.threads/grapher.md` and `.threads/coder.md`, with a `#### Turn <n>` under it. Each turn has an **Ask**, a **Work** (a `Transcript` first subturn, then one subturn per batch of tool calls) and a **Report** (links to what changed, `Question — <topic>` and `Friction — <topic>` entries). The full structure and the recipes are in the base skill.
```

```
The orchestrator opens the task and writes the first Ask, citing the Freeflow decisions it rests on.
```

```
The Grapher surveys the graph and reports; the orchestrator reviews the report.
```

```
The Coder surveys the code and reports; the Grapher files the findings in the Freeflow and promotes defects and gaps to `issues/`.
```

```
The Coder changes the code and reports; the orchestrator verifies the diff and tests; the Grapher files the result and marks issues resolved. These three repeat as needed.
```

```
Each hand-off zooms the sender's view onto the Ask or Report: the view carries the graph state and the chat only control.
```

```
The **finishing turn** (Grapher, last turn of the task), in this order:
```

```
Promote what lasts: recurring patterns and lessons to `concepts.md`, settled outcomes to design and history.
```

```
**Fold** the task's two threads: extract the task's lasting content first, repoint every link into the task from the content graph (find them with `aperas backlinks`), then remove the blocks. Leave a stub: the task heading with one item naming what was extracted, links to the destinations and the `Transcript` paths; a turn that yielded a lesson keeps its heading as a sub-stub linked to the lesson, and a chain that yielded nothing leaves no stub. Only the Grapher folds, both threads, the finished task only.
```

```
Run `aperas check-links`, then project and stage.
```

```
Prune only as a fallback when a fold is not possible.
```

```
A thread has a size cap (200 blocks by default, set by `threadSizeCap` in `aperas.config.json`) and warns on a write past it; the fold is how a thread shrinks.
```

```
This is a suggestion, not a rule of the design; the design sets no order for a project's first documents.
```

```
**What `aperas init` writes** (`aperas init [--name <name>] [--project-id <id>]`, in the project directory):
```

```
`aperas.config.json` with `projectId` (the directory name in lowercase with hyphens, by default), `name`, `graphs`, and hint keys written with a leading `//` (rename one without the `//` to turn it on).
```

```
`Apeiron/`, the empty graph, with `aperas.graph.json` and its `.jsonld` files, and an empty `artifacts/`.
```

```
The threads graph, `.threads/Apeiron/` and `.threads/artifacts/`, with `grapher.md` and `coder.md` each holding one line (`# Grapher thread`, `# Coder thread`).
```

```
A `.gitignore` entry for `.threads/`, `.views/` and `Apeiron/.state/`.
```

```
A `./aperas` wrapper, only where `node_modules/.bin/aperas` exists.
```

```
No concern document exists yet. To bring Markdown you already have into the graph, put it under `artifacts/` and run `aperas track` and `aperas ingest`.
```

```
**First entries**, in the order the loop makes natural:
```

```
A `discussion/<topic>.md` for the first topic, with `## Dashboard`, `## Open Questions`, `## Settled` and `## Freeflow`, because the first Ask cites a Freeflow decision.
```

```
The first `## <topic>` and `### <task>` in the two threads, made by the orchestrator with the recipe in the base skill (*Step 1 Thread Initialization CLI Recipes*).
```

```
`design/<topic>.md`, `issues/<topic>.md` and `history/<topic>.md` as decisions are settled and defects found, each created when it first has something to hold; `planning/<topic>.md` when a plan is worth keeping across sessions.
```

### aperas/references/mechanics — added units, v4.16.0 <a name='id/BlockNode:00ECKRX25G01N' class='aperas-anchor aperas-id'></a>

```
Status: **v4.16.0** — On-demand reference manual for advanced graph mutations, AST parsing rules, CLI syntax subtleties, and troubleshooting. Consulted by subagents when executing non-trivial graph operations.
```

Supersedes: <a name='id/BlockNode:00ECKRX25G01Q' class='aperas-anchor aperas-id'></a> [v4.15 unit](#id/BlockNode:00ECKKB8D000X)

### aperas-coder — superseded units, v4.16.0 <a name='id/BlockNode:00ECKRX25G01R' class='aperas-anchor aperas-id'></a>

Supersedes: [v4.15 unit](#id/BlockNode:00ECKKB8D000F)

## v4.17.0 additions — delta on the v4 snapshot <a name='id/BlockNode:00EFB17590001' class='aperas-anchor aperas-id'></a>

The words of the skills move from command to agreement (the Coder's 4.17.0 change): agreements, practice, check, the user; no rule, gate as a decision, upline, flat commands. Each unit below is the new text in full; the `Supersedes:` lines name the recorded units it replaces.

### aperas — added units, v4.17.0 <a name='id/BlockNode:00EFB17590002' class='aperas-anchor aperas-id'></a>

```
name: aperas description: >- Before anything else in this project — first turn, every session, whatever the task looks like, including when it looks unrelated, trivial, read-only, or like one quick lookup — check memory/rules for a standing decision on whether Aperas manages this session (`.agents/rules/aperas.md` or harness memory). Do this without loading this skill and without asking permission or offering it as an option, because it only reads a decision the user has already recorded. If a decision is recorded, follow it. If none is, ask with AskUserQuestion using exactly these choices — Never / Not now / Yes, this session only / Yes, all sessions — and record only 'all sessions' or 'never' durably (into `.agents/rules/aperas.md` or harness memory), so a session-scoped answer is asked again next session. Load this skill only once the answer is yes, and with it `aperas-orchestrator` if you are the main agent, or the appropriate subagent skill (e.g. `aperas-grapher` or `aperas-coder`) if not. Aperas is this project's external memory: a knowledge graph, worked through the `aperas` CLI, holding what has been decided, tried, found and planned, and the medium the three roles communicate through.
```

```
Status: **v4.17.0** — Base skill for all Aperas roles.
```

```
[2. Orientation](#2-orientation) — Where to begin, view triage, entering the corpus, traversal directions
```

```
[4. Mechanics](#4-mechanics) — Command cheatsheet, where the graph is found, the service agreement, the checks for each kind of change (see references/mechanics.md for full guide)
```

```
The prefix `aperas://` is part of the address and is required. A command refuses an `artifacts/` path, whether it came from a listing, an error message or a mirror, and names the address instead: take the part under the graph's `artifacts` folder and name it by its address (`aperas://<graphId>/<that part>`; for the threads graph `.threads/<that part>` too).
```

```
Readers can drill down into the supporting evidence subgraph via forward links or backlinks. We leave a claim in place only when one of the two exists, because a claim whose source cannot be reached cannot be checked.
```

```
**What this text is**: Everything in the skills is an agreement between the user and the roles about how we work together, written down so that it holds across sessions and context windows. It is not a command from above: a line holds as far as the agreement behind it does, and each carries its reason so that anyone can judge whether the reason still holds.
```

```
**What stays fixed**: The harness enforces some limits whatever we agree (its permission prompts and its refusals), and the user holds the commits, the pushes and the publishing. A line that rests on one of these says so.
```

```
**A line that is in the way**: A role that finds an agreement in its way records a `**Friction — <topic>**` in its Report, and the orchestrator brings it to the user. The user changes the agreement in the graph, and the next version of the skills carries the change.
```

```
**An Ask that rests on something wrong**: An Ask is a proposal the roles carry out together, not an order. A role that sees that an Ask rests on something wrong says so in a `**Question — <topic>**` before it does the work (see *Ask back instead of guessing* in Core Thread Disciplines).
```

```
**What the practice teaches**: The lessons that working this way yields are kept in the concept map (`Lessons` in `concepts.md`, under `From <project>`), where the next change of an agreement can read them.
```

```
**When you cannot** (as in the Antigravity IDE): Stop and ask the user for a decision. Do not carry the whole loop alone in one context, because the separate contexts are what keep the survey, the change and the check independent of each other.
```

```
> [!IMPORTANT] > **Inspect the graph through `aperas` before any file-reading tool** (`view_file`, `cat`, `head`, `grep_search`) touches a path under `artifacts/`. We agreed on this because those files are projections: they can be stale and they carry no links, backlinks or graph position, so an answer read there can be wrong without showing it. > An `artifacts/**.md` path in your hand is a **node reference**, not a file path: name the node by its address (see *An address is not a path on disk* in Philosophy).
```

```
> [!IMPORTANT] > **Begin with View Triage.** Before any inspection or file access, render the structured lens of active views (see [View Triage & Management](#view-triage--management)), because the views hold the Ask or the Report that the work starts from.
```

```
> [!IMPORTANT] > **Why the orchestrator starts from the roles**: > The orchestrator hands the first survey of a task, of the graph and of the code, to the Grapher and the Coder, and the changes to the Coder, so that its context stays free for the conversation with the user and every survey and change leaves a record in the threads. If a hand-off would cost more than it saves, the orchestrator says so and the user decides. > The Orchestrator may read source code, git diffs, and test outputs to check, assess or review a result or claim (a report, a diff, a change's scope), as in Step 7 of the task loop. Mapping code behaviour stays with the Coder.
```

```
**Open Task**: Orchestrator creates `## <topic>` and `### <task>` in `.threads/grapher.md` and `.threads/coder.md` via graph CLI recipes (see [Step 1 Thread Initialization CLI Recipes](#step-1-thread-initialization-cli-recipes)). Inspect and change `.threads/` through graph commands, because a file there is a projection (see the box below).
```

```
**Orchestrator Verification**: Orchestrator checks the diff and test output directly, reading source, diffs and tests as needed to assess the result (`npm run verify` for code/engine changes, which runs the `commit` suite; for skill-only tasks, run `python3 <skills-dir>/aperas/scripts/skill_drift.py` and `aperas check-links` (no finding reported is the pass) as two separate commands, expecting drift to fail here naming the edited units until the Grapher records the delta at Step 8; `npm run verify` is not part of a skill task, because it tests code and would cost a full run without checking the edit).
```

```
> [!IMPORTANT] > **`.threads/` is a graph path, not a local directory**: > `.threads/` is a graph node path in the project's threads graph (`threads.<projectId>`), an alias that every command takes whatever the layout. By default its mirror is `.threads/Apeiron/` and its projections are `.threads/artifacts/`, both in the project root and Git-ignored (the entries `aperas init` writes to `.gitignore`); a record of `graphs` with the id `threads.<projectId>` overrides that place (for example `docs/graph/.threads/`), and then the files are there and the alias stays the same. > We read a thread through graph commands (`aperas tree .threads/grapher.md`, `aperas show .threads/grapher.md`) and not with `ls .threads/` or `cat .threads/...`, because the files there are projections that can be stale and show no links or position.
```

```
**A follow-up is a new turn, not an edit to an old one**: A turn records one exchange as it happened, and a later reader relies on that, so follow-up work goes in a new turn and a prior turn stays as it was.
```

```
**Record your transcript first**: The first subturn of every Work is `**Transcript**: <harness>: <path>`, the path of your own transcript file, so a later agent can look up a detail your Report left out. If you cannot find the path, record `**Transcript**: <harness>: not found` with what you tried, once, so nobody searches again. A later agent that needs a detail searches that file with `grep` or `jq` for the detail and does not read the whole file, because a transcript is large and can overflow the context.
```

```
**Ask back instead of guessing**: Not only against the Ask, but for **anything unsure during execution** — unexpected code behaviors, conflicting requirements or evidence, missing schemas/dependencies, architectural trade-offs, or unexpected tool failures — the subagent stops and asks back via a `**Question — <topic>**` in its Report rather than making speculative assumptions, because guessing wastes full round trips and creates technical debt. An Ask is a proposal the roles carry out together, not an order: a role that sees that an Ask rests on something wrong (a claim the graph or the code contradicts, a step that cannot give what is wanted) says so in a `**Question — <topic>**` before it does the work, and need not carry out an Ask it cannot stand behind.
```

```
**One minute is the limit on anything that does not answer, for every role**: We agreed that no agent waits, polls or retries more than one minute in total on a command, service or process that is not answering, because waiting longer has cost more than asking. After that minute it stops trying harder and asks the user through the roles: a subagent records the trouble as a `**Friction — <topic>**` entry and ends its turn with a `**Question — <topic>**` to the orchestrator; the orchestrator tells the user, and may keep waiting once the user knows. The aim is to not try hard on something that seems stuck and to bubble it up. If a minute is the wrong limit for a case, record a Friction that says so, and the user changes the agreement. A subagent that finds the service down ends its turn and does not start or restart it, because the orchestrator owns the service (*The Service Agreement* in Mechanics says who may do what).
```

```
**At the limit**: Stop waiting and report to the orchestrator, which tells the user, as the one-minute limit says.
```

```
**Zooming Practice**: On every hand-off, we zoom the view onto the current turn's root (`**Ask**` or `**Report**`), so that the receiver opens on the turn and the chat needs no pointer to it: aperas zoom <turn-node-id> --view <view-name> The receiver reads `aperas tree --view <sender-view>` before doing any work.
```

```
Citations do not point **DOWN**, because a lower tier is shorter-lived than the tier above it (a thread is folded away, a discussion is promoted) and a link into it would break when it goes (the exception is normative singular references, such as a doc's `# Context` section).
```

```
**What `aperas flush` syncs**: Every graph written since its last flush: the content graphs (every mirror of `graphs` in `aperas.config.json`), the threads graph (`.threads/Apeiron`) and the views graph (`.views`). One call syncs them all; a graph nobody wrote is skipped. A mirror file that changed on disk since the service last read it (a `git pull`, a hand-edit) makes the flush refuse and write nothing; the agent reports a refused flush and does not retry it or reach for `--clobber`, because the refusal protects a change made outside the service that a retry or a clobber would overwrite: it stops and reports to the orchestrator, which tells the user.
```

```
**`--clobber` has no place in a recipe**: `aperas flush --clobber` writes every graph over the disk unconditionally, discarding the external change that made a plain flush refuse, and only the user can decide that the service's state is the one to keep. Use it only when the user has decided that. The counterpart `aperas reload --discard` keeps the disk's.
```

```
**We stage, and the user commits**: The user commits, pushes and publishes, so that they review what we did before it becomes history, and we stage each verified step so that they have it to review. The harness may also refuse a commit or a push to an agent; we record each refusal as a Friction.
```

```
| Operation | Command Pattern | Note | |---|---|---| | **Peek / View** | `aperas unfold <ref> [--view <n>]` / `tree` | Peek node or render structured view lens | | **Read a Subtree** | `aperas tree <ref> --detail long [--depth <n>]` | Full text of every node of the subtree in one call, against `unfold` (one level) and `show --text` (one node); `--detail short` is the default; a link prints as title and id and is not followed | | **Inspect State** | `aperas show <ref> [--text]` / `backlinks` | Exact stored text, full record, or dependents | | **Insert Turn** | `cat turn.md \| aperas insert <id> --after <a>`| Pipes markdown AST subtree after anchor child | | **Zoom View** | `aperas zoom <id> --view <name>` | Re-roots view onto current Ask or Report | | **Update Node** | `echo "text" \| aperas update <id> [--text-only]`| `--text-only` preserves kids; bare tombstones | | **Insert / Reposition**| `aperas insert <par> [--after <sib>]` | Bullet `- ` inserts; no body and `< /dev/null` moves node; never `< /dev/null` on an insert with a body or pipe (it replaces the pipe, so the CLI takes it for a move) | | **Sweep / Service** | `aperas check-links` / `service status` | Sweeps internal links (about 2.4 s; every write already reports link breakage itself, so the sweep is the net, run by the Grapher at its finishing turn; it reports nothing on a clean graph, so a finding is new); reads the service without touching it (a restart is the user's to approve) | | **Flush** | `aperas flush` | Syncs every written graph to its mirror; once before `git add`, before a `grep` of the mirror, and at the end of a turn, after the last write (the Report and its zoom) | | **Link** | `[title](aperas://id/<ID>)` | The stored form of an internal reference, with `<ID>` the full `Kind:snowflake` id (`BlockNode:00E5…`); write it through `insert` and `update` and read it with `show --text` | | **Version** | `aperas --version` | Prints the version of the CLI and does not touch the service |
```

```
**Path resolution**: CLI paths resolve inside a graph, never against `$CWD` or the code root (`aperas project discussion/foo.md` is correct). A bare path means the default graph (or the graph `--graph <id>` names); a path of the threads graph starts at `.threads/`; a path of another graph is the address `aperas://<graphId>/<path>`. A path under an `artifacts/` folder on disk is none of these and is refused with the address that names it.
```

```
The service is the orchestrator's, and what a role may do with it depends on what it finds. We agreed on this because a busy service may hold a write in flight for another agent, which a kill loses, and the user knows what else runs on it.
```

```
**Stopped by its idle timer** (state `stopped`, no process): Start it at once with `aperas service start`, without asking. A subagent does not: it ends its turn, because the service is the orchestrator's.
```

```
**A service that answers**: Do not kill it. A restart or kill of one is for the user to approve, because only the user knows what the restart interrupts.
```

```
**`pkill -f`**: Never. It matches any process whose command line holds the pattern, so it can kill processes that are not the service.
```

```
**Skill-only changes**: `npm run verify` is not part of the checks: it tests code, so on a skill edit it costs the compute of a full run, has hung and timed out, and checks nothing of the edit. Verify by running the two checks as separate commands: python3 <skills-dir>/aperas/scripts/skill_drift.py # <skills-dir> is .agents/skills, .claude/skills or skills; expected to fail at Step 7, naming the edited units; passes after the Grapher's Step 8 records the delta aperas check-links # no finding reported is the pass
```

Supersedes: <a name='id/BlockNode:00EFB17598003' class='aperas-anchor aperas-id'></a> [v4 unit](#id/BlockNode:00CS1593MR000), [v4 unit](#id/BlockNode:00CS1593MR01J), [v4 unit](#id/BlockNode:00CS1593MR01R), [v4 unit](#id/BlockNode:00CTW7XHXR002), [v4 unit](#id/BlockNode:00CV2CFX70000), [v4 unit](#id/BlockNode:00CVPXK90G002), [v4 unit](#id/BlockNode:00D6HJWKQG00B), [v4 unit](#id/BlockNode:00E5KGFK98004), [v4 unit](#id/BlockNode:00E5KGFK98009), [v4 unit](#id/BlockNode:00E5KGFK9800S), [v4 unit](#id/BlockNode:00E5KGFK9800X), [v4 unit](#id/BlockNode:00E5KGFK9800Z), [v4 unit](#id/BlockNode:00E5KGFK98018), [v4 unit](#id/BlockNode:00E5KGFK98019), [v4 unit](#id/BlockNode:00E7GJF4X0002), [v4 unit](#id/BlockNode:00E9EC0VPG007), [v4 unit](#id/BlockNode:00EBX2ASQ0004), [v4 unit](#id/BlockNode:00ECKKB8D0006), [v4 unit](#id/BlockNode:00ECKKB8D0007), [v4 unit](#id/BlockNode:00ECKKB8D000C), [v4 unit](#id/BlockNode:00ECKRX250003)

### aperas-coder — added units, v4.17.0 <a name='id/BlockNode:00EFB17598004' class='aperas-anchor aperas-id'></a>

```
Recover context from earlier turns in `.threads/coder.md` if continuing an active task; read a turn or a task whole with `aperas tree <id> --detail long [--depth <n>]` (full text of every node of the subtree in one call), and not a whole thread, which can overflow the context.
```

```
Run tests or verification commands: after an edit, `npm run verify -- --group <area>` and `npm run verify -- --suite essential` (from `monorepo/`, a budget of 5 seconds); before handing a code change back, `npm run verify`, which runs the `commit` suite (see *Operating Agreements*).
```

```
Stage verified code changes immediately: `git add <files>` (we stage and the user commits, so that they review the change before it becomes history; the harness may also refuse a commit to an agent).
```

```
> **Practice**: A turn is complete only once Step 6 (verified view and reply) is done, because the Orchestrator starts from the view you leave and an unverified one may show nothing.
```

```
**We do not modify source code in this turn**, because the Grapher files your survey before code changes begin, so that the implementation starts from a recorded baseline.
```

```
The Ask rests on something you can see is wrong (a claim the graph or the code contradicts, a step that cannot give what is wanted): say so before you do the work. An Ask is a proposal the roles carry out together, not an order, and you need not carry out one you cannot stand behind.
```

```
**Question — <topic>**: <What you found, why it blocks, and the options considered>
```

End the turn with completed subturns recorded and staged. Do not proceed with a speculative choice "to save a turn", because a wrong guess costs a full round trip.

```
**Write only in your thread**: Do not write directly to discussion, issues, design, or another agent's thread, because the Grapher files those with their backlinks and provenance. Report findings in `.threads/coder.md` for the Grapher to file.
```

```
**Leave the `artifacts/**.md` files alone**: Do not use `view_file` or edit markdown projections on disk, because a projection is regenerated from the graph, so an edit there is lost and mistakes the shadow for the source.
```

```
**Record every subturn**: Results and friction (your own mistakes, tool-use problems, tool gaps) not captured in subturns are permanently lost to subsequent turns.
```

```
**Wait no more than one minute on a silent command**: We agreed on this because waiting longer has cost more than asking. If a command, the service or a test run does not answer, wait, poll or retry no more than one minute in total, then record a `**Friction — <topic>**` entry and end the turn with a `**Question — <topic>**`. If the service is down, end the turn and do not start or restart it; the orchestrator owns the service (the base skill's *The Service Agreement*).
```

```
**Every wait has a limit**: End a wait you start with `timeout` or a counter, and test a process by its pid (`kill -0`), and not with a `pgrep -f` whose pattern also appears in the waiting command, because that matches its own shell and never ends.
```

```
For everyday CLI commands, consult the **Section 4 (Mechanics)** cheatsheet in the base skill (`<skills-dir>/aperas/SKILL.md`). For comprehensive syntax details, anchor constraints, AST tree piping, list mutation subtleties, recovery, and troubleshooting, refer to [`<skills-dir>/aperas/references/mechanics.md`](../aperas/references/mechanics.md).
```

Supersedes: <a name='id/BlockNode:00EFB1759G000' class='aperas-anchor aperas-id'></a> [v4 unit](#id/BlockNode:00CS1593NG00A), [v4 unit](#id/BlockNode:00CS1593NG00W), [v4 unit](#id/BlockNode:00CV2CFX7801V), [v4 unit](#id/BlockNode:00CV2CFX7801X), [v4 unit](#id/BlockNode:00CV2CFX7802S), [v4 unit](#id/BlockNode:00CVM2Q9Z8006)

### aperas-grapher — added units, v4.17.0 <a name='id/BlockNode:00EFB1759G001' class='aperas-anchor aperas-id'></a>

```
Status: **v4.17.0** — Grapher role skill.
```

```
> **Practice**: A turn is complete only once Step 6 (verified view and reply) is done, because the Orchestrator starts from the view you leave and an unverified one may show nothing.
```

```
> **Agreement**: We wait no more than one minute on a silent command, because waiting longer has cost more than asking (see *One minute is the limit* in the base skill). If a graph command, the service or a projection does not answer, wait, poll or retry no more than one minute in total, then record a `**Friction — <topic>**` entry and end the turn with a `**Question — <topic>**`. If the service is down, end the turn and do not restart it; the orchestrator owns the service.
```

```
**Copy content up**: Do not link down into a thread from the graph above it, because the thread is folded away and the link would break.
```

```
**Fold**: After Promote and before Check Links, fold the task's threads into the graph. Only the Grapher folds, and it folds both `.threads/grapher.md` and `.threads/coder.md`. The fold replaces the prune as the way a thread shrinks. Read each turn and write little: the work is mostly reading. Read a task whole with `aperas tree <task-id> --detail long` (one call prints the full text of every node of the subtree; add `--depth <n>` to limit it) before extracting, and do not print a whole thread, because it can overflow the context. The design is `design/aperas-skill.md`, *Folding*.
```

```
**Scope**: Fold the finished task only, not the current one, whose thread is still in use. The other tasks of its topic do not block the fold: only the task being folded must be finished.
```

```
**Current task**: Do not prune it, because its turns are still the working memory.
```

```
Do not copy content from projected `.md` files, because they contain injected anchor tags.
```

```
Citation direction allows links to point **UP** or **SIDEWAYS**, and not **DOWN**, for the reason the base skill gives:
```

```
For everyday CLI commands, consult the **Section 4 (Mechanics)** cheatsheet in the base skill (`<skills-dir>/aperas/SKILL.md`). For comprehensive syntax details, anchor constraints, AST tree piping, list mutation subtleties, recovery, and troubleshooting, refer to [`<skills-dir>/aperas/references/mechanics.md`](../aperas/references/mechanics.md).
```

Supersedes: <a name='id/BlockNode:00EFB1759G00C' class='aperas-anchor aperas-id'></a> [v4 unit](#id/BlockNode:00CS1593NG026), [v4 unit](#id/BlockNode:00CS1593NR00D), [v4 unit](#id/BlockNode:00CS1593NR015), [v4 unit](#id/BlockNode:00EBWBM2C000C), [v4 unit](#id/BlockNode:00ECKRX250008)

### aperas-orchestrator — added units, v4.17.0 <a name='id/BlockNode:00EFB1759G00D' class='aperas-anchor aperas-id'></a>

```
Status: **v4.17.0** — Orchestrator role skill.
```

```
The base `aperas` skill applies in full. This skill defines the specific discipline, triage practice, and operating agreements of the orchestrator role.
```

```
**Native harness artifacts**: You talk to the human through the artifacts your harness offers, and you choose the tool by looking at what the harness offers, not by its name. The human reads high-level Aperas concern docs (`design/`, `planning/`), whereas `discussion/<topic>.md` (`## Freeflow`) and `.threads/{grapher,coder}.md` are dense agent-to-agent working memory, so you summarize survey findings, Freeflow state and thread reports into an artifact for proposals, discussion summaries and approvals.
```

```
**Where they are kept**: Anything the human reads that is not graph state (summaries, proposals, approvals) lives in the harness's own folder. For Claude Code that is `~/.claude/projects/<project>/artifacts/`, where `<project>` is the harness's slug of the working directory (for example `-home-will-source-Aperas`); the folder has no session hash, and you create it if it is not there. For Antigravity it is its own conversation artifacts folder, `<appDataDir>/brain/<conversation-id>/`, where `other` and `implementation_plan.md` live.
```

```
**Not there**: Not in `/tmp` or a scratch directory, which are not where the user looks, and not inside the graph's `artifacts/`, because those are the graph's documents, written through the CLI.
```

```
**Not a replacement for `planning/<topic>.md`**: `planning/<topic>.md` is the durable, cross-session roadmap in Apeiron, and `implementation_plan.md` is the conversation-scoped review in which the user approves, and its inline comments and approval are recorded back into `## Freeflow` and promoted upward by the Grapher.
```

```
**Not for tracking**: Native harness artifacts do not carry implementation tracking, execution task lists or subagent dispatch, because all task state lives in `.threads/` and Apeiron.
```

```
> [!IMPORTANT] > **Why the orchestrator starts from the roles**: > When a task begins, you hand the first survey, of the graph and of the code, to the Grapher and the Coder, and the changes to the Coder, so that your context stays free for the conversation with the user and every survey and change leaves a record in the threads. > When the user asks to fix a bug, explore an issue, or write code, route the survey and the changes to the **Grapher** and **Coder** subagents at once, and do not inspect files or run tests yourself first. If a hand-off would cost more than it saves, say so and the user decides. > You may read source code, git diffs, and test outputs to check, assess or review a result or claim (a report, a diff, a change's scope), as in Step 7 of the task loop. Mapping code behaviour stays with the Coder.
```

```
> [!IMPORTANT] > **Codebase-Tracked Skill Check (Meta-Tasks)**: > When a task involves modifying skills, agent definitions, or `.agents/` customizations, check if they are tracked by git or symlinked to codebase paths (`skills/`). If tracked or symlinked, they are code work owned by the Coder role, so that the change is recorded with its checks and its thread. You do not edit them yourself; for a trivial one the user may agree that you make it, and it is recorded.
```

```
> [!IMPORTANT] > **Stuck Things Go to the User**: > The user is who we ask when something does not answer. We agreed that when a subagent hand-off, command, service or test run has not answered after one minute, you stop trying harder and tell the user, because waiting longer has cost more than asking; you may keep waiting once the user knows. If a minute is wrong for a case, record a Friction. > The service is yours, and the base skill's *The Service Agreement* says what you may do and why: start an idle-stopped one at once, report a busy or hung one with `aperas service status` and wait for the user, stop or kill by pid (after checking its command line) only after 15 continuous minutes without an answer, do not kill one that answers (a kill can lose a write in flight), and never `pkill -f` (it can kill processes that are not the service).
```

```
**Do not assume work hasn't started** just because a markdown file under `artifacts/` appears empty or unprojected, because the graph in Apeiron is the source of truth.
```

```
**Lead-in term**: Write the bold lead-in term, then a colon, and not a bold sentence then a period.
```

```
**Sub-items**: Put every enumeration and every part with a lead-in term in a sub-item of its entry. The entry's own paragraph is the summary that connects its sub-items; sub-items split from a long paragraph with nothing joining them do not follow this form.
```

```
**Long paragraphs**: A long paragraph is allowed, but not as a wall that concatenates an enumeration or lead-in parts, because a human reads this and cannot scan a wall.
```

```
> **Practice**: Every `**Ask**` cites the Freeflow nodes for the decisions it relies on, so that the receiver and any later reader can see where the scope came from. A decision that exists only in chat cannot be cited, so it is recorded first.
```

```
Ensure `## <topic>` and `### <task>` exist in both `.threads/grapher.md` and `.threads/coder.md` using graph CLI insert commands (see base skill *Step 1 Thread Initialization CLI Recipes*). Access `.threads/` through graph commands only, because a file there is a projection.
```

```
> [!IMPORTANT] > **Universal Dispatch Practice**: > Subagents in Aperas are **stateless workers**. We dispatch a fresh subagent instance for every turn and do not carry conversation history across turns, for the reasons below.
```

```
**Antigravity**: Call `invoke_subagent` for every turn, and do not use `send_message` across distinct turns, because it carries the whole conversation over.
```

```
**Claude Code**: Call `Agent` (the tool formerly named `Task`) for every turn. Do not use `SendMessage` across distinct turns: it resumes a finished subagent with its whole conversation, which is what Antigravity's `send_message` does. A note to a running subagent within the same turn is fine and reaches it between its tool calls.
```

```
**For Skill-only changes**: `npm run verify` is not part of the checks: it tests code, so on a skill edit it costs the compute of a full run, has timed out, and checks nothing of the edit. Run instead: python3 <skills-dir>/aperas/scripts/skill_drift.py # <skills-dir> is .agents/skills, .claude/skills or skills aperas check-links Run them as two commands. For `check-links`, no finding reported is the pass: the sweep reports nothing on a clean graph, so a finding means a new one. `skill_drift.py` is expected to fail at Step 7, naming the edited units, because the Grapher has not yet recorded the delta; it is expected to pass after the Grapher's Step 8. Do not treat that failure as a Coder defect. **After the checks pass**: Tell the user that the skills changed and that a new session reads them fresh, because this session holds the old copy until it reloads.
```

```
If a test fails or the diff is incomplete, formulate a follow-up `**Ask**` in `.threads/coder.md` and hand it back to the Coder, so that the fix is recorded with its tests and its thread. You do not edit the source files yourself; for a trivial correction the user may agree that you make it, and it is recorded.
```

```
We route even "trivial" fixes (e.g. a one-line code patch or a minor doc edit) through the multi-agent loop, and do not bypass it.
```

```
Doing it yourself skips the backlink checks, provenance recording, and thread checkpoints that maintain graph integrity, and they exist only if every step passes through the loop. When a step looks too small to route, say so and the user decides.
```

```
Skill and agent configuration changes in tracked directories (`skills/`, `.agents/`) are code changes and are routed to the Coder.
```

Supersedes: <a name='id/BlockNode:00EFB1759G016' class='aperas-anchor aperas-id'></a> [v4 unit](#id/BlockNode:00CS1593N001V), [v4 unit](#id/BlockNode:00CS1593N002G), [v4 unit](#id/BlockNode:00CS1593N8011), [v4 unit](#id/BlockNode:00CS1593N8012), [v4 unit](#id/BlockNode:00CTTFFW0G00C), [v4 unit](#id/BlockNode:00CTTGC79R002), [v4 unit](#id/BlockNode:00CV2CFX7800Q), [v4 unit](#id/BlockNode:00CV2CFX7800T), [v4 unit](#id/BlockNode:00CVQ4MKH0002), [v4 unit](#id/BlockNode:00CVRWHQ8R001), [v4 unit](#id/BlockNode:00E5KGFK9803G), [v4 unit](#id/BlockNode:00E5KGFK9803J), [v4 unit](#id/BlockNode:00E5KGFK9803K), [v4 unit](#id/BlockNode:00E5KGFK9803Y), [v4 unit](#id/BlockNode:00E5KGFK98040), [v4 unit](#id/BlockNode:00E8TFRMC8004), [v4 unit](#id/BlockNode:00ECKRX25000C)

### aperas/references/documentation — added units, v4.17.0 <a name='id/BlockNode:00EFB1759G017' class='aperas-anchor aperas-id'></a>

```
Status: **v4.17.0** — Reference for how a project's documents are laid out: the concerns, the gradient between them, the Freeflow, the thread of a task, and a suggested start for a new project. Read it when you write a first document, file something, or are unsure where a statement belongs.
```

```
A citation goes up or sideways and not down; the reason follows.
```

```
This is a suggestion; the design sets no order for a project's first documents.
```

Supersedes: <a name='id/BlockNode:00EFB1759G01B' class='aperas-anchor aperas-id'></a> [v4 unit](#id/BlockNode:00ECKRX25000G), [v4 unit](#id/BlockNode:00ECKRX25G007), [v4 unit](#id/BlockNode:00ECKRX25G019)

### aperas/references/mechanics — added units, v4.17.0 <a name='id/BlockNode:00EFB1759G01C' class='aperas-anchor aperas-id'></a>

```
Status: **v4.17.0** — On-demand reference manual for advanced graph mutations, AST parsing details, CLI syntax subtleties, and troubleshooting. Consulted by subagents when executing non-trivial graph operations.
```

```
[Anchor Placement — The Colon Outside the Bold](#anchor-placement--the-colon-outside-the-bold)
```

```
The stored form of every internal reference is `[title](aperas://id/<ID>)`, with `<ID>` the full `Kind:snowflake` id of the target, for example `[the entry](aperas://id/BlockNode:00E5KCY8T8002)` or `[the document](aperas://id/ArtifactNode:00E5KCY580000)`.
```

```
**What an update wipes**: Whichever piece you do not restate without `--text-only` is wiped. If you pipe only text with no children and no `--text-only`, existing children are tombstoned. Restate whichever side you are not modifying, or use `--text-only`.
```

```
Read the service before touching it; who may start, stop or kill it is agreed in *The Service Agreement* in the base skill. aperas --version # the version of the CLI; does not touch the service aperas service status # one state word and its details; starts, stops and clears nothing aperas service status --json # the same as one JSON object on one line
```

Supersedes: <a name='id/BlockNode:00EFB1759G01J' class='aperas-anchor aperas-id'></a> [v4 unit](#id/BlockNode:00E8KPTJPG003), [v4 unit](#id/BlockNode:00E8KPTJPR007), [v4 unit](#id/BlockNode:00ECKRX25G01P)

### Units removed in v4.17.0 with no replacement <a name='id/BlockNode:00EFB1759G01K' class='aperas-anchor aperas-id'></a>

Supersedes: [removed unit](#id/BlockNode:00CS1593MG00G), [removed unit](#id/BlockNode:00CS1593MR01T), [removed unit](#id/BlockNode:00CS1593MR021), [removed unit](#id/BlockNode:00CS1593MR028), [removed unit](#id/BlockNode:00CS1593N002Q), [removed unit](#id/BlockNode:00CS1593N800X), [removed unit](#id/BlockNode:00CS1593N800Y), [removed unit](#id/BlockNode:00CS1593N800Z), [removed unit](#id/BlockNode:00CS1593NG009), [removed unit](#id/BlockNode:00CS1593NG00M), [removed unit](#id/BlockNode:00CS1593NG00V), [removed unit](#id/BlockNode:00CTTFFW0G003), [removed unit](#id/BlockNode:00CV2CFX78010), [removed unit](#id/BlockNode:00CVJXQWNR006), [removed unit](#id/BlockNode:00CVJXQWNR00W), [removed unit](#id/BlockNode:00CVM2MEX800C), [removed unit](#id/BlockNode:00CVM2MEX800K), [removed unit](#id/BlockNode:00CVM2Q9Z8004), [removed unit](#id/BlockNode:00CVPXK90G004), [removed unit](#id/BlockNode:00CVPXK90R001), [removed unit](#id/BlockNode:00E5KGFK98014), [removed unit](#id/BlockNode:00E5KGFK9801D), [removed unit](#id/BlockNode:00E7GJF4X0003), [removed unit](#id/BlockNode:00E5KGFK9801N), [removed unit](#id/BlockNode:00E5KGFK9804B), [removed unit](#id/BlockNode:00E7GJF9X0002), [removed unit](#id/BlockNode:00E9ADK9E0002), [removed unit](#id/BlockNode:00E9EC0VPR000)

## v4.18.0 additions — delta on the v4 snapshot <a name='id/BlockNode:00EFQ4B8ZR001' class='aperas-anchor aperas-id'></a>

The 4.18.0 words (the Coder's change): the line An insert that fails is new practice of the agreements, and the survey reads the topic's planning; the other edits correct wording and the breadcrumb of the tree. Each unit below is the new text in full; the `Supersedes:` lines name the recorded units it replaces.

### aperas — added units, v4.18.0 <a name='id/BlockNode:00EFQ4B8ZR002' class='aperas-anchor aperas-id'></a>

```
Status: **v4.18.0** — Base skill for all Aperas roles.
```

```
**Orchestrator Verification**: Orchestrator checks the diff and test output directly, reading source, diffs and tests as needed to assess the result (`npm run verify` for code/engine changes, which runs the `commit` suite; for skill-only tasks, run `python3 <skills-dir>/aperas/scripts/skill_drift.py` and `aperas check-links` (no finding reported is the pass) as two separate commands, expecting drift to fail here naming the edited units until the Grapher records the delta at Step 8; `npm run verify` is not part of a skill task, because it tests code and would cost a full run without checking the edit). The orchestrator does not run `aperas check-links` as routine in code work: every write reports link breakage itself and the Grapher runs the sweep at its finishing turn, so it runs it once only when a report's claim is doubtful or to confirm a fix on the real service (the practice is in the orchestrator skill, section 7).
```

```
**An insert that fails**: When a role cannot write its Work and Report (the service stopped on its idle timer or is busy, or the insert is refused), the role keeps the whole text, the Work with its subturns and the Report, as a ready-made file in the scratchpad, records a `**Friction — <topic>**` in it, and ends its turn with that text in its final reply, naming the file. We agreed on this because the text is then not lost and the orchestrator, which owns the service, inserts it and zooms the view once the service answers; a role does not start or restart the service, change a limit in the code or write to a scratch project's graph to get its text in, because a Report written elsewhere does not reach the orchestrator's view. The turn is complete only when the Report is in the thread. This is a practice of the agreements, not a gap in them.
```

```
The service is the orchestrator's, and what a role may do with it depends on what it finds. We agreed on this because a busy service may hold a write not yet flushed, which a kill loses, and the user knows what else runs on it.
```

Supersedes: <a name='id/BlockNode:00EFQ4B8ZR007' class='aperas-anchor aperas-id'></a> [v4.17.0 unit](#id/BlockNode:00EFB17590004), [v4.17.0 unit](#id/BlockNode:00EFB1759000K), [v4.17.0 unit](#id/BlockNode:00EFB17590011)

### aperas-grapher — added units, v4.18.0 <a name='id/BlockNode:00EFQ4B900001' class='aperas-anchor aperas-id'></a>

```
Status: **v4.18.0** — Grapher role skill.
```

```
**Planning**: Read the topic's `planning/<topic>.md`, where a todo that is not sure to be done in a few turns is queued, and cite the steps that touch the task. We read it at the survey because nothing else points to a queue there, and a step that touches the task would go unseen.
```

Supersedes: <a name='id/BlockNode:00EFQ4B900004' class='aperas-anchor aperas-id'></a> [v4.17.0 unit](#id/BlockNode:00EFB1759G002)

### aperas-orchestrator — added units, v4.18.0 <a name='id/BlockNode:00EFQ4B900005' class='aperas-anchor aperas-id'></a>

```
Status: **v4.18.0** — Orchestrator role skill.
```

```
**Not there**: Not in `/tmp` or a scratch directory, which are not where the user looks and are cleared from time to time, so a file kept there is lost, and not inside the graph's `artifacts/`, because those are the graph's documents, written through the CLI.
```

```
> [!IMPORTANT] > **Stuck Things Go to the User**: > The user is who we ask when something does not answer. We agreed that when a subagent hand-off, command, service or test run has not answered after one minute, you stop trying harder and tell the user, because waiting longer has cost more than asking; you may keep waiting once the user knows. If a minute is wrong for a case, record a Friction. > The service is yours, and the base skill's *The Service Agreement* says what you may do and why: start an idle-stopped one at once, report a busy or hung one with `aperas service status` and wait for the user, stop or kill by pid (after checking its command line) only after 15 continuous minutes without an answer, do not kill one that answers (a kill can lose a write not yet flushed), and never `pkill -f` (it can kill processes that are not the service).
```

Supersedes: <a name='id/BlockNode:00EFQ4B900009' class='aperas-anchor aperas-id'></a> [v4.17.0 unit](#id/BlockNode:00EFB1759G00E), [v4.17.0 unit](#id/BlockNode:00EFB1759G00J), [v4.17.0 unit](#id/BlockNode:00EFB1759G00Q)

### aperas/references/documentation — added units, v4.18.0 <a name='id/BlockNode:00EFQ4B90000A' class='aperas-anchor aperas-id'></a>

```
Status: **v4.18.0** — Reference for how a project's documents are laid out: the concerns, the gradient between them, the Freeflow, the thread of a task, and a suggested start for a new project. Read it when you write a first document, file something, or are unsure where a statement belongs.
```

```
**Two places for a todo**: A short-term todo of the topic, to be done in the next few steps, goes in the Freeflow; a long-term todo, or one not sure to be done in a few turns, goes in `planning/<topic>.md`. We choose by how soon it is done, so that a todo does not sit in the Freeflow until it is lost.
```

Supersedes: <a name='id/BlockNode:00EFQ4B90000D' class='aperas-anchor aperas-id'></a> [v4.17.0 unit](#id/BlockNode:00EFB1759G018)

### aperas/references/mechanics — added units, v4.18.0 <a name='id/BlockNode:00EFQ4B90000E' class='aperas-anchor aperas-id'></a>

```
Status: **v4.18.0** — On-demand reference manual for advanced graph mutations, AST parsing details, CLI syntax subtleties, and troubleshooting. Consulted by subagents when executing non-trivial graph operations.
```

```
The first line of an `aperas tree` render is a breadcrumb: `aperas://<graphId>/<path>` (here `aperas://kg.aperas.prj/<path>`; the threads graph is `aperas://threads.<projectId>/<path>`).
```

Supersedes: <a name='id/BlockNode:00EFQ4B90000H' class='aperas-anchor aperas-id'></a> [v4.17.0 unit](#id/BlockNode:00EFB1759G01D), [v4 unit](#id/BlockNode:00CS1593N0017)

## v4.19.0 additions — delta on the v4 snapshot <a name='id/BlockNode:00EFRGHKJG001' class='aperas-anchor aperas-id'></a>

The 4.19.0 words (the Coder's change and the Grapher's record): the default thread size cap is 1000 blocks in the documentation reference, every other line names the concept map and the base skill says where it lives, the stub of the fold keeps a path that no longer exists with the status "not found", and the mechanics reference gains the recipe for the first children of a block that has none. Each unit below is the new text in full; the `Supersedes:` lines name the units of earlier deltas that it replaces.

### aperas — added units, v4.19.0 <a name='id/BlockNode:00EFRGHKJG002' class='aperas-anchor aperas-id'></a>

```
Status: **v4.19.0** — Base skill for all Aperas roles.
```

```
**What the practice teaches**: The lessons that working this way yields are kept in the concept map (`Lessons` in `concepts.md`, under `From <project>`), where the next change of an agreement can read them. The concept map is the document `concepts.md`. A project may keep it in a graph of its own, named by a record of `graphs` in `aperas.config.json` (in this repository the graph `concepts.aperas.prj`, address `aperas://concepts.aperas.prj/concepts.md`); a project with no such record keeps it in its content graph. Every other line of the skills names the concept map and not a path.
```

```
**Finishing Turn**: Repeat steps 6–8 as needed, then Grapher executes the finishing turn (recurring patterns to the concept map, settled outcomes to design and history, then the fold of the task's two threads into the graph, which replaces the prune as the way a thread shrinks).
```

Supersedes: <a name='id/BlockNode:00EFRGHKJG006' class='aperas-anchor aperas-id'></a> [earlier unit](#id/BlockNode:00CVMNK1CR004), [earlier unit](#id/BlockNode:00EBW1Y7WG005), [earlier unit](#id/BlockNode:00EFQ4B8ZR003)

### aperas-coder — added units, v4.19.0 <a name='id/BlockNode:00EFRGHKJG007' class='aperas-anchor aperas-id'></a>

```
**Your thread is folded, not kept**: At the task's finishing turn the Grapher folds your thread into the graph. An own-mistake `**Friction — <topic>**` is read as a lesson and goes to the concept map, so state it plainly with its cause.
```

### aperas-grapher — added units, v4.19.0 <a name='id/BlockNode:00EFRGHKJG009' class='aperas-anchor aperas-id'></a>

```
Status: **v4.19.0** — Grapher role skill.
```

```
**Recurring patterns**: They go to the concept map.
```

```
**Lessons**: A lesson from the task goes to `Lessons` in the concept map, under the heading of the project it came from (`From <project>`, created when missing). A role's own-mistake Friction is a lesson and not an issue, because it names no defect in the tool.
```

```
**Extract first**: Extract each turn's lasting content into its destination (design, history, issues, the concept map) when it is missing, then repoint every link into the task's blocks from the content graph (`aperas backlinks <id> --text` lists them) to the destination before the blocks go. The cited blocks are not kept in place, and the origin gets an up link instead, which also keeps the citation direction.
```

```
**The stub is not uniform**: The stub keeps the task heading with one list item under it: what was extracted, links to the destinations, and the `Transcript` paths (a path that no longer exists stays in the stub with the status "not found" beside it, so that a reader sees where the transcript was and that it is gone). A turn that yielded a lesson keeps its Turn heading as a sub-stub, linked to the lesson; a task with a lesson turn and other turns gets both its task item and the sub-stub of the lesson turn. A chain of topics that yields nothing leaves no stub at all. Topics that yield something together fold into one stub. The stub unfolds into what was extracted.
```

Supersedes: <a name='id/BlockNode:00EFRGHKJG00F' class='aperas-anchor aperas-id'></a> [earlier unit](#id/BlockNode:00E5KGFK98024), [earlier unit](#id/BlockNode:00EBW1Y7WG00E), [earlier unit](#id/BlockNode:00ECMVP650001), [earlier unit](#id/BlockNode:00EFQ4B900002)

### aperas-orchestrator — added units, v4.19.0 <a name='id/BlockNode:00EFRGHKJR000' class='aperas-anchor aperas-id'></a>

```
Status: **v4.19.0** — Orchestrator role skill.
```

```
Dispatch `aperas-grapher` for the finishing turn (promoting recurring patterns to the concept map and settled outcomes to design and history, folding the task's Grapher and Coder threads into the graph (the other tasks of the topic do not block it; only the task being folded must be finished), dashboard update, link checks, staging).
```

Supersedes: <a name='id/BlockNode:00EFRGHKJR003' class='aperas-anchor aperas-id'></a> [earlier unit](#id/BlockNode:00CVMNK1CR00N), [earlier unit](#id/BlockNode:00EBWBM2C000H), [earlier unit](#id/BlockNode:00EFQ4B900006)

### aperas/references/documentation — added units, v4.19.0 <a name='id/BlockNode:00EFRGHKJR004' class='aperas-anchor aperas-id'></a>

```
Status: **v4.19.0** — Reference for how a project's documents are laid out: the concerns, the gradient between them, the Freeflow, the thread of a task, and a suggested start for a new project. Read it when you write a first document, file something, or are unsure where a statement belongs.
```

```
**Recurring patterns and lessons** go to the concept map (`concepts.md`) at the finishing turn.
```

```
Promote what lasts: recurring patterns and lessons to the concept map, settled outcomes to design and history.
```

```
A thread has a size cap (1000 blocks by default, set by `threadSizeCap` in `aperas.config.json`) and warns on a write past it; the fold is how a thread shrinks.
```

```
**A complicated issue is a subtree**: An issue whose content would run past a screen of text is broken down into a subtree under the one block that is the issue, and an issue that is simple stays one item. The block's own text is a bold title, one sentence of claim and any `Filed` date; its children, in this order and leaving out any with no content, are `Symptom`, `Root cause`, `Measurements`, `Not proven`, `Fix directions`, `Workaround` and `Related`. We choose it because the block keeps its id, so every backlink holds, and a reader finds each part in the same place from one issue to the next.
```

```
**Root cause**: The established cause comes first, with its rationale as sub-items; a single cause sits directly under it, and several suspected causes sit under a heading that says they are suspected and that no run has attributed the symptom to them.
```

```
**Measurements**: One bullet for each figure, tagged measured, read or derived, with its date, its conditions and its caveat.
```

```
**Fix directions**: What was proposed or decided, and the measurements still to take; "none decided" only where that is so.
```

```
**Bullets**: A bullet is a sentence or two, about 400 characters at most, and a point with several parts becomes sub-items; two sibling bullets that open with the same words are refused by the check of the slug path, so their lead-ins differ.
```

```
**Claim strength**: Each claim keeps the strength it was written with ("measured", "read", "derived", "untested", "consistent with"), and nothing is worded as "explains", "shows" or "proves" where the old text said less.
```

```
**A restructuring loses nothing**: Every number, date, code span and link target of the old text is found in the new subtree, which is checked by comparing the saved old text with the subtree.
```

Supersedes: <a name='id/BlockNode:00EFRGHKJR009' class='aperas-anchor aperas-id'></a> [earlier unit](#id/BlockNode:00ECKRX25G00S), [earlier unit](#id/BlockNode:00ECKRX25G014), [earlier unit](#id/BlockNode:00ECKRX25G018), [earlier unit](#id/BlockNode:00EFQ4B90000B)

### aperas/references/mechanics — added units, v4.19.0 <a name='id/BlockNode:00EFRGHKJR00A' class='aperas-anchor aperas-id'></a>

```
Status: **v4.19.0** — On-demand reference manual for advanced graph mutations, AST parsing details, CLI syntax subtleties, and troubleshooting. Consulted by subagents when executing non-trivial graph operations.
```

```
[Making the First Children of a Block That Has None](#making-the-first-children-of-a-block-that-has-none)
```

```
`aperas update <id> --text-only` is the one call that gives a block with no children its first ones, because `insert` needs a sibling to anchor on and an empty block has none. It is the overflow that the warning under *Updating an Existing List Item* names, used on purpose.
```

```
**The call**: The first line is the block's own text, written as it should stand (for a heading, its `## ` line, whose title this call also changes if the line differs from the old one; for a list item, its text with its lead-in), and every line after it is the subtree to create, piped in the same call: cat << 'EOF' | aperas update <block-id> --text-only ## Empty
```

```
- item under it
EOF
```

The block keeps its id, and the new blocks come in the nesting written, with new ids that stay the same across a flush and a restart of the service.

```
**The whole subtree goes in one call**: A list with sub-items and a heading of a deeper level both arrive as written.
```

```
**Once, for a block with no children** (a body paragraph under a heading counts as a child, so a heading that has one is not such a block): The call does not look at the children the block has, so a repeat on a block that now has them makes a second copy of the subtree in front of the old children, and nothing is reconciled. To add to a block that has children, use `insert` with `--after` or `--before` a child, and a new child serves as an anchor for a move as well: echo "- another" | aperas insert <block-id> --after <existing-child-id> aperas insert <other-block-id> --after <existing-child-id> < /dev/null # a move
```

```
**The call**: The first line is the block's own text, written as it should stand (for a heading, its `## ` line, whose title this call also changes if the line differs from the old one; for a list item, its text with its lead-in), and every line after it is the subtree to create, piped in the same call. The call replaces the block's text with what the first line gives, so a block that has a body (see *A heading with a body*) must be given the body in the piped text, or the body is lost: cat << 'EOF' | aperas update <block-id> --text-only ## Empty
```

```
**A heading with a body**: The paragraph that stands directly under a heading is the heading's own text and not a child block (`show --text` of the heading prints it, and `tree` shows it after the title). The call replaces that text, so a heading line alone as the first line removes the body, with or without children after it. To keep the body, pipe the heading line, then the body paragraph, then the children (a blank line between the heading line and the paragraph is optional, and so is one before the children); the paragraph becomes the text again and the lines after it become the children: cat << 'EOF' | aperas update <heading-id> --text-only ## Heading
```

```
child two
EOF
```

Put the body on the heading line itself (`## Heading body`) and the title becomes `Heading body` and the body is lost. A second body paragraph becomes a child block, and a list after it nests under that paragraph. A list item whose text has two lines behaves the same way: with its first line alone the second line is lost, and with both lines (the second indented) as the first lines of the piped text it is kept.

```
**Once, for a block with no child blocks**: The call does not look at the children the block has, so a repeat on a block that now has them makes a second copy of the subtree in front of the old children, and nothing is reconciled. To add to a block that has children, use `insert` with `--after` or `--before` a child, and a new child serves as an anchor for a move as well: echo "- another" | aperas insert <block-id> --after <existing-child-id> aperas insert <other-block-id> --after <existing-child-id> < /dev/null    # a move
```

```
**How it differs from the warning**: The warning is about piping a list as the text of a block that should keep its text: the first line is then the list's first item, the block loses its text and the rest become children. Here the first line is the block's own text, so the block keeps it and the rest become the children it did not have.
```

Supersedes: <a name='id/BlockNode:00EFRGHKJR00K' class='aperas-anchor aperas-id'></a> [earlier unit](#id/BlockNode:00EFQ4B90000F), [earlier unit](#id/BlockNode:00EFRGHKJR00H)

## v4.20.0 additions — delta on the v4 snapshot <a name='id/BlockNode:00EFSBTAWR001' class='aperas-anchor aperas-id'></a>

The 4.20.0 words (the Coder's change and the Grapher's record): the staging recipe names the pair of each graph written (`git -C AperasKG add Apeiron artifacts concepts`) in place of `add -u` and `add AperasKG/`, the orchestrator catches an unstaged change before it dispatches a turn, and the fold item of the Grapher skill says that the turn that folds a task stays behind as the last Turn under the stub. Each unit below is the new text in full; the `Supersedes:` lines name the units of earlier deltas that it replaces.

### aperas — added units, v4.20.0 <a name='id/BlockNode:00EFSBTAWR002' class='aperas-anchor aperas-id'></a>

```
Status: **v4.20.0** — Base skill for all Aperas roles.
```

```
Graph mutations, one `git add <apeiron> <artifacts>` for the pair of each graph written (the pair of its record in `graphs` of `aperas.config.json`; the threads graph's pair too when it is tracked, since by default it is Git-ignored) when the graph is in the project's repository, and in this repository `git -C AperasKG add Apeiron artifacts concepts`, the pair of each graph the turn wrote (from `graphs` of `aperas.config.json`), since `AperasKG/` is a repository of its own. We stage the pairs and not the whole repository (`add -u` or `add AperasKG/`) so that only the graphs are staged and not its README files or `.gitignore`; a hand-edit of a mirror inside it is refused by the next `aperas flush`, and `artifacts/archive` is inside the pair, because the roles are the only writers of those files.
```

```
**Unstaged changes at the start of a turn**: Before it dispatches a turn, the orchestrator runs `git -C AperasKG status --short`. Every change should be staged; one that is not is a leftover of a turn that did not finish or an edit made outside the roles. The orchestrator records the leftover in the Freeflow with what the failed turn's Work says it wrote, verifies it, and stages it; it asks the user only to drop it (restoring the mirror and `aperas reload --discard`), which is the user's.
```

Supersedes: <a name='id/BlockNode:00EFSBTAX0003' class='aperas-anchor aperas-id'></a> [earlier unit](#id/BlockNode:00EFRGHKJG003), [earlier unit](#id/BlockNode:00ECKKB8D000A)

### aperas-grapher — added units, v4.20.0 <a name='id/BlockNode:00EFSBTAX0004' class='aperas-anchor aperas-id'></a>

```
Status: **v4.20.0** — Grapher role skill.
```

```
Run `aperas flush` once, then stage verified graph mutations, one `<apeiron>` and `<artifacts>` pair for each graph written (the pair of its record in `graphs` of `aperas.config.json`; the threads graph's pair is `.threads/Apeiron` and `.threads/artifacts` unless a record puts it elsewhere):
```

```
aperas flush
git add <apeiron> <artifacts>   # the graph is in the project's repository
git -C AperasKG add Apeiron artifacts concepts   # this repository: AperasKG/ is a repository of its own; the pair of each graph the turn wrote
```

```
**The turn that folds stays behind**: The turn that folds a task is itself a turn of that task, so it cannot fold its own Ask, Work and Report while it writes them. They stay as the last Turn under the stub, and this is no defect: the next fold of the topic takes them, and a task that only folds keeps its last Turn as the record that the fold happened. We keep it so that no turn has to fold itself.
```

```
Flush once with `aperas flush`, then stage the pair of the graph written: `git add <apeiron> <artifacts>/<path>` (or `git -C AperasKG add Apeiron artifacts concepts` in this repository, the pair of each graph the turn wrote)
```

Supersedes: <a name='id/BlockNode:00EFSBTAX000A' class='aperas-anchor aperas-id'></a> [earlier unit](#id/BlockNode:00EFRGHKJG00A), [earlier unit](#id/BlockNode:00ECKKJFR8001), [earlier unit](#id/BlockNode:00E9EC0VPR00B), [earlier unit](#id/BlockNode:00E5KGFK9801X), [earlier unit](#id/BlockNode:00CS1593NG01S), [earlier unit](#id/BlockNode:00CV2CFX7802Q)

### aperas-orchestrator — added units, v4.20.0 <a name='id/BlockNode:00EFSBTAX000B' class='aperas-anchor aperas-id'></a>

```
Status: **v4.20.0** — Orchestrator role skill.
```

```
Stage each write in the project's graph as it lands, after one `aperas flush` (a write reaches the mirror on a timer, so `git add` before a flush stages the old mirror): `git add <apeiron> <artifacts>` for the pair of each graph written (the paths of its record in `graphs` of `aperas.config.json`) when the graph is in the project's repository, and `git -C AperasKG add Apeiron artifacts concepts` in this repository, where the graph is a repository of its own (the pair of each graph the turn wrote).
```

```
> **Before every dispatch**: Before it dispatches a turn, the orchestrator runs `git -C AperasKG status --short`. Every change should be staged; one that is not is a leftover of a turn that did not finish or an edit made outside the roles. The orchestrator records the leftover in the Freeflow with what the failed turn's Work says it wrote, verifies it, and stages it; it asks the user only to drop it (restoring the mirror and `aperas reload --discard`), which is the user's.
```

Supersedes: <a name='id/BlockNode:00EFSBTAX000F' class='aperas-anchor aperas-id'></a> [earlier unit](#id/BlockNode:00EFRGHKJR001), [earlier unit](#id/BlockNode:00ECKKB8D000T)

### aperas/references/documentation — added units, v4.20.0 <a name='id/BlockNode:00EFSEKXCG001' class='aperas-anchor aperas-id'></a>

```
Status: **v4.20.0** — Reference for how a project's documents are laid out: the concerns, the gradient between them, the Freeflow, the thread of a task, and a suggested start for a new project. Read it when you write a first document, file something, or are unsure where a statement belongs.
```

Supersedes: <a name='id/BlockNode:00EFSEKXCR001' class='aperas-anchor aperas-id'></a> [earlier unit](#id/BlockNode:00EFRGHKJR005)

### aperas/references/mechanics — added units, v4.20.0 <a name='id/BlockNode:00EFSEKXCR002' class='aperas-anchor aperas-id'></a>

```
Status: **v4.20.0** — On-demand reference manual for advanced graph mutations, AST parsing details, CLI syntax subtleties, and troubleshooting. Consulted by subagents when executing non-trivial graph operations.
```

Supersedes: <a name='id/BlockNode:00EFSEKXCR004' class='aperas-anchor aperas-id'></a> [earlier unit](#id/BlockNode:00EFRGHKJR00B)

## v4.21.0 additions — delta on the v4 snapshot <a name='id/BlockNode:00EFTK34Q0001' class='aperas-anchor aperas-id'></a>

The 4.21.0 words (the Coder's change and the Grapher's record): the two `*Note*` items of the Coder skill's invocation step carry distinct lead-ins (`one insert` and `a body takes the pipe`), so that a drift record can name each by its own text, and the six `Status:` lines move to v4.21.0. Each unit below is the new text in full; the `Supersedes:` lines name the units of earlier deltas that it replaces.

### aperas — added units, v4.21.0 <a name='id/BlockNode:00EFTK34Q0002' class='aperas-anchor aperas-id'></a>

```
Status: **v4.21.0** — Base skill for all Aperas roles.
```

Supersedes: <a name='id/BlockNode:00EFTK34Q0004' class='aperas-anchor aperas-id'></a> [earlier unit](#id/BlockNode:00EFSBTAX0000)

### aperas-coder — added units, v4.21.0 <a name='id/BlockNode:00EFTK34Q0005' class='aperas-anchor aperas-id'></a>

```
*Note — one insert*: Writing Work and Report in a single piped AST insertion guarantees atomic recording and avoids orphan nodes.
```

```
*Note — a body takes the pipe*: This insert has a body, so it takes the pipe and no `< /dev/null`: that redirect belongs to a move only, and on an insert it replaces the pipe, leaving an empty body that the CLI takes for a move.
```

Supersedes: <a name='id/BlockNode:00EFTK34Q0008' class='aperas-anchor aperas-id'></a> [earlier unit](#id/BlockNode:00D6HJWKQG00F)

### aperas-grapher — added units, v4.21.0 <a name='id/BlockNode:00EFTK34Q0009' class='aperas-anchor aperas-id'></a>

```
Status: **v4.21.0** — Grapher role skill.
```

Supersedes: <a name='id/BlockNode:00EFTK34Q000B' class='aperas-anchor aperas-id'></a> [earlier unit](#id/BlockNode:00EFSBTAX0005)

### aperas-orchestrator — added units, v4.21.0 <a name='id/BlockNode:00EFTK34Q000C' class='aperas-anchor aperas-id'></a>

```
Status: **v4.21.0** — Orchestrator role skill.
```

Supersedes: <a name='id/BlockNode:00EFTK34Q000E' class='aperas-anchor aperas-id'></a> [earlier unit](#id/BlockNode:00EFSBTAX000C)

### aperas/references/documentation — added units, v4.21.0 <a name='id/BlockNode:00EFTK34Q000F' class='aperas-anchor aperas-id'></a>

```
Status: **v4.21.0** — Reference for how a project's documents are laid out: the concerns, the gradient between them, the Freeflow, the thread of a task, and a suggested start for a new project. Read it when you write a first document, file something, or are unsure where a statement belongs.
```

Supersedes: <a name='id/BlockNode:00EFTK34Q000H' class='aperas-anchor aperas-id'></a> [earlier unit](#id/BlockNode:00EFSEKXCR000)

### aperas/references/mechanics — added units, v4.21.0 <a name='id/BlockNode:00EFTK34Q000J' class='aperas-anchor aperas-id'></a>

```
Status: **v4.21.0** — On-demand reference manual for advanced graph mutations, AST parsing details, CLI syntax subtleties, and troubleshooting. Consulted by subagents when executing non-trivial graph operations.
```

Supersedes: <a name='id/BlockNode:00EFTK34Q000M' class='aperas-anchor aperas-id'></a> [earlier unit](#id/BlockNode:00EFSEKXCR003)

## references/mechanics.md — units recorded by hand <a name='id/BlockNode:00E89DRTC8000' class='aperas-anchor aperas-id'></a>

`skill_drift.py` reads the references of the base skill together with the four `SKILL.md` files, so the units of `aperas/references/mechanics.md` are recorded in the skill deltas like those of a `SKILL.md`, from the v4.10 delta on. This section holds no record any more.
