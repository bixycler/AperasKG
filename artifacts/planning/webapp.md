---
description: The phased webapp build: deep read with a single shallow text edit in Phase 1, deep write deliberately deferred to Phase 2+.
---

# Webapp — Planning <a name='id/BlockNode:00CJ6V6CH0001' class='aperas-anchor aperas-id'></a>

The phased webapp build: deep read with a single shallow text edit in Phase 1, deep write deliberately deferred to Phase 2+.

## Implementation Plan <a name='id/BlockNode:00CJ6V6CH0002' class='aperas-anchor aperas-id'></a>

- **Phase 1**: <a name='id/BlockNode:00CJ6V6CH0003' class='aperas-anchor aperas-id'></a> Deep read, shallow write. It is the whole read surface plus a single in-place text edit of the current node, which is the phase the settled design describes.
  
  - **Write boundary**: <a name='id/BlockNode:00E93ES1GG001' class='aperas-anchor aperas-id'></a> It is principled rather than a scope cut. One node's own text is the only change that needs no reconciliation and no structural judgment.
- **Phase 2+**: <a name='id/BlockNode:00CJ6V6CH0004' class='aperas-anchor aperas-id'></a> Deep write, composing an intent and handing it to the Agent. It is unexamined, and deliberately not foreclosed by anything in Phase 1.
- **The ordering**: <a name='id/BlockNode:00CJ6V6CH0005' class='aperas-anchor aperas-id'></a> It has a rationale, and one revision.
  
  - **Core extraction first**: <a name='id/BlockNode:00E93EV748001' class='aperas-anchor aperas-id'></a> Both the CLI and the UI consume it. Doing it while the CLI is still the only caller keeps the byte-identical text output as a free regression test.
  - **The auth token next**: <a name='id/BlockNode:00E93EV748002' class='aperas-anchor aperas-id'></a> It is independent of the listener and is the one piece whose lifecycle should be proven before anything depends on it.
  - **Listener, tick channel and UI**: <a name='id/BlockNode:00E93EV748003' class='aperas-anchor aperas-id'></a> They follow in that order, each with a working consumer by the time it lands.
  - **Revision, Slice 4 deferred**: <a name='id/BlockNode:00E93EV748004' class='aperas-anchor aperas-id'></a> The tick channel (Slice 4) is deferred past the listener rather than following it immediately. It is the first long-lived connection this service would ever hold, since everything else, including the listener, is one request and one response.
  - **Why Slice 4 waits**: <a name='id/BlockNode:00E93EV748005' class='aperas-anchor aperas-id'></a> It carries new lifecycle surface: a stream registry, cleanup on disconnect, and detecting a stale per-run token mid-stream. Its verification loop requires killing the service mid-stream and watching timing-sensitive reconnect behavior. All of that is disproportionate to Slice 4's own value once Slices 2 and 3 already work.
  - **Meanwhile**: <a name='id/BlockNode:00E93EV748006' class='aperas-anchor aperas-id'></a> The existing 1s poll keeps the app fully correct against the listener, just less snappy.
  - **Slice 16 instead**: <a name='id/BlockNode:00E93EV748007' class='aperas-anchor aperas-id'></a> Packaging takes its place immediately after the listener, since a working, packaged, testable end-to-end app is worth more sooner than a push channel layered onto one that does not exist yet.

## Task Breakdown <a name='id/BlockNode:00CJ6V6CH0006' class='aperas-anchor aperas-id'></a>

- [x] **Slice 1 — `buildRenderTree` in core**: <a name='id/BlockNode:00CJ6V6CH0007' class='aperas-anchor aperas-id'></a> promote `discoverCone`'s plan to a returned render tree, redefine `renderTreeWithView` as `toText(buildRenderTree(...))`, and add a `format` discriminator to the `tree` service op.
- [x] **Slice 2 — per-run auth token**: <a name='id/BlockNode:00CJ6V6CH8000' class='aperas-anchor aperas-id'></a> generate at service start, store in the run directory at mode 0600, expose for the dev server.
- [x] **Slice 3 — HTTP listener**: <a name='id/BlockNode:00CJ6V6CH8001' class='aperas-anchor aperas-id'></a> loopback bind, op allowlist, the four auth checks, restrictive CORS preflight.
- [ ] **Slice 4 — tick channel**: <a name='id/BlockNode:00CJ6V6CH8002' class='aperas-anchor aperas-id'></a> streaming NDJSON endpoint, `fetch()` + `ReadableStream` client with reconnect, unconditional refetch on reconnect, hidden-tab pause, and a distinct 401 state.
- [x] **Slice 5 — `FolderDiv` as a Solid component**: <a name='id/BlockNode:00CJ6V6CH8003' class='aperas-anchor aperas-id'></a> three slots onto three render tiers, fold and unfold via the arrow handle.
- [ ] **Slice 6 — links at two sites**: <a name='id/BlockNode:00CJ6V6CH8004' class='aperas-anchor aperas-id'></a> link text as `cite-ref`, endnote list as `cite-note`, click-through both ways, one back-reference per position, hover popover that can promote a link into `unfolds`.
- [x] **Slice 7 — zoom**: <a name='id/BlockNode:00CJ6V6CH8005' class='aperas-anchor aperas-id'></a> ctrl-click to set an apex, breadcrumbs to zoom out.
- [ ] **Slice 8 — shallow write**: <a name='id/BlockNode:00CJ6V6CH8006' class='aperas-anchor aperas-id'></a> host-side `updateText(id, text)` choosing the per-type input form, link-sweep results surfaced.
- [ ] **Slice 9 — the level fields on `TreeView`**: <a name='id/BlockNode:00CMXF4WTR001' class='aperas-anchor aperas-id'></a> Add `unfoldsCollapsed` and `unfoldsNoPreview` as `reference`-kind subsets of `unfolds`.
  
  - **Sweeps**: <a name='id/BlockNode:00E93EWBY8001' class='aperas-anchor aperas-id'></a> Extend `removeDanglingUnfolds` and `pruneStaleUnfolds` to sweep both, and correct the former's doc comment where it claims `unfolds` is the only such field.
  - **Storage only**: <a name='id/BlockNode:00E93EWBY8002' class='aperas-anchor aperas-id'></a> Nothing reads the fields yet, so it lands and flushes safely on its own. Every existing view stays valid with both sets empty, which is the default level.
- [ ] **Slice 10 — level-aware rendering in core**: <a name='id/BlockNode:00CMXF5K98001' class='aperas-anchor aperas-id'></a> Split the double duty `isGenuinelyUnfolded` currently does in `buildNodeItem`, which children to walk and what tier they render at, so that the titles level shows children title-only.
  
  - **The stashed level**: <a name='id/BlockNode:00E93EXHER001' class='aperas-anchor aperas-id'></a> It prunes `cone.neededChildren`, so a stashed node's pinned descendants stop forcing themselves into view.
  - **The cost**: <a name='id/BlockNode:00E93EXHER002' class='aperas-anchor aperas-id'></a> The pruning is the only part that touches cone *discovery* rather than tier assignment. It deliberately breaks the standing guarantee that a pinned node is always reachable, with the intended knock-on that a hidden home lets a `Link` elsewhere win canonical position.
  - **The resolved level**: <a name='id/BlockNode:00E93EXHER003' class='aperas-anchor aperas-id'></a> It is carried onto `RenderNodeItem`, so both renderers can pick a glyph without recomputing it.
- [ ] **Slice 11 — the verbs**: <a name='id/BlockNode:00CMXF6AD8001' class='aperas-anchor aperas-id'></a> Change `fold` and `unfold` in the service protocol ops and the CLI flags together, since the webapp reaches them through the same ops.
  
  - **`fold`**: <a name='id/BlockNode:00E93EYRNG001' class='aperas-anchor aperas-id'></a> It stops cascading by default, gaining `--recursive` for today's behaviour and `--stash` for the collapse that keeps the entry.
  - **`unfold`**: <a name='id/BlockNode:00E93EYRNR000' class='aperas-anchor aperas-id'></a> It gains `--recursive`, `--no-preview` and `--unstash`.
  - **A behaviour change**: <a name='id/BlockNode:00E93EYRNR001' class='aperas-anchor aperas-id'></a> `fold`'s default changes for every existing caller, so `verify.ts`'s fold expectations have to be re-read rather than assumed. This is the one slice that alters behaviour already relied on.
- [ ] **Slice 12 — stem and guide on the console**: <a name='id/BlockNode:00CMXF727R001' class='aperas-anchor aperas-id'></a> Rebuild the line prefix from a per-level stack of ancestor states in both `toText` and `renderTreeLines`, replacing `'│ '.repeat(depth)`, which cannot vary per column.
  
  - **The stems**: <a name='id/BlockNode:00E93EZZ4R001' class='aperas-anchor aperas-id'></a> A solid `│` where an ancestor is pinned with content, and `╎` where it is only a breadcrumb.
  - **A doc comment**: <a name='id/BlockNode:00E93EZZ4R002' class='aperas-anchor aperas-id'></a> `toText`'s "byte-identical to the old output by construction" comment stops being true, and is updated rather than left to quietly go false.
  - **The tests**: <a name='id/BlockNode:00E93EZZ4R003' class='aperas-anchor aperas-id'></a> `verify.ts`'s tree assertions are substring-based, so they do not trip.
- [ ] **Slice 13 — glyph and stem vocabulary in the UI**: <a name='id/BlockNode:00CMXF7RG0001' class='aperas-anchor aperas-id'></a> The glyphs and stems follow the level instead of the current open/closed boolean.
  
  - **Arrows**: <a name='id/BlockNode:00E93F169G001' class='aperas-anchor aperas-id'></a> `▶`/`▷` are rotated 0°/45°/90° off the level.
  - **Leaf and cut-off**: <a name='id/BlockNode:00E93F169G002' class='aperas-anchor aperas-id'></a> `●` marks a pinned leaf. `…` is promoted from a marker beneath the row to the control itself at a depth cut-off, with the arrow disabled there, since nothing about the node can be toggled.
  - **The stem**: <a name='id/BlockNode:00E93F169G003' class='aperas-anchor aperas-id'></a> `hasStem` is keyed on the level instead of on `hasChildren()`, which removes today's inert full-height stems.
  - **The passive guide**: <a name='id/BlockNode:00E93F169G004' class='aperas-anchor aperas-id'></a> It is a `repeating-linear-gradient` rather than `dotted` or `dashed`, both of which read as a merely lighter solid line at 1px.
- [ ] **Slice 14 — gestures**: <a name='id/BlockNode:00CMXF8EYG001' class='aperas-anchor aperas-id'></a> Wire the click/shift/ctrl/alt/alt+shift matrix onto the row, the arrow and the stem alike.
  
  - **A side fix**: <a name='id/BlockNode:00E93F2F38001' class='aperas-anchor aperas-id'></a> It fixes [ctrl-click on the arrow](../issues/webapp.md#id/BlockNode:00CMWN0XDG001) as a side effect rather than as a separate errand, since that bug is exactly the uniformity this slice has to establish.
  - **The `Gutter`**: <a name='id/BlockNode:00E93F2F38002' class='aperas-anchor aperas-id'></a> Its `e.stopPropagation()` has to start letting a modified click through instead of swallowing it.
- [ ] **Slice 15 — width-derived depth**: <a name='id/BlockNode:00CMXF94Z8001' class='aperas-anchor aperas-id'></a> Compute `maxDepth` as `floor((width − buffer) / gutter)` in the webapp, thread it through `/api/tree`, and refetch debounced on resize.
  
  - **Independent**: <a name='id/BlockNode:00E93F3P88001' class='aperas-anchor aperas-id'></a> It is independent of the rest and safe to land last. Until it does, the cut-off state simply never occurs in the UI, exactly as today.
- [x] **Slice 16 — packaging**: <a name='id/BlockNode:00CNS7EXQ8000' class='aperas-anchor aperas-id'></a> Turn Slices 2 and 3 into one self-contained, distributable artifact, rather than something only reachable from a source checkout.
  
  - **Static assets**: <a name='id/BlockNode:00E93F4XSG001' class='aperas-anchor aperas-id'></a> The same listener serves the webapp's built `dist/`, with the current auth token injected into `index.html` server-side so the page's own same-origin JS can read it.
  - **`apiFetch()`**: <a name='id/BlockNode:00E93F4XSR000' class='aperas-anchor aperas-id'></a> A shared helper attaches `X-Aperas-Token` on every call once the token is present.
  - **`aperas serve`**: <a name='id/BlockNode:00E93F4XSR001' class='aperas-anchor aperas-id'></a> A new subcommand resolves the graph from cwd and ensures a service is running for it.
  - **The build**: <a name='id/BlockNode:00E93F4XSR002' class='aperas-anchor aperas-id'></a> A `build.mjs` step also builds the webapp and bundles its static output alongside the CLI binary.

## Verification Plan <a name='id/BlockNode:00CJ6V6CH8007' class='aperas-anchor aperas-id'></a>

- **Slice 1**: <a name='id/BlockNode:00CJ6V6CH8008' class='aperas-anchor aperas-id'></a> Verified by the existing suite. The text render must stay byte-identical across the extraction. Any diff is a regression, and no new assertion is needed to catch it.
- **Slice 2**: <a name='id/BlockNode:00CJ6V6CH8009' class='aperas-anchor aperas-id'></a> Verified by file mode and lifetime. The token file exists at 0600, its value changes across a service restart, and the old value stops being accepted.
- **Slice 3**: <a name='id/BlockNode:00CJ6V6CH800A' class='aperas-anchor aperas-id'></a> Verified adversarially, not just positively.
  
  - **Rejected requests**: <a name='id/BlockNode:00E93F75H8001' class='aperas-anchor aperas-id'></a> A request with no token, with a wrong token, with a foreign `Origin`, and with a non-loopback `Host` must each be rejected.
  - **The preflight**: <a name='id/BlockNode:00E93F75H8002' class='aperas-anchor aperas-id'></a> A cross-origin `fetch` from a scratch page must fail at the preflight rather than reaching a handler.
  - **The allowlist**: <a name='id/BlockNode:00E93F75H8003' class='aperas-anchor aperas-id'></a> An op outside the allowlist must be refused even with a valid token.
- **Slice 4**: <a name='id/BlockNode:00CJ6V6CH800B' class='aperas-anchor aperas-id'></a> Verified by killing the service mid-stream. The client must reconnect and refetch unconditionally. Once the token from the previous run is rejected, it must surface the 401 state rather than retrying silently.
- **Slices 5 to 7**: <a name='id/BlockNode:00CJ6V6CH800C' class='aperas-anchor aperas-id'></a> Verified against `aperas tree --view`. The same view rendered by the UI and by the CLI must agree on tier, canonical-position verdict and hidden counts for every node, since both now read the same render tree.
- **Slice 8**: <a name='id/BlockNode:00CJ6V6CH800D' class='aperas-anchor aperas-id'></a> Verified by round-tripping an edit. Text typed in the UI, stored, projected and re-parsed must come back byte-identical. A write whose links fail to persist must be visible in the UI rather than swallowed.
- **Slice 16**: <a name='id/BlockNode:00CNS7K630001' class='aperas-anchor aperas-id'></a> Verified end-to-end against a second graph. The packaged binary, run from a throwaway graph's own directory with the AperasKG-bound service stopped first, must show that graph's own name in the UI. It must support fold, unfold, zoom and edit against it, exactly as it does against AperasKG from source.
  
  - **Sequential**: <a name='id/BlockNode:00E93FA9G0001' class='aperas-anchor aperas-id'></a> The service is a single machine-wide singleton (`serviceLock.ts`), so this is sequential, not concurrent.
  - **Adversarial checks**: <a name='id/BlockNode:00E93FA9G0002' class='aperas-anchor aperas-id'></a> Slice 3's own checks (no token, wrong token, foreign `Origin`, non-loopback `Host`, an op outside the allowlist) are re-run against the packaged listener specifically, not assumed to still hold from testing the source checkout.
