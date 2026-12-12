---
description: The webapp as a third thin wrapper over `@aperas/core`, alongside [`cli`](aperas://id/BlockNode:00CF2AEMER007) — deep read now, an explicit op allowlist, and a client-side poll standing in for the tick channel.
---

# Webapp — Design <a name='id/BlockNode:00CJ6TGSX8001' class='aperas-anchor aperas-id'></a>

The webapp is a third thin wrapper over `@aperas/core` that renders core's tree in the browser and reaches the graph only through the service.

## Context <a name='id/BlockNode:00CJ6TGSY8000' class='aperas-anchor aperas-id'></a>

The documents of the webapp's other concerns, and the two design documents whose semantics it renders.

- **Discussion**: <a name='id/BlockNode:00CJ6TGSY8001' class='aperas-anchor aperas-id'></a> [scope, transport, rendering and auth, with the rejected alternatives behind each](../discussion/webapp.md#id/BlockNode:00CJ2TCV40001).
- **Issues**: <a name='id/BlockNode:00CJ6TGSYG000' class='aperas-anchor aperas-id'></a> [what is still open and what is still to build](../issues/webapp.md#id/BlockNode:00CJ6V6370001).
- **Planning**: <a name='id/BlockNode:00CJ6TGSYG001' class='aperas-anchor aperas-id'></a> [the phased implementation plan and its verification](../planning/webapp.md#id/BlockNode:00CJ6V6CH0001).
- **History**: <a name='id/BlockNode:00CJ6TGSYG002' class='aperas-anchor aperas-id'></a> [current status and milestones](../history/webapp.md#id/BlockNode:00CJ6V6N9R001).
- **TreeView**: <a name='id/BlockNode:00CJ6TGSYG003' class='aperas-anchor aperas-id'></a> [Rendering](treeview.md#id/BlockNode:00CE1GW4Y800G) and [Viewcone Zoom](treeview.md#id/BlockNode:00CE1GW4YG008) are the semantics this UI renders. It re-derives none of them.
- **Linking**: <a name='id/BlockNode:00CJ6TGSYG004' class='aperas-anchor aperas-id'></a> [`name` vs `id`](linking.md#id/BlockNode:00CDC0D590010) reserves the `id` attribute for this concern's own HTML element management.

## Architecture <a name='id/BlockNode:00CJ6TGSYG005' class='aperas-anchor aperas-id'></a>

The webapp renders core's structured tree and reaches the store only through an authenticated HTTP listener in the service, refreshed by a tick that a client-side poll stands in for.

- **Third thin wrapper**: <a name='id/BlockNode:00CJ6TGSYG006' class='aperas-anchor aperas-id'></a> The webapp sits over `@aperas/core` as the UI-projection tier, alongside `cli`. It was anticipated by name in [cli's settled scope](../discussion/cli.md#id/BlockNode:00CF2AEMER007). It owns presentation and interaction, not graph semantics: every rule it renders (fold tiers, canonical position, zoom) is computed in core and consumed here.
- **Sole writer**: <a name='id/BlockNode:00CJ6TGSYG007' class='aperas-anchor aperas-id'></a> The webapp never opens the store and leaves every write to the ApeironNgn service. It reaches the graph only through the service, which keeps single-writer discipline, the lock file, the code-fingerprint check and conflict reporting exactly as they are for CLI callers.
- **Transport**: <a name='id/BlockNode:00CJ6TGSYG008' class='aperas-anchor aperas-id'></a> The webapp reaches the service through an HTTP listener inside it, not a separate bridge process and not a Node-hosted shell. Live notification can only honestly originate in the service, because it is the sole writer and the only thing that knows when the store changed. The unix socket is untouched and remains the CLI's path, and the listener is an addition beside it.
- **Op allowlist**: <a name='id/BlockNode:00CJ6TGSYG009' class='aperas-anchor aperas-id'></a> The listener exposes only an explicit list of ops, and it is not a proxy onto the service protocol. The list holds deep read and a single-node text update. This bounds the blast radius of any auth failure, and it is the part that cannot be retrofitted cheaply.
- **Auth**: <a name='id/BlockNode:00CJ6TGSYG00A' class='aperas-anchor aperas-id'></a> Five controls protect the listener.
  
  - **Custom header**: <a name='id/BlockNode:00E806MSP8000' class='aperas-anchor aperas-id'></a> Every request carries the `X-Aperas-Token` header. It forces a CORS preflight, and so it prevents a cross-origin request from being sent at all, independent of the token's value.
  - **Loopback bind**: <a name='id/BlockNode:00E806MSP8001' class='aperas-anchor aperas-id'></a> The listener binds to `127.0.0.1`.
  - **Per-run token**: <a name='id/BlockNode:00E806MSP8002' class='aperas-anchor aperas-id'></a> Each run of the service draws a fresh `randomBytes(32)` and stores it at mode 0600 in the existing run directory beside the lock and socket. It is compared with `timingSafeEqual`.
  - **Host check**: <a name='id/BlockNode:00E806MSP8003' class='aperas-anchor aperas-id'></a> The `Host` header must name the loopback address, which is the specific anti-DNS-rebinding control.
  - **Origin allowlist**: <a name='id/BlockNode:00E806MSP8004' class='aperas-anchor aperas-id'></a> Only listed `Origin` values pass, for defence in depth, and the header is never reflected back.
- **Change notification**: <a name='id/BlockNode:00CJ6TGSYG00B' class='aperas-anchor aperas-id'></a> The service pushes only a bare tick, *the store changed*, and the UI refetches its current apex. The tick is idempotent and stateless, so no delta format exists and none is needed.
- **Client-side poll**: <a name='id/BlockNode:00CJDHHVA8000' class='aperas-anchor aperas-id'></a> Until the tick channel ships, the UI refetches on a timer in its place.
  
  - **Refetch**: <a name='id/BlockNode:00E806QGQR002' class='aperas-anchor aperas-id'></a> The dev tab bumps its own refetch every 1s, regardless of whether anything actually changed. It goes through the same refetch path an in-page fold or edit action already uses. An external `aperas fold`, `unfold` or other CLI write is so picked up without a manual reload.
  - **Toggle**: <a name='id/BlockNode:00E806QGQR003' class='aperas-anchor aperas-id'></a> A `sync` checkbox in the header turns the poll on and off. A poll racing a session that is deliberately mid-edit via the CLI is more noise than help.
  - **Not the design**: <a name='id/BlockNode:00E806QGQR004' class='aperas-anchor aperas-id'></a> The poll deliberately departs from the design above. It is a poll, not a push, and it lives entirely client-side rather than in the service.
- **Tick stream**: <a name='id/BlockNode:00CJ6TGSYG00C' class='aperas-anchor aperas-id'></a> The ticks travel as NDJSON over a streaming `fetch()` response, read with `ReadableStream` rather than `EventSource`. `EventSource` cannot set a request header, so it cannot carry the token without falling back to a cookie or a URL ticket. NDJSON is already the service's framing on the unix socket, so no second wire format is introduced.
- **Structured render**: <a name='id/BlockNode:00CJ6TGSYG00D' class='aperas-anchor aperas-id'></a> `buildRenderTree` in core renders the tree as data, and the CLI's text output becomes a projection of it.
  
  - **Two passes**: <a name='id/BlockNode:00E806PFA8002' class='aperas-anchor aperas-id'></a> `renderTreeWithView` already runs two passes. `discoverCone` builds the render plan, and only then does `emitNode`/`emitLinkLine` flatten it to strings. Pass 1 is what a UI wants, and pass 2 is the only part that assumes text.
  - **Guarantee**: <a name='id/BlockNode:00E806PFA8003' class='aperas-anchor aperas-id'></a> The plan is extracted as a tree of render items, and the text render is redefined as `toText(buildRenderTree(...))`. The existing verification suite so stays the guarantee that nothing changed, since the text output must stay byte-identical.
- **Single `updateText`**: <a name='id/BlockNode:00CJ6TGSYG00E' class='aperas-anchor aperas-id'></a> The host hides the write path's rules per node type behind `updateText(id, text)`. An existing list item takes bare text with no bullet marker, and a heading needs `--text-only`. The UI so encodes none of it.
- **Child-display level**: <a name='id/BlockNode:00CMX5GNB0001' class='aperas-anchor aperas-id'></a> `TreeView` carries how much of a pinned node's children shows as two orthogonal subset fields.
  
  - **Fields**: <a name='id/BlockNode:00E806RQDG002' class='aperas-anchor aperas-id'></a> `unfolds` keeps membership alone, so every existing sweep over it is untouched. `unfoldsCollapsed` and `unfoldsNoPreview` are subsets of it. The default level (previews) is the absence of both, and it costs no storage.
  - **Orthogonal**: <a name='id/BlockNode:00E806RQDG003' class='aperas-anchor aperas-id'></a> Two reasons favour two independent fields over one ordered scalar. No mutual-exclusion invariant has to be enforced in code, and stashing remembers the level to return to.
  - **Sweeps**: <a name='id/BlockNode:00E806RQDG004' class='aperas-anchor aperas-id'></a> Both new fields have to join `removeDanglingUnfolds` and `pruneStaleUnfolds`.
  - **Discussion**: <a name='id/BlockNode:00E80FZZS0001' class='aperas-anchor aperas-id'></a> [the four sub-states, and why not a reified entry](../discussion/webapp.md#id/BlockNode:00CMWMRX88001).

## Topology <a name='id/BlockNode:00CJ6TGSYR000' class='aperas-anchor aperas-id'></a>

How the tree renders: the slots and glyphs of a row, its fold state and gestures, the colors, the two sites of a link and the backlink count of a node.

- **Three slots**: <a name='id/BlockNode:00CJ6TGSYR001' class='aperas-anchor aperas-id'></a> `FolderDiv` already lays a row out as the three render tiers. That is why the port is a port and not a rewrite.

- **Kind glyph**: <a name='id/BlockNode:00CJDHWT9G001' class='aperas-anchor aperas-id'></a> A node shows its kind as a small symbol, not a bracketed type name. It is a silent per-kind opt-in, not a universal re-skin.
  
  - **Mapped kinds**: <a name='id/BlockNode:00E806QKGR002' class='aperas-anchor aperas-id'></a> `📂`, `📄`, `§`, `¶` and `🔗` mark `FolderNode`, `ArtifactNode`, heading, paragraph and link. These are the handful of kinds a reader actually orients by.
  - **Other kinds**: <a name='id/BlockNode:00E806QKGR003' class='aperas-anchor aperas-id'></a> Anything else (`listItem`, `code`, `table`, ...) gets no tag at all, rather than falling back to the old `[type]` text. Unmapped kinds stay exactly as bare as a plain list item always read.

- **Arrow and stem**: <a name='id/BlockNode:00CJDHYES8001' class='aperas-anchor aperas-id'></a> Both form one control, not two. Hovering or clicking either the fold arrow or the guide line below it is the same action.
  
  - **Origin**: <a name='id/BlockNode:00E806QP3R002' class='aperas-anchor aperas-id'></a> The control is ported from the original vanilla `FolderDiv.js` sketch, whose single `<label>` wraps both (`UniinfoNotes/assets/HTML/FolderDiv.js`, outside this repo).
  - **Stem position**: <a name='id/BlockNode:00E806QP3R003' class='aperas-anchor aperas-id'></a> Sharing the arrow's fixed-width column places the stem, rather than a separately guessed margin. The earlier `.fd-children` border-left had no actual relationship to the arrow's position, which is what made it misaligned.
  - **Hover**: <a name='id/BlockNode:00E806QP3R004' class='aperas-anchor aperas-id'></a> The arrow and the line recolor together under the pointer. It never washes the row with a background highlight, which read as an unrelated hover box rather than part of the control.

- **Body brightness**: <a name='id/BlockNode:00CJE11FRR000' class='aperas-anchor aperas-id'></a> Full by default, never dimmed.
  
  - **Former dimming**: <a name='id/BlockNode:00E806QSKG000' class='aperas-anchor aperas-id'></a> `.fd-abstract` and the link-preview popover's own abstract used to sit at reduced opacity or a muted color (`0.75`, `var(--fg-muted)`). Nothing in their actual state was the reason.
  - **Reserved dimming**: <a name='id/BlockNode:00E806QSKG001' class='aperas-anchor aperas-id'></a> Only genuinely secondary things are dimmed: a tombstoned tag, a truncation ellipsis, the poll status line. A node's own stored text is not one of them.
  - **Link titles**: <a name='id/BlockNode:00E806QSKG002' class='aperas-anchor aperas-id'></a> They are the one exception, in the other direction. Each is highlighted in the same blue as an inline wikilink, precisely because it is the clickable part. The link's abstract stays at the same full brightness and does not share the highlight.

- **Palette**: <a name='id/BlockNode:00CMNJY31G001' class='aperas-anchor aperas-id'></a> Explicit and dual: screen dark, print light.
  
  - **Custom properties**: <a name='id/BlockNode:00E806R66G002' class='aperas-anchor aperas-id'></a> Every theme color is declared on `:root` (`index.css`): `--bg`, `--fg`, `--fg-muted`, `--border`, `--surface`, `--surface-hover` and `--accent`. None is left to an inherited `color-scheme` default. It is the same discipline as behind [full-brightness body text](#id/BlockNode:00CJE11FRR000): an implicit color is one half of a pairing that can silently disagree with its other half.
  - **Screen values**: <a name='id/BlockNode:00E806R66G003' class='aperas-anchor aperas-id'></a> On screen, they are `--bg #26292b`, `--surface #313538`, `--fg #9ea4aa`, `--fg-muted #6b7278`, `--border #3a3d40` and `--accent #5aa7ff`. They were sampled directly from the pixels of the Logseq UI this app is read alongside day to day (`UniinfoNotes/logseq/custom.css`), not eyeballed. The first pass matched a numerically close but wrong pixel cluster (Logseq's page-title heading rather than its ordinary body text), and it had to be corrected once compared by role, not just by value.
  - **Accent**: <a name='id/BlockNode:00E806R66G004' class='aperas-anchor aperas-id'></a> Never checked against Logseq this way. Its hue happens to land within ~10° of Logseq's own `--accent` (`#0090ff`) regardless. That is apparently by common convergence on "the obvious blue" rather than by design.
  - **Print**: <a name='id/BlockNode:00E806R66G005' class='aperas-anchor aperas-id'></a> An `@media print` block on the same `:root` re-declares every variable for light-on-white (`--bg #fff`, `--fg #1b1e21`, `--accent #1a63c4`, ...), plus `color-scheme: light` and `print-color-adjust: exact`. Print so never depends on the browser's own "Background graphics" toggle. That option only decides whether an authored background survives, and a page with no light palette of its own had nothing to fall back to once one was stripped.
  - **Literal hex**: <a name='id/BlockNode:00E806R66G006' class='aperas-anchor aperas-id'></a> This only holds where a rule actually reads the variable. A literal hex silently bypasses both the Logseq match and the print fallback. That is how `.fd-link-title`, `.inline-link` and the gutter's hover state each carried their own hardcoded blue until found by inspection.
- **Two sites**: <a name='id/BlockNode:00CJ6TGSYR002' class='aperas-anchor aperas-id'></a> A link renders twice under one identity: as its own text inside the block's prose, and as an endnote in the link list after the children.
  
  - **Marker**: <a name='id/BlockNode:00E806PR00002' class='aperas-anchor aperas-id'></a> This is Wikipedia's `cite-ref`/`cite-note` scheme without the superscript marker. A wikilink already carries the words the reader is looking at, so the link text *is* the marker.
  - **Styling**: <a name='id/BlockNode:00E806PR00003' class='aperas-anchor aperas-id'></a> The link's style shows that an endnote exists below. A link that resolved to a graph node is styled as one, and a dangling link is not.
- **Link row**: <a name='id/BlockNode:00CJE14W0R001' class='aperas-anchor aperas-id'></a> The target's own kind glyph sits next to the link glyph. The title and abstract split like a normal node's.
  
  - **Kind glyph**: <a name='id/BlockNode:00E806QWV8002' class='aperas-anchor aperas-id'></a> `RenderLinkItem.targetDisplayLabel` makes the glyph possible. It was added alongside `targetTitle` and is populated in every mode but `no-target`. It needs no second lookup, by the same reasoning as `RenderNodeItemFound.displayLabel`.
  - **Title and abstract**: <a name='id/BlockNode:00E806QWV8003' class='aperas-anchor aperas-id'></a> The two used to run together as one `"title — abstract"` string inside a single highlighted span. Now only the title carries the link highlight, and the abstract renders beneath it as an ordinary `.fd-abstract` line. A link preview so reads as "a title, then its actual body text", the same way an unfolded node does, rather than one long highlighted run.
- **Canonical position**: <a name='id/BlockNode:00CJ6TGSYR003' class='aperas-anchor aperas-id'></a> Both link sites obey this rule rather than re-deriving it. How a link's target renders is a property of where that target's [structural home](treeview.md#id/BlockNode:00CE1GW4YG006) sits relative to the current render, not a property of the link. It takes one of three states.
  
  - **Home absent**: <a name='id/BlockNode:00E806PTER002' class='aperas-anchor aperas-id'></a> The home is nowhere in the render, and the link renders the target itself ([rule a folded, rule b unfolded](treeview.md#id/BlockNode:00CE1GW4YG004)).
  - **Home present**: <a name='id/BlockNode:00E806PTER003' class='aperas-anchor aperas-id'></a> The home is in the render, even as a title-only breadcrumb. The link then collapses to the `[*see <path>]` pointer plus a jump.
  - **Above the apex**: <a name='id/BlockNode:00E806PTER004' class='aperas-anchor aperas-id'></a> The target sits above the apex, and it renders as `(outside view)` plus a zoom-out.
  - **One verdict**: <a name='id/BlockNode:00E806PTER005' class='aperas-anchor aperas-id'></a> Both sites read one shared verdict, so they cannot disagree with each other or with `aperas tree`.
  - **Cycle safety**: <a name='id/BlockNode:00E806PTER006' class='aperas-anchor aperas-id'></a> This also means link-following needs no visited set.
- **One `Link` per target**: <a name='id/BlockNode:00CJ6TGSYR004' class='aperas-anchor aperas-id'></a> A target cited twice gets a single `Link` with two positions. Resolution groups by distinct target, so identity is the target alone and each occurrence contributes a `position`. The endnote is therefore per `Link`, with one back-reference per position (Wikipedia's `^ a b`), which is already the stored shape.
- **Recorded apex**: <a name='id/BlockNode:00CJ6TGSYR005' class='aperas-anchor aperas-id'></a> Persisted, not merely local. Zooming (a tree click, a backlink zoom, a breadcrumb, or the root button) sets the local apex immediately and persists it alongside as the current view's `root` (`/api/zoom`). That is the same field `aperas zoom` sets from the CLI, as TreeView's [Recorded zoom](treeview.md#id/BlockNode:00CR3WYBM8001) records.
  
  - **Deep links**: <a name='id/BlockNode:00E806PZZ8002' class='aperas-anchor aperas-id'></a> A bare `?view=<name>` with no `path` at all resolves from that recorded root, not the corpus root. An explicit `path=.` still means the corpus root, whatever root a view carries.
- **Backlink count**: <a name='id/BlockNode:00CJEDTR40001' class='aperas-anchor aperas-id'></a> A node's title line shows how many nodes cite it, and a click reveals them.
  
  - **Badge**: <a name='id/BlockNode:00E806R058002' class='aperas-anchor aperas-id'></a> `RenderNodeItemFound.backlinkCount` drives a small badge floating right on the title line, shown only once there is something to show. It is `backlinks(store, id, 'target').length` in `buildNodeItem`, an indexed store match and not a corpus scan. It is `0` while `hidden`, like this item's sibling found-node fields.
  - **Popover**: <a name='id/BlockNode:00E806R058003' class='aperas-anchor aperas-id'></a> Clicking the badge fetches the actual list lazily through the dev bridge's `/api/backlinks`, a thin wrapper over the CLI's own `backlinks` service op. It opens a popover above the line, or below it, clamped into the viewport, when there is no room above. Each entry renders like a folded node's own preview (kind glyph, title, abstract), since that is what a backlink is: another node's title and text, citing this one.
  - **Plain click**: <a name='id/BlockNode:00E806R058004' class='aperas-anchor aperas-id'></a> Clicking an entry unfolds both the citing `Link` and its owning node *without changing the apex*, then scrolls to wherever the owner actually renders. The same canonical-position machinery that [both sites already obey](#id/BlockNode:00CJ6TGSYR003) decides whether that is inline content, a pointer elsewhere in the current render, or nowhere at all. It is nowhere if the owner is not reachable from the current apex, and the scroll then silently finds nothing, as with any anchor to an absent id.
  - **Ctrl-click**: <a name='id/BlockNode:00E806R058005' class='aperas-anchor aperas-id'></a> The stronger action, which also zooms the apex to the owner. This matches ctrl-click's meaning everywhere else in this app, rather than introducing a third gesture.
  - **Both unfolds**: <a name='id/BlockNode:00E806R058006' class='aperas-anchor aperas-id'></a> Revealing the link needs the owner unfolded as well as the link. A node's own links only render at all once the node itself is in the view's `unfolds` set (`buildNodeItem`'s `linksToShow`). The link's own unfold alone leaves it invisible until its owner is unfolded too.
- **Link row click**: <a name='id/BlockNode:00CJFDGBVR001' class='aperas-anchor aperas-id'></a> A plain click toggles the link's own fold state, and a ctrl-click zooms.
  
  - **One handler**: <a name='id/BlockNode:00E806R36G002' class='aperas-anchor aperas-id'></a> `preview` and `expanded` share one row-level `onClick`. A plain click unfolds (`preview`) or folds (`expanded`) that link, and a ctrl- or meta-click zooms to its target instead. This mirrors the modifier-key convention this UX pass gave the [backlinks popover](#id/BlockNode:00CJEDTR40001).
  - **Gutter**: <a name='id/BlockNode:00E806R36G003' class='aperas-anchor aperas-id'></a> The `Gutter`'s own arrow and stem click still works too, and `e.stopPropagation()` keeps the two from double-toggling on the same click. This just extends the same fold and unfold gesture to the rest of the row, instead of leaving it as the arrow's own private affordance.
  - **Pointer rows**: <a name='id/BlockNode:00E806R36G004' class='aperas-anchor aperas-id'></a> `pointer` and `outside-view` rows are unchanged. They have no fold state of their own to toggle, so their plain click still jumps directly, as before.
- **Hover open delay**: <a name='id/BlockNode:00CMPNNP90001' class='aperas-anchor aperas-id'></a> Opening the hover popover waits too, not just closing it. A quick pass over a link, reading down the list without actually pausing on it, used to trigger the popover on every link the pointer crossed.
  
  - **Scheduling**: <a name='id/BlockNode:00E806R8V0002' class='aperas-anchor aperas-id'></a> `NavigableLink`'s `onEnter` (`Inline.tsx`) now schedules the open the same way `scheduleClose` already did. A matching `cancelOpen` cancels it if the pointer leaves before it fires. The delay is 600ms, tuned to match this OS's own tooltip delay.
- **Id-copy button**: <a name='id/BlockNode:00CMPNQAVR001' class='aperas-anchor aperas-id'></a> Every row gets one next to the edit pencil, revealed on hover like the pencil.
  
  - **Copy**: <a name='id/BlockNode:00E806RB8G002' class='aperas-anchor aperas-id'></a> `CopyIdButton` (`FolderDiv.tsx`) copies that row's exact id to the clipboard. The id is a node's own `n.id`, or a `Link`'s own `l().linkId` on every `LinkRow` mode, which had no pencil to sit next to at all.
  - **Feedback**: <a name='id/BlockNode:00E806RB8G003' class='aperas-anchor aperas-id'></a> The button first swaps to `✅` for about a second. A clipboard write has no effect of its own to see, unlike the pencil's own click (a visible edit box opens) or an unfold (a visible expansion). Leaving it silent would so read as broken.
  - **Pencil**: <a name='id/BlockNode:00E806RB8G004' class='aperas-anchor aperas-id'></a> Before this same pass, `✎` (U+270E) made it quietly illegible too, since it renders as a thin, low-contrast outline glyph in most fonts. It was swapped for the two-tone `✏️` (U+270F+FE0F) emoji presentation, matching every other icon already in the row.
- **Fold state**: <a name='id/BlockNode:00CMX5F2H8001' class='aperas-anchor aperas-id'></a> Two axes: whether the node is pinned, and how much of its children shows.
  
  - **Axes**: <a name='id/BlockNode:00E806RDH8002' class='aperas-anchor aperas-id'></a> `unfolds` membership is the first axis. A per-node *level* (stashed, titles, previews) is the second, and it applies only to a pinned node.
  - **States**: <a name='id/BlockNode:00E806RDH8003' class='aperas-anchor aperas-id'></a> The two axes together produce six. A seventh, cut off by `maxDepth`, belongs to the render rather than to the node. It so carries no arrow at all, and there the `…` marker is itself the control.
  - **Arrow glyphs**: <a name='id/BlockNode:00E806RDH8004' class='aperas-anchor aperas-id'></a> One shape, two fills, three angles: `▶` (U+25B6) is pinned and `▷` (U+25B7) is not. They rotate 0°/45°/90° through the `transform` transition `.fd-arrow` already carries.
  - **Angles**: <a name='id/BlockNode:00E806RDH8005' class='aperas-anchor aperas-id'></a> East for nothing shown, southeast for partially and south for fully. `▷` so never reaches south, since an unpinned node never shows children as content.
  - **Pinned leaf**: <a name='id/BlockNode:00E806RDH8006' class='aperas-anchor aperas-id'></a> `●` (U+25CF, not the too-small U+2022) marks a pinned leaf, a confirmed dead end.
  - **Discussion**: <a name='id/BlockNode:00E80G04S0001' class='aperas-anchor aperas-id'></a> [every state tabulated, and why two axes rather than one bit](../discussion/webapp.md#id/BlockNode:00CMWKJYR0001).
- **Gesture by state**: <a name='id/BlockNode:00CMX5FF3G001' class='aperas-anchor aperas-id'></a> Chosen by the state it lands on, not fixed per key.
  
  - **Bare click**: <a name='id/BlockNode:00E806RG2R000' class='aperas-anchor aperas-id'></a> Always the obvious thing for whatever is in front of it: unfold when folded, stash when open, unstash when stashed, unpin at a leaf, zoom at a depth cut-off. One click so reads as "close this" wherever the row looks closed and "open this" wherever it looks open. It never needs a second gesture to mean the same intent.
  - **Modifiers**: <a name='id/BlockNode:00E806RG2R001' class='aperas-anchor aperas-id'></a> Ranked by how often they are wanted. Shift steps the level, ctrl zooms, alt is the plain non-recursive `fold`, and alt+shift is the recursive pair.
  - **Remember and forget**: <a name='id/BlockNode:00E806RG2R002' class='aperas-anchor aperas-id'></a> Bare click therefore never removes a node from `unfolds`, except at a leaf. Click is "remember", and alt is "forget".
  - **Ctrl on the arrow**: <a name='id/BlockNode:00E806RG2R003' class='aperas-anchor aperas-id'></a> The zoom applies on the arrow and the stem as well as on the row, which the [arrow has never actually honoured](../issues/webapp.md#id/BlockNode:00CMWN0XDG001).
  - **Discussion**: <a name='id/BlockNode:00E80G09NR001' class='aperas-anchor aperas-id'></a> [the full gesture matrix and its transition diagram](../discussion/webapp.md#id/BlockNode:00CMWMP6X8001).
- **Stem and guide**: <a name='id/BlockNode:00CMX5FXA0001' class='aperas-anchor aperas-id'></a> The first is the fold control, and the second a passive mark of path.
  
  - **Stem**: <a name='id/BlockNode:00E806RJGG002' class='aperas-anchor aperas-id'></a> Solid and hoverable, it appears only where a node is pinned *and* its children render as content. Clicking it so always folds, and never promises an action that is not there.
  - **Guide**: <a name='id/BlockNode:00E806RJGG003' class='aperas-anchor aperas-id'></a> A row that shows a child only because something deeper is pinned, a breadcrumb, gets a non-interactive sparse dotted guide instead. The guide is a `repeating-linear-gradient` of roughly 2px on and 5px off, and `╎` on the console. It is what tells a path stairway apart from real content.
  - **Restored rule**: <a name='id/BlockNode:00E806RJGG004' class='aperas-anchor aperas-id'></a> This restores the rule that the [arrow and its stem are one control](#id/BlockNode:00CJDHYES8001) already implied. The Solid port lost it by keying the stem on "has children".
  - **Console prefix**: <a name='id/BlockNode:00E806RJGG005' class='aperas-anchor aperas-id'></a> On the console it has to be built from a per-level stack, rather than `'│ '.repeat(depth)`, which cannot vary per column.
  - **Rationale**: <a name='id/BlockNode:00E80B9SV8001' class='aperas-anchor aperas-id'></a> [the stem as the fold control, and the guide as path](../discussion/webapp.md#id/BlockNode:00CMWMMRGG001), in the discussion.
- **Depth limit**: <a name='id/BlockNode:00CMX5G968001' class='aperas-anchor aperas-id'></a> Derived from available width.
  
  - **Formula**: <a name='id/BlockNode:00E806RN30002' class='aperas-anchor aperas-id'></a> The limit is `floor((width − buffer) / gutter)` against a fixed `1.2rem` gutter. It is recomputed and refetched, debounced, on resize.
  - **Server render**: <a name='id/BlockNode:00E806RN30003' class='aperas-anchor aperas-id'></a> It is kept as `maxDepth` on the server render rather than truncated client-side, so that `truncated` keeps a single meaning.
  - **Backstop**: <a name='id/BlockNode:00E806RN30004' class='aperas-anchor aperas-id'></a> It is for legibility, not a performance cap. At a typical viewport it lands far past anything this corpus nests to, so the `…` control is rare by construction.
  - **Rationale**: <a name='id/BlockNode:00E80B9W68001' class='aperas-anchor aperas-id'></a> [the depth limit from available width](../discussion/webapp.md#id/BlockNode:00CMWMVMV0001), in the discussion.

## Workflows <a name='id/BlockNode:00CJ6TGSYR006' class='aperas-anchor aperas-id'></a>

The five things a user does: read, fold and unfold, zoom, follow live changes and write in place.

- **Reading**: <a name='id/BlockNode:00CJ6TGSYR007' class='aperas-anchor aperas-id'></a> The render runs from the apex down, at whatever tier each node earns. A link is followed by its endnote or its hover popover, and both obey canonical position.
- **Fold and unfold**: <a name='id/BlockNode:00CJ6TGSYR008' class='aperas-anchor aperas-id'></a> Both share one arrow handle, which toggles children and the endnote list alike. Hovering a link offers an unfold control that adds the `Link` itself to `unfolds`, which is what expands its endnote. There is one source of truth, and no fold state in the popover.
- **Zooming**: <a name='id/BlockNode:00CJ6TGSYR009' class='aperas-anchor aperas-id'></a> The arrow handle and the breadcrumb both zoom. Ctrl-click the arrow handle to make that node the apex, and click a breadcrumb to zoom back out to it. Either action also persists the new apex as the view's `root`, not only the local one (see [Recorded apex](#id/BlockNode:00CJ6TGSYR005)).
- **Live sync**: <a name='id/BlockNode:00CJ6TGSYR00A' class='aperas-anchor aperas-id'></a> The service pushes a tick on every store change, and the UI refetches its apex. The UI also refetches unconditionally on reconnect. A 401 is surfaced as a distinct state, because the per-run token dies whenever the service restarts.
- **Shallow write**: <a name='id/BlockNode:00CJ6TGSYR00B' class='aperas-anchor aperas-id'></a> An in-place edit of the current node's own text, sent as a single-node update. The editor round-trips plain authored markdown. No projection anchor is stored, so there is nothing for an edit to preserve.
