---
description: Fully implemented and migrated: all three cases of the unified list law are live, and the real corpus has zero bare `list` nodes left.
---

# List Consumption — History <a name='id/BlockNode:00CE32GW3G001' class='aperas-anchor aperas-id'></a>

Fully implemented and migrated: all three cases of the unified list law are live, and the real corpus has zero bare `list` nodes left.

## Current Status <a name='id/BlockNode:00CE32GW3G002' class='aperas-anchor aperas-id'></a>

Fully implemented and migrated. All three cases of the unified law (consumption, dissolution via merged self, dissolution when orphaned) are live in `astParser.ts`/`project.ts`, and zero `list`-typed BlockNodes remain live. See [Issues](../issues/list-consumption.md) (now all resolved) and [Planning](../planning/list-consumption.md) (Task Breakdown, all done).

- **Normalization**: <a name='id/BlockNode:00E93M78FG002' class='aperas-anchor aperas-id'></a> `orderedList`/`startIndex` are normalized onto each run's own first item everywhere.
- **Real corpus**: <a name='id/BlockNode:00E93M78FG003' class='aperas-anchor aperas-id'></a> Migrated, with 48 legacy anchors relocated and 59 live `list` nodes fixpoint-spliced and tombstoned.
- Promoted to [No bare list](../design/list-consumption.md#id/BlockNode:00E896EZ98003)

## Milestones <a name='id/BlockNode:00CE32GW3G003' class='aperas-anchor aperas-id'></a>

- **Consumption and self-dissolution**: <a name='id/BlockNode:00CE32GW3G005' class='aperas-anchor aperas-id'></a> Verified live, via direct reads of `astParser.ts`/`project.ts`, as already correctly implemented. No code change was needed for either case. This design's contribution is stating them as one law and identifying the one case they don't yet cover.
  
  - **Consumption**: <a name='id/BlockNode:00E93M8VY8002' class='aperas-anchor aperas-id'></a> A list adopts into whichever real node immediately precedes it.
  - **Self-dissolution**: <a name='id/BlockNode:00E93M8VY8003' class='aperas-anchor aperas-id'></a> A list adopts into its own container once that container's leading paragraph has been consumed into its `.text`.
  - **Safeguard**: <a name='id/BlockNode:00E93M8VY8004' class='aperas-anchor aperas-id'></a> Two adjacent lists cannot corrupt each other's props, since `adoptionAnchor` resets after every list, adopted or orphaned.

- **Parser, serializer and corpus**: <a name='id/BlockNode:00CE5BVP6R001' class='aperas-anchor aperas-id'></a> Implemented and migrated, with `npm run verify` passing clean against the migrated corpus.
  
  - **Parser**: <a name='id/BlockNode:00E93M8XQ8002' class='aperas-anchor aperas-id'></a> `astParser.ts`'s `convertChildren` normalizes `orderedList`/`startIndex` onto the run's own first converted item uniformly across all three cases. The orphan branch splices items flat instead of wrapping a `list`-typed node.
  - **Serializer**: <a name='id/BlockNode:00E93M8XQ8003' class='aperas-anchor aperas-id'></a> `project.ts`'s `renderChildren` reads props from each run's own first item. It ends a run at a type change or the next item's own explicit `orderedList` prop.
  - **Migration**: <a name='id/BlockNode:00E93M8XQ8004' class='aperas-anchor aperas-id'></a> A one-off migration script relocated props off the 48 legacy anchors and fixpoint-spliced all 59 live `list` nodes into their parents. The spliced nodes are tombstoned and kept, per the never-splice-out-of-children convention.
  - **Verification**: <a name='id/BlockNode:00E93M8XQ8005' class='aperas-anchor aperas-id'></a> A full before/after projection diff across all 28 tracked artifacts was byte-identical, except one pre-existing, unrelated quirk in `issues/packaging.md` (see [Resolved](../issues/list-consumption.md#id/BlockNode:00CE32GRZG007)). The `npm run verify` run includes three new synthetic tests: consumption, zero-separator dissolution and separated-runs dissolution.
