---
description: The four-level shape (Philosophy → Orientation → Discipline → Mechanics) the skill rewrite is organized around, each level explaining a consequence of the one above it.
---

# Aperas Skill — Design <a name='id/BlockNode:00CEA5Y5J8001' class='aperas-anchor aperas-id'></a>

The shape of the Aperas skill: its four levels, the workflows that use and grow it, and its split across three roles.

## Context <a name='id/BlockNode:00CEA5Y5J8002' class='aperas-anchor aperas-id'></a>

The discussion, issues, planning and history of the Aperas skill.

- **Discussion**: <a name='id/BlockNode:00CEA5Y5J8003' class='aperas-anchor aperas-id'></a> [Settled](../discussion/aperas-skill.md#id/BlockNode:00CEA56A0G001) — the philosophy this design is drawn from, and the incidents it was drawn from.
- **Issues**: <a name='id/BlockNode:00CEA5Y5JG000' class='aperas-anchor aperas-id'></a> [Open Issues](../issues/aperas-skill.md#id/BlockNode:00CEA5KW4G002) — where the current v0 falls short of the shape below.
- **Planning**: <a name='id/BlockNode:00CEA5Y5JG001' class='aperas-anchor aperas-id'></a> [Task Breakdown](../planning/aperas-skill.md#id/BlockNode:00CEA5M6S8005) — the ordered work to get there.
- **History**: <a name='id/BlockNode:00CEA5Y5JG002' class='aperas-anchor aperas-id'></a> [Current Status](../history/aperas-skill.md#id/BlockNode:00CEA5MHD8002) — what exists today.

## Architecture <a name='id/BlockNode:00CEA5Y5JG003' class='aperas-anchor aperas-id'></a>

The skill has four levels, from Philosophy to Mechanics, and each is a consequence of the one above.

The skill teaches one thing, and everything else in it is a consequence: **Apeiron is the source, and the `.md` files under `artifacts/` are shadows projected from it.** A projection can be regenerated at any time; it is never where a change is made.

**Four levels**: <a name='id/BlockNode:00CEA5Y5JG004' class='aperas-anchor aperas-id'></a> Each level follows from the one above.

1. **Philosophy**: <a name='id/BlockNode:00CEA5Y5JG005' class='aperas-anchor aperas-id'></a> The graph is the source, and its substance is nodes together with the links between them. A node's meaning is constituted by what it links to, what links back, and where it sits, not by its own text alone.
2. **Orientation**: <a name='id/BlockNode:00CEA5Y5JG006' class='aperas-anchor aperas-id'></a> Traversal is the primary mode of work, not a check appended to it. Reading means following links, and writing means placing them. `archive/Aperas-design.md`'s Multi-Agent Projection Pattern names both as the architecture's own capabilities.
   
   - **Deep read**: <a name='id/BlockNode:00E89S5BHR002' class='aperas-anchor aperas-id'></a> It runs in two directions that answer different questions. Forward and downward, through a block's children and its outgoing links, is deeper **content**: what the block is made of and refers to, which an ordinary read wants. Backward along backlinks is deeper **context**: who depends on this and what surrounds it, reached for when the decision is harder than reading.
   - **The tool surface**: <a name='id/BlockNode:00E89S5BHR003' class='aperas-anchor aperas-id'></a> It already carves deep read this way. `aperas unfold` previews children and forward links together because both are content, while `backlinks` stands alone because it is the other axis.
   - **Deep write**: <a name='id/BlockNode:00E89S5BHR004' class='aperas-anchor aperas-id'></a> It is inherently backward, since what a change breaks is only answerable from the citing side.
   - **Dense linking**: <a name='id/BlockNode:00E89S5BHR005' class='aperas-anchor aperas-id'></a> It is the precondition for all of it, since a sparsely linked graph gives deep read nothing to descend into and deep write nothing to follow.
   - **Standing**: <a name='id/BlockNode:00E89S5BHR006' class='aperas-anchor aperas-id'></a> These are crystallized practice rather than theory, carried in as design from years of real knowledge-graph work in Logseq. That this system has barely exercised them yet is a fact about its infancy, not their standing. It is the same bottom-up emergence that turns an incident into a skill item, running at the scale of a whole architecture.
3. **Discipline**: <a name='id/BlockNode:00CEA5Y5JG007' class='aperas-anchor aperas-id'></a> How to behave once oriented. Edit graph-first, target the smallest block that actually changed, write discussion before executing, stage each verified step, and respect citation direction. Prefer a move over remove-and-recreate wherever identity should survive, the same guarantee [the compatibility bridge](linking.md#id/BlockNode:00CDC0D59000B) makes structurally by adding an anchor rather than replacing one.
4. **Mechanics**: <a name='id/BlockNode:00CEA5Y5JG008' class='aperas-anchor aperas-id'></a> How to type it. It covers CLI verbs and their path-resolution rules, [wikilink and anchor syntax](linking.md#id/BlockNode:00CDBYV4T8002), `--after`/`--before` parentage, shell quoting, and the current tool gaps with their workarounds.

An item belongs at the level that explains *why* it is true, not the level where it was first noticed. A shell-quoting bug is Mechanics. Treating a projected file as the source is Philosophy — and its recurrence is evidence that the first level has not landed, which no quantity of Mechanics will repair.

## Topology <a name='id/BlockNode:00CEA5Y5JG00A' class='aperas-anchor aperas-id'></a>

The order of the levels and of each item's rule and incident, and what the document keeps out.

The four levels are the document's own top-level structure, in that order, abstract to concrete. The ordering is load-bearing rather than cosmetic: a reader who stops after the first two levels should already act correctly in the ordinary case, while a reader who starts at the bottom acquires a list of gotchas with nothing to hang them on.

**Originating incident**: <a name='id/BlockNode:00CEA5Y5JG00B' class='aperas-anchor aperas-id'></a> Within a level, each item is stated rule-first, with its originating incident attached rather than leading. The incident must travel with the rule, since a rule whose cause is lost gets misapplied at its edges or cargo-culted past its expiry. It should still not have to be excavated before the rule can be read.

**Current items only**: <a name='id/BlockNode:00CEA5Y5JG00C' class='aperas-anchor aperas-id'></a> A rule whose cause has since been removed, and one identified but not yet confirmed live, both stay in `discussion/aperas-skill.md` instead. A caution whose cause has been removed is worse than no caution, because it still costs the reader something and no longer buys anything.

- **No status vocabulary**: <a name='id/BlockNode:00E89S7990002' class='aperas-anchor aperas-id'></a> An inline status vocabulary makes every reader of every item pay to mark the rare exception. The snapshot-and-delta thread already records the same distinction more precisely, without touching the rules themselves.

**The document's own past**: <a name='id/BlockNode:00CGF54B5G001' class='aperas-anchor aperas-id'></a> Prior wordings, a section's retired name, tool behaviour that has since changed, and version history all belong in `discussion/aperas-skill.md`. This differs from [the originating incident above](#id/BlockNode:00CEA5Y5JG00B), which is provenance rather than history: it explains why a rule that is true now is true, and so travels with the rule. The test is whether a sentence still reads to someone with no memory of the version that preceded it.

- **Repair**: <a name='id/BlockNode:00E89S7ASR002' class='aperas-anchor aperas-id'></a> A correction appended to text left unfixed always fails that test. The repair is to rewrite the item until it is complete on its own, never to leave it standing and add a paragraph explaining what the earlier one got wrong.

### Examples — the vertical thread <a name='id/BlockNode:00CEB0XSW0001' class='aperas-anchor aperas-id'></a>

Examples are not a fifth level. They run vertically through all four, because a level stated only as theory is the failure mode the levels exist to prevent: a reader who has understood a principle abstractly but never seen it instantiated will still reach for the wrong tool under pressure.

Each level takes a different kind of example, and the kind is dictated by what that level has to teach.

- **Philosophy**: <a name='id/BlockNode:00CEB0XSW0003' class='aperas-anchor aperas-id'></a> A *contrast pair*, the same task done both ways, wrong then right, so the principle registers as a lived distinction rather than a slogan. Grepping projected files against traversing the graph, with both transcripts shown and the cost of the first made visible, teaches the source/shadow distinction in a way no restatement of it can.
- **Orientation**: <a name='id/BlockNode:00CEB0XSW0004' class='aperas-anchor aperas-id'></a> A *short traversal transcript*: a real `aperas backlinks` answer, one hop followed, and the thing found at the other end. This is what "reading means following links" looks like when it is happening, and it is short enough to read as a whole.
- **Discipline**: <a name='id/BlockNode:00CEB0XSW8000' class='aperas-anchor aperas-id'></a> *One full worked loop*, end to end: locate the smallest block that changed, update it, verify via backlinks rather than the summary line, project, stage. Nearly every real task is this loop, so one complete instance carries further than five fragments.
- **Mechanics**: <a name='id/BlockNode:00CEB0XSW8001' class='aperas-anchor aperas-id'></a> The *minimal command plus its exact failure text*. The error string is half the example and often the more useful half: recognising `anchor is not a child of X` is what converts a five-minute detour into a five-second one.

Examples are harvested, never synthesised. The bottom-up growth path already produces them: every incident that earns an item is, by construction, a real transcript with a real error message attached. A synthesised example can be subtly wrong in ways nobody notices until it is followed — this corpus has already paid that price once, when a migration's "before" snapshot was computed through the already-updated serialiser and produced a baseline that looked plausible and was meaningless.

### What lives in the body, and what gets deferred <a name='id/BlockNode:00CEDF5XVR001' class='aperas-anchor aperas-id'></a>

A skill loads in three stages: name and description are always in context, the SKILL.md body arrives once the skill triggers, and bundled `references/` files are read only when actually needed. The levels map onto that directly, so **what to defer is decided by loading frequency, not by size.**

Philosophy and Orientation belong in the body unconditionally. Their whole job is to land before anything else is read, and a reader who never reaches them is the failure mode the level ordering exists to prevent. Discipline belongs there too, being the shape of ordinary work.

- **Mechanics**: <a name='id/BlockNode:00E89S7JE8002' class='aperas-anchor aperas-id'></a> It is different in kind, being lookup material consulted when a specific problem is hit rather than read through. That makes it the natural candidate for deferral into `references/` once its bulk starts crowding out the levels above it.

Size is only a weak proxy for this, and navigability is the symptom rather than the cause. The real question about any passage is whether a reader needs it *every* time or *occasionally* — and a level whose items are all consulted occasionally can be deferred wholesale without the reader losing anything they were relying on.

## Workflows <a name='id/BlockNode:00CEA5Y5JG00D' class='aperas-anchor aperas-id'></a>

The edit loop, growth, citation direction, the entry route, crystallization and versioning, each an object or a meta workflow.

Two scopes run through this section, and they coincide rather than merely resembling one another. The **object workflow** is what the skill teaches an agent to do while working the graph. The **meta workflow** is how the skill document itself is grown and maintained.

- **Overlap**: <a name='id/BlockNode:00E89S7KXG003' class='aperas-anchor aperas-id'></a> Growth below is purely meta, and the edit loop purely object. Citation direction and crystallization are object rules that the skill's own upkeep then obeys in turn.
- **Meta-Aperas**: <a name='id/BlockNode:00E89S7KXG004' class='aperas-anchor aperas-id'></a> `archive/Aperas-design.md` calls this coincidence Meta-Aperas: the platform builds itself using the exact principles it uses to manage knowledge. The overlap is therefore the design working as intended, not a section wanting to be split in two.

### The edit loop — object workflow <a name='id/BlockNode:00CEB8N5EG001' class='aperas-anchor aperas-id'></a>

The shape of nearly every real task against the graph, and the thing a Discipline-level worked example should instantiate end to end.

1. **Orient**: <a name='id/BlockNode:00CEB8N5ER000' class='aperas-anchor aperas-id'></a> Content comes first, and context when the decision is hard. Start with `aperas unfold <ref>`, which previews the block's children *and* its forward links together: both are deeper **content**, the substance the block is made of and refers to, which an ordinary read needs. Escalate to `aperas backlinks <id> --text` for deeper **context** (who depends on this block, who cites it, what surrounds it) when the decision is harder than reading, as in editing or an investigation whose scope has widened.
   
   - **Editing**: <a name='id/BlockNode:00E89S7NDG002' class='aperas-anchor aperas-id'></a> It always needs both directions, since step 5 cannot find what a change breaks without the backlinks. A block's meaning is not contained in its own text, so an edit decided without both is decided on partial information.
2. **Smallest block**: <a name='id/BlockNode:00CEB8N5ER001' class='aperas-anchor aperas-id'></a> Locate the one that actually changed: not the artifact, not the enclosing heading, but the leaf whose content is wrong. Anything larger means reconstructing unchanged siblings by hand, where a single transcription slip silently tombstones a block and mints a new id in its place.
3. **Graph-first edit**: <a name='id/BlockNode:00CEB8N5ER002' class='aperas-anchor aperas-id'></a> Pipe replacement content to `aperas update <id>`, or `aperas insert` for genuinely new content, and reposition with a stdin-less `insert` when a node should move rather than be recreated. The projected file is never the place an edit is made.
4. **Verification by traversal**: <a name='id/BlockNode:00CEB8N5ER003' class='aperas-anchor aperas-id'></a> A summary line is no proof, since a reconcile count reports what the command believes it did. A backlink that actually resolves, or a `--dry-run` projection where the content is actually visible, is what proves it happened.
5. **Deep write**: <a name='id/BlockNode:00CEB8N5ER004' class='aperas-anchor aperas-id'></a> Follow what the change made stale. Check the block's backlinks and forward links and update what now disagrees with it. This is the step most easily skipped, and the one that keeps the graph coherent rather than merely correct in one place.
6. **Project and stage**: <a name='id/BlockNode:00CEB8N5ER005' class='aperas-anchor aperas-id'></a> Run `aperas project <path> --flush`, then stage the pair of each graph written straight away (`git -C AperasKG add Apeiron artifacts concepts` in this repository, from `graphs` of `aperas.config.json`), so the index stands as a checkpoint if a later step goes wrong. Staging only: committing stays the user's call. Before it dispatches a turn, the orchestrator runs `git -C AperasKG status --short` and stages the leftover it has verified.

### Growth — bottom-up emergence <a name='id/BlockNode:00CEA5Y5JG00E' class='aperas-anchor aperas-id'></a>

The skill accretes from live incidents, never from reasoning in the abstract. An item travels a fixed path: an incident occurs during real work; it is captured raw in the task's own freeflow discussion, before it is understood rather than after; it is then confirmed, by reproduction or by tracing it to a cause in the code; and only then is it promoted into the skill, at the level that explains it.

The first two steps are non-negotiable in that order. A finding written up once the work has concluded has already lost the specifics that made it worth keeping.

**Tooling path**: <a name='id/BlockNode:00CEDF24W0001' class='aperas-anchor aperas-id'></a> It emerges the same way as the skill, along **practice → skill script → discussion → issues → toolset update.** A helper written ad hoc during real work is the practice. Bundling it under the skill's own `scripts/` is a staging area: reusable and shared but not yet part of the product, as git staging sits between a working tree and a commit.

- **Later stages**: <a name='id/BlockNode:00E89S7YC0002' class='aperas-anchor aperas-id'></a> Articulating why it keeps being needed is the discussion, and tracking it as a real gap is the issue. Absorbing it as a first-class CLI verb is the toolset update.

The signal for entry onto this path is repetition, which is a measurement rather than a judgement: the same helper written independently, session after session. A skill that *instructs* the reinvention — telling the reader to write a one-liner it could simply have bundled — has identified the need and then declined to stage it.

### Citation direction <a name='id/BlockNode:00CEA5Y5JG00G' class='aperas-anchor aperas-id'></a>

The concerns form an abstraction gradient: `design` most abstract, then `issues`, `planning` and `history`, then the shared `concepts` map, then `discussion`, with an agent's own `thread` least. A citation may point up that gradient or sideways along it freely. It may not point down: a design block does not reference a discussion block, for the same reason a node carries a parent pointer and not a list of children.

- **Threads**: <a name='id/BlockNode:00E89STPC8002' class='aperas-anchor aperas-id'></a> Nothing ranks below the threads tier, so nothing above it can cite into a thread, while threads cite each other sideways like any other tier ([Threads](#id/BlockNode:00CR3X3N08004)).
- **The `## Context` convention**: <a name='id/BlockNode:00E89STPC8003' class='aperas-anchor aperas-id'></a> The concern taxonomy's own `## Context` convention ([documentation](documentation.md#id/BlockNode:00CDD68E8000K): "one link plus a brief, non-argumentative summary per doc") states the same up-only citation shape for its own instance of the exception below, independently of this rule.

**The sanctioned exception**: <a name='id/BlockNode:00CEA5Y5JG00H' class='aperas-anchor aperas-id'></a> A **normative, singular** pointer, one whose target is the block's whole referent rather than one of many possible mentions. A design doc's own `## Context` section is the familiar instance, one link per facet over a fixed set. It is the *property* that is sanctioned rather than that location: a history milestone announcing one snapshot, or a design block naming *the* canonical exemplar, qualify the same way.

**The incompleteness test**: <a name='id/BlockNode:00CN6SMSX0001' class='aperas-anchor aperas-id'></a> A pointer qualifies when removing it leaves the block **incomplete**. A milestone whose content is "this snapshot was taken" no longer says what it exists to say once its pointer is gone, while "here is a discussion that also touched on this" loses only enrichment and stays forbidden. What the rule is actually against is a *list of children* (unbounded, discretionary, accumulating), so cardinality is the real criterion and direction is only its usual symptom.

### Entry route — both directions, and the gap where they meet <a name='id/BlockNode:00CN7XM9TG001' class='aperas-anchor aperas-id'></a>

The gradient that constrains citation is also the route for reading along it, and both directions are legitimate. Neither is a fallback for the other.

- **Top-down**: <a name='id/BlockNode:00E89STW78000' class='aperas-anchor aperas-id'></a> `design`, then `issues` and `history`, then `discussion`, then the code. It narrows like a binary search and yields the frame: what the corpus claims about an area, and which facet the work is actually in.
- **Bottom-up**: <a name='id/BlockNode:00E89STW78001' class='aperas-anchor aperas-id'></a> A concrete identifier is grepped against the store, landing on the exact node, and the reader climbs outward from it. It yields the pinpoint, which a top-down descent cannot supply without first choosing among dozens of sibling entries.

Drift between a tier and what it governs is detectable only where the two directions meet, because it is an absence as often as a contradiction. The abstract tier may be silent where the concrete has a rule, or assert one the concrete has since replaced, and in both forms it is indistinguishable from agreement until something has been compared against it. Descending alone confirms the abstract, and ascending alone confirms the concrete.

- **The axis of the climb**: <a name='id/BlockNode:00E89STXS8000' class='aperas-anchor aperas-id'></a> It follows from citation direction. A lower block cites the higher one it realizes, so forward links usually run up the gradient, while a higher block points down only where it speaks normatively. Backlinks are that same relation from the other end and find an abstract block's realizers below, while ancestors climb within one artifact only, recovering the surrounding thread rather than the tier that governs it.

### Crystallization — content and topology <a name='id/BlockNode:00CEA5Y5JG00J' class='aperas-anchor aperas-id'></a>

Crystallization matures a thought along two axes at once.

On the **content** axis, prose moves from freeform discussion into normative design, issues, planning, or history.

On the **topology** axis, a relationship that first existed *indirectly* — mediated by a discussion node that cites both ends and carries the judgment in its own text — becomes a *direct* citation between those ends once it proves load-bearing rather than incidental, and the mediating node's work is then done. Link density is the product of this lifecycle, which is why it reads as maturity from outside rather than as tidiness.

### Versioning — snapshot, delta, thread <a name='id/BlockNode:00CF595QQR001' class='aperas-anchor aperas-id'></a>

The skill file is a *generative* projection of this concern rather than a mechanical one: no command serializes design into SKILL.md, so the two can drift in a way an `aperas project` artifact cannot. Three devices keep the drift legible, and together they are the meta workflow's maintenance half.

A **snapshot** is a verbatim copy of the skill file taken at a major version and split so every item is individually addressable. It is a copy, not a projection: a projection holds only the current version, so what a restructure *drops* would survive nowhere but git archaeology. Successive snapshots make the skill's evolution the object of study rather than just its latest state.

- **A real loss**: <a name='id/BlockNode:00E89STZQR002' class='aperas-anchor aperas-id'></a> The loss is not hypothetical, since v0's snapshot is the only reason a trigger v1 silently dropped was ever found.

A **delta** records a minor version's additions verbatim against the standing snapshot, rather than re-snapshotting the whole document. The base stays stable, what changed stays legible, and each addition is addressable on the same terms as the snapshot's own items.

A **thread** wires each Philosophy and Orientation principle to the items that realize it below, as mediating nodes, which are needed because the snapshot must stay verbatim to stay comparable. The thread makes the level structure auditable instead of merely asserted: a principle with no realizer is a measurement, not an impression.

- **Read backward**: <a name='id/BlockNode:00E89SV190002' class='aperas-anchor aperas-id'></a> From a principle's backlinks, it detects a principle stated and never operationalized.
- **Read forward**: <a name='id/BlockNode:00E89SV190003' class='aperas-anchor aperas-id'></a> From a realizer's grounding, it detects the opposite defect: an item whose explanation sits outside the level structure, the observable form of a principle never stated at all.
- **Under-realization**: <a name='id/BlockNode:00E89SV190004' class='aperas-anchor aperas-id'></a> The thread cannot detect it, since presence and sufficiency are not the same measurement and this graph is too coarse to count the difference. That judgment stays with the reader.

A delta entry that *replaces* rather than adds carries a **`Supersedes:`** line naming the snapshot item it retires, as an ordinary wikilink. Without it, an item a minor version deliberately rewrote is indistinguishable from one silently dropped, and telling the two apart is the single judgement the whole arrangement exists to support. The marker is bookkeeping rather than skill text, and is excluded from the verbatim comparison on both sides.

**The drift check**: <a name='id/BlockNode:00CF5N6B88002' class='aperas-anchor aperas-id'></a> Drift between the file and this record is mechanically checkable, which is the point. `scripts/skill_drift.py` reads the four `SKILL.md` files and the references of the base skill (`aperas/references/*.md`) as one text, and reports text written into it but never recorded, recorded items absent from it with no entry claiming to supersede them, and a `Status:` line in any of those files whose version differs from the newest recorded one. The check is gated, not advisory: the script exits nonzero on any of the three findings, and the chain `skill_drift.py && aperas check-links` that closes a skill-only task stops on drift.

- **Before the check**: <a name='id/BlockNode:00E89SV480002' class='aperas-anchor aperas-id'></a> The first two defects had previously been caught only by a reader noticing, three times in one session for the first and once across a major version for the second.

**The `Status:` line**: <a name='id/BlockNode:00CVM39ANG001' class='aperas-anchor aperas-id'></a> A skill's line carries the version of the newest recorded delta, or of the snapshot when there is none. A delta titled vN therefore needs one `Status` entry per skill whose line moved to vN, each superseding that skill's previous `Status` unit, and the versions compare with trailing zeros trimmed, so v4 equals v4.0. A line ahead of the record is a finding as much as one behind it, and a mismatch is raised to the orchestrator as a question rather than resolved by guessing which side is right.

## Multi-agent working <a name='id/BlockNode:00CR3X3N00001' class='aperas-anchor aperas-id'></a>

The three roles, their loop and communication, their threads, views and skills, and the agreements for the callers of the CLI, the service and the version of the skills.

Three roles share one graph: <a name='id/BlockNode:00E89SV77G002' class='aperas-anchor aperas-id'></a> an **orchestrator** that talks with the user, a **grapher** that works the graph, and a **coder** that works the code. One agent carrying the whole skill alone drops steps, because the loop has outgrown what a single context reliably keeps in hand, so the work is split by what each role writes. Every role loads the same base skill, since the graph is both the substrate of all the work and the medium the roles communicate through.

### Roles and write scope <a name='id/BlockNode:00CR3X3N00002' class='aperas-anchor aperas-id'></a>

- **Orchestrator**: <a name='id/BlockNode:00CR3X3N00003' class='aperas-anchor aperas-id'></a> It records the conversation with the user as `discussion` freeflow, creating the topic's `## Freeflow` when it has none, decides what happens next, and hands work to a subagent. It writes only freeflow and its own turns in the subagent threads, and stages those writes itself, as every role stages what it writes for its own recovery.
  
  - **Where it starts**: <a name='id/BlockNode:00E89SV8Q8002' class='aperas-anchor aperas-id'></a> A task's first read of the graph and its first map of the code go to the grapher and the coder, so that its context stays free for the conversation and each survey leaves a record in the threads; it does not investigate or modify code on its own at task start. After that it may read code, diffs and tests to check, assess or review a result or a claim, as in Step 7 Verification, while mapping what the code does stays with the coder. If a hand-off would cost more than it saves, it says so and the user decides.
  - **Relaying**: <a name='id/BlockNode:00E89SV8Q8003' class='aperas-anchor aperas-id'></a> It reads the graph and the code directly to check a result or a claim before relaying it. Whatever it relays goes into freeflow first, citing its source.
  - **Resuming**: <a name='id/BlockNode:00E89SV8Q8004' class='aperas-anchor aperas-id'></a> At session start or when resuming, it runs the in-flight triage protocol (`aperas profile list <p>`, inspect `<p>-coder-orchestrator` and `<p>-grapher-orchestrator`).
  - **Whom it asks**: <a name='id/BlockNode:00E89SV8Q8005' class='aperas-anchor aperas-id'></a> The user is who it asks when something does not answer. When a hand-off, command, service or test run has not answered after one minute, it tells the user, because waiting longer has cost more than asking, and it may keep waiting once the user knows. What it may do to the service is set by [The service agreement](#id/BlockNode:00D9XVS7J0003).
- **Grapher**: <a name='id/BlockNode:00CR3X3N00004' class='aperas-anchor aperas-id'></a> It does every other graph operation: deep read to find what is relevant, deep write to update it, every promotion (thread to `concepts.md` or higher, discussion to the formal docs), and each thread's lifecycle. It is the only role that writes the graph at large.
- **Coder**: <a name='id/BlockNode:00CR3X3N08000' class='aperas-anchor aperas-id'></a> It surveys and changes source code. It reads the graph for context and writes only to its own thread.

### The loop <a name='id/BlockNode:00CR3X3N08001' class='aperas-anchor aperas-id'></a>

A task runs a fixed 9-step sequence of turns, grapher always first: grapher surveys the graph, coder surveys the code without changing it, grapher files that survey, coder changes the code, the orchestrator verifies the diff and the tests itself, and grapher files the result. The change, its verification and its filing repeat as needed, and the finishing turn follows. Each hand-off can run several turns, the subagent asking back when unsure and the orchestrator asking follow-ups or, after verifying, for fixes.

- **Where it starts**: <a name='id/BlockNode:00E89SVBPR002' class='aperas-anchor aperas-id'></a> The orchestrator hands the first survey of a task to the grapher and the coder instead of investigating or modifying code itself, so that its own context stays free for the conversation. When resuming in-flight work, it triages the views (`<p>-coder-orchestrator`, `<p>-grapher-orchestrator`) before dispatching new turns.
- **Own side**: <a name='id/BlockNode:00E89SVBPR003' class='aperas-anchor aperas-id'></a> Each survey stays on its own side. The grapher touches source code only to pinpoint an entry into the graph, and an Ask asks only for its receiver's kind of work.
- **Cited decisions**: <a name='id/BlockNode:00E89SVBPR004' class='aperas-anchor aperas-id'></a> Every Ask cites the freeflow nodes for the decisions it relies on, so a decision that exists only in chat blocks the hand-off until it is recorded.
- **Ask checklist**: <a name='id/BlockNode:00E89SVBPR005' class='aperas-anchor aperas-id'></a> Before dispatch the orchestrator runs each Ask against a short checklist of the agreements most often missed while one is being written, since nothing else raises them at that moment. The checklist is only the receiver's kind of work, every decision cited from freeflow, cite rather than retype, and one task per dispatch.
- **Promotions**: <a name='id/BlockNode:00E89SVBPR006' class='aperas-anchor aperas-id'></a> The coder's findings reach the formal graph only through the grapher. It promotes a finding that is a defect or a gap to an `issues/` entry in the Filing Turn that records it. Promotions of recurring patterns to `concepts.md` and of settled outcomes to design and history happen in each task's finishing step, together with its [fold](#id/BlockNode:00EBW0G8ZG001) of the thread.
- **The survey reads planning**: <a name='id/BlockNode:00EFQ5XYK0001' class='aperas-anchor aperas-id'></a> The grapher's first turn of a task reads the topic's `planning/<topic>.md` as well as design, issues and history, and cites the steps that touch the task. Nothing else points to a queue there, and a step that touches the task would go unseen.

### Communication — views carry data, chat carries control <a name='id/BlockNode:00CR3X3N08002' class='aperas-anchor aperas-id'></a>

A message between roles is a call: the view is its shared context, like `this`, and the message can still name specific nodes, links and questions as further arguments. Chat tracks progress; the view tracks the current state of the work. A subagent's continuity between turns is its thread plus its views rather than its chat history, so the design holds on a platform that does not keep a subagent alive between invocations.

A dashboard is where a view is projected from: <a name='id/BlockNode:00CR3X3N08003' class='aperas-anchor aperas-id'></a> the discussion doc's `## Dashboard` between user and orchestrator, and that subagent's thread between orchestrator and a subagent. Each turn the sender adds only the nodes and links that changed, creates a new root node citing them alongside the content already there, and re-roots its view on it ([Recorded zoom](treeview.md#id/BlockNode:00CR3WYBM8001)). The root moves every turn while the content beneath it is mostly reused.

**Native artifacts**: <a name='id/BlockNode:00DAB8E9F8001' class='aperas-anchor aperas-id'></a> The orchestrator talks to the human through the native artifacts of its harness, for every harness, and an agent finds out which tool that is by looking at what its harness offers, not by the harness's name. Such an artifact is for the human only: it summarizes the dense working memory of the Freeflow and the threads into what a person reads. It is never the task state, which lives in the graph and in `.threads/`, and an approval gate is conversation-scoped and never replaces `planning/<topic>.md`.

- **Antigravity**: <a name='id/BlockNode:00E89SVEVG002' class='aperas-anchor aperas-id'></a> The tools are `other` artifacts, for discussion, tables and code blocks, and `implementation_plan.md` with `RequestFeedback` set, which is the approval gate (the built-in `Proceed` button). Both take inline selection comments.
- **Claude Code**: <a name='id/BlockNode:00E89SVEVG003' class='aperas-anchor aperas-id'></a> The tool is its native artifact, a Claude doc or artifact where the tool is available, and the chat and the `## Dashboard` where it is not, for proposals, summaries of the discussion and approval gates.
- **Where they are kept**: <a name='id/BlockNode:00E89SVEVG004' class='aperas-anchor aperas-id'></a> The user-facing artifacts (summaries, proposals, approval gates, anything the human reads that is not graph state) are kept in the harness's own folder for them. They are never kept in `/tmp`, in a scratch directory, or in the graph's `artifacts/`, which holds the Aperas artifacts, the graph's documents, written through the CLI.
  
  - **The folder of Claude Code**: <a name='id/BlockNode:00E89SVEVG005' class='aperas-anchor aperas-id'></a> `~/.claude/projects/<project>/artifacts/`, where `<project>` is the harness's slug of the working directory. The folder has no session hash, and the orchestrator creates it if it is not there.
  - **The folder of Antigravity**: <a name='id/BlockNode:00E89SVEVG006' class='aperas-anchor aperas-id'></a> Its conversation artifacts folder, `<appDataDir>/brain/<conversation-id>/`, where `other` and `implementation_plan.md` live.

### Threads <a name='id/BlockNode:00CR3X3N08004' class='aperas-anchor aperas-id'></a>

Each subagent has one thread, `artifacts/.threads/<role>.md` (`grapher.md`, `coder.md`), one per role while work is not parallel. A thread is a tree of topic (named by the user) > task (set by the orchestrator) > turn (one exchange with the orchestrator) > subturn. A topic is a concern the user names: usually one concern's artifact set, sometimes spanning concerns, or a batch of related tasks.

- **Subturns**: <a name='id/BlockNode:00E89SVGD0002' class='aperas-anchor aperas-id'></a> Every turn has subturns, at least one per batch of tool calls. The turn's Work line holds the approach in a single line and cannot hold the results, so each subturn records its batch's progress and reasoning and the essence of each tool result a later turn will need, written as it happens or at the end of the turn. A result left unrecorded is gone for every later turn, since the thread, not the chat, is what carries context forward.
- **Friction**: <a name='id/BlockNode:00E89SVGD0003' class='aperas-anchor aperas-id'></a> A subturn also records the friction it hit, which is any trouble in the turn: its own mistake, a tool-use problem, or a tool gap, with the workaround built, the call that failed or hung, or the retry and what changed. The grapher files a real tool gap under the tool's issue, and an own mistake or a tool-use problem stays in the task's freeflow.
- **Report entries**: <a name='id/BlockNode:00E89SVGD0004' class='aperas-anchor aperas-id'></a> The Report lists each friction as its own `Friction — <topic>` entry, and each open question as its own `Question — <topic>` entry. Sibling slugs derive from the lead-in, and two identical lead-ins collide and reject the whole write.
- **Bounded waiting**: <a name='id/BlockNode:00E89SVGD0005' class='aperas-anchor aperas-id'></a> Waiting is bounded the same way for every role. A turn that meets a command, service or process that does not answer stops after one minute in total, records it as a `Friction — <topic>` entry and ends with a `Question — <topic>` to the orchestrator. A subagent that finds the service down ends its turn without restarting it, because the orchestrator owns the service.
- **An insert that fails**: <a name='id/BlockNode:00EFQ5XYHR001' class='aperas-anchor aperas-id'></a> A role that cannot write its Work and Report (the service is stopped on its idle timer or busy, or the insert is refused) keeps the whole text as a file in the scratchpad with a Friction in it, and ends its turn with that text in its reply, naming the file. The orchestrator owns the service, so it inserts the text and zooms the view once the service answers; the role does not start the service, change a limit in the code or write to a scratch project, because a Report written elsewhere does not reach the orchestrator's view. The turn is complete only when the Report is in the thread, and this is a practice of the agreements and not a gap in them.

**Tier and persistence**: <a name='id/BlockNode:00CR3X3N08005' class='aperas-anchor aperas-id'></a> Threads are the lowest tier of the [citation gradient](#id/BlockNode:00CEA5Y5JG00G), so a thread cites upward and threads cite each other sideways, while nothing above the threads tier links into one, and promotion copies content upward rather than citing it. Their graph content persists to the threads graph of the project, `threads.<projectId>` in the gitignored `.threads/Apeiron`, outside the `.state/` of any mirror ([Thread persistence](treeview.md#id/BlockNode:00CR3WYRG8001), [The project graphs](packaging.md#id/BlockNode:00DB3874N8001)).

- **Size cap**: <a name='id/BlockNode:00E89SVHXR002' class='aperas-anchor aperas-id'></a> Every write to a thread checks it against a size cap and warns once the cap is reached, and the grapher then prunes it with an ordinary `remove`. The cap is configurable (`threadSizeCap` in `aperas.config.json`, or `APERAS_THREAD_SIZE_CAP`), 1000 by default, and read once at service start.

- **Folding**: <a name='id/BlockNode:00EBW0G8ZG001' class='aperas-anchor aperas-id'></a> A fold extracts a finished task's lasting content from its thread into the graph and leaves a stub in its place. Folding pairs with unfolding: the base is folded into the apex, and the stub unfolds back into what was extracted. The work is mostly reading each turn and little writing.
  
  - **Destinations**: <a name='id/BlockNode:00EBW0G8ZG002' class='aperas-anchor aperas-id'></a> Recurring patterns go to [`concepts.md`](../../concepts.aperas.prj/concepts.md), the document of the graph `concepts.aperas.prj` (address `aperas://concepts.aperas.prj/concepts.md`), open defects and gaps to `issues/`, and settled outcomes to design and history. Lessons go to `Lessons` > `From Aperas` in `concepts.md`, an unbounded tree.
  - **Lessons**: <a name='id/BlockNode:00EBW0G8ZR000' class='aperas-anchor aperas-id'></a> A lesson comes from the turns of a task, including a Friction that records the role's own mistake. Such a Friction is a lesson and not an issue, because it names no defect in the tool.
  - **Stub**: <a name='id/BlockNode:00EBW0G8ZR001' class='aperas-anchor aperas-id'></a> The folded task stays in the thread as a stub that links to what was extracted, and the stub unfolds into those destinations. What stays is not uniform, and it depends on what each part of the task yielded.
    
    - **A turn that yields a lesson**: <a name='id/BlockNode:00EBW0G8ZR002' class='aperas-anchor aperas-id'></a> It folds up into a sub-stub of its own, linked to the lesson.
    - **A chain of topics that yields nothing**: <a name='id/BlockNode:00EBW0G8ZR003' class='aperas-anchor aperas-id'></a> It leaves no stub at all.
    - **Topics that yield something together**: <a name='id/BlockNode:00EBW0G8ZR004' class='aperas-anchor aperas-id'></a> They fold into one stub.
  - **When a task is folded**: <a name='id/BlockNode:00EF9TJF60001' class='aperas-anchor aperas-id'></a> A task is folded when its lessons, issues, design and history already sit in the graph, confirmed by reading it, since a task has no mark of being finished and the finishing turn is worded differently from task to task. A task that returns adds a Turn beside its stub. This agreement replaces the check on a finishing `**Ask**`, which rested on a wrong assumption about the finishing turn; [the open issue on closed tasks](../issues/aperas-skill.md#id/BlockNode:00ECK4MJ38001) keeps what is undecided.
  - **When**: <a name='id/BlockNode:00EBW0G8ZR005' class='aperas-anchor aperas-id'></a> A task is folded once it meets the condition above, which its finishing turn is one occasion for and not the only one. The Grapher thread and the Coder thread are folded alike, and the Grapher does both.
  - **Links into the task**: <a name='id/BlockNode:00EBW0G8ZR006' class='aperas-anchor aperas-id'></a> Before a task's blocks go, every link into them from the content graph is repointed to the extracted destination, which the Grapher extracts first when it is missing. The cited blocks are not kept in place, and the origin gets an up link instead, which also keeps the citation direction.
  - **Backlog**: <a name='id/BlockNode:00EBW0G8ZR007' class='aperas-anchor aperas-id'></a> Tasks already in the threads fold in the order of size, small tasks first, in separate passes. The tasks of 100 blocks or fewer go first, and each very large task is a pass of its own over several turns.
  - **The turn that folds stays behind**: <a name='id/BlockNode:00EFSCA7TR001' class='aperas-anchor aperas-id'></a> The turn that folds a task is itself a turn of that task, so it cannot fold its own Ask, Work and Report while it writes them. They stay as the last Turn under the stub, the next fold of the topic takes them, and a task that only folds keeps its last Turn as the record that the fold happened.

### Profiles and view naming <a name='id/BlockNode:00CR3X3N08006' class='aperas-anchor aperas-id'></a>

Per platform `<p>` (`claude`, `antigravity`) there are three profiles: `<p>`, `<p>-grapher` and `<p>-coder`. Views facing the user are `<p>-<topic>`. Each thread carries two views, one from each side.

- **Thread views**: <a name='id/BlockNode:00E89SVKE0002' class='aperas-anchor aperas-id'></a> The orchestrator's views facing each subagent are `<p>-orchestrator-grapher` and `<p>-orchestrator-coder`. Each subagent's view facing the orchestrator is `<p>-grapher-orchestrator` or `<p>-coder-orchestrator`.

### Skill packaging <a name='id/BlockNode:00CR3X3N08007' class='aperas-anchor aperas-id'></a>

One shared base skill, working the graph, is loaded by every role, with one role skill each for orchestrator, grapher and coder that states only what that role writes, when it hands off, and how. The task loop itself lives in the base skill, so every role sees the whole sequence around its own turns, and each role skill details only its own.

- **Agent definitions**: <a name='id/BlockNode:00E89SVMX8002' class='aperas-anchor aperas-id'></a> Each subagent is an agent definition that preloads the base and its role skill: `.claude/agents/<name>.md` for Claude Code and `.agents/agents/<name>.md` for Antigravity. `aperas skill install` ships both by default and skips them with `--no-agents`, and a host that reads no agent directory gets the skills only.
- **Cited documents**: <a name='id/BlockNode:00E89SVMX8003' class='aperas-anchor aperas-id'></a> The documents a skill cites travel with it, in the skill's own `references/` folder. A skill then points only at files every project has, and none of its sentences needs an annotation saying the file exists upstream only.

### The callers of the CLI <a name='id/BlockNode:00D9XVS7J0001' class='aperas-anchor aperas-id'></a>

The skills write the command as `aperas <verb>`, and the default caller is the global bare `aperas`: a project that uses it, this repository included, changes nothing. Only a project that installs Aperas as a dependency and has a wrapper `./aperas` at its root calls that wrapper instead. The skill says which applies by looking at the project root: an executable `./aperas` there means the local caller, and none means the global `aperas`, which for this repository is the shim that runs the checkout's current source (see [Dev environment setup](packaging.md#id/BlockNode:00CVJH6930001)).

- **The wrapper**: <a name='id/BlockNode:00E89SVPCR002' class='aperas-anchor aperas-id'></a> `aperas init` writes it. It records the caller's directory in `APERAS_CWD` and then stands in the project root before it runs the local install (see [Configuration](packaging.md#id/BlockNode:00CDHSJQE8001)).
- **Same recipes**: <a name='id/BlockNode:00E89SVPCR003' class='aperas-anchor aperas-id'></a> The wrapper sets one environment variable, `APERAS_CWD`, for that exec only and never in the caller's shell, and the settings of the service live in `aperas.config.json`. The recipes are therefore the same for both callers and only the command name differs, and either caller finds its project by the walk-up from the caller's directory (see [The caller's directory](packaging.md#id/BlockNode:00DB269S4G001)).
- **The handshake**: <a name='id/BlockNode:00E89SVPCR004' class='aperas-anchor aperas-id'></a> The protection against the wrong caller is the handshake, not the skill. A service serves the graphs in its lock, and a client and a service of different graphs refuse each other whatever binary either runs (see [The service's identity and the handshake](packaging.md#id/BlockNode:00D9YRBH4G001)). The global `aperas` called in a local-install project is therefore at worst a version difference, shown by the staleness note.
- **Nothing else**: <a name='id/BlockNode:00E89SVPCR005' class='aperas-anchor aperas-id'></a> The agent definitions the installer writes and the first check of the skills carries this preference line and nothing more: no caller key in the config, no allow-list of installs, no version range.

### The multi-agent check <a name='id/BlockNode:00D9XVS7J0002' class='aperas-anchor aperas-id'></a>

The loop assumes separate contexts for the three roles, so the agent starts by checking whether it can dispatch subagents. When it cannot, as in the Antigravity IDE, it does not go on alone and carry the whole loop in one context: it stops and asks the user for a decision.

### The service agreement <a name='id/BlockNode:00D9XVS7J0003' class='aperas-anchor aperas-id'></a>

The service is the orchestrator's: a subagent that finds it down ends its turn without restarting it (see [Threads](#id/BlockNode:00CR3X3N08004)). What the orchestrator may do is graded by what it finds, as agreed with the user, and a kill is the step kept for the user's approval on a service that answers, because the service holds its writes in memory until its next flush and a kill loses the writes made since.

- **Idle stop**: <a name='id/BlockNode:00E89SVQW8002' class='aperas-anchor aperas-id'></a> A service stopped by its idle timer, with no process, is started at once with `aperas service start`, without asking.
- **Busy or not answering**: <a name='id/BlockNode:00E89SVQW8003' class='aperas-anchor aperas-id'></a> The service is read with `aperas service status` and reported to the user, and the orchestrator waits for the user's answer.
- **Hung**: <a name='id/BlockNode:00E89SVQW8004' class='aperas-anchor aperas-id'></a> The service stays `busy` or `starting` without answering for 15 continuous minutes, measured by repeated `aperas service status`. When those minutes pass without the user's answer, the orchestrator stops it (`aperas service stop`) or kills it by pid after checking that the command line of that pid is the service's, and reports the protective shutdown.
- **Live service**: <a name='id/BlockNode:00E89SVQW8005' class='aperas-anchor aperas-id'></a> One that answers is not killed, and a restart or kill of it is for the user to approve, because only the user knows what the restart interrupts.
- **`pkill -f`**: <a name='id/BlockNode:00E89SVQW8006' class='aperas-anchor aperas-id'></a> Not used, because it matches any process whose command line holds the pattern.

**No self-restart**: <a name='id/BlockNode:00E5E9B9GR001' class='aperas-anchor aperas-id'></a> A service never restarts or exits by itself when its fingerprint differs from the code on disk. The user refused it (2026-12-06), since it would take from the user the approval of a restart of a service that answers. The stale banner is the only effect of a differing fingerprint.

### The version of the skills <a name='id/BlockNode:00D9XVS7J0004' class='aperas-anchor aperas-id'></a>

The version of a skill has three places. A downstream project that patches its installed skills counts its patches in the third place (`4.8.1`, `4.8.2`), and the skills of this repository count their releases in the second place (`4.9.0`). A change made downstream that belongs to every project is taken in by raising the second place, so it reaches every project by `npm update aperas` and `aperas skill install --force`.

- **Project facts**: <a name='id/BlockNode:00E89SVTTR002' class='aperas-anchor aperas-id'></a> The project's own facts, such as its port or its run directory, are settings in `aperas.config.json` and not skill text (see [Configuration](packaging.md#id/BlockNode:00CDHSJQE8001)).
- **Reload after a compaction or a skill edit**: <a name='id/BlockNode:00E9ADQZRG001' class='aperas-anchor aperas-id'></a> A session reads a skill once, when it loads it, so a long session keeps the copy it loaded while the files move on. A compaction keeps the latest loaded copy but can cut it short at the tail. The orchestrator therefore calls the `Skill` tool for `aperas` and `aperas-orchestrator` after a compaction and after a verified skill edit, before its first graph write, because the tool reads the file on disk. After the checks of a skill-only task pass, the orchestrator tells the user that the skills changed and that a new session reads them fresh. Subagents and new sessions load from disk and are not affected.
- **A write carries no `--flush`; a flush runs at set points**: <a name='id/BlockNode:00E9EC8560001' class='aperas-anchor aperas-id'></a> Settled 2026-12-12. A flush rewrites each class file whole, so a flush on every write costs the size of the graph each time. The recipes of the skills therefore carry no `--flush`, and `aperas flush` runs at three points.
  
  - **When**: <a name='id/BlockNode:00E9EC8560002' class='aperas-anchor aperas-id'></a> Once before `git add`, once before the mirror is searched with `grep` (its files are stale until a flush), and once at the end of a turn, after the last write (the Report and its zoom).
  - **What else flushes**: <a name='id/BlockNode:00E9EC8560003' class='aperas-anchor aperas-id'></a> The service's timers (10 seconds for a content graph, 3 for the threads and views graphs) and its stop flush as before.
  - **What `--flush` is**: <a name='id/BlockNode:00E9EC8560004' class='aperas-anchor aperas-id'></a> The same sync, run for the one call, and nothing more; no recipe uses it.
  - **A refused flush**: <a name='id/BlockNode:00E9EC8560005' class='aperas-anchor aperas-id'></a> A flush refuses, and writes nothing, when a mirror file changed on disk since the service last read it. An agent reports the refusal to the orchestrator, which tells the user, and does not retry it or reach for `--clobber`, because a retry or a clobber would overwrite the change made outside the service.
