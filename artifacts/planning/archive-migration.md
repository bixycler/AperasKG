---
description: The sub-task order for migrating `archive/`'s legacy docs, newest era first since the newest docs are most load-bearing to have in the graph early.
---

# Archive Migration — Planning <a name='id/BlockNode:00CE01Y1Z8001' class='aperas-anchor aperas-id'></a>

The sub-task order for migrating `archive/`'s legacy docs, newest era first since the newest docs are most load-bearing to have in the graph early.

## Implementation Plan <a name='id/BlockNode:00CE01Y1Z8002' class='aperas-anchor aperas-id'></a>

Every sub-task follows the same steps, and what it teaches is folded back into the skills before the next one starts.

- **Ingest and check**: <a name='id/BlockNode:00E93D435R001' class='aperas-anchor aperas-id'></a> Author the split concern-doc-set on disk under a new concern name, then run `aperas ingest --track --flush`. Verify round-trip fidelity with `aperas project --dry-run`, diffed modulo anchors. Project for real and re-ingest to confirm a clean pass.
- **Cross-references**: <a name='id/BlockNode:00E93D435R002' class='aperas-anchor aperas-id'></a> Upgrade any legacy prose cross-references into real wikilinks and verify them with `aperas backlinks`.
- **Skills**: <a name='id/BlockNode:00E93D435R003' class='aperas-anchor aperas-id'></a> Fold anything learned back into the [`aperas`](../design/aperas-skill.md#id/BlockNode:00CEA5Y5JG00E)/`kg-doc-ingest` skills before starting the next sub-task.

## Task Breakdown <a name='id/BlockNode:00CE01Y1Z8003' class='aperas-anchor aperas-id'></a>

- [x] **Meta-task doc set**: <a name='id/BlockNode:00CE07TC0G003' class='aperas-anchor aperas-id'></a> This doc set is created and tracked. Done.
- [x] **`Aperas-treeview-design.md`**: <a name='id/BlockNode:00CE07TC0G004' class='aperas-anchor aperas-id'></a> Done. It is split into [design](../design/treeview.md#id/BlockNode:00CE1GW4Y8001)/[issues](../issues/treeview.md#id/BlockNode:00CE1GW638001)/[planning](treeview.md#id/BlockNode:00CE1GW7CG001)/[history](../history/treeview.md#id/BlockNode:00CE1GW8T8001)/[discussion](../discussion/treeview.md#id/BlockNode:00CE1DDF4G001) as `treeview`. Round-trip verified, cross-references upgraded, backlinks confirmed.
- [ ] **`Aperas-crud-design.md`**: <a name='id/BlockNode:00CE07TC0G005' class='aperas-anchor aperas-id'></a> The concern name is to be decided, likely `crud`.
- [ ] **`Aperas-apeironngn-design.md`**: <a name='id/BlockNode:00CE07TC0G006' class='aperas-anchor aperas-id'></a> Settled to decompose into multiple concern-doc-sets. Which ones and how many is still open (see [Issues](../issues/archive-migration.md#id/BlockNode:00CE01Y0T0002)).
- [ ] **`Aperas-dev-status.md`**: <a name='id/BlockNode:00CE07TC0G007' class='aperas-anchor aperas-id'></a> TDB-era in origin, despite sitting at the `archive/` top level, so it is treated like `tdb-era/*` below (see [Settled](../discussion/archive-migration.md#id/BlockNode:00CE0HD0HG002)).
  
  - **Why at the top level**: <a name='id/BlockNode:00E93D8738001' class='aperas-anchor aperas-id'></a> It was pulled out of `tdb-era/` only because its coverage spans many future dev phases, too broad for that folder.
  - **Method**: <a name='id/BlockNode:00E93D8738002' class='aperas-anchor aperas-id'></a> Brainstorm a structure, then write new docs from scratch, not a decomposition.
- [ ] **`Aperas-design.md`**: <a name='id/BlockNode:00CE07TC0G008' class='aperas-anchor aperas-id'></a> The original pre-ApeironNgn roadmap needs its own brainstorm for a proper structure, since it does not map onto a normal subsystem shape like the others (see [Open Questions](../discussion/archive-migration.md#id/BlockNode:00CE0HD0H8001)).
- [ ] **`reports/bugs/`**: <a name='id/BlockNode:00CE07TC0G009' class='aperas-anchor aperas-id'></a> Inventory the reports, then map each into the `issues/` concern of the subsystem it actually belongs to.
- [ ] **`tdb-era/*`**: <a name='id/BlockNode:00CE07YNJ800A' class='aperas-anchor aperas-id'></a> 16 files, the oldest, and not a mechanical decomposition (see [Settled](../discussion/archive-migration.md#id/BlockNode:00CE0HD0HG002)).
  
  - **New docs**: <a name='id/BlockNode:00E93DAG28001' class='aperas-anchor aperas-id'></a> For whatever knowledge in them is still live in the current system, write *new* concern docs reflecting today's understanding.
  - **Naming**: <a name='id/BlockNode:00E93DAG28002' class='aperas-anchor aperas-id'></a> Follow Document Topology from the start, with concern names chosen up front to avoid collision.
  - **Superseded content**: <a name='id/BlockNode:00E93DAG28003' class='aperas-anchor aperas-id'></a> It goes to that concern's `history` doc only.
- Promoted to [Topology](../design/archive-migration.md#id/BlockNode:00CE01XZPR000)

## Verification Plan <a name='id/BlockNode:00CE01Y1Z800D' class='aperas-anchor aperas-id'></a>

A sub-task is done when all four of these hold.

- **Round trip**: <a name='id/BlockNode:00E93DBP90001' class='aperas-anchor aperas-id'></a> The round-trip diff is clean.
- **Links**: <a name='id/BlockNode:00E93DBP90002' class='aperas-anchor aperas-id'></a> `aperas backlinks` confirms every upgraded cross-reference actually resolves.
- **Tree**: <a name='id/BlockNode:00E93DBP90003' class='aperas-anchor aperas-id'></a> `aperas tree` shows the new concern docs in place.
- **Legacy file**: <a name='id/BlockNode:00E93DBP90004' class='aperas-anchor aperas-id'></a> The corresponding legacy file, or the piece of it that is now covered, is either retired from the `archive/` top level or left with a note that it is superseded.
