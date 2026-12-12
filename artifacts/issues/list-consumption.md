---
description: No open issues — the list-consumption law is fully implemented and the corpus migration is complete.
---

# List Consumption — Issues <a name='id/BlockNode:00CE32GRZ8001' class='aperas-anchor aperas-id'></a>

## Open Issues <a name='id/BlockNode:00CE32GRZG000' class='aperas-anchor aperas-id'></a>

None.

## Pending Tasks <a name='id/BlockNode:00CE32GRZG006' class='aperas-anchor aperas-id'></a>

None — Task Breakdown is complete, see [History](../history/list-consumption.md#id/BlockNode:00CE32GW3G002).

## Resolved <a name='id/BlockNode:00CE32GRZG007' class='aperas-anchor aperas-id'></a>

- **Consumption and self-dissolution**: <a name='id/BlockNode:00CE32GRZG009' class='aperas-anchor aperas-id'></a> Already correctly implemented, as the existing behavior of §2 and §8. The unified law's first two cases were never broken, only unstated as one rule before. See [History](../history/list-consumption.md#id/BlockNode:00CE32GW3G002).
- **Orphaned lists**: <a name='id/BlockNode:00CE5B6A58001' class='aperas-anchor aperas-id'></a> They dissolve, and `orderedList`/`startIndex` are normalized onto the run's own first item.
  
  - **Parser**: <a name='id/BlockNode:00E80GXFYG002' class='aperas-anchor aperas-id'></a> `astParser.ts`'s orphan branch now splices items flat into the true parent instead of wrapping a `list`-typed node. All three adoption branches set props uniformly via one `setProp(items[0], ...)` call.
  - **Projection**: <a name='id/BlockNode:00E80GXFYG003' class='aperas-anchor aperas-id'></a> `project.ts`'s `renderChildren` reads props from each run's own first item. It ends a run at a type change or at the next item's own explicit `orderedList`.
  - **Verification**: <a name='id/BlockNode:00E80GXFYG004' class='aperas-anchor aperas-id'></a> Two synthetic cases checked it: a separator between two runs, and two runs directly adjacent with none. The full real corpus checked it too: 48 legacy anchors were relocated, and 59 live `list` nodes were fixpoint-spliced and tombstoned; see [History](../history/list-consumption.md#id/BlockNode:00CE32GW3G002).
- **Nested list on insert**: <a name='id/BlockNode:00CE5D1A10004' class='aperas-anchor aperas-id'></a> `aperas insert <list-id>` piping a bare `- item` line created a list inside a list. It was confirmed moot after the migration: on the migrated corpus, a live test inserting a bare bullet after an existing listItem creates a plain sibling `listItem` with no wrapper. No live `list`-typed node is left anywhere in the corpus to target this way.
- **Unmarked insert**: <a name='id/BlockNode:00CE5D1A10005' class='aperas-anchor aperas-id'></a> `aperas insert <list-id>` piping plain text with no leading `- ` marker created a wrongly typed `paragraph`. This half was never about whether list nodes exist: text with no bullet marker still parses as a `paragraph`, migration or not, as a live test showed. It is no list-consumption bug, since the parser does what the input told it to do.
  
  - **Caution**: <a name='id/BlockNode:00E80GXMN8000' class='aperas-anchor aperas-id'></a> It belongs in the `aperas` skill's own insert guidance, and this design cannot fix it.
- **Assertions of `verify.ts`**: <a name='id/BlockNode:00CE5D1A10006' class='aperas-anchor aperas-id'></a> They hard-asserted the old anchor-owns-it convention, and they were rewritten. "Testing consumption", "Testing dissolution when orphaned, zero-separator variant" and "Testing dissolution when orphaned, separated variant" replace the old "heading consume + list adoption" and "adjacent lists" checks. They assert props on each run's own first item and dissolution into flat children.
- **Adjacent orphan runs**: <a name='id/BlockNode:00CE5D1A10007' class='aperas-anchor aperas-id'></a> The rule that a run ends at an item's own explicit props (see Design) is implemented in `project.ts`. `verify.ts`'s zero-separator test covers it.

- **Fresh run-leader on insert**: <a name='id/BlockNode:00CE32GRZG002' class='aperas-anchor aperas-id'></a> `aperas insert` piping a single new bullet always parsed it as its own orphaned one-item list. The new item so got its own explicit `orderedList`/`startIndex` from the normalization rule (see Design), which marked it a run-leader even after an ordinary continuation of the same list with the identical value. The render-time boundary rule then treated it as a *second* run and rendered a spurious blank line before it.
  
  - **Severity**: <a name='id/BlockNode:00E80GXVH0002' class='aperas-anchor aperas-id'></a> It was no data corruption, since bullet type and numbering both stayed correct. It was a real regression against the old anchor-owns-it model, where a freshly inserted item carried no prop of its own and silently joined whatever run it landed in.
  - **Resolution**: <a name='id/BlockNode:00E80GXVH0003' class='aperas-anchor aperas-id'></a> `kgInsert.ts` now clears a freshly parsed lone `listItem`'s own `orderedList`/`startIndex` when the sibling it lands next to is a plain `listItem` with no props of its own.
  - **Discussion**: <a name='id/BlockNode:00E80GXVH0004' class='aperas-anchor aperas-id'></a> [the full mechanism and its deliberate scope limit](../discussion/list-consumption.md#id/BlockNode:00CE5EHVXR008).
