---
description: The now-complete parser-and-serializer change that landed the list-consumption law and migrated the whole corpus in one gated pass.
---

# List Consumption — Planning <a name='id/BlockNode:00CE32GTR8001' class='aperas-anchor aperas-id'></a>

The now-complete parser-and-serializer change that landed the list-consumption law and migrated the whole corpus in one gated pass.

## Implementation Plan <a name='id/BlockNode:00CE32GTR8002' class='aperas-anchor aperas-id'></a>

The parser change (orphan-dissolution) and the serializer change (props-on-run-leader) land together, not one after the other.

- **Why together**: <a name='id/BlockNode:00E93CSN3G001' class='aperas-anchor aperas-id'></a> Shipping either alone leaves the other case silently wrong. An orphan-dissolved run has no node-level props to read, or a node-level prop read cannot tell two dissolved runs apart.
- **Migration**: <a name='id/BlockNode:00E93CSN3G002' class='aperas-anchor aperas-id'></a> The corpus migration follows once both are verified against a synthetic multi-run case. It then runs against the real corpus with a full before/after diff as the gate.

## Task Breakdown <a name='id/BlockNode:00CE32GTR8003' class='aperas-anchor aperas-id'></a>

All done.

- [x] **Parser**: <a name='id/BlockNode:00CGMVCXYG000' class='aperas-anchor aperas-id'></a> `astParser.ts` normalizes props onto the run's own first item and splices orphaned lists flat.
- [x] **Serializer**: <a name='id/BlockNode:00CGMVCXYG001' class='aperas-anchor aperas-id'></a> `project.ts` reads props per run leader and detects boundaries by type or by the item's own explicit props.
- [x] **Synthetic cases**: <a name='id/BlockNode:00CGMVCXYG002' class='aperas-anchor aperas-id'></a> Both synthetic multi-run cases, separated and zero-separator, are covered in `verify.ts`.
- [x] **Real corpus**: <a name='id/BlockNode:00CGMVCXYG003' class='aperas-anchor aperas-id'></a> The 48 legacy anchors and 59 live `list` nodes are migrated and verified byte-identical, except one approved, understood exception (see [Issues](../issues/list-consumption.md#id/BlockNode:00CE32GRZG007)).
- [x] **Old tests**: <a name='id/BlockNode:00CGMVCXYG004' class='aperas-anchor aperas-id'></a> `verify.ts`'s old hard-asserted tests are rewritten.
- [x] **Insert gotchas**: <a name='id/BlockNode:00CGMVCXYG005' class='aperas-anchor aperas-id'></a> The two `insert`-into-a-list-target gotchas are reassessed. One is moot, since no live `list` node is left to mistakenly target. The other is reclassified as a general, unrelated parser-input caveat, not a list-consumption bug.
- [x] **Regression after the migration**: <a name='id/BlockNode:00CGMVCXYG006' class='aperas-anchor aperas-id'></a> A separate regression found afterward, `aperas insert` always minting a fresh run-leader prop on a lone piped bullet, is now also fixed (see [Issues](../issues/list-consumption.md#id/BlockNode:00CE32GRZG002)).

## Verification Plan <a name='id/BlockNode:00CE32GTR800A' class='aperas-anchor aperas-id'></a>

Done: every tracked artifact was projected before and after the migration and diffed, and 27 of 28 came out byte-identical.

- **The exception**: <a name='id/BlockNode:00E93CYZY8001' class='aperas-anchor aperas-id'></a> The 28th, `issues/packaging.md`, was a pre-diagnosed, user-approved exception. A chain of fully-tombstoned nested `list` wrappers had an old rendering quirk that manufactured spurious blank lines, and the migration correctly renders the now-fully-dead chain as truly empty.
- **The suite**: <a name='id/BlockNode:00E93CYZY8002' class='aperas-anchor aperas-id'></a> `npm run verify` passes clean against the migrated corpus, including the two synthetic multi-run cases.
