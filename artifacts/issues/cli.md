---
description: Seven open — `aperas check-links`'s runtime prefix, a misplaced insert anchor, the message of `update --text-only`, an unhandled `EPIPE`, the skill list of `--help`, an empty `show --text` and unknown flags accepted without a warning; see Resolved for the single `kg:insert` ordering bug that used to live here.
---

# CLI — Issues <a name='id/BlockNode:00CF2AEAX0001' class='aperas-anchor aperas-id'></a>

## Open Issues <a name='id/BlockNode:00CF2AEAX0002' class='aperas-anchor aperas-id'></a>

Seven are open: the runtime prefix of `aperas check-links`, a misplaced insert anchor, the message of `update --text-only`, an unhandled `EPIPE`, the skill list of `--help`, an empty `show --text`, and unknown flags accepted without a warning.

- **Old prefix of `check-links`**: <a name='id/BlockNode:00CR8XN9VG002' class='aperas-anchor aperas-id'></a> Still printed as `[ApeironNgn check-links]`, at all five sites of `packages/cli/src/kgCheckLinks.ts` (lines 44, 58, 61, 65, 79). Found by the grapher, reproduced by the orchestrator, 2026-09-27.
  
  - **Other commands**: <a name='id/BlockNode:00E800V240002' class='aperas-anchor aperas-id'></a> Every other `kgX.ts` file's runtime `console.log`/`console.error` prefix was already rewritten from `[ApeironNgn kg:X]` to `[aperas X]`. That matches [the `aperas` dispatcher covering every verb identically](../design/packaging.md#id/BlockNode:00CDGTZHSR005).
  - **Likely cause**: <a name='id/BlockNode:00E800V240003' class='aperas-anchor aperas-id'></a> This file's prefix had no `kg:` in it, which likely let it escape a pattern-based rename.
  - **Fix**: <a name='id/BlockNode:00E800V240004' class='aperas-anchor aperas-id'></a> Reword the five sites to `[aperas check-links]`, matching the convention every other command's runtime prefix already follows.
- **Misplaced insert anchor**: <a name='id/BlockNode:00CRCGZDT0001' class='aperas-anchor aperas-id'></a> The insert-transactionality fix covers a missing anchor but not a misplaced one. An anchor that resolves but is not a child of the given parent is still rejected late, in `insertOrderedChild` after the piped nodes are hydrated. Found 2026-09-27.
  
  - **The resolved fix**: <a name='id/BlockNode:00E800RPSG002' class='aperas-anchor aperas-id'></a> [Transactionality of `kg:insert`](#id/BlockNode:00CF2AEAX0003) is marked Resolved. It moved anchor *resolution* ahead of hydration, and it was verified only with a nonexistent anchor id.
  
  - **Repro**: <a name='id/BlockNode:00CRCGZDT0002' class='aperas-anchor aperas-id'></a> `cat item.md | aperas insert BlockNode:00CGJHDK68001 --after BlockNode:00CGJHDK68001` (the item passed as its own parent) failed with "insertOrderedChild: anchor … is not a child of …". It left the live parentless orphan `BlockNode:00CR6BD1X0001`, since tombstoned.
  - **Skill drift**: <a name='id/BlockNode:00CRCGZDT0003' class='aperas-anchor aperas-id'></a> The base skill's *`--after`/`--before` anchors* still says "Be aware this failure is not clean". That is stale against the Resolved issue for a missing anchor, and still true for a misplaced one.
- **Message of `update --text-only`**: <a name='id/BlockNode:00CRCH1DBR001' class='aperas-anchor aperas-id'></a> Always reads "overflow prepended, no reconciliation", even with zero overflow. The behavior is correct, since nothing gets reconciled away either way, and only the message is misleading. Found 2026-09-27.
  
  - **Cause**: <a name='id/BlockNode:00E800V4ER002' class='aperas-anchor aperas-id'></a> The CLI handler of `kgUpdate.ts` prints that message whenever the service's result has `reconciled: false`. It is not gated on whether any content actually followed the leading paragraph.
  
  - **Condition**: <a name='id/BlockNode:00E58AHEYR001' class='aperas-anchor aperas-id'></a> `UpdateResult` carries `reconciled` and, for a reconcile, its counts, but no count of prepended blocks. So the CLI cannot tell an empty overflow from a real one. Two paths return `reconciled: false`, read from the source on 2026-12-06.
    
    - **The `--text-only` branch of `updateNode`**: <a name='id/BlockNode:00E800V6XR002' class='aperas-anchor aperas-id'></a> It returns `reconciled: false` whatever the length of `overflow`.
    - **`runFolderUpdate`**: <a name='id/BlockNode:00E800V6XR003' class='aperas-anchor aperas-id'></a> An update of a FolderNode's frontmatter prints the same "--text-only: overflow prepended" line, even when `--text-only` was not passed. That path refuses any body and never prepends.
  - **Confirmed live**: <a name='id/BlockNode:00E800V4ER003' class='aperas-anchor aperas-id'></a> A bare single-line `--text-only` update against a disposable throwaway node printed the same message with nothing to prepend.
  - **Seen again**: <a name='id/BlockNode:00E58AHEYR002' class='aperas-anchor aperas-id'></a> 2026-12-06, on every `--text-only` update of a grapher turn. The children of each updated node were checked unchanged with `unfold`.
  - **Seen a third time**: <a name='id/BlockNode:00E8NFZ06R001' class='aperas-anchor aperas-id'></a> 2026-12-11, on 19 `--text-only` updates of rewrite Turn 33, none of which had overflow. The line is printed by `kgUpdate.ts` at line 495, for every call that is not reconciled, so a clean update reads like a fault.
  - **Closing condition**: <a name='id/BlockNode:00E58AHEYR003' class='aperas-anchor aperas-id'></a> The printed message matches what was done. A prepend is reported only when blocks were prepended, and a FolderNode update is not reported as `--text-only`.
  - **Fix directions**: <a name='id/BlockNode:00E8NFZ1V0001' class='aperas-anchor aperas-id'></a> Print the line only when overflow was prepended, which needs the count of prepended blocks in `UpdateResult`. Or print a line that holds in both cases, such as "text only, children kept".

- **Unhandled `EPIPE`**: <a name='id/BlockNode:00CVMP9N58001' class='aperas-anchor aperas-id'></a> Thrown by the CLI when its output pipe closes early. A command whose output is piped into a reader that stops early exits with an error. Found by the coder piping `aperas tree` into `head` and `grep`, reproduced by the grapher.
  
  - **Symptom**: <a name='id/BlockNode:00E800Y1XR002' class='aperas-anchor aperas-id'></a> `aperas tree discussion/aperas-skill.md | head -1` and `aperas unfold BlockNode:00CVMKAP28001 | head -1` both exit 1. They print Node's "Unhandled 'error' event … write EPIPE" stack trace on stderr, after the reader has already taken what it wanted. Reproduced 2026-10-02.
  - **Other verbs**: <a name='id/BlockNode:00E800Y1XR003' class='aperas-anchor aperas-id'></a> `aperas show`, `aperas backlinks` and `aperas check-links` did not fail the same way on the same pipe. Their output is small, which is not confirmed as the reason.
  - **Cause**: <a name='id/BlockNode:00E800Y1XR004' class='aperas-anchor aperas-id'></a> The throw comes from the plain `console.log` at `packages/cli/src/kgTree.ts:114`, which writes the whole result in one call. No `EPIPE` handler exists anywhere in `monorepo/packages`.
  - **Fix**: <a name='id/BlockNode:00E800Y1XR005' class='aperas-anchor aperas-id'></a> Handle the `error` event on `process.stdout` once, in the dispatcher `aperas.ts`, exiting quietly on `EPIPE` for every verb. The CLI has about 270 `console.log` sites, so a per-call-site guard would not hold.
- **Skill list of `--help`**: <a name='id/BlockNode:00CVMP9N5G000' class='aperas-anchor aperas-id'></a> Names two bundled skills where `aperas skill install` installs five. The top-level help is the one a first-time user reads, and it hides the three role skills that [Skill packaging](../design/aperas-skill.md#id/BlockNode:00CR3X3N08007) says ship together. Found by the coder during the v4.3 skill edit; filed 2026-10-02.
  
  - **Help text**: <a name='id/BlockNode:00E800Y49R000' class='aperas-anchor aperas-id'></a> `packages/cli/src/aperas.ts:53` describes `skill` as installing "this package's bundled skills (aperas, kg-doc-ingest)".
  - **Installed skills**: <a name='id/BlockNode:00E800Y49R001' class='aperas-anchor aperas-id'></a> `packages/cli/src/kgSkill.ts:25` lists `aperas`, `aperas-orchestrator`, `aperas-grapher`, `aperas-coder` and `kg-doc-ingest` in `SKILLS`. That file's own description at line 70 names all five.
  - **Fix**: <a name='id/BlockNode:00E800Y49R002' class='aperas-anchor aperas-id'></a> Reword the `aperas.ts` description to the five names, or build it from `SKILLS` so the two cannot disagree.
- **Empty `show --text`**: <a name='id/BlockNode:00D9W7Y758001' class='aperas-anchor aperas-id'></a> Low. Nothing was printed for a node whose stored title is its own id. Filed 2026-10-24, from the grapher's Turn 75, and not reproduced since.
  
  - **Symptom**: <a name='id/BlockNode:00D9W7Y758002' class='aperas-anchor aperas-id'></a> For the nodes `00D9S53MG8009` and `00D9TJHY0800B`, whose stored title is their own id, `aperas show <id> --text` printed nothing. `aperas show <id>` (the JSON) and the stored file held the text, and the grapher read them in the JSON. Seen while the working service held code older than the source on disk, when every command printed "Running code is stale".
  - **Check**: <a name='id/BlockNode:00D9W7Y758003' class='aperas-anchor aperas-id'></a> 2026-10-24, on the service started at 20:59 on current code (version 0.3.0). `aperas show <id> --text`, with the id bare or with the `BlockNode:` prefix, printed the full text for `00D9S53MG8009` (1,518 bytes), `00D9TJHY0800B` (265 bytes) and `00D9W5TYYG002` (868 bytes). The three titles are their own ids.
  - **Closing condition**: <a name='id/BlockNode:00D9W7Y758004' class='aperas-anchor aperas-id'></a> If it is seen again, record the command, the service's code state and the node, and find the cause. If it is not seen again, close it as not reproduced.
- **Unknown flags accepted**: <a name='id/BlockNode:00E80VJBXR001' class='aperas-anchor aperas-id'></a> Medium. `aperas update` takes a flag it does not know, such as `--dry-run`, without a warning and applies the write. Found by the grapher on 2026-12-10, in the rewrite of `issues/aperas-skill.md`.
  
  - **Symptom**: <a name='id/BlockNode:00E80VJBXR002' class='aperas-anchor aperas-id'></a> `aperas update <id> --dry-run` was run to preview a heading's text. `update` has no `--dry-run` flag, and it wrote the piped text to the heading with no message about the flag. The text was overwritten by the real one in the same turn.
  - **Risk**: <a name='id/BlockNode:00E80VJBXR003' class='aperas-anchor aperas-id'></a> A flag that reads as a safe preview performs a real write. Any misspelt flag is lost the same way, for example `--text-onyl`, which would replace the children that `--text-only` keeps.
  - **Fix**: <a name='id/BlockNode:00E80VJBXR004' class='aperas-anchor aperas-id'></a> Not yet implemented. Every verb refuses a flag it does not know, names it, and writes nothing.
- **Front matter of an artifact alone**: <a name='id/BlockNode:00E8911RJR001' class='aperas-anchor aperas-id'></a> No CLI verb changes only an `ArtifactNode`'s front matter, such as its `description`.
  
  - **Symptom**: <a name='id/BlockNode:00E8911RJR002' class='aperas-anchor aperas-id'></a> A front matter piped alone to `update` parses to no children. With `--text-only` it clears the artifact's `text`, and without it the reconcile tombstones every child of the artifact.
  - **Cause**: <a name='id/BlockNode:00E8911RJR003' class='aperas-anchor aperas-id'></a> `kgUpdate.ts` treats the piped body as the whole content of the target. `applyArtifactFrontmatter` writes `description` only on the same pass that sets `text`.
  - **Workaround**: <a name='id/BlockNode:00E8911RJR004' class='aperas-anchor aperas-id'></a> Pipe the front matter followed by the artifact's current `text` paragraph with `--text-only`. The paragraph becomes `text` again, no child is touched, and `description` is written.
  - **Fix**: <a name='id/BlockNode:00E8911RJR005' class='aperas-anchor aperas-id'></a> A path that writes the front matter alone, either a flag of `update` or a verb of its own, which leaves `text` and the children as they are.
  - **Source**: <a name='id/BlockNode:00E8911RJR006' class='aperas-anchor aperas-id'></a> Found by the grapher on 2026-12-11, while setting a `description` in the core engine task. Filed 2026-12-11.
- **`zoom` on a link id throws**: <a name='id/BlockNode:00EAS3KTB0001' class='aperas-anchor aperas-id'></a> Found 2026-12-14 by the coder's Turn 4 of http-api-v1, outside the part and not fixed.
  
  - **Symptom**: <a name='id/BlockNode:00EAS3KTB0002' class='aperas-anchor aperas-id'></a> `aperas zoom <link id> --view <view>` throws `node.toDisplayPath is not a function`. A later `aperas tree --view <that view>` threw `node.toPath is not a function` in the coder's first recording, so the root of the view seems to be left on the link.
  - **Cause**: <a name='id/BlockNode:00EAS3KTB0003' class='aperas-anchor aperas-id'></a> Seen only as far as the coder looked, and not confirmed: `runZoom` calls path methods on the node, and a `Link` has none.
  - **Wanted**: <a name='id/BlockNode:00EAS3KTB0004' class='aperas-anchor aperas-id'></a> `zoom` on a link either refuses with a message or roots the view on the link's target, and it never leaves a view that `tree` cannot render.
  - **Closing condition**: <a name='id/BlockNode:00EAS3KTB0005' class='aperas-anchor aperas-id'></a> A test zooms a view onto a link id and then renders the view with `tree --view`, and neither call throws. The golden file of the CLI's text has no case for it.
  - **Source**: <a name='id/BlockNode:00EAS3KTB0006' class='aperas-anchor aperas-id'></a> The coder's Turn 4 of http-api-v1 (part 3), 2026-12-14, a friction entry of its Report; the reproduction is the first line of the Symptom.
- **A move into an empty parent has no anchor**: <a name='id/BlockNode:00EBW5NBSR001' class='aperas-anchor aperas-id'></a> Found 2026-12-12 by the grapher's turn of scale-document, not fixed.
  
  - **Symptom**: <a name='id/BlockNode:00EBW5NBSR002' class='aperas-anchor aperas-id'></a> `aperas insert <node> --after <anchor>` and `--before <anchor>` are the only way to move a node, and both take the new parent from the anchor's parent. A parent with no children has no anchor, so a node cannot be moved into it.
  - **Workaround**: <a name='id/BlockNode:00EBW5NBSR003' class='aperas-anchor aperas-id'></a> Insert a temporary placeholder child with a pipe, move the node after it, and tombstone the placeholder, which stays behind as a tombstone.
  - **Wanted**: <a name='id/BlockNode:00EBW5NBSR004' class='aperas-anchor aperas-id'></a> A move names the parent, for example a flag that places the node as the first or last child of a given parent.
  - **Closing condition**: <a name='id/BlockNode:00EBW5NBSR005' class='aperas-anchor aperas-id'></a> A test moves a block into a parent with no children, with no placeholder and no tombstone left behind.
  - **Source**: <a name='id/BlockNode:00EBW5NBSR006' class='aperas-anchor aperas-id'></a> A friction entry of the grapher's turn of the task scale-document, 2026-12-12.
- **`aperas backlinks` takes one id**: <a name='id/BlockNode:00EBX2ZTJ0001' class='aperas-anchor aperas-id'></a> Found 2026-12-16 by the second pass that folded the threads, not fixed.
  
  - **Symptom**: <a name='id/BlockNode:00EBX2ZTJ0002' class='aperas-anchor aperas-id'></a> The command takes a single id and prints the links that target it. A fold has to find every link into every block of a task, so the pass called it once per block and made 258 calls.
  - **Wanted**: <a name='id/BlockNode:00EBX2ZTJ0003' class='aperas-anchor aperas-id'></a> A form that takes a list of ids, or a subtree root and so every block under it, and prints each link with the id of the block it targets.
  - **Closing condition**: <a name='id/BlockNode:00EBX2ZTJ0004' class='aperas-anchor aperas-id'></a> A test names a subtree and gets every link into any of its blocks from one call.
  - **Source**: <a name='id/BlockNode:00EBX2ZTJ0005' class='aperas-anchor aperas-id'></a> The second fold pass of the threads, 2026-12-16.
- **A write reports `1 changed` without naming the link**: <a name='id/BlockNode:00EBX2ZTM0001' class='aperas-anchor aperas-id'></a> Found 2026-12-16 by the second pass that folded the threads, not fixed.
  
  - **Symptom**: <a name='id/BlockNode:00EBX2ZTM0002' class='aperas-anchor aperas-id'></a> The line `Links: N resolved, N dangling, N changed.` that `insert` and `update` print says how many links were changed, and not which ones. After an insert that rewrote a link, the writer cannot tell from the output whether the change was the one it meant.
  - **Wanted**: <a name='id/BlockNode:00EBX2ZTM0003' class='aperas-anchor aperas-id'></a> The line names each changed link, with its old and new target, or a flag prints them.
  - **Closing condition**: <a name='id/BlockNode:00EBX2ZTM0004' class='aperas-anchor aperas-id'></a> A test inserts a block whose link is rewritten and finds the link named in the output.
  - **Source**: <a name='id/BlockNode:00EBX2ZTM0005' class='aperas-anchor aperas-id'></a> The second fold pass of the threads, 2026-12-16.
- **The thread-size warning still says to prune**: <a name='id/BlockNode:00EBX2ZTP0001' class='aperas-anchor aperas-id'></a> Found 2026-12-16 by the second pass that folded the threads, not fixed.
  
  - **Symptom**: <a name='id/BlockNode:00EBX2ZTP0002' class='aperas-anchor aperas-id'></a> When a thread passes its cap, the service warns `THREAD SIZE: ... prune finished tasks whose content has been promoted`. Since skills v4.13 the fold is the way a thread shrinks and the prune is a fallback, so the warning sends the reader to the fallback.
  - **Wanted**: <a name='id/BlockNode:00EBX2ZTP0003' class='aperas-anchor aperas-id'></a> The warning tells the reader to fold the finished tasks, and keeps the prune as the second step.
  - **Closing condition**: <a name='id/BlockNode:00EBX2ZTP0004' class='aperas-anchor aperas-id'></a> The test of the warning text names the fold, and the golden text file is updated with it.
  - **Source**: <a name='id/BlockNode:00EBX2ZTP0005' class='aperas-anchor aperas-id'></a> The second fold pass of the threads, 2026-12-16. The text is in `cliLines.ts`.

- **No command lists a block's links by target layer**: <a name='id/BlockNode:00EBX73GWR000' class='aperas-anchor aperas-id'></a> Found 2026-12-16 by the third pass that folded the threads, not fixed.
  
  - **Symptom**: <a name='id/BlockNode:00EBX73GWR001' class='aperas-anchor aperas-id'></a> A fold must tell the links that point into the content graph from those that stay inside the threads, and no verb prints a block's links with the layer of their targets. The design-links task of the grapher thread (Turns 1 and 2) read the mirror with a script to get them.
  - **Wanted**: <a name='id/BlockNode:00EBX73GWR002' class='aperas-anchor aperas-id'></a> A form of `show` or `backlinks`, or a verb of its own, that lists the outgoing links of a block or subtree with the layer (content, threads, views) of each target.
  - **Closing condition**: <a name='id/BlockNode:00EBX73GWR003' class='aperas-anchor aperas-id'></a> A test names a subtree and gets each link with its target layer from one call, without reading the mirror.
  - **Source**: <a name='id/BlockNode:00EBX73GWR004' class='aperas-anchor aperas-id'></a> The third fold pass of the threads, 2026-12-16, a friction entry of the grapher's turn on design-links.
- **No command makes content in a second mirror**: <a name='id/BlockNode:00EBX73GWR005' class='aperas-anchor aperas-id'></a> Found 2026-12-16 by the third pass that folded the threads, not fixed.
  
  - **Symptom**: <a name='id/BlockNode:00EBX73GWR006' class='aperas-anchor aperas-id'></a> There is no way to build graph content in a mirror other than the project's own. The result-shapes-survey task of the coder thread ingested files in a second project and copied its `Apeiron` directory in by hand.
  - **Wanted**: <a name='id/BlockNode:00EBX73GWR007' class='aperas-anchor aperas-id'></a> A command, or a flag on `ingest` and the write verbs, that targets another project or mirror and leaves the project's own graph untouched.
  - **Closing condition**: <a name='id/BlockNode:00EBX73GWR008' class='aperas-anchor aperas-id'></a> A test builds content in a second mirror through the CLI and finds the project's own mirror unchanged.
  - **Source**: <a name='id/BlockNode:00EBX73GWR009' class='aperas-anchor aperas-id'></a> The third fold pass of the threads, 2026-12-16, a friction entry of the coder's turn on result-shapes-survey.
- **List items that start with `Supersedes` collide on slug**: <a name='id/BlockNode:00EBZF5H88001' class='aperas-anchor aperas-id'></a> Found 2026-12-16 by the fifth pass that folded the threads, not fixed. Several list items under one heading whose text starts with `Supersedes` are given the same slug path, so a write that adds them is refused as a collision.
  
  - **Symptom**: <a name='id/BlockNode:00EBZF5H88002' class='aperas-anchor aperas-id'></a> The paragraphs of a skill delta that each open with a `Supersedes:` line, written under one heading, collide with each other. The workaround is a different leading word, or one wrapper block per entry.
  - **Wanted**: <a name='id/BlockNode:00EBZF5H88003' class='aperas-anchor aperas-id'></a> Either the slug of an item is taken from more than its first word, or the refusal names the colliding sibling and the way out.
  - **Closing condition**: <a name='id/BlockNode:00EBZF5H88004' class='aperas-anchor aperas-id'></a> A test inserts three sibling list items that start with `Supersedes: [` and finds them written, or refused with the sibling named.
  - **Source**: <a name='id/BlockNode:00EBZF5H88005' class='aperas-anchor aperas-id'></a> The fifth fold pass of the threads, 2026-12-16, a friction entry of the grapher's turn on the folded tasks of `scale`; the exact paragraphs were not kept, so the cause is not read from the code.

- **`run.mjs --case` skips the `before` of a service-suite test**: <a name='id/BlockNode:00EBZAYKSG001' class='aperas-anchor aperas-id'></a> Found 2026-12-16 in the fold of the threads, not fixed.
  
  - **Symptom**: <a name='id/BlockNode:00EBZAYKSG002' class='aperas-anchor aperas-id'></a> `run.mjs --case <name>` on a test of a service suite runs that test without its `before` hook, so the test fails or passes for the wrong reason.
  - **Wanted**: <a name='id/BlockNode:00EBZAYKSG003' class='aperas-anchor aperas-id'></a> A single case runs its suite's `before` (and `after`) as in a full run.
  - **Closing condition**: <a name='id/BlockNode:00EBZAYKSG004' class='aperas-anchor aperas-id'></a> A test with a `before` that sets state passes under `--case`.
  - **Source**: <a name='id/BlockNode:00EBZAYKSG005' class='aperas-anchor aperas-id'></a> The project-file-ops Coder, Turn 3, reported at the fold of the threads, 2026-12-16.
- **`remove` of a linked block warns once per link**: <a name='id/BlockNode:00EBZAYKSG006' class='aperas-anchor aperas-id'></a> Found 2026-12-16 in the fold of the threads, not fixed.
  
  - **Symptom**: <a name='id/BlockNode:00EBZAYKSG007' class='aperas-anchor aperas-id'></a> A `remove` of a block that others link to prints a broken-link warning for every link, so folding a task prints about a dozen warnings that are expected because the links are repointed in the same pass.
  - **Wanted**: <a name='id/BlockNode:00EBZAYKSG008' class='aperas-anchor aperas-id'></a> One summary line per remove that counts the links, or a flag that says the links are being repointed, so a real break is not lost among expected ones.
  - **Closing condition**: <a name='id/BlockNode:00EBZAYKSG009' class='aperas-anchor aperas-id'></a> A test removes a block with several links and finds one line that counts them.
  - **Source**: <a name='id/BlockNode:00EBZAYKSG00A' class='aperas-anchor aperas-id'></a> The fourth fold pass of the threads, 2026-12-16.
- **No text-search verb**: <a name='id/BlockNode:00ECKNZ1Z0001' class='aperas-anchor aperas-id'></a> Found 2026-12-17 in the release of 0.5.2, not fixed.
  
  - **Symptom**: <a name='id/BlockNode:00ECKNZ1Z0002' class='aperas-anchor aperas-id'></a> `aperas search` is an unknown command, and no other verb finds a block by its text. An agent that has a phrase and no id greps the mirror JSON (`<apeiron>/BlockNode.jsonld`) by script after a flush, which reads a stale file and returns raw records and not the tree position.
  - **Wanted**: <a name='id/BlockNode:00ECKNZ1Z0003' class='aperas-anchor aperas-id'></a> A verb that takes a text (or pattern) and an optional graph or subtree, and prints each matching block with its id, kind and path in the tree.
  - **Closing condition**: <a name='id/BlockNode:00ECKNZ1Z0004' class='aperas-anchor aperas-id'></a> A test searches for a phrase of a live block and gets its id and path from one call, with no flush and no mirror read.
  - **Source**: <a name='id/BlockNode:00ECKNZ1Z0005' class='aperas-anchor aperas-id'></a> The release of 0.5.2, 2026-12-17, where `aperas search` was tried and refused as an unknown command.
- **No verb deletes the projection file of a removed document**: <a name='id/BlockNode:00ECNCGKVG001' class='aperas-anchor aperas-id'></a> Open, filed 2026-12-17. `aperas remove <document>` tombstones the document and the projection file stays on disk until it is deleted by hand.
  
  - **Symptom**: <a name='id/BlockNode:00ECNCGKVG002' class='aperas-anchor aperas-id'></a> After a document is removed, for example when its content was moved into another graph, its old file under the projection folder remains.
  - **Decision**: <a name='id/BlockNode:00ECNCGKVG003' class='aperas-anchor aperas-id'></a> Not decided. A flag such as `remove --file` is a possible convenience, and it is not part of the fix of the move across graphs.
  - **Closing condition**: <a name='id/BlockNode:00ECNCGKVG004' class='aperas-anchor aperas-id'></a> A verb removes the projection file with the document, or the design says the file is deleted by hand.

- **A config change under a running service is refused with a text that names no restart**: <a name='id/BlockNode:00EEN0TEG0001' class='aperas-anchor aperas-id'></a> Open, filed 2026-12-20. Found 2026-12-17 by the Coder in a scratch project: the config of a running service got a second graph, and every command then refused.
  
  - **Symptom**: <a name='id/BlockNode:00EEN0TEG0002' class='aperas-anchor aperas-id'></a> `reload`, `service restart`, `service stop` and `tree` all refuse with a project-mismatch text that says the service serves another project and that `runtimeDir` or `httpPort` must be set. It does not say that the config changed or that a stop and a start are needed.
  - **What works**: <a name='id/BlockNode:00EEN0TEG8000' class='aperas-anchor aperas-id'></a> Put the old config back, run `aperas service stop`, put the new config in, run `aperas service start`. The service reads the list of graphs once, so `reload` cannot add a graph.
  - **Closing condition**: <a name='id/BlockNode:00EEN0TEG8001' class='aperas-anchor aperas-id'></a> The refusal says that the config changed since the service started and that a stop and a start of the service are needed.
- **`tsc --noEmit` reports one unused parameter in the service**: <a name='id/BlockNode:00EEN0TEG8002' class='aperas-anchor aperas-id'></a> Open, filed 2026-12-20. `tsc --noEmit -p packages/cli` reports `service.ts(135,38): 'req' is declared but its value is never read`, in `wordResolveRefusals`.
  
  - **Found**: <a name='id/BlockNode:00EEN0TEG8003' class='aperas-anchor aperas-id'></a> By the Coder in its Turns 4 and 7 of the concepts-graph task, before and after its changes, so it is not from them. `npm run verify` passes with it.
  - **Closing condition**: <a name='id/BlockNode:00EEN0TEG8004' class='aperas-anchor aperas-id'></a> `tsc --noEmit -p packages/cli` reports nothing, or the design says the check is not run.

## Sub-Parts <a name='id/BlockNode:00CF2AEAX0004' class='aperas-anchor aperas-id'></a>

The known parts of the CLI, and where the issues of each one currently live:

- **`packaging`**: <a name='id/BlockNode:00CF2AEAX0005' class='aperas-anchor aperas-id'></a> None open. See [Open Issues](packaging.md#id/BlockNode:00CDDVC8N0002).

## Pending Tasks <a name='id/BlockNode:00CF2AEAX0006' class='aperas-anchor aperas-id'></a>

None. The Task Breakdown is complete.

## Resolved <a name='id/BlockNode:00CF2AEAX0007' class='aperas-anchor aperas-id'></a>

- **Transactionality of `kg:insert`**: <a name='id/BlockNode:00CF2AEAX0003' class='aperas-anchor aperas-id'></a> A single call was not transactional, and it was fixed by resolving and validating the `--after`/`--before` anchor right after `rejectSlugPathCollisions`, before any of the piped markdown's top-level nodes are hydrated via `hydrateFromParsed`. A bad anchor is now rejected before anything is written, instead of after.
  
  - **Verification**: <a name='id/BlockNode:00E800YPV8002' class='aperas-anchor aperas-id'></a> An anchor-resolution failure was forced mid-`kg:insert`, with a nonexistent anchor id. A raw `BlockNode.jsonld` read after an explicit flush showed no orphan node, and the on-disk store's hash was unchanged from immediately before the attempt.
  - **Happy path**: <a name='id/BlockNode:00E800YPV8003' class='aperas-anchor aperas-id'></a> A follow-up insert with a valid anchor still succeeds, confirming the happy path is unaffected.
- **An item emptied by a list-as-text update was tombstoned by `remove`**: <a name='id/BlockNode:00E89WA4P8001' class='aperas-anchor aperas-id'></a> Resolved 2026-12-11 by the verb `aperas revive` and the warning in the skills. `update --text-only` and the engine did as specified, so the defect was the missing warning and the missing way back.
  
  - **Symptom**: <a name='id/BlockNode:00E89WA4P8002' class='aperas-anchor aperas-id'></a> A paragraph item of `design/aperas-skill.md`, `BlockNode:00CEA5Y5JG006`, was tombstoned on 2026-12-10 at 20:18:51Z with its five new children live, and no verb could bring it back.
  - **Evidence**: <a name='id/BlockNode:00E89WA4P8003' class='aperas-anchor aperas-id'></a> The first update piped a numbered item with sub-items into the existing item. A piped list is children, so `update --text-only` took no text for the item, prepended the whole list raw as new children, and left the item textless. A `remove` of the six overflow children then emptied the item, and `tombstoneEmptiedContainers` tombstoned it in the same write, as [A removed node leaves its container](../design/core.md#id/BlockNode:00D24N87T000R) says; a body-less move put it back among the children of its parent, but `tombstonedAt` stayed set.
  - **Way back**: <a name='id/BlockNode:00E89WA4P8004' class='aperas-anchor aperas-id'></a> `aperas revive <id> [--after <sibling>]` clears `tombstonedAt` and `formerParent` and lists the block again, as [No revive operation](core.md#id/BlockNode:00CN1PT1B0001) asked in part. The block `BlockNode:00CEA5Y5JG006` was restored on 2026-12-11 with `aperas revive BlockNode:00CEA5Y5JG006 --after BlockNode:00CEA5Y5JG005`, after `refresh:built` and a restart.
  - **Cause and fix**: <a name='id/BlockNode:00E89WA4P8005' class='aperas-anchor aperas-id'></a> The fault was no engine defect: the skills did not warn that a piped list is never an item's text, and no verb undid a removal. The fix is the verb and two lines of the skills, one in `references/mechanics.md` where `--text-only` is described and one in the grapher skill's Prune text. `remove` still tombstones an item it empties, by design.
  - **Source**: <a name='id/BlockNode:00E89WA4P8006' class='aperas-anchor aperas-id'></a> Found by the grapher on 2026-12-11 while rewriting `design/aperas-skill.md`, and filed that day as a fault of `update --text-only`. Corrected the same day, after a survey of the code, to the cause above.
