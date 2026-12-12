---
description: The now-done fix list for treeview's real gaps: stale `unfolds` tracking, a mutating bare `unfold`, no raw inspection command, plus two relocated parser bugs.
---

# TreeView — Planning <a name='id/BlockNode:00CE1GW7CG001' class='aperas-anchor aperas-id'></a>

The now-done fix list for treeview's real gaps: stale `unfolds` tracking, a mutating bare `unfold`, no raw inspection command, plus two relocated parser bugs.

## Implementation Plan <a name='id/BlockNode:00CE1GW7CG002' class='aperas-anchor aperas-id'></a>

Fix the treeview-specific gaps and the two relocated ingest/parser gaps together, since they were bundled by direct instruction rather than filed separately. There is no particular cross-dependency between them, so order them by whichever is simplest to verify in isolation.

## Task Breakdown <a name='id/BlockNode:00CE1GW7CG003' class='aperas-anchor aperas-id'></a>

- [x] **`TreeView.unfolds` staleness**: <a name='id/BlockNode:00CE1GW7CG005' class='aperas-anchor aperas-id'></a> Done (see [Issues](../issues/treeview.md#id/BlockNode:00CE1GW638004)).
  
  - **The sweep**: <a name='id/BlockNode:00E93DJ728001' class='aperas-anchor aperas-id'></a> `pruneStaleUnfolds` (`node.ts`) sweeps every `TreeView`'s `unfolds` list at the same explicit-sweep points as `pruneUnreachableTombstones`. It strips any entry with no quads at all.
  - **At write time**: <a name='id/BlockNode:00E93DJ728002' class='aperas-anchor aperas-id'></a> `TreeView.unfold(ref)` refuses (no-op) a nonexistent ref.
  - **The live corpus**: <a name='id/BlockNode:00E93DJ728003' class='aperas-anchor aperas-id'></a> Its `.state/TreeView.jsonld` was already clean of stale ids by the time the sweep landed, so no manual cleanup was needed.
- [x] **Bare `aperas unfold <ref>` (no `--view` at all)**: <a name='id/BlockNode:00CE1GW7CG006' class='aperas-anchor aperas-id'></a> Done (see [Issues](../issues/treeview.md#id/BlockNode:00CE1GW638005)).
  
  - **The distinction**: <a name='id/BlockNode:00E93DKF90001' class='aperas-anchor aperas-id'></a> `kgUnfold.ts` tells the flag's outright absence from `--view` present with no name following it. The absence is a peek, with no `view.unfold(id)` and no default-view bootstrap. A `--view` with no name keeps the unchanged bootstrap-and-mutate default.
  - **Verified live**: <a name='id/BlockNode:00E93DKF90002' class='aperas-anchor aperas-id'></a> A bare unfold on an already-unfolded ref left the default view's `unfolds` count unchanged, and `--view default` on a fresh ref still grew it.
- [x] **`aperas show <ref>`**: <a name='id/BlockNode:00CE1GW7CG007' class='aperas-anchor aperas-id'></a> Done (see [Issues](../issues/treeview.md#id/BlockNode:00CE1GW638006)).
  
  - **What it prints**: <a name='id/BlockNode:00E93DMK38001' class='aperas-anchor aperas-id'></a> `kgShow.ts` resolves the ref the normal deep-path way, then prints the node's exact stored fields via `dehydrate.ts`'s own exported `serializeDoc`. That is the identical per-kind shape walk that writes the on-disk mirror.
  - **`--text`**: <a name='id/BlockNode:00E93DMK38002' class='aperas-anchor aperas-id'></a> It prints only the raw `text` field, undecorated, for a byte-identical round trip back into `kg:update`.
- [x] **GFM task-list round trip**: <a name='id/BlockNode:00CE1GW7CG008' class='aperas-anchor aperas-id'></a> Done, resolved (see [Issues](../issues/treeview.md#id/BlockNode:00CE1GW638007)). The plan was to fix the bug in the parser and serializer, likely in `astParser.ts`'s task-list handling.
- [x] **A `List` consumed by a preceding `Heading`**: <a name='id/BlockNode:00CE1GW7CG009' class='aperas-anchor aperas-id'></a> Done, resolved (see [Issues](../issues/treeview.md#id/BlockNode:00CE1GW638008)). The fix makes a `Heading` consume a following `List` the way it already consumes a single paragraph.
- [x] **Tombstoned nodes hidden**: <a name='id/BlockNode:00CGM6MJER001' class='aperas-anchor aperas-id'></a> Done. `kg:tree` and `kg:unfold` hide them by default and tag `(tombstoned)` only via `--tombstoned`.
  
  - **Mechanism**: <a name='id/BlockNode:00E93DPZXG001' class='aperas-anchor aperas-id'></a> `TreeOptions.showTombstoned` gates every renderer.
  - **Origin**: <a name='id/BlockNode:00E93DPZXG002' class='aperas-anchor aperas-id'></a> It was not originally in this Task Breakdown. It was added once `kg:unfold`'s own tombstone-marker gap ([Issues](../issues/treeview.md#id/BlockNode:00CE8T6W7G001)) was reviewed and found to have a proposed direction but no tracked plan item.
- [x] **`aperas update` re-deriving an artifact's title**: <a name='id/BlockNode:00CGM6MJF0000' class='aperas-anchor aperas-id'></a> Done. It no longer re-derives an `ArtifactNode` target's own title from pushed text. See [Issues](../issues/core.md#id/BlockNode:00CGM54FX0001) for the full account.
  
  - **Found by**: <a name='id/BlockNode:00E93DR4MR001' class='aperas-anchor aperas-id'></a> It was found auditing this batch's own leading-summary-text edits, which were corrupting `issues/core.md`'s and `issues/linking.md`'s own path resolution.
  - **Scope**: <a name='id/BlockNode:00E93DR4MR002' class='aperas-anchor aperas-id'></a> It was not originally scoped to this plan, but belongs to the same tombstone/title-integrity family as the rest of it.

## Verification Plan <a name='id/BlockNode:00CE1GW7CG00A' class='aperas-anchor aperas-id'></a>

Each fix was verified the same way prior `apeironNgn` fixes in this corpus have been.

- **Stored state**: <a name='id/BlockNode:00E93DSAA8001' class='aperas-anchor aperas-id'></a> A direct `BlockNode.jsonld`/`ArtifactNode.jsonld` read confirms the exact stored state, not just a command's own summary line.
- **Round trip**: <a name='id/BlockNode:00E93DSAA8002' class='aperas-anchor aperas-id'></a> Where applicable, a check via `aperas project --dry-run` against real content exercising the fixed case.
