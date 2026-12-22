---
description: What's still undecided about splitting `artifacts/archive/`'s legacy docs — chiefly `Aperas-design.md`, which doesn't map onto one subsystem's concern-doc shape.
---

# Archive Migration — Discussion <a name='id/BlockNode:00CE01Y42R001' class='aperas-anchor aperas-id'></a>

## Dashboard <a name='id/BlockNode:00CE01Y42R002' class='aperas-anchor aperas-id'></a>

- [Design](../design/archive-migration.md#id/BlockNode:00CE01XZPG001) — architecture/topology once crystallized.
- [Issues](../issues/archive-migration.md#id/BlockNode:00CE01Y0T0001) — gaps this reasoning surfaces.
- [Planning](../planning/archive-migration.md#id/BlockNode:00CE01Y1Z8001) — task breakdown.
- [History](../history/archive-migration.md#id/BlockNode:00CE01Y320001) — status/milestones.

## Open Questions <a name='id/BlockNode:00CE0HD0H8001' class='aperas-anchor aperas-id'></a>

- **What's the proper structure for `Aperas-design.md` (the pre-ApeironNgn roadmap)?** It doesn't map cleanly onto one subsystem's design/issues/planning/history/discussion shape like every other doc migrated so far — needs a dedicated brainstorm before that sub-task starts. (`Aperas-dev-status.md` no longer belongs here — see [Settled](#id/BlockNode:00CE0HD0HG002): it's TDB-era in origin and follows that era's already-settled approach.)

- **`archive/Aperas-design.md` is simultaneously this sub-task's least-structured pending item and already-load-bearing philosophy elsewhere**: <a name='id/BlockNode:00CF060R78001' class='aperas-anchor aperas-id'></a> the open question above is only about how to eventually split it into a concern-doc-set — it says nothing about the fact that, still unmigrated, it's already cited as founding source in [aperas-skill's own Architecture](../design/aperas-skill.md#id/BlockNode:00CEA5Y5JG004) (the Multi-Agent Projection Pattern, deep read/deep write as its defining capabilities) and in [aperas-skill's History](../history/aperas-skill.md#id/BlockNode:00CEA5MHD8007) (the Apeiron/Aperas/Peras triad, restated in the graph itself for the first time). Whatever structure this eventual brainstorm lands on should account for citations that already exist against the unmigrated file, not just its own content.
- Promoted to [`Aperas-design.md`](../design/archive-migration.md#id/BlockNode:00E895Y3XG003)

## Settled <a name='id/BlockNode:00CE0HD0HG000' class='aperas-anchor aperas-id'></a>

- **TDB-era migration approach**: <a name='id/BlockNode:00CE0HD0HG002' class='aperas-anchor aperas-id'></a> don't decompose `tdb-era/` docs 1:1 (this includes `Aperas-dev-status.md`, which is TDB-era in origin despite sitting at the `archive/` top level — pulled out of `tdb-era/` only because its coverage spans many future dev phases too broad for that folder). For whatever knowledge in them is still live in the current (ApeironNgn) system, author brand-new concern docs reflecting today's understanding — following Document Topology from the start, with concern names chosen up front to avoid any collision (no post-hoc rename needed, unlike the `cli.md` → `packaging.md` incident). Anything no longer live goes to that concern's `history` doc as retired background, not carried into `design`.
  
  - Promoted to [The documents of `tdb-era/`](../design/archive-migration.md#id/BlockNode:00CE0HPRV8001)
- **`Aperas-apeironngn-design.md` decomposition**: <a name='id/BlockNode:00CE0HD0HG003' class='aperas-anchor aperas-id'></a> settled — split into multiple concern-doc-sets, not one. Which ones and how many is still open (see [Issues](../issues/archive-migration.md#id/BlockNode:00CE01Y0T0002)).

- **The disk-first/graph-first split this migration's own design names is the same scope boundary aperas-skill already settled**: <a name='id/BlockNode:00CF068JQ0001' class='aperas-anchor aperas-id'></a> [Architecture](../design/archive-migration.md#id/BlockNode:00CE01XZPG008) describes migrating a legacy doc via "the disk-first path the `kg-doc-ingest` skill defines for a genuinely new, not-yet-tracked doc set" — the exact same `kg-doc-ingest`-owns-disk-first / `aperas`-owns-graph-first boundary [already settled in aperas-skill's own discussion](aperas-skill.md#id/BlockNode:00CE8XWZK000B). Restated independently in both places rather than cited once; worth knowing they're the same rule if either one drifts.

## Checkpoints <a name='id/BlockNode:00CE0HD0HG004' class='aperas-anchor aperas-id'></a>

- Meta-task doc set (`archive-migration`) created, round-trip verified, cross-references upgraded to real wikilinks.
- Two ingest/parser gaps found while drafting the Task Breakdown — a GFM task-list round-trip bug and `List` not being consumed by a preceding `Heading` — were parked here with no real home (wrongly logged in Packaging — Issues at first; reverted). Both have since moved to [TreeView — Issues](../issues/treeview.md#id/BlockNode:00CE1GW638002), filed alongside that concern's own gaps and slated to be fixed together.

- **Dense cross-linking pass planned**: <a name='id/BlockNode:00CF053V2R001' class='aperas-anchor aperas-id'></a> unfolded aperas-skill.md and archive-migration.md's full concern-doc-sets together into a `dense-link` view to check for real, un-linked relationships between them. Plan: (1) direct-link the "aperas" skill mention in [Implementation Plan](../planning/archive-migration.md#id/BlockNode:00CE01Y1Z8002) to [aperas-skill's Growth section](../design/aperas-skill.md#id/BlockNode:00CEA5Y5JG00E), since "fold anything learned back" is exactly that section's bottom-up-emergence practice; (2) add an indirect-edge node here noting `archive/Aperas-design.md` is simultaneously this migration's least-structured pending sub-task ([Open Questions](#id/BlockNode:00CE0HD0H8001)) and aperas-skill's already-load-bearing philosophy source ([Architecture](../design/aperas-skill.md#id/BlockNode:00CEA5Y5JG004), [History](../history/aperas-skill.md#id/BlockNode:00CEA5MHD8007)); (3) add a Settled entry here cross-linking this design doc's disk-first/graph-first [Architecture](../design/archive-migration.md#id/BlockNode:00CE01XZPG008) split to aperas-skill's own [scope-boundary Settled entry](aperas-skill.md#id/BlockNode:00CE8XWZK000B); (4) link the completed treeview sub-task [milestone](../history/archive-migration.md#id/BlockNode:00CE1JRAC0004) to aperas-skill's Discipline-level [worked-loop example](../design/aperas-skill.md#id/BlockNode:00CEB8N5EG001), as a live instance of that principle. All four executed and verified via `aperas backlinks`.

## Freeflow <a name='id/BlockNode:00CE0YFEN0001' class='aperas-anchor aperas-id'></a>

### History <a name='id/BlockNode:00E90HVMC8001' class='aperas-anchor aperas-id'></a>

Settled, old entries of this concern, in time order: <a name='id/BlockNode:00E90HVP00000' class='aperas-anchor aperas-id'></a> the inventory of the archive and the order of its migration.

- **Inventory of `artifacts/archive/`**: <a name='id/BlockNode:00CE0YFEN0003' class='aperas-anchor aperas-id'></a> Contents as found:
  
  - Top-level (ApeironNgn era, mixed-concern, newest): <a name='id/BlockNode:00CE0YFEN0004' class='aperas-anchor aperas-id'></a> `Aperas-treeview-design.md`, `Aperas-crud-design.md`, `Aperas-apeironngn-design.md`, `Aperas-design.md` (the pre-ApeironNgn roadmap).
  - `reports/bugs/` — working bug reports, not yet inventoried in detail.
  - `design/`, `discussion/`, `issues/`, `history/`, `planning/` (each holding a `linking.md`) — pre-migration snapshots of the doc set already fully live at the top-level `linking.md` concern docs. Confirmed by diff: same content modulo slug-path vs. id-based anchors. Nothing to migrate here; archived for history only.
  - `tdb-era/` — 16 files describing the TerminusDB-backed substrate ApeironNgn replaced, plus `Aperas-dev-status.md`: <a name='id/BlockNode:00CE0YFEN0007' class='aperas-anchor aperas-id'></a> TDB-era in origin despite sitting at the `archive/` top level, pulled out of `tdb-era/` only because its coverage spans many future dev phases too broad for that folder. Treated the same as the rest of this era — see [Settled](#id/BlockNode:00CE0HD0HG002). Oldest, and lowest priority for this pass.
- **Why newest-first**: <a name='id/BlockNode:00CE0YFEN0008' class='aperas-anchor aperas-id'></a> The ApeironNgn-era docs describe the substrate this migration itself runs on (`store.ts`, `artifacts.ts`, reconciliation, addressing) — getting that into the graph early means later sub-tasks (including the TDB-era ones, which are pure history at this point) can link back to live design docs instead of archived prose. TDB-era docs don't block anything downstream, so they go last.
