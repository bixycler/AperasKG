---
description: No open issues — the Context/Discussion boundary question that used to sit here is resolved.
---

# Documentation — Issues <a name='id/BlockNode:00CDD68FE0001' class='aperas-anchor aperas-id'></a>

## Open Issues <a name='id/BlockNode:00CDD68FE0002' class='aperas-anchor aperas-id'></a>

None.

- **`## Checkpoints` is named and not defined**: <a name='id/BlockNode:00ECKS4H6R002' class='aperas-anchor aperas-id'></a> Open, found 2026-12-17. The [Document-Level Skeletons](../design/documentation.md#id/BlockNode:00CDD68E8000H) name a fourth slot of the discussion document, `## Checkpoints`, and no document defines what it holds or who writes it.
  
  - **Symptom**: <a name='id/BlockNode:00ECKS4H6R003' class='aperas-anchor aperas-id'></a> The design names the slot and defines nothing about it, and no real discussion document uses it. The documentation reference of the skills now states what the user ruled and relies on no more.
  - **Decision**: <a name='id/BlockNode:00ECKS4H6R004' class='aperas-anchor aperas-id'></a> Not decided in the design. The user stated that `## Checkpoints` is a third fixed slot of a discussion, after `## Settled`, used for a task's progress notes; the reference of the skills says so, and the design has still to be changed to say it.
  - **Closing condition**: <a name='id/BlockNode:00ECKS4H6R005' class='aperas-anchor aperas-id'></a> The design either defines `## Checkpoints` or no longer names it.
- **`archive/` is not defined**: <a name='id/BlockNode:00ECKS4H6R006' class='aperas-anchor aperas-id'></a> Open, found 2026-12-17. The skills mention `archive/` once as a path, and the [Architecture](../design/documentation.md#id/BlockNode:00CDD68E80007) of the design does not list it among the concerns.
  
  - **Symptom**: <a name='id/BlockNode:00ECKS4H6R007' class='aperas-anchor aperas-id'></a> The skills say what the README of `archive/` says, that superseded documents are kept there for history and not deleted. What qualifies a document, who moves it and how its links are repointed are written nowhere.
  - **Decision**: <a name='id/BlockNode:00ECKS4H6R008' class='aperas-anchor aperas-id'></a> Not decided in the design. The user stated that `archive/` holds superseded documents kept for history, as its README says; the reference of the skills says so, and the design has still to list it among the concerns.
  - **Closing condition**: <a name='id/BlockNode:00ECKS4H6R009' class='aperas-anchor aperas-id'></a> The design defines `archive/`, or states that it is not a concern.
- **No rule sets the order of a project's first documents**: <a name='id/BlockNode:00ECKS4H6R00A' class='aperas-anchor aperas-id'></a> Open, found 2026-12-17. `aperas init` writes the config, an empty graph and the two threads, and no concern document.
  
  - **Symptom**: <a name='id/BlockNode:00ECKS4H6R00B' class='aperas-anchor aperas-id'></a> Neither the skills nor the design say which document comes first. The loop's first Ask cites a Freeflow decision, which suggests `discussion/<topic>.md` first, and that is a suggestion in the reference and not a rule.
  - **Decision**: <a name='id/BlockNode:00ECKS4H6R00C' class='aperas-anchor aperas-id'></a> Not decided. The user decides whether the order is a rule or stays a suggestion.
  - **Closing condition**: <a name='id/BlockNode:00ECKS4H6R00D' class='aperas-anchor aperas-id'></a> The design states the order, or states that none is set.

- **`concepts.md` moves to its own graph**: <a name='id/BlockNode:00ECMVWFRG001' class='aperas-anchor aperas-id'></a> Open, filed 2026-12-17. The user ruled that the concept map moves to a dedicated graph, `concepts.aperas.prj`, independent of any sharing mechanism. `concepts.md` is now a node of the `AperasKG` tree, made there as a quick move.
  
  - **Symptom**: <a name='id/BlockNode:00ECMVWFRG002' class='aperas-anchor aperas-id'></a> The concept map is bound to a subject across projects, and it sits in the content graph of one project. Where the graph lives, how its nodes and the links into them move, what the `default` of the config names once there are two content graphs, which paths the skills use and the restart of the service that a new graph needs are not settled.
  - **Decision**: <a name='id/BlockNode:00ECMVWFRG003' class='aperas-anchor aperas-id'></a> Not decided, and this entry decides none of them. A survey of the graph and the code comes first.
  - **Closing condition**: <a name='id/BlockNode:00ECMVWFRG004' class='aperas-anchor aperas-id'></a> The concept map is a graph of its own, every link into it is repointed, and the skills name where it is.

## Pending Tasks <a name='id/BlockNode:00CDD68FE0003' class='aperas-anchor aperas-id'></a>

None.

## Resolved <a name='id/BlockNode:00CDD68FE0004' class='aperas-anchor aperas-id'></a>

- **Context and Discussion boundary**: <a name='id/BlockNode:00CDD68FE0006' class='aperas-anchor aperas-id'></a> It was undefined. `design.md`'s skeleton named `# Context` as a heading, while the concern taxonomy filed "motivation" under Discussion Docs. With no stated line between the two, Context could silently regrow into narrative.
  
  - **Resolution**: <a name='id/BlockNode:00E80GTSE8002' class='aperas-anchor aperas-id'></a> `# Context` was defined as a factual index: a link plus a brief, non-argumentative summary per linked document, saying what exists and not why. Rationale and narrative stay in the linked `discussion.md`, never inline in `design.md`. See [Context](../design/documentation.md#id/BlockNode:00CDD68E80002) and [Document-Level Skeletons](../design/documentation.md#id/BlockNode:00CDD68E8000H).

- **Heading depth of the fixed sections**: <a name='id/BlockNode:00ECKS4H6G001' class='aperas-anchor aperas-id'></a> Resolved (2026-12-17). The [Document-Level Skeletons](../design/documentation.md#id/BlockNode:00CDD68E8000H) of the design wrote the fixed sections of a document as `#`, and the real documents write them as `##` under one `#` title.
  
  - **Symptom**: <a name='id/BlockNode:00ECKS4H6G002' class='aperas-anchor aperas-id'></a> `design/packaging.md`, `issues/packaging.md`, `history/packaging.md`, `planning/packaging.md`, `discussion/packaging.md` and `discussion/scale.md` all use `##`. The design text and the documents disagree, and a reader of the design builds a document the checks do not expect.
  - **Resolution**: <a name='id/BlockNode:00ECKS4H6R000' class='aperas-anchor aperas-id'></a> The design now states one `#` title and the fixed sections as `##`, as the real documents have them, in the [Document-Level Skeletons](../design/documentation.md#id/BlockNode:00CDD68E8000H) and its section lists. The documentation reference of the skills says the same once. See [the v4.16.0 milestone](../history/aperas-skill.md#id/BlockNode:00ECKS4HE8001).
- **`concepts.md` holds lessons only**: <a name='id/BlockNode:00ECKS4H6R00E' class='aperas-anchor aperas-id'></a> Withdrawn (2026-12-17). The [Concepts Doc](../design/documentation.md#id/BlockNode:00CR3XH5DG000) of the design says recurring patterns are filed there as sections, and the file holds `Lessons` > `From Aperas` and nothing else.
  
  - **Symptom**: <a name='id/BlockNode:00ECKS4H6R00F' class='aperas-anchor aperas-id'></a> The reference of the skills said lessons go there and had no real pattern section to show, and it was open whether a user project's lessons belong under `Lessons`, since `From Aperas` is this repository's.
  - **Reason**: <a name='id/BlockNode:00ECKS4H6R00G' class='aperas-anchor aperas-id'></a> The issue read the concept map as a file of lessons. The user ruled that it holds more than lessons and is bound to a subject across projects, and that its graph is a task of its own, filed as [`concepts.md` moves to its own graph](#id/BlockNode:00ECMVWFRG001).
