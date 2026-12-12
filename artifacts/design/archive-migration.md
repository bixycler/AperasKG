---
description: How a legacy `archive/` doc gets split into its own design/issues/planning/history/discussion concern set, disk-first via `kg-doc-ingest`.
---

# Archive Migration — Design <a name='id/BlockNode:00CE01XZPG001' class='aperas-anchor aperas-id'></a>

A legacy document of `archive/` is split into a concern set of its own, one sub-task at a time and newest era first.

## Context <a name='id/BlockNode:00CE01XZPG002' class='aperas-anchor aperas-id'></a>

The documents of the migration's other concerns.

- **Discussion**: <a name='id/BlockNode:00CE01XZPG004' class='aperas-anchor aperas-id'></a> [Inventory and open questions](../discussion/archive-migration.md#id/BlockNode:00CE0YFEN0003) — what's in `artifacts/archive/`, and decisions still open about how to split it.
- **Issues**: <a name='id/BlockNode:00CE01XZPG005' class='aperas-anchor aperas-id'></a> [Open Issues](../issues/archive-migration.md#id/BlockNode:00CE01Y0T0002) — hazards and pending decomposition calls.
- **Planning**: <a name='id/BlockNode:00CE01XZPG006' class='aperas-anchor aperas-id'></a> [Task Breakdown](../planning/archive-migration.md#id/BlockNode:00CE01Y1Z8003) — the ordered sub-task list.
- **History**: <a name='id/BlockNode:00CE01XZPG007' class='aperas-anchor aperas-id'></a> [Current Status](../history/archive-migration.md#id/BlockNode:00CE01Y320002) — progress so far.

## Architecture <a name='id/BlockNode:00CE01XZPG008' class='aperas-anchor aperas-id'></a>

Each legacy document becomes a concern set of its own by the disk-first path, in sub-tasks taken one at a time.

`artifacts/archive/` holds hand-written documents that predate the concern-based separation of the [Document Topology](documentation.md#id/BlockNode:00CDD68E8000E). Each one mixes design, issues, planning and history for its subject in a single file. Migrating one splits it into a concern set of its own (`design/`, `issues/`, `planning/`, `history/`, `discussion/`) under a new concern name.

- **Disk-first path**: <a name='id/BlockNode:00E895XQZR003' class='aperas-anchor aperas-id'></a> The split uses the path that the `kg-doc-ingest` skill defines for a new doc set that is not yet tracked. The split `.md` files are written directly and then ingested with `aperas ingest --track --flush`. The round trip is verified, the files are projected, and any legacy prose cross-references are upgraded into real wikilinks.

Each legacy document, or tight cluster of documents covering one subsystem, becomes its own sub-task. A sub-task runs to completion before the next one starts, and what it teaches is folded back into the `aperas` and `kg-doc-ingest` skills.

- **Order**: <a name='id/BlockNode:00E895XTK8002' class='aperas-anchor aperas-id'></a> Sub-tasks run from the newest era to the oldest: the top-level documents of the ApeironNgn era first, then `reports/bugs/`, then `tdb-era/` last. The newer documents describe the substrate this migration itself runs on, so they are the most load-bearing to have in the graph early.

## Topology <a name='id/BlockNode:00CE01XZPR000' class='aperas-anchor aperas-id'></a>

Which parts of `archive/` still need a sub-task, and how the documents of `tdb-era/` and the two top-level designs are migrated.

The `archive/{design,discussion,issues,history,planning}/linking.md` documents are snapshots of a doc set taken before its migration, which is now fully migrated to the top-level `linking.md` concern documents. They need no sub-task and stay archived as they are, for history.

Everything else in `archive/` still needs a sub-task. The target concern names are decided per sub-task and are not fixed here. The [Task Breakdown](../planning/archive-migration.md#id/BlockNode:00CE01Y1Z8003) holds the current list, and the [Open Issues](../issues/archive-migration.md#id/BlockNode:00CE01Y0T0002) hold the documents whose split is not obvious yet.

**The documents of `tdb-era/`**: <a name='id/BlockNode:00CE0HPRV8001' class='aperas-anchor aperas-id'></a> They are not decomposed one to one. The knowledge in them that is still live in the ApeironNgn system goes into new concern documents that reflect today's understanding. What is no longer live goes to that concern's `history` document as retired background, and is not carried into `design`.

- **`Aperas-dev-status.md`**: <a name='id/BlockNode:00E895Y1AG000' class='aperas-anchor aperas-id'></a> It is taken with `tdb-era/`, since it is TDB-era in origin. It sits at the top level of `archive/` only because its coverage spans many future phases of development, too broad for that folder.
- **Concern names**: <a name='id/BlockNode:00E895Y1AG001' class='aperas-anchor aperas-id'></a> The new documents follow the Document Topology from the start, with concern names chosen up front to avoid any collision. No rename is needed afterwards, unlike the `cli.md` → `packaging.md` incident.
- **Discussion**: <a name='id/BlockNode:00E895Y1AG002' class='aperas-anchor aperas-id'></a> [TDB-era migration approach](../discussion/archive-migration.md#id/BlockNode:00CE0HD0HG002).

**The two top-level designs**: <a name='id/BlockNode:00CE0HPRV8002' class='aperas-anchor aperas-id'></a> They are migrated differently.

- **`Aperas-apeironngn-design.md`**: <a name='id/BlockNode:00E895Y3XG002' class='aperas-anchor aperas-id'></a> Settled. It is decomposed into several concern sets, since it is too broad for one.
- **`Aperas-design.md`**: <a name='id/BlockNode:00E895Y3XG003' class='aperas-anchor aperas-id'></a> Its structure is not decided yet. This roadmap from before ApeironNgn does not map cleanly onto the design, issues, planning, history and discussion shape of a single subsystem, unlike every other document migrated so far.
  
  - **Discussion**: <a name='id/BlockNode:00E895Y3XG004' class='aperas-anchor aperas-id'></a> [Open Questions](../discussion/archive-migration.md#id/BlockNode:00CE0HD0H8001).
