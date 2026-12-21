---
description: The concern taxonomy — design/issues/planning/history/discussion — that keeps each doc's own logical thread isolated instead of mixed together.
---

# Architecture of Documents: Separation of Concerns & Matrix Workflow <a name='id/BlockNode:00CDD68E80001' class='aperas-anchor aperas-id'></a>

The documents of a subject are stored apart, one per concern, and a Freeflow document in `discussion/` is the workspace that links them and feeds them.

## Context <a name='id/BlockNode:00CDD68E80002' class='aperas-anchor aperas-id'></a>

The documents of the documentation concern's other concerns.

- **Discussion**: <a name='id/BlockNode:00CDD68E80004' class='aperas-anchor aperas-id'></a> [Motivation: The Mixing Problem](../discussion/documentation.md#id/BlockNode:00CDD68EV8002) — rationale for adopting block-based separation, evidenced by the corpus from before Phase 1.1.
- **Issues**: <a name='id/BlockNode:00CDD68E80005' class='aperas-anchor aperas-id'></a> [Context and Discussion boundary](../issues/documentation.md#id/BlockNode:00CDD68FE0006) — resolved. Context conflicted with Discussion's "motivation", and the issue was resolved by defining Context as a factual index, not a narrative.
- **History**: <a name='id/BlockNode:00CDD68E80006' class='aperas-anchor aperas-id'></a> to be updated.

## Architecture <a name='id/BlockNode:00CDD68E80007' class='aperas-anchor aperas-id'></a>

To achieve pure Perata, clean projections for the reader, the storage layer must adopt a **Block-Based Separation of Concerns**. Instead of one mixed file, the Apeiron stores strictly isolated documents (or trees):

1. **Design Docs**: <a name='id/BlockNode:00CDD68E80008' class='aperas-anchor aperas-id'></a> Pure architectural specifications, data models and rules.
2. **Issue Docs**: <a name='id/BlockNode:00CDD68E80009' class='aperas-anchor aperas-id'></a> Bug reports, architectural gaps and pending fixes.
3. **Planning Docs**: <a name='id/BlockNode:00CDD68E8000A' class='aperas-anchor aperas-id'></a> Implementation plans, task breakdowns and step-by-step execution guides.
4. **History/Status Docs**: <a name='id/BlockNode:00CDD68E8000B' class='aperas-anchor aperas-id'></a> What was implemented, when it was verified, and milestones.
5. **Discussion Docs**: <a name='id/BlockNode:00CDD68E8000C' class='aperas-anchor aperas-id'></a> Rejected ideas, motivation and theoretical context.

- **Concepts Doc**: <a name='id/BlockNode:00CR3XH5DG000' class='aperas-anchor aperas-id'></a> The document `concepts.md` of the graph `concepts.aperas.prj` (the folder `AperasKG/concepts`, addressed `aperas://concepts.aperas.prj/concepts.md`) is one concept map shared across every concern. It holds the vocabulary and relationships the work keeps reusing, promoted up from discussion and from agent threads. It ranks above discussion and below the formal docs.
- **Threads**: <a name='id/BlockNode:00CR3XJX5G001' class='aperas-anchor aperas-id'></a> `.threads/<agent>.md`, the address of a document of the project's threads graph, is each subagent's own linear working record and the least mature tier. A thread is Git-ignored and persisted to the project's threads graph, `.threads/Apeiron` (see [The project graphs](packaging.md#id/BlockNode:00DB3874N8001)). Nothing outside the threads cites it ([threads](aperas-skill.md#id/BlockNode:00CR3X3N08004)).

This guarantees that a reader parsing the "Design Doc" sees *only* the design, without needing complex transducers to strip out bug reports and history logs.

## Topology <a name='id/BlockNode:00CDD68E8000E' class='aperas-anchor aperas-id'></a>

A rigid physical directory structure inevitably fails, because software development needs different lenses at different times, such as building a feature or fixing a cross-cutting bug. All edits happen on the unbounded tree (Apeiron), so physical storage is optimized for the **Reader** (stability), and TreeViews and Freeflow documents serve the **Agent** (dynamic tasks).

### Physical Storage: Concern-Centric <a name='id/BlockNode:00CDD68E8000F' class='aperas-anchor aperas-id'></a>

At the file-system layer, artifacts are strictly grouped by concern. This forms the system-wide documentation naturally.

```text
artifacts/
  ├── design/
  │   ├── crud.md                 (Pure Perata: Architecture, Models, Specs)
  │   └── treeview.md
  ├── issues/
  │   ├── crud.md                 (Bugs, gaps, pending tasks)
  │   └── network.md
  ├── planning/
  │   └── crud.md                 (Implementation plans, step-by-step execution guides)
  ├── history/
  │   └── crud.md                 (Implementation status, log of changes)
  └── discussion/
      └── crud.md                 (Rationale, rejected ideas, unstructured thought)
```

### Document-Level Skeletons <a name='id/BlockNode:00CDD68E8000H' class='aperas-anchor aperas-id'></a>

To ensure uniformity across the corpus, each concern document follows one structure: a single `#` title and its fixed sections as `##` headings beneath it. Standardizing these paths (e.g., `design/crud.md/Data-Model`) allows the agent to reliably address them.

- **Design Docs**: <a name='id/BlockNode:00CDD68E8000J' class='aperas-anchor aperas-id'></a> `design/*.md` holds only normative, current-state architectural facts, with no "I think we should...".
  
  - **`## Context`**: <a name='id/BlockNode:00CDD68E8000K' class='aperas-anchor aperas-id'></a> A factual index of this concern's discussion, issue, planning and history docs. It holds one link per doc with a brief, non-argumentative summary, saying what exists and not why. Rationale, rejected alternatives and narrative stay in the linked Discussion doc, never inline here.
  - **Other sections**: <a name='id/BlockNode:00CDD68E8000M' class='aperas-anchor aperas-id'></a> `## Architecture`, `## Topology`, `## Workflows`.
- **Issue Docs**: <a name='id/BlockNode:00CDD68E8000N' class='aperas-anchor aperas-id'></a> `issues/*.md` holds actionable, resolvable nodes.
  
  - **Sections**: <a name='id/BlockNode:00CDD68E8000P' class='aperas-anchor aperas-id'></a> `## Open Issues`, `## Pending Tasks`, `## Resolved`.
- **Planning Docs**: <a name='id/BlockNode:00CDD68E8000Q' class='aperas-anchor aperas-id'></a> `planning/*.md` holds actionable steps and plans for implementation.
  
  - **Sections**: <a name='id/BlockNode:00CDD68E8000R' class='aperas-anchor aperas-id'></a> `## Implementation Plan`, `## Task Breakdown`, `## Verification Plan`.
- **History Docs**: <a name='id/BlockNode:00CDD68E88000' class='aperas-anchor aperas-id'></a> `history/*.md` holds chronological or state-based facts.
  
  - **Sections**: <a name='id/BlockNode:00CDD68E88001' class='aperas-anchor aperas-id'></a> `## Current Status`, `## Milestones`.

## Workflows <a name='id/BlockNode:00CDD68E88002' class='aperas-anchor aperas-id'></a>

The strict physical isolation of concerns is necessary for long-term health, but it is hostile to the creative process. The Aperas workflow bridges this gap by using a **Freeflow Artifact** in the `discussion/` directory as the active workspace.

When starting a task, the agent does not jump between `design.md` and `issues.md`. It creates a freeflow discussion document, which serves two purposes at once:

### The Dashboard (Context Assembly) <a name='id/BlockNode:00CDD68E88004' class='aperas-anchor aperas-id'></a>

The top of the freeflow document acts as a control panel. The agent authors structural links to all the formal blocks across the corpus that are relevant to the current task.

**`discussion/crud-reconciliation-task.md`**

```markdown
# CRUD Reconciliation Task

## Dashboard
[Current Architecture](../design/crud.md#id/BlockNode:00C0000000001)
[The Bug Report](../issues/crud.md#id/BlockNode:00C0000000002)
[The Plan](../planning/crud.md#id/BlockNode:00C0000000003)
[Status](../history/crud.md#id/BlockNode:00C0000000004)
```

By linking these, the agent anchors the formal state into its workspace. Unfolded through a `TreeView`, the document projects all these scattered formal blocks into a single localized lens.

### The Scratchpad (Freeflow Authoring) <a name='id/BlockNode:00CDD68E88008' class='aperas-anchor aperas-id'></a>

Beneath the dashboard, the agent dumps unstructured, messy thoughts exactly as they do today.

```markdown
## Brainstorming
So the issue happens because the parent node is missing.
If we use a placeholder flag on the node, it could reconcile safely...
```

This is pure Apeiron. It is unbounded, unstructured, and safe from strict schema rules. It exists only in the discussion concern.

**An unbounded list**: <a name='id/BlockNode:00CE9FTDAR004' class='aperas-anchor aperas-id'></a> In practice the scratchpad grows as an unbounded *list*, not a flat set of headings. A few dedicated top-level slots right after the Dashboard (`## Open Questions`, `## Settled`, `## Checkpoints`) give a fixed home to whatever is concern-shaped enough. The content piling up under each is nested list structure, not further headings.

- **Headings and lists**: <a name='id/BlockNode:00E896ZHZG002' class='aperas-anchor aperas-id'></a> A heading is the tool for a small, fixed, predefined set of sections. A list nests natively and indefinitely through indentation, which is what actually lets a `TreeView`'s fold and unfold act on a growing subtree.
- **Moving an item**: <a name='id/BlockNode:00E896ZHZG003' class='aperas-anchor aperas-id'></a> Moving an item between slots, such as an Open Questions bullet resolving into a Settled one, is a real move, not a remove and then an insert. Repositioning the existing node preserves its id, its backlinks and its place in history. Remove and recreate it only when the wording changes enough that it is genuinely a different thought.

### Crystallization (The Update Loop) <a name='id/BlockNode:00CDD68E8800B' class='aperas-anchor aperas-id'></a>

Eventually, the brainstorming yields a concrete decision. The thought *crystallizes* from a messy idea into a formal architectural rule, or a formal task.

Instead of leaving that crystallized rule buried in the freeflow text, the agent projects it back to the formal block through the CRUD surface. `aperas update` always takes the replacement content on stdin, never as a flag:

```bash
# Push the crystallized rule to the formal design block
echo "A placeholder is a flag, not a distinct kind..." | aperas update design/crud.md/Architecture

# Push the execution steps to the formal planning block
printf '%s\n' "- [ ] Add placeholder flag to nodes" "- [ ] Reconcile missing parents" | aperas update planning/crud.md/Task-Breakdown

# Push the resolution status to the formal history block
echo "Resolved Nowhere Problem via placeholder flags." | aperas update history/crud.md/Current-Status
```

### The Resulting Ecosystem <a name='id/BlockNode:00CDD68E8800E' class='aperas-anchor aperas-id'></a>

This creates a perfect symbiosis:

- **Freeflow Document**: <a name='id/BlockNode:00CDD68E8800F' class='aperas-anchor aperas-id'></a> In `discussion/`, it retains the entire historical journey of the thought process, the rejected ideas, and the dashboard of links that defined the task context.
- **Formal Documents**: <a name='id/BlockNode:00CDD68E8800G' class='aperas-anchor aperas-id'></a> In `design/`, `issues/`, `planning/` and `history/`, they remain pristine and strictly isolated, containing only the crystallized reality of the system.
- **Agent**: <a name='id/BlockNode:00CDD68E8800H' class='aperas-anchor aperas-id'></a> It navigates the graph easily, using the freeflow document as a central hub that fans out to the formal specs.
