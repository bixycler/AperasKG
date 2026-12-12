---
description: The two implementation slices that carried linking's addressing convention from design to a working, verified mechanism.
---

# Linking — Planning <a name='id/BlockNode:00CDBZ77EG001' class='aperas-anchor aperas-id'></a>

The two implementation slices that carried linking's addressing convention from design to a working, verified mechanism.

## Implementation Plan <a name='id/BlockNode:00CDBZ77EG002' class='aperas-anchor aperas-id'></a>

Two slices carry [design/linking.md](../design/linking.md)'s addressing convention to a working implementation:

- **Slice 1**: <a name='id/BlockNode:00CDBZ77EG003' class='aperas-anchor aperas-id'></a> Landed, the mechanism itself.
  
  - **Title extraction**: <a name='id/BlockNode:00E93FXQ5R001' class='aperas-anchor aperas-id'></a> Lead-in-term title extraction.
  - **Link forms**: <a name='id/BlockNode:00E93FXQ5R002' class='aperas-anchor aperas-id'></a> Recognizing the `aperas://` and `#fragment` link forms.
  - **Id anchors**: <a name='id/BlockNode:00E93FXQ5R003' class='aperas-anchor aperas-id'></a> Id-anchor emission, for both headings and list items.
- **Slice 2**: <a name='id/BlockNode:00CDBZ77EG004' class='aperas-anchor aperas-id'></a> Landed. It completes the toolset for working directly on Apeiron.
  
  - **Collision rejection**: <a name='id/BlockNode:00E93FYYA8001' class='aperas-anchor aperas-id'></a> Collisions are rejected at ingestion.
  - **The cleanup pass**: <a name='id/BlockNode:00E93FYYA8002' class='aperas-anchor aperas-id'></a> A compatibility anchor can retire once it is safe to.
  - **Verification**: <a name='id/BlockNode:00E93FYYAR000' class='aperas-anchor aperas-id'></a> Slice 1's own verification is folded into `verify.ts`.
  - **Not here**: <a name='id/BlockNode:00E93FYYAR001' class='aperas-anchor aperas-id'></a> The corpus-wide rollout of the convention, correcting non-compliant colon lead-ins and migrating old-style `[[deep-path]]` links, is a separate topic, not detailed here.

Slice 1 needs no anchor *recognition/absorption* mechanism. A hand-written tree anchor is left as ordinary content and round-trips today with zero new code, confirmed live (see [Dropping anchor recognition entirely](../discussion/linking.md#id/BlockNode:00CDBZ76TG003)). The only new mechanism is emitting a fresh id-anchor at projection time.

## Task Breakdown <a name='id/BlockNode:00CDBZ77F0001' class='aperas-anchor aperas-id'></a>

### Slice 1 <a name='id/BlockNode:00CDBZ77F0002' class='aperas-anchor aperas-id'></a>

1. [x] **Lead-in-term title extraction**: <a name='id/BlockNode:00CDBZ77F0004' class='aperas-anchor aperas-id'></a> Landed in `astParser.ts` as `findLeadInColonOffset`/`extractLeadInTitle`. It was revised after live corpus ingestion surfaced real corruption from the originally-planned raw-character scan (see [Lead-In Term Detection](../design/linking.md#id/BlockNode:00CDBYV4TG000) for the settled rule and [Finding the real lead-in colon](../discussion/linking.md#id/BlockNode:00CDBZ76TR000) for why).
   
   - Walks the block's own parsed inline mdast nodes, not raw characters. A candidate colon (or `：` for Japanese) must sit in plain text, never inside `inlineCode` or a `strong`/`emphasis` span.
   - Gated by a length cap (10 words / 20 Japanese characters) and, for a space-delimited script, a following-whitespace check. Both are needed on top of the code/bold exclusion, not instead of it.
   - Which script's rules apply comes from a new `lang: en|ja|vi` frontmatter field (`extractLangFromFrontmatter`), threaded through both parsing and projection.
   - No qualifying colon found → keep the existing `blockId` fallback (astParser.ts:274) unchanged.
   - `text` is left completely unmodified by this. `title` is a read-only label extracted from, not cut out of, the span before the colon. That is safe because `serializeListItem` and the paragraph projection case already render from `text` alone and never touch a list item's or paragraph's `title`, so there is nothing to reassemble at projection.
   - Superseded `kg:title` entirely rather than coexisting with it — see [History](../history/linking.md#id/BlockNode:00CDBZ7698003).
2. [x] **Recognizing `aperas://` and `#fragment` forms** (`astParser.ts` + `apeironNgn/artifacts.ts`)
   
   - Extend `collectLinkCodes`'s matching (currently only `LINK_URL_RE`, astParser.ts:107,152).
   - `aperas://tree/<path>` and `aperas://id/<ID>` pass through verbatim. `resolveDeepPathDetail` (`resolveCreate.ts`) already dispatches on these prefixes for resolution.
   - A relative link with a `#fragment`: <a name='id/BlockNode:00CDBZ77F000E' class='aperas-anchor aperas-id'></a> It takes one of two routes, after its leading file-path part is made canonical.
     
     - **An `id/<ID>` fragment**: <a name='id/BlockNode:00E93G4YB8001' class='aperas-anchor aperas-id'></a> It reroutes to the direct-id tier, ignoring the file-path part.
     - **Any other fragment**: <a name='id/BlockNode:00E93G4YB8002' class='aperas-anchor aperas-id'></a> It flattens `#` to `/` and reuses the existing folder/file/heading deep-path grammar, which is sound since `slugify` is idempotent on an already-slugified segment.
     - **The leading part**: <a name='id/BlockNode:00E93G4YB8003' class='aperas-anchor aperas-id'></a> The grammar applies only once the leading file-path part (`../folder/file`, or empty for a same-document fragment) has been turned into a canonical artifact path, as the next bullet says. The grammar's own `..` is not usable directly on it.
   - The existing `[[code]]` bracket form keeps working unchanged — additive, not a replacement.
   - **Leading-part translator**: <a name='id/BlockNode:00CDBZ77F000G' class='aperas-anchor aperas-id'></a> Built in full here, as a new module, e.g. `apeironNgn/leadingPart.ts`.
     
     - **Why it is needed**: <a name='id/BlockNode:00E93G69GG001' class='aperas-anchor aperas-id'></a> Resolving a compatible-context fragment link at all requires converting its OS-relative leading part into a canonical artifact path. `resolveCreate.ts`'s own `..` counts every segment (folder, filename, heading) as one uniform hop, a different rule than an ordinary relative file path uses, since a filename is not its own directory level. So the grammar's `..` cannot be fed the raw leading part directly.
     - **Both directions now**: <a name='id/BlockNode:00E93G69GG002' class='aperas-anchor aperas-id'></a> The conversion has to exist anyway just to resolve, so both directions are built together. They are relative to canonical for resolution, and canonical to relative for the cleanup pass, to emit or rewrite a compatible link from a resolved target. Splitting them across two slices would mean designing the same path arithmetic twice, inconsistently.
     - **What is called now**: <a name='id/BlockNode:00E93G69GG003' class='aperas-anchor aperas-id'></a> Only the relative to canonical direction is actually called by this slice. The reverse sits ready, unused until Slice 2's cleanup pass needs it.
   - **Required companion fix**: <a name='id/BlockNode:00CDBZ77F000H' class='aperas-anchor aperas-id'></a> `artifacts.ts`'s `resolveBlockLinks` (~line 221) needs to strip the `aperas://tree/` prefix, or use `[]` for `aperas://id/` codes, which have zero name-tokens, before its `titles` split.
     
     - **The computation**: <a name='id/BlockNode:00E93G7NG0001' class='aperas-anchor aperas-id'></a> Its `titles: code.split('/').filter(...)` is a separate, non-resolution computation for `--create-holder`'s placeholder-naming, tail-aligned against the resolver's own name-token count (`resolveCreate.ts:113-116`).
     - **The defect**: <a name='id/BlockNode:00E93G7NG0002' class='aperas-anchor aperas-id'></a> It is not scheme-aware, so for an `aperas://tree/...` code it produces extra bogus entries (`"aperas:"`, `"tree"`) that survive the existing empty/`.`/`..` filter.
     - **The effect**: <a name='id/BlockNode:00E93G7NG8000' class='aperas-anchor aperas-id'></a> The entries push `titles.length` past `nameCount` and hit `resolveCreate.ts:113-116`'s existing `titles.length > nameCount` throw for *every* `aperas://`-prefixed link, not just producing a wrong holder name.
   - **Resolution gate**: <a name='id/BlockNode:00CDBZ77F000J' class='aperas-anchor aperas-id'></a> Required for disambiguation. A `#fragment` link has no `[[...]]`-style wrapper to mark intent, so it is syntactically identical to an ordinary, unrelated same-page anchor link.
     
     - **The rule**: <a name='id/BlockNode:00E93G90R0001' class='aperas-anchor aperas-id'></a> After the existing name-token/id walk finds a *candidate* target, only accept it if that candidate also carries a `class="aperas-anchor"` tag whose `name` equals the fragment.
     - **Where the anchor is read**: <a name='id/BlockNode:00E93G90R0002' class='aperas-anchor aperas-id'></a> From the heading's stashed anchor prop (Task 3), or by a literal scan of a list item's or paragraph's own `text`, since no prop is kept for these.
     - **Why a heuristic is not enough**: <a name='id/BlockNode:00E93G90R0003' class='aperas-anchor aperas-id'></a> A syntactic heuristic, such as requiring a leading dash, covers only heading-derived slugs, not list-item ones. See [Distinguishing a wikilink from an ordinary anchor link](../discussion/linking.md#id/BlockNode:00CDBZ76TG006).
3. [x] **Id-anchor emission**: <a name='id/BlockNode:00CDBZ77F000K' class='aperas-anchor aperas-id'></a> Done in `astParser.ts` parsing and `project.ts` projection.
   
   - **Heading**: <a name='id/BlockNode:00CDBZ77F000M' class='aperas-anchor aperas-id'></a> 
     
     - Before assigning `title = rawText` (astParser.ts:279), check for a trailing `<a name='...' class='aperas-anchor aperas-(tree|id)'></a>` on the raw line.
     - If present, strip it from `title` and stash the anchor markup in a prop (`setProp`) — survives reconciliation via the generic props copy.
     - In `project.ts`'s heading case (project.ts:113-119), re-append: <a name='id/BlockNode:00CDBZ77F000Q' class='aperas-anchor aperas-id'></a> the stashed tree-anchor if present, and unconditionally an `<a name='id/<ID>' class='aperas-anchor aperas-id'>` for the block's own permanent id, both at line end.
     - See [Verifying anchor placement against the real parser](../discussion/linking.md#id/BlockNode:00CDBZ76TG004) for why this placement, not a preceding line.
   - **List item / paragraph**: <a name='id/BlockNode:00CDBZ77F000S' class='aperas-anchor aperas-id'></a> 
     
     - No title-side change — the anchor lives in `text`, after the colon, as literal content.
     - In `project.ts` (`serializeListItem`, project.ts:157-167, and the paragraph case): <a name='id/BlockNode:00CDBZ77F000V' class='aperas-anchor aperas-id'></a> when a block's `text` doesn't already contain its own `id/<ID>` anchor, splice `<a name='id/<ID>' class='aperas-anchor aperas-id'></a> ` in right after the first `:`.
     - Idempotency matters — re-projecting an already-anchored block must not duplicate it.
   - **Caveat found later**: <a name='id/BlockNode:00E93GADG0001' class='aperas-anchor aperas-id'></a> The list-item/paragraph idempotency property this was built to guarantee (see the "List item / paragraph" sub-item above) currently fails `verify.ts`'s own step 13 check, "re-projecting an already-anchored list item duplicates/loses its id-anchor". It reproduces on a clean checkout with no unrelated changes applied, and the root cause is not yet investigated.

### Slice 2 <a name='id/BlockNode:00CDBZ77F000X' class='aperas-anchor aperas-id'></a>

Slice 2 completes the toolset needed to work directly on Apeiron day-to-day.

- **Rejection**: <a name='id/BlockNode:00E93GBTA8001' class='aperas-anchor aperas-id'></a> Reject a real authoring mistake at ingestion time.
- **Retiring**: <a name='id/BlockNode:00E93GBTA8002' class='aperas-anchor aperas-id'></a> Let a compatibility anchor actually retire once it is safe to.
- **Coverage**: <a name='id/BlockNode:00E93GBTA8003' class='aperas-anchor aperas-id'></a> Cover Slice 1's own mechanism in `verify.ts`.
- **Out of scope**: <a name='id/BlockNode:00E93GBTA8004' class='aperas-anchor aperas-id'></a> The corpus-wide rollout, correcting non-compliant colon lead-ins and migrating old-style `[[deep-path]]` links, is a separate topic.

1. [x] **Fold Slice 1's scratch-ingest verification into `verify.ts`**: <a name='id/BlockNode:00CDBZ77F000Y' class='aperas-anchor aperas-id'></a> Landed as `verify.ts`'s step 13, following its existing pattern (`DEMO_DIR` scratch artifacts, thrown-`Error` assertions).
   
   - Covers: <a name='id/BlockNode:00CDBZ77F000Z' class='aperas-anchor aperas-id'></a> Five cases.
     
     - **Heading round trip**: <a name='id/BlockNode:00E93GEB4R001' class='aperas-anchor aperas-id'></a> A heading's tree-anchor and id-anchor survive a round trip.
     - **Leading prose**: <a name='id/BlockNode:00E93GEB4R002' class='aperas-anchor aperas-id'></a> A heading with genuine leading prose stays unaffected.
     - **List-item splice**: <a name='id/BlockNode:00E93GEB4R003' class='aperas-anchor aperas-id'></a> A list item's id-anchor splice is idempotent, checked via its *parent's* projection. A bare `listItem` has no `serializeBlock` case of its own, and `serializeListItem` is only ever invoked by the parent's `renderChildren`.
     - **Link forms**: <a name='id/BlockNode:00E93GEB4R004' class='aperas-anchor aperas-id'></a> `aperas://id/<ID>`, `../file#id/<ID>` and `[[Kind:snowflake]]` all resolve identically. The last is written as a real link, `[title](<[[code]]>)`, since a bare, unwrapped `[[code]]` was never itself a recognized link (see [History](../history/linking.md#id/BlockNode:00CDBZ7698003)).
     - **The gate**: <a name='id/BlockNode:00E93GEB4R005' class='aperas-anchor aperas-id'></a> The anchor-matching gate correctly rejects a title-only match with no anchor.
2. [x] **Full-slug-path collision rejection**: <a name='id/BlockNode:00CDBZ77F0010' class='aperas-anchor aperas-id'></a> Landed as `apeironNgn/node.ts`'s `rejectSlugPathCollisions`, called from three write paths.
   
   - **Ingestion**: <a name='id/BlockNode:00E93GFQ3G000' class='aperas-anchor aperas-id'></a> `ArtifactNode.ingestFromDisk` calls it on a whole artifact's fresh parse, right before `hydrateFromParsed`.
   - **Insert**: <a name='id/BlockNode:00E93GFQ3G001' class='aperas-anchor aperas-id'></a> `kg:insert`'s create mode calls it on a new subtree under an arbitrary live parent.
   - **Rename**: <a name='id/BlockNode:00E93GFQ3G002' class='aperas-anchor aperas-id'></a> `kg:update`'s heading-rename path calls it on a single renamed title, checked against its own parent's path.
   - **Coverage**: <a name='id/BlockNode:00E93GFQ3G003' class='aperas-anchor aperas-id'></a> Every place a block's title can be set or changed now shares the same check.
   
   - [Full-Path Collisions](../design/linking.md#id/BlockNode:00CDBYV4TG006) is a writer-facing authoring rule, not a system-managed lifecycle concept. The system's only job is to detect a violation and refuse it, never to fix it or track history on the writer's behalf.
   - A collision is the new block's computed slug-path matching another live block's current `toPath()`, *or* any anchor `name` still embedded in that block's `treeAnchor` prop or raw text. [Anchor-Matching Requirement for Resolution](../design/linking.md#id/BlockNode:00CDBYV4TG005) already treats either as a live resolvable target today, so both are real collisions, not just the current title. `astParser.ts`'s `extractAnchorNames` is the new find-all counterpart to `TRAILING_HEADING_ANCHOR_RE` this needed, for the list-item/paragraph case, since headings already had a way via `treeAnchor`.
   - On collision: <a name='id/BlockNode:00CDCMWPC8003' class='aperas-anchor aperas-id'></a> throws, rejecting the whole write (no partial write), naming both colliding blocks/paths. See [A bare snowflake isn't a full node id](../discussion/linking.md#id/BlockNode:00CDBZ76TR00C) for a real bug this surfaced while landing it.
   - `kg:update`'s own check covers only the renamed heading itself, not its separately-reconciled overflow subtree — a freshly-introduced multi-level tree is `kg:insert`'s own check to catch.
3. [x] **The cleanup pass**: <a name='id/BlockNode:00CDBZ77F0014' class='aperas-anchor aperas-id'></a> Landed as documented, with no new removal API, since none was needed.
   
   - **Confirming every referrer has switched**: <a name='id/BlockNode:00CDBZ77F0015' class='aperas-anchor aperas-id'></a> `kg:backlinks` alone cannot do it.
     
     - **Its blind spot**: <a name='id/BlockNode:00E93GJWQ8001' class='aperas-anchor aperas-id'></a> It only queries the graph, so it only sees referrers that have themselves already been tracked and ingested into Apeiron. A file with an old-style reference that is not tracked, or has not been re-ingested since converting, would be missed.
     - **The check**: <a name='id/BlockNode:00E93GJWQ8002' class='aperas-anchor aperas-id'></a> A full-text search across the corpus, every markdown file tracked or not, is what actually confirms it.
   - **Removal**: <a name='id/BlockNode:00CDBZ77F8000' class='aperas-anchor aperas-id'></a> Once that comes back clean, removal is a blanket mechanical strip. Every `<a name='...' class='aperas-anchor aperas-tree'></a>` tag, wherever it appears, is deleted directly from its source text, not edited case by case per block.
   - **Re-ingest afterward**: <a name='id/BlockNode:00CDBZ77F8001' class='aperas-anchor aperas-id'></a> Nothing else is needed, and no separate prop-removal step was ever needed (confirmed live in `verify.ts` step 15).
     
     - **Why**: <a name='id/BlockNode:00E93GMWPG001' class='aperas-anchor aperas-id'></a> A heading's `treeAnchor` prop, and a list item's or paragraph's embedded anchor, is derived fresh from the current file text on every ingestion. `carryForwardFields` already rebuilds `props` from scratch each time, so once the anchor is gone from the text, it is gone from the graph too.

## Verification Plan <a name='id/BlockNode:00CDBZ77F8002' class='aperas-anchor aperas-id'></a>

### Slice 1 <a name='id/BlockNode:00CDBZ77F8003' class='aperas-anchor aperas-id'></a>

Reuse the scratch-ingest methodology already used while planning this: write a throwaway artifact under a scratch subfolder of the real `AperasKG/artifacts/`, matching `verify.ts`'s own `DEMO_DIR` pattern. Hold the real mirror in memory with `rehydrateStore()`, never dehydrated back, and run `trackArtifact`, `ingestFolderTree` and `ingestArtifact`. Read back via `wrap()`, and `rmSync` the scratch folder after.

- A heading with a hand-written tree-anchor at line-end: <a name='id/BlockNode:00CDBZ77F8004' class='aperas-anchor aperas-id'></a> `title` is clean, the anchor survives in a prop, and projecting re-emits both anchors at line end in the right order.
- A heading with genuine leading prose *and* a tree-anchor: <a name='id/BlockNode:00CDBZ77F8005' class='aperas-anchor aperas-id'></a> prose stays exactly as `text`, unaffected — this was the live-verified regression to guard against.
- A list item with a colon and no anchor: <a name='id/BlockNode:00CDBZ77F8006' class='aperas-anchor aperas-id'></a> projecting adds the id-anchor once, right after the colon; re-projecting the same already-ingested content doesn't duplicate it.
- The `aperas://id/<ID>` and `../file#id/<ID>` link forms both resolve to the same target as the equivalent `[[Kind:snowflake]]` form does today.
- A `#fragment` link whose text happens to match some block's title, but that block carries no `aperas-anchor` tag, does *not* resolve — the anchor-matching gate correctly rejects the candidate rather than treating it as a wikilink.

Longer-term, this scratch-ingest check is worth folding into `verify.ts` as a new numbered step. It is not required to land this slice, but is tracked in [issues/linking.md](../issues/linking.md#id/BlockNode:00CDBYV5A8003) so it is not lost.

### Slice 2 <a name='id/BlockNode:00CDBZ77F800A' class='aperas-anchor aperas-id'></a>

Landed as `verify.ts`'s steps 13-15, all three passing against the real corpus mirror:

- **Task 1** (step 13): <a name='id/BlockNode:00CDBZ77F800B' class='aperas-anchor aperas-id'></a> the Slice 1 checklist above, end to end.
- **Task 2** (step 14): <a name='id/BlockNode:00CDBZ77F800C' class='aperas-anchor aperas-id'></a> Four cases.
  
  - **Same fresh path**: <a name='id/BlockNode:00E93GQQFG001' class='aperas-anchor aperas-id'></a> Two blocks with an identical fresh path in the same doc are rejected.
  - **Current path**: <a name='id/BlockNode:00E93GQQFR000' class='aperas-anchor aperas-id'></a> A new block colliding with another live block's current `toPath()` is rejected.
  - **Embedded anchor**: <a name='id/BlockNode:00E93GQQFR001' class='aperas-anchor aperas-id'></a> A new block colliding with another live block's still-embedded anchor name is also rejected.
  - **Distinct paths**: <a name='id/BlockNode:00E93GQQFR002' class='aperas-anchor aperas-id'></a> There is no false positive when paths are genuinely distinct.
- **Task 3** (step 15): <a name='id/BlockNode:00CDBZ77F800D' class='aperas-anchor aperas-id'></a> Deleting an anchor tag from a block's source text and re-ingesting drops it from `treeAnchor` and the graph, with no other block affected.
  
  - **Safety search**: <a name='id/BlockNode:00E93GRWP8001' class='aperas-anchor aperas-id'></a> A full-text safety search catches an old-style reference living in a file that is not tracked or ingested, a case `kg:backlinks` alone misses.
