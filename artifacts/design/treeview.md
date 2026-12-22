---
description: `TreeView`'s fold state as its own i-projection layer between the raw graph and any UI, built on top of [linking's own resolution mechanism](aperas://id/BlockNode:00CDBYV4T8002).
---

# TreeView — Design <a name='id/BlockNode:00CE1GW4Y8001' class='aperas-anchor aperas-id'></a>

`TreeView` keeps a viewer's fold state as its own i-projection layer, between the raw graph and any UI.

## Context <a name='id/BlockNode:00CE1GW4Y8002' class='aperas-anchor aperas-id'></a>

The documents of TreeView's other concerns.

- **Discussion**: <a name='id/BlockNode:00CE1GW4Y8004' class='aperas-anchor aperas-id'></a> [Inventory and split rationale](../discussion/treeview.md#id/BlockNode:00CE1DDF58005), on how `Aperas-treeview-design.md` was divided across the concerns.
- **Issues**: <a name='id/BlockNode:00CE1GW4Y8005' class='aperas-anchor aperas-id'></a> [Open Issues](../issues/treeview.md#id/BlockNode:00CE1GW638002): stale `unfolds` tracking, the mutation of a bare `unfold`, no inspection of a raw node, and two gaps of ingest and the parser.
- **Planning**: <a name='id/BlockNode:00CE1GW4Y8006' class='aperas-anchor aperas-id'></a> [Task Breakdown](../planning/treeview.md#id/BlockNode:00CE1GW7CG003), the fixes for these issues.
- **History**: <a name='id/BlockNode:00CE1GW4Y8007' class='aperas-anchor aperas-id'></a> [Current Status](../history/treeview.md#id/BlockNode:00CE1GW8T8002), what is implemented and verified.

## Architecture <a name='id/BlockNode:00CE1GW4Y8008' class='aperas-anchor aperas-id'></a>

`TreeView` folds links into the walk over children, as the middle one of three tiers of perata.

Structural `children` and `links` are two independent structures over the same graph. `children` is the physical, authored and positional containment tree, the same for every viewer. `links` are the mental structure: the nodes related enough right now to be thought about together, whatever their physical distance.

- **Proximity**: <a name='id/BlockNode:00E89BEYB0000' class='aperas-anchor aperas-id'></a> Folding `links` into the same walk as `children` lets a view bring related content close without moving or duplicating anything in the physical tree. Physical structure still wins wherever the two collide, by the canonical-position rule below.
- **Resolution**: <a name='id/BlockNode:00E89BEYB0001' class='aperas-anchor aperas-id'></a> The walk over `links` is only as good as what resolved into a `Link` in the first place. TreeView's fold is built on top of [linking's own resolution mechanism](linking.md#id/BlockNode:00CDBYV4T8002), and this concern does not re-implement it.

**Three tiers of perata**: <a name='id/BlockNode:00CE1GW4Y8009' class='aperas-anchor aperas-id'></a> There are three, not one, and `TreeView` is the middle one.

- **Artifact projection**: <a name='id/BlockNode:00E89BH2R0002' class='aperas-anchor aperas-id'></a> The existing `.md` sync, always fully unfolded. `BlockNode.children` stays the source of truth for document structure and ignores fold state entirely.
- **I-projection**: <a name='id/BlockNode:00E89BH2R0003' class='aperas-anchor aperas-id'></a> `TreeView` itself, the graph's own internal and indexable idea of what a viewer currently sees. It sits between the raw substrate and any outward render.
- **UI projection**: <a name='id/BlockNode:00E89BH2R0004' class='aperas-anchor aperas-id'></a> A human UI or an agentic interface that consumes an i-projection, rather than reading a raw fold-state flag off the graph.

This replaces a single shared `BaseNode.unfolded` boolean, written by whoever last called `unfold` or `fold`. A human expanding a subtree and an agent doing its own traversal were the same writer as far as the graph was concerned. There was no "expanded for me" as against "expanded in the underlying data".

## Data Model <a name='id/BlockNode:00CE1GW4Y800B' class='aperas-anchor aperas-id'></a>

Two classes hold a viewer's identity and fold state: `Profile` and `TreeView`.

The two top-level classes are un-suffixed (`Profile` and `TreeView`, not `ProfileNode` and `TreeViewNode`), since neither is a `TreeNode` subclass. Neither has a title, text or tree position of its own, so their names follow `Link` and `StringProp`, not `BlockNode`, `ArtifactNode` and `FolderNode`:

```
Profile
  handle:      One, xsd:string           -- stable, addressable slug ("default", "will", "claude-agent-1")
  name:        Optional xsd:string       -- display/social name
  kind:        Optional xsd:string       -- open label, suggested {"human","agent"}; no enforced enum, no auth
  preferences: Set, embed -> StringProp  -- arbitrary key/value bag, same shape as BlockNode.props

TreeView
  profile: One, reference -> Profile
  name:    One, xsd:string               -- stable, globally-unique addressable handle
  unfolds: Set, reference -> (TreeNode | Link)
  root:    Optional, reference -> TreeNode  -- current zoom apex; only the current one is recorded
```

A `TreeView` is a lens over the one real graph, not a parallel structure with its own copy of nodes. Rendering walks the real graph of `TreeNode`s and `Link`s directly, consulting the view's `unfolds` membership at each hop.

- **One to many**: <a name='id/BlockNode:00E89BN3Y8002' class='aperas-anchor aperas-id'></a> `Profile > TreeView` is one-to-many through a backlink query on `TreeView.profile`, the pattern every other one-to-many relationship in this graph resolves, and not through a stored `views` list on `Profile`. It is so kind-agnostic for free: a future view kind other than `TreeView` needs no extra plumbing, as long as it also stores a forward `profile` reference.

**Global uniqueness**: <a name='id/BlockNode:00CE1GW4Y800E' class='aperas-anchor aperas-id'></a> A view name is held by at most one view across all profiles, not per profile, so two different `Profile`s can never share it.

`Profile` has no auth or permissions, matching the stance of this solo local tool everywhere else. The ApeironNgn service assumes one trusted local caller.

**Recorded zoom**: <a name='id/BlockNode:00CR3WYBM8001' class='aperas-anchor aperas-id'></a> A view's `root` is the apex that `aperas tree --view` renders from when no apex is given. Every zoom overwrites it, whether an agent re-roots a view for a hand-off or a human zooms in the webapp, and only the current root is recorded, with no history of past ones. Unset, it means the whole corpus, as before `root` existed.

- **Dashboards**: <a name='id/BlockNode:00E89BNA0R002' class='aperas-anchor aperas-id'></a> Rooting a view on a dashboard node turns the dashboard from a list of links into a working lens. The reader sees exactly the scope the author gathered under that node, through its children and links, and the unfold state decides how deep each part opens.

## Rendering <a name='id/BlockNode:00CE1GW4Y800G' class='aperas-anchor aperas-id'></a>

How a view renders: the tiers of a node, the rules of a link, folding, canonical position and the depth marker.

`aperas tree --view <ref>` renders in unfolded mode, keyed off that view's `unfolds` set. Without the option it keeps the plain default, titles only, with no simulation of expanding and collapsing. `aperas unfold <ref> --view <ref>` adds *only* the one given ref, a `TreeNode` or a `Link`, to the view's `unfolds` set, and never its children or links too.

**Render tiers**: <a name='id/BlockNode:00CE1GW4YG000' class='aperas-anchor aperas-id'></a> A `TreeNode`'s own line shows one of three levels of detail.

- **Genuinely unfolded**: <a name='id/BlockNode:00CE1GW4YG001' class='aperas-anchor aperas-id'></a> The node is in `unfolds`. It shows `{title, abstract}` and lists both its structural children and its own links, each recursively at whichever tier applies.
- **Parent unfolded**: <a name='id/BlockNode:00CE1GW4YG002' class='aperas-anchor aperas-id'></a> The node is not unfolded itself, but its immediate parent is, or it is a direct child of `Root`, which always counts without an `unfolds` entry of its own. It shows a `{title, abstract}` preview and lists nothing further by default. The one exception is something unfolded below it: it then also lists the one child that continues toward it, and prunes every other child.
- **Breadcrumb**: <a name='id/BlockNode:00CE1GW4YG003' class='aperas-anchor aperas-id'></a> The node is reached only as a breadcrumb in another node's chain. It shows `{title}` only, with the same pass-through of the one child and no abstract.

**Full text**: <a name='id/BlockNode:00CRA8JPFR001' class='aperas-anchor aperas-id'></a> `abstract` in the tiers above is the node's complete stored text, and `aperas tree` and `aperas unfold` never truncate it, at any tier. Only `aperas backlinks --text` still returns a preview line capped in length.

**The capped field stays**: <a name='id/BlockNode:00EFAY5TK8001' class='aperas-anchor aperas-id'></a> The render item keeps a capped `abstract` beside the full `text`, and the CLI prints the full text. The webapp's link-hover popover reads the capped `abstract` alone, so a change that removes the cap where the item is built would uncap the popover as well, and the print choice is the place to change.

**Text of a subtree**: <a name='id/BlockNode:00EBWMHB60001' class='aperas-anchor aperas-id'></a> `aperas tree <ref> --detail long` prints the full stored text of every node the render shows, after its title (`title  ║  text`), where the plain render prints the title alone.

- **Values**: <a name='id/BlockNode:00EBWMHB60002' class='aperas-anchor aperas-id'></a> `short` is the default and `long` is the only other value. Any other value, or the flag with no value, is refused with a message naming the two.
- **Links**: <a name='id/BlockNode:00EBWMHB60003' class='aperas-anchor aperas-id'></a> A link in the text is not followed. It prints as its title and its id, as it does in every other render.
- **Text**: <a name='id/BlockNode:00EBWMHB60004' class='aperas-anchor aperas-id'></a> The text is raw and may span several lines, with the same full text that the tiers above print and no cap.
- **With a view**: <a name='id/BlockNode:00EBWMHB60005' class='aperas-anchor aperas-id'></a> `--detail long` combines with `--view`. It adds the text and changes no choice of which nodes, links or folds the view shows.
- **Depth**: <a name='id/BlockNode:00EBWMHB60006' class='aperas-anchor aperas-id'></a> `--depth n` bounds the render as it does without the flag.
- **HTTP API**: <a name='id/BlockNode:00EBWMHB60007' class='aperas-anchor aperas-id'></a> The `tree` op takes the same as a `detail` field, `long` or `short`, and the Rust client forwards `--detail`.

**Link rules**: <a name='id/BlockNode:00CE1GW4YG004' class='aperas-anchor aperas-id'></a> A `Link`'s rendering is layered on the tier its owner earns, and it applies only when the owner is genuinely unfolded. Nothing here is stored: it is computed fresh at render time from the current `unfolds` set and the structure of the graph.

- **Rule a**: <a name='id/BlockNode:00E89BNR98002' class='aperas-anchor aperas-id'></a> The link is merely listed, its owner unfolded and the link itself not. It shows the target's `{title, abstract}` as a flat preview and never recurses.
- **Rule b**: <a name='id/BlockNode:00E89BNR98003' class='aperas-anchor aperas-id'></a> The link itself is genuinely unfolded. It shows its target fully for one level, recursing into the target's own children and links at whichever tier applies.

`aperas fold <ref> --view <ref>` removes `<ref>`'s own `unfolds` entry. It cascades to anything reached *from* `<ref>`, its structural children and then its own links, that also has an explicit entry. A `Link` that reaches into the folded subtree from elsewhere, unrelated, is untouched.

**Canonical position**: <a name='id/BlockNode:00CE1GW4YG006' class='aperas-anchor aperas-id'></a> A node reachable more than one way has one true home, its structural position along the `parent` chain. The home wins and is always the canonical full expansion wherever the node appears in the render for *any* reason, even at the bare title-only tier: unfolded itself, under an unfolded parent, or as a breadcrumb toward something unfolded beneath it.

- **Pointers**: <a name='id/BlockNode:00E89BNXER002' class='aperas-anchor aperas-id'></a> Any `Link` elsewhere to the same node, even one in `unfolds` itself, collapses to a pointer back to the home, tagged `[*see <path>]`. The home itself is tagged `[*]`.
- **Homeless node**: <a name='id/BlockNode:00E89BNXER003' class='aperas-anchor aperas-id'></a> Only when the home has no reason to appear in the render at all does a `Link` to it render the target fully, at the link's own position, since no other position in the view competes. Two or more links that reach a homeless node with no order between them are a genuine, unprincipled tie, settled by whichever the walk visits first, and need no structural answer.
- **Cycle safety**: <a name='id/BlockNode:00E89BNXER004' class='aperas-anchor aperas-id'></a> Link-following is so cycle-safe for free. A link back toward an ancestor, or to anything else already canonical elsewhere, takes the branch "already canonical, point back" before it can recurse.

Depth in the plain-text output of `aperas tree` is marked by a repeated glyph per level that is not whitespace, `'│ '.repeat(depth)`, one `│` and one space. It is self-describing, since the depth is the count of markers before the first other character, and immune to whitespace collapsing, at the same width of two characters per level as the plain-space indent it replaced. No box-drawing corner glyphs (`├─`, `└─`) are used, and every level renders the same marker whatever the position of its siblings.

## Viewcone Zoom <a name='id/BlockNode:00CE1GW4YG008' class='aperas-anchor aperas-id'></a>

A viewcone is the structural subtree under an apex, and a zoom nests one cone inside another.

A **viewcone** is purely structural, the entire structural subtree under an apex node: every descendant whatever its `unfolds`, the cone a containment tree traces below any one of its nodes. `cone(Root)` is the whole graph by construction, so a zoom to `Root` degenerates to the ordinary flat render above. Viewcone zoom is so a strict generalization, for an apex other than `Root`.

Inside one viewcone, the rules of rendering and canonical position above apply unchanged. The one new case is a link in `unfolds` itself (rule b) whose target falls *outside* the current cone: it triggers a **zoom**, and the whole two-pass render recurses with the target as a new apex, producing a nested cone. A rule-b link whose target falls *inside* the current cone needs no recursion, and it resolves by the same canonical-position rule as any case within the cone.

**Canonical position across cones**: <a name='id/BlockNode:00CE1GW4YG00A' class='aperas-anchor aperas-id'></a> It follows **containment**. Within one cone, a node's own structural position wins over any link to it inside that same cone, unchanged.

- **Containers**: <a name='id/BlockNode:00E89BS6B8002' class='aperas-anchor aperas-id'></a> A link inside a nested cone may escape to a node that already has a canonical position in one of that cone's containers, the cones whose own escaping links led to the nested cone. The container's position then wins, and the nested link becomes a pointer back to it.
- **Tie**: <a name='id/BlockNode:00E89BS6B8003' class='aperas-anchor aperas-id'></a> Only two cones with no containment relation at all, two independent zooms or two sibling nested cones, make a genuine, unprincipled tie. It is resolved as the flat tie-break of a single apex above.

A link that points back up toward an ancestor of the current apex is handled by declining to recurse into it. Before a nested cone is spawned for an escaping target, a check walks the active cone chain, every cone already open in this discovery and not only the root apex, to see whether the target is an ancestor of any of them; if so, the link renders as a flat reference that does not recurse. This keeps the contract of `aperas tree <apex>` exact, "show me the tree from *this* apex, nothing above it", rather than silently widening the view to a link the caller never asked to follow.

## Persistence <a name='id/BlockNode:00CE1GW4YG00C' class='aperas-anchor aperas-id'></a>

Where `TreeView`, `Profile` and the threads are stored, and why each is stored there.

`TreeView` is per-viewer UI state, genuinely ephemeral and churning on every expand and collapse. It is written to the gitignored `TreeView.jsonld` of the project's views graph (`.views/TreeView.jsonld` beside the config), on a flush interval of its own, tuned apart from the cadence of the content mirror. Its nodes are in the views graph, `views.<projectId>` in `.views`, and not in the `.state/` of a mirror (see [The project graphs](packaging.md#id/BlockNode:00DB3874N8001)).

- **Profile**: <a name='id/BlockNode:00E89BSB8G003' class='aperas-anchor aperas-id'></a> Stable identity and preferences, which should survive a `git clone` and diff like any other tracked file, though each caller still owns its own rows. It is written to the ordinary tracked mirror (`Profile.jsonld`), beside `BlockNode`, `ArtifactNode` and `FolderNode`, on the ordinary flush cadence. Whether a repository commits `Profile.jsonld` is that repository's own `.gitignore` decision, and the code does not enforce it.
- **Staging**: <a name='id/BlockNode:00E89BSB8G004' class='aperas-anchor aperas-id'></a> The `pre-commit` hook stages neither file. It only adds `aperas track`'s own rewrite of the three content-mirror files to the commit of the `.md` change that triggered it. A change to `Profile.jsonld`, from `aperas profile` or a direct edit, is so a manual `git add`, like any other hand-edited settings file.

**Thread persistence**: <a name='id/BlockNode:00CR3WYRG8001' class='aperas-anchor aperas-id'></a> Every node of a thread document, the ArtifactNode, its BlockNodes and their links, is in a graph of its own, the project's threads graph `threads.<projectId>` in `.threads/Apeiron` (see [The project graphs](packaging.md#id/BlockNode:00DB3874N8001)). It is outside the `.state/` of any mirror and never in the tracked content mirror, because an agent's thread is working state, as per-agent and as ephemeral as a view.

- **Ordinary nodes**: <a name='id/BlockNode:00E89BSDCG002' class='aperas-anchor aperas-id'></a> Thread nodes are ordinary `ArtifactNode`s and `BlockNode`s otherwise, so every existing verb (`unfold`, `show`, `update`, `insert`, `remove`) works on them unchanged. Pruning is an ordinary `remove` under the existing tombstone mechanism, with no separate deletion path.
- **Safe split**: <a name='id/BlockNode:00E89BSDCG003' class='aperas-anchor aperas-id'></a> Nothing outside a thread links into one, and that makes the split safe: the tracked mirror never holds a reference into state it does not carry.

## Bootstrap <a name='id/BlockNode:00CE1GW4YG00D' class='aperas-anchor aperas-id'></a>

A bare call bootstraps a `"default"` view on first use.

A bare CLI call with no `--view` resolves to a `TreeView` named `"default"`. It is created on the first miss, with a `Profile` of `handle: "default"` to own it, so a fresh install works with no setup step. This is the *only* place either class is special-cased, and once bootstrapped `"default"` is an ordinary row: listed, editable by hand and removable like any other.

- **Callers**: <a name='id/BlockNode:00E89BSF8R003' class='aperas-anchor aperas-id'></a> `aperas tree` deliberately does *not* fall back to it, and without `--view` it keeps the plain no-view default. Only `aperas unfold` and `aperas fold` use the bootstrap, when `--view` is given with no name after it.
- **Bare unfold**: <a name='id/BlockNode:00E89BSF8R004' class='aperas-anchor aperas-id'></a> A bare `aperas unfold <ref>` with no `--view` option at all currently also falls into this bootstrap path, a known misdesign not yet fixed.
