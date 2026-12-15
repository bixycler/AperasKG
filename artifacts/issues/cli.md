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
