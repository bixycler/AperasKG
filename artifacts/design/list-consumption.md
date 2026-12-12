---
description: The one law governing a markdown list at parse time: it either nests into whatever precedes it or dissolves flat into that node's own children — never survives as a bare list node.
---

# List Consumption — Design <a name='id/BlockNode:00CE32GQM8001' class='aperas-anchor aperas-id'></a>

A markdown list never survives the parse as a node of its own: it nests into the text before it or dissolves into its parent's children.

## Context <a name='id/BlockNode:00CE32GQM8002' class='aperas-anchor aperas-id'></a>

The documents of the law's other concerns.

- **Discussion**: <a name='id/BlockNode:00CE32GQM8004' class='aperas-anchor aperas-id'></a> [The unified law, and how it was found](../discussion/list-consumption.md#id/BlockNode:00CE32GXH000A) — the consumption/dissolution distinction and the corpus survey behind it.
- **Issues**: <a name='id/BlockNode:00CE32GQM8005' class='aperas-anchor aperas-id'></a> [Open Issues](../issues/list-consumption.md#id/BlockNode:00CE32GRZG000) — where today's code stops short of the settled law.
- **Planning**: <a name='id/BlockNode:00CE32GQM8006' class='aperas-anchor aperas-id'></a> [Task Breakdown](../planning/list-consumption.md#id/BlockNode:00CE32GTR8003) — the fix.
- **History**: <a name='id/BlockNode:00CE32GQM8007' class='aperas-anchor aperas-id'></a> [Current Status](../history/list-consumption.md#id/BlockNode:00CE32GW3G002) — what's implemented today versus what's new.

## Architecture <a name='id/BlockNode:00CE32GQM8008' class='aperas-anchor aperas-id'></a>

A `list` block met while parsing markdown into the graph never survives as its own node when something can absorb it. To absorb is one law with two outcomes, which depend on what the nearest preceding text turns out to be:

1. **Consumption**: <a name='id/BlockNode:00CE32GQM8009' class='aperas-anchor aperas-id'></a> The list is immediately preceded, among its raw siblings, by a paragraph, listItem or heading that is emitted as a real node of its own. The list's items become that node's own `children`, nested one level inside it.
   
   - **Reading**: <a name='id/BlockNode:00E896EWXG002' class='aperas-anchor aperas-id'></a> This matches ordinary reading. A list right after "Given ...:" belongs to that sentence, not to whatever paragraph came before it.
2. **Dissolution via merged self**: <a name='id/BlockNode:00CE32GQM800A' class='aperas-anchor aperas-id'></a> The immediately preceding paragraph is the enclosing heading's or listItem's own *leading* paragraph, already consumed into the container's own `.text`. No separate node is left for the list to nest into, so its items become the container's *own* children directly, flat and not nested one level deeper.
   
   - **Leading paragraph**: <a name='id/BlockNode:00E896EY38002' class='aperas-anchor aperas-id'></a> A separate, older rule makes the first paragraph child of a heading or listItem its text, not a child node.
   - **Same law**: <a name='id/BlockNode:00E896EY38003' class='aperas-anchor aperas-id'></a> It is the law of consumption above. It resolves to the container's own identity only because that is what the nearest preceding text turned out to be.
3. **Dissolution when orphaned**: <a name='id/BlockNode:00CE32GQMG000' class='aperas-anchor aperas-id'></a> Nothing precedes the list at all, neither a separate node nor a mergeable leading paragraph. The list still dissolves, and its items become flat children of the true structural parent, at the position the list itself held among its siblings.
   
   - **Cases**: <a name='id/BlockNode:00E896EZ98002' class='aperas-anchor aperas-id'></a> A code block or blockquote sits directly above the list, or the list is the first content with nothing before it.
   - **No bare list**: <a name='id/BlockNode:00E896EZ98003' class='aperas-anchor aperas-id'></a> No case under this law makes a bare, unaddressable `list` node the correct outcome. None is left live in the corpus, since the law is fully implemented and migrated ([History](../history/list-consumption.md#id/BlockNode:00CE32GW3G002)).

`orderedList` and `startIndex` always live on the run's own first item, uniformly across all three cases above. They are never on the anchor, the merged container or a synthetic wrapper.

- **Several runs**: <a name='id/BlockNode:00E896F0FG002' class='aperas-anchor aperas-id'></a> This is a deliberate normalization, not a place chosen as convenient. A structural parent can host more than one run, such as two authored lists separated by an intervening code block. Only a per-run location can describe two different runs at once, and a shared slot on the anchor or container cannot, whichever of the three cases produced that anchor.
- **One decision**: <a name='id/BlockNode:00E896F0FG003' class='aperas-anchor aperas-id'></a> It also collapses the three decisions on where the props go, one per case above, into one. Whatever run of adjacent listItems this is, its own first member owns its metadata.

**Adjacent lists**: <a name='id/BlockNode:00CE47F32G001' class='aperas-anchor aperas-id'></a> A run of adjacent `listItem`s does not always mean one list. Two lists can sit directly adjacent in the source with nothing between them. Once both dissolve as orphans, their items land back to back under the same parent, all typed `listItem` with no structural marker between them.

- **Common shape**: <a name='id/BlockNode:00E896F580002' class='aperas-anchor aperas-id'></a> A bullet list immediately followed by an ordered list, with no blank line, is a real and common markdown shape, not a contrived edge case.
- **End of a run**: <a name='id/BlockNode:00E896F580003' class='aperas-anchor aperas-id'></a> A run therefore ends where the type changes, and also wherever the *next* item carries its own explicit `orderedList`/`startIndex`. Every dissolved run's first item already carries that run-leader signal, adjacent or not.
- **Orphans only**: <a name='id/BlockNode:00E896F580004' class='aperas-anchor aperas-id'></a> The case is specific to dissolution when orphaned. Consumption and self-dissolution can never produce two runs under one parent, since only one thing can ever adopt into, or merge into, one given anchor.

Nested lists (`listItem -> listItem`, an item whose own content is only a sub-list) are unaffected by any of this. They were already, and still are, an ordinary containment edge.

## Projection <a name='id/BlockNode:00CE32GQMG003' class='aperas-anchor aperas-id'></a>

A contiguous run of sibling `listItem`s renders as one markdown list, regrouped from adjacency the way CommonMark itself recovers list structure from flat text, and never from an explicit container.

- **Run boundaries**: <a name='id/BlockNode:00E896F2V8002' class='aperas-anchor aperas-id'></a> Regrouping keys on two things, the type boundary where the `listItem`s stop and, within a span of one type, any next item that carries its own explicit `orderedList`/`startIndex`. Such an item marks the start of a new run, although the type has not changed. Two lists dissolved as orphans and landing back to back need it to stay distinguishable, as the Architecture says.
- **Props of a run**: <a name='id/BlockNode:00E896F2V8003' class='aperas-anchor aperas-id'></a> The props of each run always come from that run's own first item, uniformly, and never from whichever anchor happens to sit above it. Today's code still reads them from the enclosing node instead, and only ever finds one run per node, as the Issues and the Planning say.
- **Same markdown**: <a name='id/BlockNode:00E896F2V8004' class='aperas-anchor aperas-id'></a> Projected markdown is identical whether a run is owned by consumption or by dissolution. The distinction is invisible on disk, and only matters for how the graph itself is addressed, folded and traversed.

## Relationship to prior design <a name='id/BlockNode:00CE32GQMG004' class='aperas-anchor aperas-id'></a>

This design states as one explicit rule what `astParser.ts` already implements as two separate mechanisms, and extends it with the case of dissolution when orphaned, which those mechanisms leave unresolved.

- **The two mechanisms**: <a name='id/BlockNode:00E896F40G002' class='aperas-anchor aperas-id'></a> They are §2's rule that consumes the leading paragraph and §8's list-adoption rule of `Aperas-apeironngn-design.md`. Both were first specified in `Aperas-markdown-fractal-mapping-design.md`, archived under `tdb-era/` and not yet migrated.
- **Reconciliation**: <a name='id/BlockNode:00E896F40G003' class='aperas-anchor aperas-id'></a> This document is to be reconciled with that archived one's own §2 and §8 when it is migrated.
