---
description: How the repository's tests are organised and run so that a change is checked in seconds and a commit in under a minute: standalone scripts in groups, suites as compound scripts, tiers as suites, one process per file.
---

# Testing — Design <a name='id/BlockNode:00D1D5F63R001' class='aperas-anchor aperas-id'></a>

How the repository's tests are organised and run, so that a change is checked in seconds and a commit in under a minute: standalone scripts in groups, suites as compound scripts, tiers as suites, one process per file.

## Context <a name='id/BlockNode:00D1D5F63R002' class='aperas-anchor aperas-id'></a>

The decision this design records and the issue it answers.

- **Discussion**: <a name='id/BlockNode:00D1DBFQER001' class='aperas-anchor aperas-id'></a> [Decision — the test redesign is settled](../discussion/aperas-skill.md#id/BlockNode:00D1D2MKVR001) — the decision this design records. The Freeflow it sits in holds the later verification of the build and the answers that settled the open points.

- **Issues**: <a name='id/BlockNode:00D1D5F63R003' class='aperas-anchor aperas-id'></a> [Verify emergency](../issues/core.md#id/BlockNode:00D1BAT6Q0001) — the issue this design answers, resolved by the suites it describes. The earlier full `npm run verify` took about 24 minutes, and [the earlier slowdown entry](../issues/core.md#id/BlockNode:00CJ0202MG001) and [its resolved "why" entry](../issues/core.md#id/BlockNode:00CJ0HX2Y0000) record the same cost at about 5 minutes.

## Status of claims <a name='id/BlockNode:00D1D5F640000' class='aperas-anchor aperas-id'></a>

Each claim below carries one of four marks.

- **measured**: <a name='id/BlockNode:00D1D5F640001' class='aperas-anchor aperas-id'></a> Observed in a recorded run, with the number given. Every measurement is one sample unless stated; machine load was not controlled.
- **read**: <a name='id/BlockNode:00D1D5F640002' class='aperas-anchor aperas-id'></a> Taken from reading code or from a reasoned reading of measurements; not tested directly.
- **built**: <a name='id/BlockNode:00D1DBCA98001' class='aperas-anchor aperas-id'></a> Exists in the source tree under `monorepo/packages/cli/src/tests/` and was read there. A built claim that also gives a number from a run carries *built, measured*, and the numbers keep the one-sample rule above.
- **designed, not built**: <a name='id/BlockNode:00D1D5F640003' class='aperas-anchor aperas-id'></a> Decided, with no code yet.

## The problem <a name='id/BlockNode:00D1D5F640004' class='aperas-anchor aperas-id'></a>

Why the earlier suite took about 24 minutes, what is shown about the cause, and the remedy that landed for the service.

The earlier suite, `verify.ts` (deleted), ran 26 numbered steps as one function in one process, against a store loaded with the real mirror. The store held about 48,000 quads *(measured)* in a 5 MB `Apeiron/` directory *(read)*. The 26 steps are read from the step headers in the deleted file.

One full run took 1,434 s, about 24 minutes at roughly 100% CPU. Steps 7, 9c, 10 and 11 took 649, 203, 188 and 202 s *(measured)*.

A still earlier split into `verify.ts` and `verifyExtended.ts` brought the run to about 42 s, and it had grown again *(measured, then reported by the user)*.

What is shown about the cause: <a name='id/BlockNode:00D1D5F640005' class='aperas-anchor aperas-id'></a>

- **The steps are cheap, the process is not**: <a name='id/BlockNode:00D1D5F640006' class='aperas-anchor aperas-id'></a> The same work inside `verify.ts` costs minutes, so the cost comes from running it in one long process against the real-size store, not from the steps *(read, from the measurements below)*.
  
  - Copies of steps 1 to 5f and 8 to 9c on an empty scratch store ran in 232 ms of step time *(measured)*.
  - Steps 13 and 14 ran in 78 ms *(measured)*.
  - The link-refusal chain (5g and 13), as its own file on a tiny store, ran in 0.70 s for the whole run *(measured)*.
- **The slow steps are repeated full garbage collections that free almost nothing**: <a name='id/BlockNode:00D1D5F640007' class='aperas-anchor aperas-id'></a> In every slow step Mark-Compact time was 70 to 87% of the step time *(measured, two runs each cut at 180 s; max resident set 1.39 GB and 1.29 GB)*.
  
  - 849 of 895 Mark-Compacts in one run and 1,041 of 1,088 in the other freed 5 MB or less from a heap of about 230 to 450 MB.
  - Each pause took about 150 to 290 ms.
- **A pause between steps stops it in some steps and not in others**: <a name='id/BlockNode:00D1D5F640008' class='aperas-anchor aperas-id'></a> A 50 ms timer between steps made steps 5, 5d and 5f much faster, and step 3 and step 5g did not improve *(measured, one sample per variant)*.
  
  - Step 5 took 17.0 s with no yield, 23.1 s with a bare `setImmediate`, and 1.6 s after a 50 ms timer.
  - With `--trace-gc`, step 5d fell from 54.6 s to 1.9 s and step 5f from at least 34 s (cut off) to 9.5 s.
  - Step 3 took 13.6 s against 15.5 s, and step 5g did not finish in 125 s.
- **The suspected trigger is external memory**: <a name='id/BlockNode:00D1D5F640009' class='aperas-anchor aperas-id'></a> V8 starts a full collection when memory held outside its heap, here the WebAssembly memory of the store, has grown past a limit *(read, not tested)*.
  
  - The collection cannot lower that memory, because the wasm side is released by a later callback, and a pause lets the callbacks run.
  - The earlier scan test showed that `free()` on the quads leaves external memory flat.
- **The same data costs about thirteen times more in a process that has already worked**: <a name='id/BlockNode:00D1EG6N6R001' class='aperas-anchor aperas-id'></a> A copy of the real mirror (55,968 quads, 0 dangling references) rehydrated in 2.8 s in a fresh process, which then dehydrated it in 24.3 s *(measured, one run)*. The cost is state built up in the process, not the data. The dehydrate, which scans the store, leaves the wrappers that slow the next rehydrate *(read)*.
  
  - A second fresh process rehydrated the dehydrated directory in 2.9 s.
  - The same directory took 37.8 s to rehydrate in a process that had already rehydrated and dehydrated.
- **Not shown**: <a name='id/BlockNode:00D1D5F64000A' class='aperas-anchor aperas-id'></a> The cause of the cost in steps 3 and 5g, and the cost of steps 7, 9c, 10 and 11 under the same tracing, which no run reached.

The service holds the same store in one long-lived process and cannot be split by process. The remedy that landed is releasing the quads: every read of the store frees its wasm objects at the root as soon as the value is read (commit `d794060`).

On a copy of the mirror, a dehydrate of both mirrors fell from 33 to 38 s to 2.5 to 3.8 s (3 samples), and the live service answered 17 s after its start at 379 MB resident (one sample) *(built, measured)*.

That the service's memory stays flat over a long run is not shown, and a pause is not part of this design *(open; see Open points)*.

## Architecture <a name='id/BlockNode:00D1D5F64000C' class='aperas-anchor aperas-id'></a>

Tests are standalone files in groups, suites list them and make the tiers, a runner runs each file in its own process, and fixtures keep every test off the real mirror.

### Scripts and groups <a name='id/BlockNode:00D1D5F64000D' class='aperas-anchor aperas-id'></a>

- **A test is a file**: <a name='id/BlockNode:00D1D5F64000E' class='aperas-anchor aperas-id'></a> A file `<name>.test.ts` runs in its own process *(built)*.
  
  - A chain whose steps pass state to the next is one ordered file, such as `ingest/chain.test.ts`, `links/refusals.test.ts` and `store/dangling-unfolds.test.ts`.
  - The numbered steps of the earlier suite, 1 to 22, are all standalone files in the groups below; a chain is split into self-contained cases only where it pays.
- **A group is a subdirectory**: <a name='id/BlockNode:00D1D5F64000F' class='aperas-anchor aperas-id'></a> A group is a subdirectory of `monorepo/packages/cli/src/tests/` other than `suites/` and `support/` *(built)*.
  
  - `--group <area>` runs the files in it; several groups may be given separated by commas, and with `--suite` the run holds the files in both.
  - The groups are `commands`, `corpus`, `differential`, `engine`, `folder`, `gc`, `ingest`, `linking`, `links`, `lookups`, `migrate`, `mirror`, `parse`, `prompt`, `rehearsal`, `runner`, `service`, `shell`, `smoke` and `store`.
- **Two verifiers stay as functions of a store**: <a name='id/BlockNode:00D1D5F64000G' class='aperas-anchor aperas-id'></a> `verifyLinkRefusals.ts` and `verifyDanglingUnfolds.ts` stay in `monorepo/packages/cli/src/` *(built)*.
  
  - `links/refusals.test.ts` and `store/dangling-unfolds.test.ts` call them on a tiny fixture store, and `corpus/dangling-unfolds.test.ts` calls the second on a copy of the real mirror.
  - Each can also be run on its own: <a name='id/BlockNode:00E8N2T6DG002' class='aperas-anchor aperas-id'></a> the first on a scratch store, the second on a copy of a real `Apeiron/` directory.
  - The earlier suite's files, `verify.ts`, `verifyExtended.ts` and `verifySupport.ts`, no longer exist.

### Suites and tiers <a name='id/BlockNode:00D1D5F64000H' class='aperas-anchor aperas-id'></a>

A suite lists test files, the tiers are suites, and each suite carries a budget that is only a warning line.

- **A suite is a small compound script**: <a name='id/BlockNode:00D1D5F64000J' class='aperas-anchor aperas-id'></a> `suites/<name>.suite.mjs` lists test files and other suites and does nothing else *(built)*.
  
  - The form is `export default defineSuite(import.meta.url, [paths], budgetSeconds?)`, with the paths relative to the suite.
  - The optional budget is the wall time in seconds the suite promises to finish within; the reporter warns only past it, and a suite with no budget never warns.
  - The runner imports a suite to get its list and never imports a member, because importing would put the members in one process and bring the build-up back.
  - A suite run on its own (`node suites/commit.suite.mjs`) hands itself to the runner, which runs each member in its own process.
  - A missing member or a cycle exits 2; there is no header line in a test file and no central manifest.
- **A test file in no suite is a warning, not a failure**: <a name='id/BlockNode:00D1DBEMC0001' class='aperas-anchor aperas-id'></a> On every run the runner compares the test files on disk (outside `support/` and `suites/`) with the union of the files every suite resolves to, and prints one `warning:` line naming the files in no suite. There is no `all` suite file to keep in step. *(built)*
- **The tiers**: <a name='id/BlockNode:00D1D5F64000K' class='aperas-anchor aperas-id'></a> Each tier is a suite *(built)*.
  
  - **Per change**: <a name='id/BlockNode:00D1D5F64000M' class='aperas-anchor aperas-id'></a> `npm run verify -- --group <area>` for the area touched, then `npm run verify -- --suite essential`, in seconds. They are two runs, because `--group` with `--suite` selects the files in both. *(built)*
  - **`essential`**: <a name='id/BlockNode:00D1D5F64000N' class='aperas-anchor aperas-id'></a> The few-seconds set for every change, with a budget of 5 s *(built, measured; one run, by the orchestrator, and two later)*.
    
    - **Members**: <a name='id/BlockNode:00E8N2TKD0001' class='aperas-anchor aperas-id'></a> The cheapest and most central file of each group, each on a tiny store or none: `parse/ast.test.ts`, `parse/linkDestinations.test.ts`, `parse/linkFilter.test.ts`, `ingest/chain.test.ts`, `folder/folders.test.ts`, `store/fixture.test.ts`, `mirror/roundtrip.test.ts`, `gc/collection.test.ts`, `links/refusals.test.ts`, `engine/boundary.test.ts`, `linking/anchors.test.ts` and `commands/render.test.ts`.
    - **Figures**: <a name='id/BlockNode:00E8N2TKD0002' class='aperas-anchor aperas-id'></a> With 10 files, 74 cases ran in 3.6 s wall at a load average of 0.6; since then 3.5 s at a load average of 4.6 to 8.1 (the Coder, 2026-10-24) and 3.9 s (the orchestrator, 2026-10-24, load not recorded).
    
    - **The filter test, 2026-12-09 (Batch 20)**: <a name='id/BlockNode:00E7EMPR60001' class='aperas-anchor aperas-id'></a> `parse/linkFilter.test.ts` is a member of `essential`, and the suite's case count and time were not measured again after it was added *(built; not timed)*.
      
      - The test is pure and takes 43 forms of link and non-link text.
      - It checks that the filtered read of a text gives the same occurrences as the full parse, and that two filters made too tight on purpose are caught.
  - The `commit` suite has a budget of 60 s and lists `essential` and every other test file of the engine and the service that runs on a tiny store *(built, measured; the groups of commands, ingest, links, linking, parse, folder and prompt moved to `graphops` on 2026-12-15)*.
    
    - **What it leaves out**: <a name='id/BlockNode:00E8N358T0001' class='aperas-anchor aperas-id'></a> The corpus, the seeded model files, the runner's own test, the rehearsal and the smoke list of the cutover, the tests that run Python or start a service of their own (`differential/`), and the files of `service/` that start, stop and inspect services. They are in `models`, `service`, `servicestate`, `caches`, `tools`, `cutover`, `processes` and `differential`.
    - **What it holds**: <a name='id/BlockNode:00E8N358T0002' class='aperas-anchor aperas-id'></a> The fast engine files and the files of the groups below, except the groups that moved to `graphops` (the eight files that `essential` needs stay).
      
      - `engine/schema` to `engine/embeddedOrdered`, and `engine/boundary` through `essential`.
      - The files of `mirror/` (with the reader of the settings, `settings`), `lookups/maps`, `store/`, `links/`, `linking/`, `folder/ghost` and `prompt/removalPrompt`.
      - `commands/` (with `skillInstall`; `commands/init` is in `processes`).
      - The operation files of `service/` (`flush`, `ops`, `refusal`, `refusalLength`, `refusedLeavesNothing`, `noGraph`, `splitCharacter` and `splitRequest`; `service/noGraph` is in `processes`) and `service/mirrorLockRules`.
      - `shell/db`, `shell/version`, `shell/buildPlan`, and `runner/suites.test.ts`, which fails when a test file is in none or in two of `commit`, `graphops`, `models`, `service`, `servicestate`, `tools`, `cutover`, `processes` and `differential`.
    - **Latest figures**: <a name='id/BlockNode:00E8N358T0008' class='aperas-anchor aperas-id'></a> 1,550 cases in 42.2 s of its 60 s budget (the orchestrator, 2026-12-14, after parts 1 and 2 of step 4 of the scale work), and `--help` lists 122 files now. *(built, measured)*
    - **The figures after the three steps of the scale work, 2026-12-14**: <a name='id/BlockNode:00EAJ5NZ0R001' class='aperas-anchor aperas-id'></a> `npm run verify` ran `commit` 1,509 of 1,509 cases in 41.9 s of 60, `processes` 28 of 28 in 22.3 s of 30 and `caches` 13 of 13 in 15.6 s of 25 (the orchestrator). The suites `service` (70 cases, 26.3 s of 29) and `servicestate` (35 cases, 23.0 s of 26) took the new service tests in `caches` and keep their slack, and the `cutover` suite has one failure, `smoke/cutoverSmoke.test.ts`, that is not from these steps and is filed as an issue.
    - **The tests of the HTTP API and the figures, 2026-12-14**: <a name='id/BlockNode:00EAM4V0M8001' class='aperas-anchor aperas-id'></a> Parts 1 and 2 of step 4 added four files to `commit`, 41 cases in all, and the suite took 42.2 s of its 60 s (1,550 of 1,550 cases, the orchestrator), with `processes` 28 of 28 in 21.5 s of 30 and `caches` 13 of 13 in 14.2 s of 25. They did not fit in `service`, which stands at 28.8 s of its 29 s.
      
      - **In the group `service`**: <a name='id/BlockNode:00EAM4V0M8002' class='aperas-anchor aperas-id'></a> `service/httpApiHandler.test.ts` (22 cases) is the pure file over the route table with a fake `callOp`: routes and operations in step, the two scopes, the fixed fields, the envelope, the codes, the body limit, the wait in the queue, the Host and Origin checks and the files of a graph that is not the default one. `service/httpApiService.test.ts` (11 cases) runs a real service over TCP and over the unix socket with the token and the Bearer secret.
      - **In the group `mirror`**: <a name='id/BlockNode:00EAM4V0M8003' class='aperas-anchor aperas-id'></a> `mirror/pathScope.test.ts` (5 cases) tests the path scope of the resolver and the address code, and `mirror/httpApiSettings.test.ts` (3 cases) the keys `httpBind`, `httpSecret`, `httpBodyLimitMb` and `httpQueueWaitSeconds` and their environment variables.
      - **Changed**: <a name='id/BlockNode:00EAM4V0M8004' class='aperas-anchor aperas-id'></a> `linking/linkStatusVersion.test.ts` has a new hash for the files it reads, recorded under the same version 1, since no scope is set in a sweep.
    - **Earlier figures**: <a name='id/BlockNode:00E8N358T0009' class='aperas-anchor aperas-id'></a> Newest first, each with the files and cases of its time. *(built, measured)*
      
      - 113 files, 1,480 cases: <a name='id/BlockNode:00EAJ5ME80001' class='aperas-anchor aperas-id'></a> about 42 s of its 60 s budget (the orchestrator, 2026-12-11), before the tests of the three steps of the scale work.
      
      - 74 files, 1197 cases: <a name='id/BlockNode:00E8N358T000A' class='aperas-anchor aperas-id'></a> 44.1 s wall (the orchestrator's re-timing that closed step 3b of Batch 17, 2026-12-06, from `monorepo/`, one suite after another, at a load of 2.65 on 4 cores rising to 6.18), with 15.9 s inside the budget, and 50.8 s after the switch of 2026-10-29, under a load of 2 to 5.
      - 70 files, 1123 cases: <a name='id/BlockNode:00E8N358TG000' class='aperas-anchor aperas-id'></a> 32.5 s wall (the Coder's Turn 67 and the orchestrator's check of it, 2026-10-25, load not recorded), 27.5 s inside the budget, after the move of the service files.
      - Before that move, 1149 cases in 56.0 s at a load average of 1.3 (the orchestrator, 2026-10-25), the `init` test alone adding about 9 s.
      - 73 files, 1121 cases, before the tests of steps 1 and 2 of Batch 17: 45.0 s wall (the orchestrator, 2026-10-24, load not recorded), 15 s inside the budget, and 42.9 s (the Coder, 2026-10-24), after the fix of the insert link resolution and of the `differential` flake.
      - On the way there, 1098 cases in 39.7 s and 1109 cases in 43.6 s (the orchestrator's checks of the Coder's Turns 56 and 57), the six new files being `shell/version.test.ts`, `service/status.test.ts`, `shell/buildPlan.test.ts`, `service/noGraph.test.ts`, `service/refusalLength.test.ts` and `links/pathLinks.test.ts`.
      - 67 files, 1084 cases: <a name='id/BlockNode:00E8N358TG004' class='aperas-anchor aperas-id'></a> 41.0 s wall at a load average of 5 to 10 (the orchestrator, 2026-10-24) and 40.3 s at 4.6 to 8.1 (the Coder, 2026-10-24); the Coder's 10 runs alone and 10 under a deliberate load took 21 s to 65 s, and the orchestrator ran it three times.
      - 66 files, 1080 cases: <a name='id/BlockNode:00E8N358TG005' class='aperas-anchor aperas-id'></a> 29.2 s wall (the orchestrator, 2026-10-23, load not recorded) and 29.3 s (the Coder), after the fix of the refused commands. The 66 are the 64 before and the two files `commands/refusedLeavesNothing.test.ts`, 12 cases, and `service/refusedLeavesNothing.test.ts`, 2 cases, and the 1080 include 14 and 4 more in `shell/db.test.ts`.
      - 64 files, 1062 cases: <a name='id/BlockNode:00E8N358TG006' class='aperas-anchor aperas-id'></a> 28.2 s wall (the orchestrator, 2026-10-23, load not recorded) and 28.5 s (the Coder), after the fix of the port defect of the service.
      - 63 files, 1059 cases, before `service/port.test.ts` (3 cases): <a name='id/BlockNode:00E8N358TG007' class='aperas-anchor aperas-id'></a> 29.9 s wall (the orchestrator, 2026-10-23, load not recorded); the orchestrator's runs were 29.9 s and 29.6 s, and the Coder had 5 of 5 runs after the fix of the port flake.
      - 61 files, 1052 cases, before the two files `service/splitCharacter.test.ts` and `service/splitRequest.test.ts`: <a name='id/BlockNode:00E8N358TG008' class='aperas-anchor aperas-id'></a> 37.4 s wall at a load average of 5 to 7 (the orchestrator) and 32.8 s at 4 to 6 (the Coder).
      - 1047 cases, before the five tests of `service/busy.test.ts`: <a name='id/BlockNode:00E8N358TG009' class='aperas-anchor aperas-id'></a> 23.0 s at 3 to 4 (the orchestrator) and 27.2 s (the Coder).
    
    - **Decided, 2026-12-06 (the orchestrator, non-design), the split of `commit`**: <a name='id/BlockNode:00E5EM2KK0001' class='aperas-anchor aperas-id'></a> The suite sat at 53.4 s of its 60 s at 1337 cases after piece 7 of Batch 16, and each piece of that batch added about 3 s, so it is split now and not at the next breach.
      
      - The coder's Turn 10 (2026-12-06) built the split: <a name='id/BlockNode:00E8N35CVG001' class='aperas-anchor aperas-id'></a> `commit` runs without `service/noGraph.test.ts` and `commands/init.test.ts`, which are the new `processes` suite, and `runner/suites.test.ts` keeps its rule that a test file is in exactly one suite.
      - `commit` is 1317 cases in 31.8 s and `processes` 20 cases in 15.1 s, the same 1337 together.
      - `npm run verify` runs `commit` and then `processes`, each reported against its own budget, so that a forgotten suite cannot hide (decided by the orchestrator, non-design; built by the coder's Turn 11, 2026-12-06: `commit` 1317 of 1317 in 32.3 s of 60 s and `processes` 20 of 20 in 16.5 s of 30 s, the orchestrator's run).
    - **The write-check test and the figures, 2026-12-09 (Batch 20)**: <a name='id/BlockNode:00E7EMPWP8001' class='aperas-anchor aperas-id'></a> `linking/writeCheck.test.ts` is in `commit` *(built, measured; loads not recorded)*.
      
      - It runs each kind of write under `record` and compares the findings of the write check with the full check of the artifact, and it times a thread of 1,501 blocks.
      - After it, with 3 new files, `commit` ran 1,366 of 1,366 cases in 32.5 s (the orchestrator) and 33.2 s (the coder), inside the 60 s budget.
      - `processes` ran 25 of 25 in 19.6 s (the orchestrator) and 21.1 s (the coder), inside its 30 s.
      - The `service` suite (100 cases) passed after the last service change.
    - **The instrumentation tests and the figures, 2026-12-09**: <a name='id/BlockNode:00E7EZJNX8001' class='aperas-anchor aperas-id'></a> `service/perfAccount.test.ts` (the account, the two writers, rotation, trim and the cost) is in `commit`, and `service/perfLog.test.ts`, which starts a service, is in `processes`, not in `service` *(built, measured; loads not recorded)*.
      
      - `perfLog` is not in `service`, because that suite was at 37.9 to 38.8 s of its 40 s without it and 40.6 to 41.1 s with it.
      - The coder's run of `commit` was 36.3 s of 60 and `processes` 20.1 s of 30.
      - The orchestrator's `commit` was 1,376 of 1,376 in 35.2 s and `processes` 28 of 28 in 26.6 s.
      - Both `processes` and `service` were watch items, and `service` was not split then (it is split now, see the entry of 2026-12-11 below).
      - The bounds of the cost case are loose by a factor of 100 so as not to flake under load, so they do not catch a small regression.
    - **The slug-guard test and the figures, 2026-12-09 (Batch 21)**: <a name='id/BlockNode:00E7FNSWN0001' class='aperas-anchor aperas-id'></a> `linking/slugGuard.test.ts` is in `commit` *(built, measured; loads not recorded)*.
      
      - It keeps the old slug-path scan as the oracle and checks that insert, update and ingest give the same refusal and the same text as before.
      - It checks that a move into another parent, a retype and a rename refuse a collision, and that the index of anchor names follows every write and is rebuilt on open.
      - With it `commit` ran 1,387 of 1,387 cases in 38.8 s (the orchestrator) and 36.9 s (the coder), inside the 60 s budget.
      - `processes` ran 28 of 28 in 23.0 s (the orchestrator) and 21.9 s (the coder), inside its 30 s; both suites are watch items.
    - **The dead-id test and the figures, 2026-12-09**: <a name='id/BlockNode:00E7G1NE6G001' class='aperas-anchor aperas-id'></a> `linking/integrityFindings.test.ts`, already in `commit`, has a new case *(built, measured; load not recorded)*.
      
      - It checks that a dead id named by a stored Link and by the text of the same block is reported once, among the dead ids, by the graph sweep and by the artifact sweep.
      - With it `commit` ran 1,388 of 1,388 cases in 41.7 s and `processes` 28 of 28 in 21.9 s (the orchestrator), inside their budgets of 60 s and 30 s.
    - **The write-cost tests and the figures, 2026-12-10**: <a name='id/BlockNode:00E87N1DQR001' class='aperas-anchor aperas-id'></a> Seven new test files came with the trace, the cheaper flush and the six write cuts, all in `commit` *(built, measured; loads not recorded)*.
      
      - The files are `service/perfTrace.test.ts`, `mirror/dumpCache.test.ts`, `service/mirrorStamps.test.ts`, `engine/buildReverses.test.ts` (5 cases), `linking/liveCounts.test.ts` (5), `parse/writeParses.test.ts` (24) and `service/warmUp.test.ts` (2).
      - `service/flush.test.ts` has a new case, and `service/perfLog.test.ts` in `processes` was changed.
      - With them `commit` ran 1,444 of 1,444 cases in 39.8 to 40.2 s of its 60 s budget and `processes` 28 of 28 in 22.5 to 23.3 s of its 30 s (the orchestrator); `commit` is the suite to watch.
    - **The bench-guard test and the figures, 2026-12-11**: <a name='id/BlockNode:00E89DNFJ8001' class='aperas-anchor aperas-id'></a> `service/scratchGuard.test.ts` (7 cases) came with the bench guard, in `commit`. With it `commit` ran 1,450 of 1,450 cases in 38.5 s of its 60 s budget and `processes` 28 of 28 in 22.1 s of its 30 s (the orchestrator). *(built, measured; loads not recorded)*
    - **The revive and grace-window tests and the figures, 2026-12-11**: <a name='id/BlockNode:00E8MECWY8000' class='aperas-anchor aperas-id'></a> Five new files and five changed ones came with the engine `revive`, the links of a revive and the grace window (see [Tombstones](core.md#id/BlockNode:00D24N87SR01V)). `commit` ran 1,478 of 1,478 cases in about 40 s of its 60 s budget and `processes` 28 of 28 in about 22 s of its 30 s (the orchestrator, 39.9 s and 22.0 s). *(built, measured; loads not recorded)*
      
      - **In `commit`**: <a name='id/BlockNode:00E8MECWY8001' class='aperas-anchor aperas-id'></a> Four new files and two changed ones.
        
        - `engine/revive.test.ts` (8 cases): <a name='id/BlockNode:00E8N3606R000' class='aperas-anchor aperas-id'></a> end and place, a second revive and another host refused, a subtree back node by node, ten refusals each compared with a snapshot, a host in another graph, and a schema without the roles.
        - `commands/reviveGraphs.test.ts` (2 cases, two mirrors): <a name='id/BlockNode:00E8N3606R001' class='aperas-anchor aperas-id'></a> a former container or an anchor in another graph is refused, and a revive within one graph works.
        - `commands/reviveLinks.test.ts` (3 cases): <a name='id/BlockNode:00E8N3606R002' class='aperas-anchor aperas-id'></a> the links are made again and the check is clean, a block with no link, and a link to a gone node skipped.
        - `engine/sweepGrace.test.ts` (4 cases) covers the cutoff, with a stamp equal to it kept.
        - `engine/tombstone.model.test.ts` gained a `revive` operation of 4 percent of its operations, over 20 seeds.
        - `support/oracle.ts` gained a `revive` by scan.
      - **In `service`**: <a name='id/BlockNode:00E8MECWY8002' class='aperas-anchor aperas-id'></a> `service/graceWindow.test.ts` (2 cases) starts a real scratch service and adds about 3 s. The suite ran 46.4 s of its declared 40 s, which is resolved by the split into `service` and `servicestate`.
      - **Changed**: <a name='id/BlockNode:00E8MECWY8003' class='aperas-anchor aperas-id'></a> Three test files were changed.
        
        - `service/lifecycle.test.ts` sets the window to 0 in its scratch config, since five of its cases remove things and count pruned tombstones.
        - `service/settings.test.ts` covers the new setting.
        - `commands/init.test.ts` expects five hint keys.
    - **The printout of a revive, the split of the `service` suite and the figures, 2026-12-11**: <a name='id/BlockNode:00E8MZ4WYR001' class='aperas-anchor aperas-id'></a> `aperas revive` prints each link it skipped (see [A removed node leaves its container](core.md#id/BlockNode:00D24N87T000R)). The former `service` suite is now `service` (68 cases, budget 29 s, about 25 s) and `servicestate` (35 cases, budget 26 s, about 23 s), both outside `npm run verify` (see [Suites and tiers](#id/BlockNode:00D1D5F64000H)). `commit` ran 1,480 cases in about 42 s of its 60 s budget and `processes` 28 cases in about 22 s of its 30 s (the orchestrator). *(built, measured; loads not recorded)*
  - **`graphops`**: <a name='id/BlockNode:00EBBA1ZSG001' class='aperas-anchor aperas-id'></a> The tests of the commands and the graph operations that run on a tiny store, with a budget of 60 s *(built, measured, 2026-12-15; the split of `commit`)*.
    
    - **Members**: <a name='id/BlockNode:00EBBA1ZSG002' class='aperas-anchor aperas-id'></a> The groups `commands` (with `skillInstall`), `ingest`, `links`, `linking`, `parse`, `folder` and `prompt`, except the eight files of them that `essential` needs, which stay in `commit` because `runner/suites.test.ts` requires `essential` to lie inside `commit`. The 45 files of `main` are the 46 of `rust-bak` without `commands/identity.test.ts`.
    - **Figures**: <a name='id/BlockNode:00EBBA1ZSG003' class='aperas-anchor aperas-id'></a> On `main`, 448 of 448 cases in 15.2 s of 60 s with 45 files, and `commit` 1303 of 1303 in 32.4 s of 60 (the orchestrator, 2026-12-16). On `rust-bak`, 466 of 466 cases in 17.8 s of 60 s, with `commit` 1297 of 1297 in 41.1 s of 60 (the orchestrator, 2026-12-15, nothing else running).
    - **Order**: <a name='id/BlockNode:00EBBA1ZSG004' class='aperas-anchor aperas-id'></a> The default order of `npm run verify` is `commit`, `graphops`, `processes`, `caches`, `client`.
    - **Balance**: <a name='id/BlockNode:00EBBA1ZSG005' class='aperas-anchor aperas-id'></a> Left at 41 s and 18 s on purpose; the `mirror` group would balance them near 32 s and 25 s, and would make the name `graphops` wrong.
  - The `demand` suite has no budget and lists `commit`, `graphops`, `models`, `service`, `servicestate`, `caches`, `processes`, `tools`, `cutover` and `differential`, and then the corpus files *(built, measured)*.
    
    - **The corpus files**: <a name='id/BlockNode:00E8N3B570001' class='aperas-anchor aperas-id'></a> They run on a copy of the real mirror made by `makeCorpusCopy()`: `corpus/copy.test.ts` (the test of the copy helper itself), `corpus/link-integrity.test.ts`, `corpus/linkFilter.test.ts`, `corpus/mirror.test.ts`, `corpus/lookups.test.ts`, `corpus/derivedPath.test.ts`, `corpus/sweeps.test.ts`, `corpus/projectRoundTrip.test.ts` and `corpus/layoutOrder.test.ts`. The suite lists 165 files in all (`--help`).
    - **The timed run of 89 files**: <a name='id/BlockNode:00E8N3B570002' class='aperas-anchor aperas-id'></a> On 2026-10-24 the orchestrator, on a quiet machine (a load average of 9.2 at the start, from its own suites just before) and on a copy of the real mirror, ran 1349 of 1349 cases in 125.2 s, exit 0, including the 4 cases of `smoke/cutoverSmoke.test.ts` (19.9 s). The 165 files have not been timed.
    - **The runs of 19 files**: <a name='id/BlockNode:00E8N3B570003' class='aperas-anchor aperas-id'></a> When it listed 19 files, 56 cases, it ran in 73 s and 74 s on two occasions, one by the orchestrator and one by the user.
    - **The corpus files alone**: <a name='id/BlockNode:00E8N3B570004' class='aperas-anchor aperas-id'></a> They took 3.4 s, 19 s, 22 s and about 43 s, the last running the round trip as two fresh child processes, 2.8 s to rehydrate and 24.3 s to dehydrate in the first and 2.9 s to rehydrate in the second.
    
    - **The corpus filter test, 2026-12-09 (Batch 20)**: <a name='id/BlockNode:00E7EMQ1KG001' class='aperas-anchor aperas-id'></a> `corpus/linkFilter.test.ts` is in `demand`, on a copy of the real mirror made by `makeCorpusCopy()` *(built, measured)*.
      
      - It checks that every block text and every artifact or folder description gives the same occurrences by the filtered read and the full parse, that the filtered report of `checkLinkIntegrity` equals the full one, and that a filter looking only for `](aperas://id/` differs.
      - It ran 3 cases ok, in 6.3, 7.5 and 7.8 s; the suite as a whole was not re-run.
  
  - **`models`**: <a name='id/BlockNode:00D76D48C0001' class='aperas-anchor aperas-id'></a> The seeded model-based files, with a budget of 30 s: 8 files, 187 cases, 14.3 s wall at a load average of 3.7 *(built, measured; the Coder's run, 14.3 s, and a run by the orchestrator, 187 of 187)*.
    
    - **Files**: <a name='id/BlockNode:00E8N3BCCG001' class='aperas-anchor aperas-id'></a> `engine/graphs.model`, `engine/tombstone.model`, `engine/containment.model`, `engine/relations.model`, `engine/literals.model`, `mirror/roundtrip.model`, `lookups/lookups.model` and `shell/writeLayer.model`.
    - **Where a file belongs**: <a name='id/BlockNode:00E8N3BCCG002' class='aperas-anchor aperas-id'></a> A model file over about 1 s in-file goes here and a smaller one stays in `commit`, which does not list these files.
    - **Who runs it**: <a name='id/BlockNode:00E8N3BCCG003' class='aperas-anchor aperas-id'></a> Whoever edits `core/src/apeironNgn/`, `lookups.ts`, `mirror*.ts` or the write layer, and the orchestrator at Step 7 of such a batch and before the baseline of the differential run.
    - **Later runs**: <a name='id/BlockNode:00E8N3BCCG004' class='aperas-anchor aperas-id'></a> 16.9 s at a load average of 4.6 to 8.1 (the Coder, 2026-10-24) and 17.2 s (the orchestrator, 2026-10-24, load not recorded), 187 of 187 each.
  - **`tools`**: <a name='id/BlockNode:00D76D48C8000' class='aperas-anchor aperas-id'></a> The tests of the runner and of the built copy, with a budget of 30 s *(built, measured; the Coder's run, 15.6 s, and the orchestrator's, 17.0 s, for 15 cases)*.
    
    - **Members**: <a name='id/BlockNode:00E8N3BFZ8001' class='aperas-anchor aperas-id'></a> `runner/runner.test.ts` (15 cases), `service/builtService.test.ts` and `shell/builtRefresh.test.ts`; the figures below are those of the runner file alone.
    - **Figures**: <a name='id/BlockNode:00E8N3BFZ8002' class='aperas-anchor aperas-id'></a> 1 file, 15 cases, 15.6 s wall at a load average of 4.6 to 8.1 (the Coder, 2026-10-24) and 17.0 s (the orchestrator, 2026-10-24, load not recorded).
    - **What belongs here**: <a name='id/BlockNode:00E8N3BFZ8003' class='aperas-anchor aperas-id'></a> The runner's cases start the runner as a process, so none runs in `commit`. A test that spawns a process belongs here, in `cutover` when it is a test of the cutover's scripts, or in `differential` when it is a test of the differential run.
    - **What such a test does**: <a name='id/BlockNode:00E8N3BFZ8004' class='aperas-anchor aperas-id'></a> It takes a scratch directory and a slice of ports of its own, claims each port through `free_ports` (an `flock` per port, so that two test processes never choose the same one), and waits on no wall-clock bound that a loaded machine can break.
    - **Who runs it**: <a name='id/BlockNode:00E8N3BFZ8005' class='aperas-anchor aperas-id'></a> Whoever edits `run.mjs`, `support/suite.mjs`, `support/reporter.mjs` or a suite file, and the orchestrator at Step 7 of such a change. `commit` does not list it.
    - **Why the cutover files are not here**: <a name='id/BlockNode:00E8N3BFZ8006' class='aperas-anchor aperas-id'></a> With the rehearsal of the cutover (9 cases) it was 2 files, 24 cases, 16.7 s to 17.5 s wall at a load average of 1.0 to 4.0, and with the smoke test (4 cases) 28 cases in 24.9 s to 27.3 s, too near its budget, so the tests of the cutover's scripts are in `cutover`.
  - **`cutover`**: <a name='id/BlockNode:00D9QBXZKG001' class='aperas-anchor aperas-id'></a> The tests of the cutover's scripts, with a budget of 40 s *(built, measured; 18 of 18 in 22.5 s and in 22.7 s by the orchestrator and in 21.9 s by the Coder)*.
    
    - **Members**: <a name='id/BlockNode:00E8N3BK58001' class='aperas-anchor aperas-id'></a> `rehearsal/cutoverRehearsal.test.ts` (9 cases), `rehearsal/migrationScripts.test.ts` (5 cases: the default rules of the two migration scripts and their usage errors) and `smoke/cutoverSmoke.test.ts` (4); the suite now holds also `rehearsal/migrateProjectGraphs.test.ts`, `rehearsal/markGraphRoots.test.ts` and `rehearsal/corpusCopy.test.ts`.
    - **Figures**: <a name='id/BlockNode:00E8N3BK58002' class='aperas-anchor aperas-id'></a> 3 files, 18 cases, 22.7 s wall (the orchestrator, 2026-10-24, load not recorded), 22.5 s (the orchestrator, after the Coder's Turn 57) and 21.9 s (the Coder). Before the second file, 2 files, 13 cases, 25.0 s wall (the orchestrator, 2026-10-24, load not recorded) and 24.0 s, 22.1 s and 25.8 s at a load average of 4.6 to 8.1 (the Coder's three runs, 2026-10-24), 13 of 13 each.
    - **Where the time goes**: <a name='id/BlockNode:00E8N3BK58003' class='aperas-anchor aperas-id'></a> The time is the smoke test's (21.2 s alone, 14.5 s of it in the clean-corpus case); the rehearsal's file takes 3.1 s.
    - **Why none runs in `commit`**: <a name='id/BlockNode:00E8N3BK58004' class='aperas-anchor aperas-id'></a> Their cases run `scripts/cutover-rehearsal.py` and `scripts/cutover-smoke.sh` (the smoke list of the cutover, 23 checks) and start services of their own in scratch directories.
    - **The budget**: <a name='id/BlockNode:00E8N3BK58005' class='aperas-anchor aperas-id'></a> It is 40 s, like `differential`, because a suite that starts services needs the margin and a test of a script that runs 23 checks cannot be trimmed without weakening it.
    - **Who runs it**: <a name='id/BlockNode:00E8N3BK58006' class='aperas-anchor aperas-id'></a> Whoever edits those two scripts, a service start or the migration scripts, and the orchestrator at Step 7 of such a change. `commit` does not list them.
    
    - **Decided, 2026-12-06 (the orchestrator, non-design), the `cutover` suite stays**: <a name='id/BlockNode:00E5EM3188001' class='aperas-anchor aperas-id'></a> It holds the 17 cases of the script that marks the roots of the real graphs.
      
      - Its cases that rehearse the finished 0.3 cutover (nine failed after piece 7 of Batch 16) are kept as a record and are changed to match the refusal of a stored `path` and to compare without `path`.
      - The user decided on 2026-12-06 that the load is strict, and the service refuses a mirror that stores a `path`, naming `aperas migrate`.
      - Built by the coder's Turn 11 (2026-12-06): <a name='id/BlockNode:00E8N3BP90003' class='aperas-anchor aperas-id'></a> the suite is 78 of 78; the nine cases drop `path` where the scripts' output is loaded (the rehearsal script and `support/corpus.ts`), one case asserts the refusal, and `verify-migration.py` no longer reads `root: true` as an id.
  - **`processes`**: <a name='id/BlockNode:00E5EQZ1H0001' class='aperas-anchor aperas-id'></a> The test files that start the most `aperas` processes, with a budget of 30 s *(built, measured)*.
    
    - **Members**: <a name='id/BlockNode:00E8N3HG4G001' class='aperas-anchor aperas-id'></a> `service/noGraph.test.ts` and `commands/init.test.ts`, each over ten seconds in its file, and now also `migrate/command.test.ts` and `service/perfLog.test.ts`.
    - **Figures**: <a name='id/BlockNode:00E8N3HG4G002' class='aperas-anchor aperas-id'></a> 2 files, 20 cases, 15.1 s wall (the coder's Turn 10, 2026-12-06).
    - **Relation to `commit`**: <a name='id/BlockNode:00E8N3HG4G003' class='aperas-anchor aperas-id'></a> `commit` does not list them, and with `commit` they are the 1337 cases of the former `commit` set (`commit` alone is 1317 cases in 31.8 s).
    - **How it runs**: <a name='id/BlockNode:00E8N3HG4G004' class='aperas-anchor aperas-id'></a> `npm run verify:processes` runs the suite alone, and `npm run verify` runs it after `commit`. It is run when `init`, the service's no-graph answers or the way a command starts a process change (decided by the orchestrator, non-design; built by the coder's Turn 11, 2026-12-06: 20 of 20 in 16.5 s of 30 s, the orchestrator's run).
  - **`service`**: <a name='id/BlockNode:00DA0NE6XR001' class='aperas-anchor aperas-id'></a> The half of the former `service` suite that holds the lifecycle, the port, the handshake, the grace window, the hand-off between projects and the settings, with a budget of 29 s *(built, measured; 68 cases in about 25 s of 29)*.
    
    - **Members**: <a name='id/BlockNode:00E8N3HKVG001' class='aperas-anchor aperas-id'></a> `service/legacyLayout.test.ts`, `service/scratchNet.test.ts`, `service/handshake.test.ts`, `service/busy.test.ts`, `service/port.test.ts`, `service/lifecycle.test.ts`, `service/severalMirrors.test.ts`, `service/projectHandoff.test.ts`, `service/graceWindow.test.ts` and `service/settings.test.ts`; the slowest files come first so that the two lanes end together.
    - **Figures**: <a name='id/BlockNode:00E8N3HKVG002' class='aperas-anchor aperas-id'></a> 68 cases, about 25 s wall (the orchestrator, 2026-12-11).
    - **The split**: <a name='id/BlockNode:00E8N3HKVG003' class='aperas-anchor aperas-id'></a> [`servicestate`](#id/BlockNode:00E8MYZHWG000) holds the other half. The former suite, 103 cases, ran 46.4 s of its 40 s budget and was split.
    - **Earlier figures of the whole suite**: <a name='id/BlockNode:00E8N3HKVG004' class='aperas-anchor aperas-id'></a> 93 cases in 37.0 s (2026-12-06, a load of 2.65 on 4 cores rising to 6.18), 39.0 s after the switch of 2026-10-29, and 75 cases in 25.7 s on 2026-10-25.
    - **What the files do**: <a name='id/BlockNode:00E8N3HKVG005' class='aperas-anchor aperas-id'></a> They are the files of `service/` that start, stop and inspect services of their own in scratch projects (the lock, the mirror lock, the handshake, the status and the lock it reads, the settings, the start wait, the port, the startup sweep, the legacy layout, the hand-off of a project, several mirrors), so none runs in `commit`. The files that send operations to a running service and check the answers (`flush`, `ops`, `refusal`, `refusalLength`, `refusedLeavesNothing`, `noGraph`, `splitCharacter`, `splitRequest`) and `mirrorLockRules` stay in `commit`.
    - **Origin**: <a name='id/BlockNode:00E8N3HKVR000' class='aperas-anchor aperas-id'></a> The undivided suite was the seventh suite, made when `commit` reached 56.0 s of its 60 with the tests of `aperas init`.
    - **Who runs it**: <a name='id/BlockNode:00E8N3HKVR001' class='aperas-anchor aperas-id'></a> Whoever edits the service, its lock, the settings or the handshake, and the orchestrator at Step 7 of such a change. `demand` nests it and `servicestate`.
  - **`servicestate`**: <a name='id/BlockNode:00E8MYZHWG000' class='aperas-anchor aperas-id'></a> The other half of the former `service` suite, with a budget of 26 s *(built, measured; 35 cases in about 23 s of 26)*.
    
    - **Members**: <a name='id/BlockNode:00E8N3HQ4G001' class='aperas-anchor aperas-id'></a> `service/mirrorLock.test.ts`, `service/status.test.ts`, `service/startWait.test.ts`, `service/startupSweep.test.ts`, `service/statusLock.test.ts` and `service/storedShape.test.ts`.
    - **What they cover**: <a name='id/BlockNode:00E8N3HQ4G002' class='aperas-anchor aperas-id'></a> The files of `service/` that start services on scratch roots and look at what the service reports and refuses at its start: its status, its lock and mirror lock, the sweep at its start, the stored shape of the mirror and the wait for a start.
    - **Figures**: <a name='id/BlockNode:00E8N3HQ4G003' class='aperas-anchor aperas-id'></a> 35 cases, about 23 s wall (the orchestrator, 2026-12-11). The two budgets sum to 55 s, which the orchestrator accepted, since a budget is only a warning line.
    - **Who runs it**: <a name='id/BlockNode:00E8N3HQ4G004' class='aperas-anchor aperas-id'></a> Whoever edits the status, the locks or the start of the service, and `demand` nests it.
  - **`caches`**: <a name='id/BlockNode:00EAJ5GMDG001' class='aperas-anchor aperas-id'></a> The service-level tests of the caches, the search option and the durable writes, with a budget of 25 s *(built, measured; 13 cases in 15.6 s of 25, the orchestrator, 2026-12-14)*.
    
    - **Members**: <a name='id/BlockNode:00EAJ5GMDG002' class='aperas-anchor aperas-id'></a> `caches/searchOff.test.ts` (3 cases), `caches/linkStatus.test.ts` (6) and `caches/crashFlush.test.ts` (4), each starting services of its own.
    - **What they cover**: <a name='id/BlockNode:00EAJ5GMDG003' class='aperas-anchor aperas-id'></a> That a service started with `off` loads no search module and that the schema holds no search field; that a start on identical files makes no sweep, that files changed from outside are checked by the fine gate, that writes through the service leave the status equal to a sweep of the flushed files, that a damaged status file is ignored and made again, and that `check-links --full` sweeps every graph; and that a kill at each of the four points of a flush leaves no torn mirror file and the next start removes the leftover and loads.
    - **Where the pure tests are**: <a name='id/BlockNode:00EAJ5GMDG004' class='aperas-anchor aperas-id'></a> In `commit`, since they start no service: `mirror/searchSetting.test.ts`, `linking/linkStatus.test.ts` (the status equal to the sweep after each kind of write), `linking/linkStatusVersion.test.ts` (the code version pinned to the hash of the source files the check reads) and `mirror/atomicWrite.test.ts`.
    - **Who runs it**: <a name='id/BlockNode:00EAJ5GMDG005' class='aperas-anchor aperas-id'></a> Whoever edits the link status, the atomic write, the search option or their hooks in the service, and `demand` nests it.
    - **In the chain**: <a name='id/BlockNode:00EAJ5GMDG006' class='aperas-anchor aperas-id'></a> The orchestrator decided (2026-12-14, non-design) that `caches` is in the default chain of `npm run verify`, after `commit` and `processes`, since the chain stays inside every budget.
  
  - **`client`**: <a name='id/BlockNode:00EBSVZ9EG001' class='aperas-anchor aperas-id'></a> The build and the tests of the Rust client and its run against a scratch service, with a budget of 60 s *(built, measured; 52 cases in 5.7 s of 60, the orchestrator, 2026-12-16)*.
    
    - **Members**: <a name='id/BlockNode:00EBSVZ9EG002' class='aperas-anchor aperas-id'></a> `client/cargo.test.ts` (`cargo build` and `cargo test` of the crate) and `client/live.test.ts` (the binary run against a real scratch service for a few verbs, compared with the Node CLI on the same state, and the six verbs that run on Node).
    - **Skipped without cargo**: <a name='id/BlockNode:00EBSVZ9EG003' class='aperas-anchor aperas-id'></a> On a machine with no cargo the build of the client is left out. The first build fetches the crate's one dependency and needs the network once.
    - **In the chain**: <a name='id/BlockNode:00EBSVZ9EG004' class='aperas-anchor aperas-id'></a> It is the last suite of a bare `npm run verify`, after `caches`, and `npm run verify -- --suite client` runs it alone.
  - **`compare`**: <a name='id/BlockNode:00EBSVZ9EG005' class='aperas-anchor aperas-id'></a> The byte-for-byte comparison of the client with the Node CLI, with a budget of 120 s at concurrency 2 *(built, measured; 656 cases in 41.2 s of 120, the orchestrator, 2026-12-16)*.
    
    - **Members**: <a name='id/BlockNode:00EBSVZ9EG006' class='aperas-anchor aperas-id'></a> Six files in `compare/`: `writesLive`, `accepted`, `editsLive`, `filesLive`, `filesLiveBareDefault` and `ingestLive`.
    - **What a case does**: <a name='id/BlockNode:00EBSVZ9EG007' class='aperas-anchor aperas-id'></a> It runs the client and the Node CLI on one state of a scratch service, puts the state back between the two runs (`support/liveCompare.ts`), and compares standard output, standard error, the exit status, the files a verb leaves and what the graph says after it. The accepted differences are pairs of what each CLI says, each with its reason.
    - **Not in a bare `verify`**: <a name='id/BlockNode:00EBSVZ9EG008' class='aperas-anchor aperas-id'></a> Its 41.2 s would add to the chain, and it needs cargo, so `npm run verify -- --suite compare` runs it on request. A machine with no cargo skips each file.
    - **Who runs it**: <a name='id/BlockNode:00EBSVZ9EG009' class='aperas-anchor aperas-id'></a> Whoever changes the client, the lines of a verb in the service, or the output of a Node verb.
  - **`release`**: <a name='id/BlockNode:00EBTYY17R001' class='aperas-anchor aperas-id'></a> The tests of the release packages: the client and the payload are built, packed into the two tarballs, installed into scratch prefixes with `npm install -g --prefix`, and the installed command is run. It has a budget of 90 s at concurrency 2 *(built, measured; 7 cases in 10.9 s of 90, the orchestrator, 2026-12-16)*.
    
    - **Members**: <a name='id/BlockNode:00EBTYY17R002' class='aperas-anchor aperas-id'></a> The file `release/package.test.ts`. It runs against a scratch service, scratch prefixes, a scratch home and a scratch npm cache, and a machine with no cargo skips it.
    - **Outside a bare `verify`**: <a name='id/BlockNode:00EBTYY180000' class='aperas-anchor aperas-id'></a> It is not in the suites that `npm run verify` runs, because it builds the client and the webapp. The `demand` suite includes it, and `npm run verify -- --suite release` runs it alone, when the packaging, the launcher, the `postinstall` or the client's lookup of the bundle changes.
  - **`differential`**: <a name='id/BlockNode:00D92HTDZG001' class='aperas-anchor aperas-id'></a> The tests of the differential run, with a budget of 40 s *(built, measured)*.
    
    - **Members**: <a name='id/BlockNode:00E8N3HTB8001' class='aperas-anchor aperas-id'></a> `differential/harness.test.ts`, `differential/compare.test.ts`, `differential/commands.test.ts` (8 cases), `differential/realcopy.test.ts`, `differential/timing.test.ts` (the harness's retries of a command and its edits after one) and `differential/servicefigures.test.ts` (the figures script of the service and the sampled run).
    - **Latest figures**: <a name='id/BlockNode:00E8N3HTB8002' class='aperas-anchor aperas-id'></a> 6 files, 35 cases, 29.4 s wall (the orchestrator's re-timing that closed step 3b of Batch 17, 2026-12-06, from `monorepo/`, one suite after another, at a load of 2.65 on 4 cores rising to 6.18), and 40.0 s after the switch of 2026-10-29, under a load of 2 to 5.
    - **Earlier figures**: <a name='id/BlockNode:00E8N3HTB8003' class='aperas-anchor aperas-id'></a> Newest first. *(built, measured)*
      
      - 6 files, 32 cases: <a name='id/BlockNode:00E8N3HTB8004' class='aperas-anchor aperas-id'></a> 28.5 s to 29.0 s wall (the final checks of the night of 2026-10-25, the orchestrator, load not recorded), after the fix of the third flake below.
      - 6 files, 31 cases: <a name='id/BlockNode:00E8N3HTB8005' class='aperas-anchor aperas-id'></a> 27.8 s wall (the orchestrator, 2026-10-24, load not recorded) and 26.1 s (the Coder), after the fix of the second flake below.
      - The Coder's 20 consecutive runs of the suite took 25 s to 29 s at a load average of 4.2 to 10.7; the orchestrator had 33.2 s wall at a load average of up to 10 (2026-10-24; to be watched against the budget), and the Coder 26.7 s at 4.6 to 8.1 (2026-10-24).
      - Before the sixth file, 5 files, 29 cases: <a name='id/BlockNode:00E8N3HTB8007' class='aperas-anchor aperas-id'></a> 20.6 s to 28.4 s wall, and 25.5 s to 28.4 s for the 29 cases (the orchestrator's 6 runs of 2026-10-23 at a load average of 2 to 5).
      - 28 cases: <a name='id/BlockNode:00E8N3HTB8008' class='aperas-anchor aperas-id'></a> 24 s to 27.6 s, with 27.6 s the Coder's run of 2026-10-23 and 24.9 s and 23.1 s the orchestrator's two failing runs of six (see the first flake below).
      - 26 cases of four files: <a name='id/BlockNode:00E8N3HTB8009' class='aperas-anchor aperas-id'></a> 27.8 s (the orchestrator's run of 2026-10-23, load not recorded).
      - 20 cases of three files: <a name='id/BlockNode:00E8N3HTB800A' class='aperas-anchor aperas-id'></a> 20.6 s and 23.7 s, the latter at a load average of 5.8.
      - 24 cases of four files: <a name='id/BlockNode:00E8N3HTB800B' class='aperas-anchor aperas-id'></a> 26.6 s (the orchestrator's earlier run of the same day, load not recorded).
      - The runs behind these: <a name='id/BlockNode:00E8N3HTB800C' class='aperas-anchor aperas-id'></a> the Coder's 23.7 s and the orchestrator's 20.6 s for 20 cases; 23.2 s by the Coder and 26.6 s by the orchestrator for 24; 27.8 s by the orchestrator for 26; 27.6 s by the Coder for 28; 25.5 s to 28.4 s by the orchestrator for 29, and 10 runs of the Coder at a load average of 7.8 to 10.8.
    - **Why none runs in `commit`**: <a name='id/BlockNode:00E8N3HTB800D' class='aperas-anchor aperas-id'></a> Their cases run the Python of `scripts/differential/` (the harness, the comparer, the script of commands on the small corpus with its rules, its corpus and its lists), and the harness's and the script's start services of their own in scratch directories.
    - **Who runs it**: <a name='id/BlockNode:00E8N3HTB800E' class='aperas-anchor aperas-id'></a> Whoever edits `scripts/differential/`, and the orchestrator at Step 7 of such a change. `commit` does not list them.
    - **Three flakes, fixed**: <a name='id/BlockNode:00E8N3HTB800F' class='aperas-anchor aperas-id'></a> Each had a cause in how the tests chose ports.
      
      - **The shared HTTP port**: <a name='id/BlockNode:00E8N3HTB800G' class='aperas-anchor aperas-id'></a> One case, `commands.test.ts :: runs a step of files, a wait, a capture, the expected statuses and a hang on both sides and leaves no process`, failed in 2 of 6 runs of the 28 cases and passed 6 of 6 alone. Two test processes had chosen the same HTTP port for their services, and the suite takes its ports through `claim_port` now (an `flock` per port in `/tmp/aperas-dh-ports/`). The flake is resolved, with 10 of 10 runs of the Coder and 6 of 6 of the orchestrator ending without a failure.
      - **A race in the claim test**: <a name='id/BlockNode:00E8N3HTB800H' class='aperas-anchor aperas-id'></a> `harness.test.ts :: claims the ports of the live cases…` (`test_a_claimed_port_is_refused_to_another_process_until_it_is_released` in `scripts/differential/test_harness.py`) failed once in about five runs of the suite. The test released its claim on a pool port and started a child that had to claim it, and another process choosing from the same slice could take the port in between. Alone the test ran 40 times with 0 failures, with a process hammering that slice it failed 6 times in 40, and with two suite runs at once 1 in 12.
        
        - **Fix**: <a name='id/BlockNode:00E8N3HTB800J' class='aperas-anchor aperas-id'></a> The test now checks only that a port claimed from the pool is refused while it is held, and tries release and re-claim on a private number outside the pool (`100000 + pid`). After it, 0 failures in 60 under the hammer, 12 of 12 pairs, and 20 of 20 consecutive runs of the suite.
      - **A fake lock inside the pool**: <a name='id/BlockNode:00E8N3HTB800K' class='aperas-anchor aperas-id'></a> `harness.test.ts :: leaves untouched true when a working pid named by a lock ends by itself during the run` failed because the fake working lock named a port inside the pool (2876 in the test, 2877 by default in `fake_lock`), which the harness rightly refused to touch when another test had claimed it.
        
        - **Fix**: <a name='id/BlockNode:00E8N3HTB800M' class='aperas-anchor aperas-id'></a> The fake lock names 2736 now (`FAKE_WORKING_PORT`, the working service's real default, outside the pool) and a test holds that it is outside `harness.PORT_RANGE`. 12 consecutive runs of the suite and 40 of 40 runs of the test alone ended without a failure.
  - **`commit` and the split**: <a name='id/BlockNode:00D76D48C8001' class='aperas-anchor aperas-id'></a> `commit` keeps every other file, including the fast engine files and `engine/boundary`, so that the tests of the layers above the engine fit in its 60 s with room for the batches still to come *(built, measured)*.
    
    - `demand` lists `commit`, `graphops`, `models`, `service`, `servicestate`, `caches`, `processes`, `tools`, `cutover`, `differential` and the corpus files.
    - `essential` may take at most two of the new files, one of `commands/` and one of `shell/`, only if each runs in 300 ms or less; it holds `commands/render.test.ts` and no file of `shell/` yet.
    - Every test file outside `corpus/` is in exactly one of `commit`, `graphops`, `models`, `service`, `servicestate`, `caches`, `processes`, `tools`, `cutover` and `differential`, and `runner/suites.test.ts` fails if one is in none or in two.
- **`npm run verify`**: <a name='id/BlockNode:00D1D5F648002' class='aperas-anchor aperas-id'></a> With no flag it runs `commit`, `graphops`, `processes`, `caches` and `client`, in that order, each against its own budget *(built, measured)*.

### Runner <a name='id/BlockNode:00D1D5F648003' class='aperas-anchor aperas-id'></a>

- **No type stripping**: <a name='id/BlockNode:00D1D5F648004' class='aperas-anchor aperas-id'></a> Node v22.22.1 has no type stripping, so TypeScript tests run as `node --import tsx --test <explicit globs>`, and a directory argument fails. *(measured)*
- **One process per file**: <a name='id/BlockNode:00D1D5F648005' class='aperas-anchor aperas-id'></a> Each file runs in its own child process (two files printed different pids and an 8 MB heap each), and start-up costs 0.3 to 0.7 s a file on a tiny store. *(measured)*
- **Concurrency**: <a name='id/BlockNode:00D1D5F648006' class='aperas-anchor aperas-id'></a> It defaults to 2, and `--concurrency N` overrides it. *(the figures: measured; the default and the option are built)*
  
  - Six copies of the heavier file took 3.62 s at 1, 2.56 s at 2 and 2.50 s at 3.
- **The per-file timeout**: <a name='id/BlockNode:00D1D5F648007' class='aperas-anchor aperas-id'></a> `--test-timeout` kills a stuck file, a synchronous spin and a live handle included, and a per-test `{ timeout }` option alone does not. *(measured)*
  
  - The runner sets a per-file `--test-timeout` from the suite: <a name='id/BlockNode:00E8N3Q928001' class='aperas-anchor aperas-id'></a> 900 s for a suite with no budget and 120 s for one with a budget; `--timeout MS` overrides it and 0 turns it off. *(built, chosen and not measured)*
  - A hung file and a file with a syntax error each give a `FAIL` line and exit 1. *(reported by the Coder, not re-run)*
- **`--case`**: <a name='id/BlockNode:00D1D5F648008' class='aperas-anchor aperas-id'></a> `--case <name>` is passed as a test-name pattern, and a pattern that matches no case exits 0 under `node --test`. The runner therefore reads the `SUMMARY ran=` line of the reporter and exits 1 with an error line when no case ran. *(built, measured: `--case zzz` exits 1)*
- **The options and the exit codes**: <a name='id/BlockNode:00D1D5F648009' class='aperas-anchor aperas-id'></a> The runner takes `--suite <name|path>`, `--group <dir[,dir]>`, `--case <name>`, `--list`, `--concurrency N`, `--timeout MS` and `--help` (`-h`).
  
  - `--list` prints the files the selection resolves to and runs nothing; it loads the suite scripts, which import no member, because `node --test` has no list mode.
  - Exit 0 means all passed, and `--help`; exit 1 a failed case, a crashed or timed-out file, or a `--case` that matched nothing; exit 2 a bad invocation or a broken suite. *(built, measured: `--list --suite demand` prints the 165 files of `demand`)*
- **`--help`**: <a name='id/BlockNode:00D1EXMKPG001' class='aperas-anchor aperas-id'></a> `--help` (`-h`) prints the usage, the options with their defaults, the suites with budget, file count and a description built from the first sentence of the suite's leading comment, the groups with their file counts, and examples, and exits 0.
  
  - `npm run verify -- --help` exits 0 and lists `commit` at 60 s and 118 files, `demand` with no budget and 174 files, `differential` at 40 s and 6 files, `essential` at 5 s and 12 files, `models` at 30 s and 8 files, `tools` at 30 s and 3 files, `processes` at 30 s and 4 files, `service` at 29 s and 11 files, `servicestate` at 26 s and 6 files, `caches` at 25 s and 3 files, `cutover` at 40 s and 6 files, and twenty-one groups. *(built, measured)*
- **The header line**: <a name='id/BlockNode:00D1EXNME8001' class='aperas-anchor aperas-id'></a> Every run except `--list` and `--help` prints a header line first, naming the suite or the group with its budget, the file count, the concurrency and the per-file timeout, and the case pattern when `--case` is given: `suite commit (budget 60 s) - 61 files, concurrency 2, timeout 120 s a file`. *(built, measured)*
- **The reporter**: <a name='id/BlockNode:00D1D5F64800A' class='aperas-anchor aperas-id'></a> A custom reporter module, `support/reporter.mjs`, prints one line per case and one per file with the time the file measured, and a file's own output only when it failed.
  
  - A final line `SUMMARY suite=<name> ran=… passed=… failed=…` names the suite (a bare `--group` run is named `group:<dirs>`).
  - Once the run is past the budget of the running suite (`NT_BUDGET_S`, in seconds, set by the runner from the suite's declared budget), each case that ends prints one extra `WARN` line with the elapsed time and the case; a suite with no budget sets no `NT_BUDGET_S`, and the reporter prints no `WARN` line. *(built)*

### Fixtures <a name='id/BlockNode:00D1D5F64800B' class='aperas-anchor aperas-id'></a>

- **The fixture helper**: <a name='id/BlockNode:00D1D5F64800C' class='aperas-anchor aperas-id'></a> Tests build tiny stores from one shared helper, `makeFixtureStore()` in `support/fixture.ts`, which makes a scratch project in a temporary directory. *(built)*
  
  - The project holds an empty, well-formed `Apeiron/` and `artifacts/` and the `aperas.config.json` that names them (`writeScratchConfig`: the `projectId` `scratch.test` and the one mirror).
  - `APERAS_CWD` is set to it for the process (each test file is its own process) and put back by `cleanup()`, which also removes the directory and runs on exit.
  - The helper refuses to build when the project or a root the code resolves from it is, or lies inside, the real mirror (`AperasKG`), however it is spelled, when a root resolves outside the scratch directory, and when the config the code resolves is not the scratch one.
- **The corpus checks use a copy**: <a name='id/BlockNode:00D1D5F64800D' class='aperas-anchor aperas-id'></a> Only the corpus checks use the real mirror's data, and they use a copy made by `makeCorpusCopy()` in `support/corpus.ts`. *(built)*
  
  - The copy takes the real `Apeiron/` (the content mirror and `.state/`) into a fresh scratch directory and migrates it (`scripts/migrate-mirror.py`, then `scripts/migrate-project-graphs.py`).
  - It writes over the copy the config of a scratch project (the copy and an empty artifacts directory, with a run directory inside the scratch directory and a port of its own), sets `APERAS_CWD` to it and loads it, so no test reads or writes the real mirror in place, and the fixture helper keeps refusing the real roots.
  - The copy is the mirror as it is on disk, which lags the service's memory by up to its flush interval.
  - The helper has its own test, `corpus/copy.test.ts`, which comes first among the corpus files.
  - The corpus checks stay in the on-demand tier; they keep the coverage at real size that the old suite gave by accident.
- **A service that a test starts is stopped when the test ends, however it ends**: <a name='id/BlockNode:00E5E337GR001' class='aperas-anchor aperas-id'></a> A service is spawned detached and unreferenced, so it outlives the process that started it.
  
  - **The harness**: <a name='id/BlockNode:00E8N3QZN8001' class='aperas-anchor aperas-id'></a> `serviceHarness.ts` stops its scratch service by the pid of the scratch lock and has a safety net on the exit of the test process, which finds the `service.ts` processes whose `APERAS_CWD` is the scratch project in `/proc/*/environ` and kills them.
  - **The gap**: <a name='id/BlockNode:00E8N3QZN8002' class='aperas-anchor aperas-id'></a> A test process that is killed (the per-file timeout of the runner and a kill from outside give no `exit` event) cannot run its own net.
  - **A start by the CLI**: <a name='id/BlockNode:00E8N3QZN8003' class='aperas-anchor aperas-id'></a> A test that starts its services by the CLI and not through the harness cleans them only with `aperas service stop`, which finds a service through the lock in its run directory, so a service whose run directory was removed or replaced is not found and stays.
  - **The rule, built**: <a name='id/BlockNode:00E8N3QZN8004' class='aperas-anchor aperas-id'></a> Every service of a test is started through the harness, the net is registered for every start and answers `SIGTERM` and `SIGINT` as well as `exit`, and the runner stops any `service.ts` whose `APERAS_CWD` lies under the scratch parent after the whole run and on a signal that it receives, which covers a killed test process. A sweep after each test file is not built.
  - **What the net finds**: <a name='id/BlockNode:00E8N3QZN8005' class='aperas-anchor aperas-id'></a> The services found by `APERAS_CWD` are a test's own and never the real service, which has no scratch `APERAS_CWD`.
  
  - **A test of a service reaches the real cache only through the runner's own `XDG_CACHE_HOME`**: <a name='id/BlockNode:00E7EZJTGR001' class='aperas-anchor aperas-id'></a> The performance logs go to `~/.cache/aperas`, and tests that start a service without the harness wrote three directories there. The runner now sets its own `XDG_CACHE_HOME` for every test, and `~/.cache/aperas` does not exist after a run of `npm run verify`. A test file run directly with `node --test <file>`, outside the runner and the harness, still writes to the real cache for a service it starts.
- **A bench or scratch-driver script binds itself to its scratch project**: <a name='id/BlockNode:00E89DMSDG001' class='aperas-anchor aperas-id'></a> Its first call is `bindScratchProject(<dir>)` in `support/scratchGuard.ts`, which sets `APERAS_CWD`, `XDG_CACHE_HOME` and `APERAS_RUNTIME_DIR` (and `APERAS_HTTP_PORT` when given) in the process itself, so no shell export is needed. It then resolves the project as the CLI does and throws unless the config found is the scratch directory's own and shares no config, `projectId`, mirror, run directory or port with the checkout's project. Its test is `service/scratchGuard.test.ts` (7 cases, in `commit`). *(built)*
  
  - **A bench copy of the real mirror**: <a name='id/BlockNode:00E89DMSDG002' class='aperas-anchor aperas-id'></a> It carries a `projectId` and an `httpPort` of its own. A copy that keeps the real config keeps `aperas.prj` and with it the real default run directory, so the guard refuses it.

### No test run saturates the machine <a name='id/BlockNode:00D1D5F64800E' class='aperas-anchor aperas-id'></a>

Concurrency defaults to 2 and a run is bounded by the per-file timeout, 900 s for a suite with no budget and 120 s otherwise; no tier is run with more parallelism than the machine can spare. *(built; the concurrency figures above are measured)*

### The differential tools <a name='id/BlockNode:00D9TE9VXR001' class='aperas-anchor aperas-id'></a>

The tools in `scripts/differential/` compare the old engine with the new one on the same commands.

What the tools are made of: <a name='id/BlockNode:00E8N3R2T0001' class='aperas-anchor aperas-id'></a>

- **The harness**: <a name='id/BlockNode:00E8N3R2T0002' class='aperas-anchor aperas-id'></a> `harness.py` starts a service of each engine in scratch directories on claimed ports and runs one list of commands on both.
- **The comparer**: <a name='id/BlockNode:00E8N3R2T0003' class='aperas-anchor aperas-id'></a> `compare.py` and its rules compare the two sides' answers and graphs.
- **The script of commands**: <a name='id/BlockNode:00E8N3R2T0004' class='aperas-anchor aperas-id'></a> `cmdrun.py`, with `cases.py` and `corpus.py`, runs 311 commands on a small corpus.
- **The figures script**: <a name='id/BlockNode:00E8N3R2T0005' class='aperas-anchor aperas-id'></a> `service_figures.py` takes the memory and time figures of the two services.

The 31 deliberate differences between the engines are the entries of Layer 4 in the plan of Batch 13 (`planning/core.md`). They were built to prove the cutover, and by the user's decision of 2026-10-24 they are kept for later use, if any. *(built)*

**When to run them**: <a name='id/BlockNode:00D9TE9VXR002' class='aperas-anchor aperas-id'></a> The `differential` suite (see [Suites and tiers](#id/BlockNode:00D1D5F64000H)) runs when `scripts/differential/` changes. A real comparison of the engines is run only against a checkout of the `oxigraph` branch, given to the harness as `--reference-code`, on a snapshot of an unmigrated graph; the harness asserts before each start that nothing it starts can reach the working service, its roots or the real graph. *(built)*

**Where the how-to is**: <a name='id/BlockNode:00D9TE9VXR003' class='aperas-anchor aperas-id'></a> `scripts/differential/README.md` is a short recipe: a worktree of the `oxigraph` branch with its own `npm install` as `--reference-code`, a snapshot of an unmigrated graph, `cmdrun.py` and its flags, and where the 31 entries are. Until it exists the usage is in the header of `harness.py` and of `cmdrun.py`. *(planned)*

## Workflows <a name='id/BlockNode:00D1D5F64800F' class='aperas-anchor aperas-id'></a>

Each workflow in this section carries its own mark.

- **After an edit**: <a name='id/BlockNode:00D1D5F64800G' class='aperas-anchor aperas-id'></a> Run `npm run verify -- --group <area>`, then `npm run verify -- --suite essential`. *(built)*
- **Before a commit**: <a name='id/BlockNode:00D1D5F64800H' class='aperas-anchor aperas-id'></a> Run `npm run verify`, which runs `commit` and then `processes`, and the reporter warns once a run passes its budget (60 s and 30 s). *(built, measured)*
  
  - The latest figures are 1,480 cases of `commit` in about 42 s and 28 cases of `processes` in about 22 s (the orchestrator, 2026-12-11).
  - Earlier, 1121 cases took about 45 s (the orchestrator, 2026-10-24), and 1049 cases took 19.6 s to 21.2 s.
- **On demand**: <a name='id/BlockNode:00D1D5F64800J' class='aperas-anchor aperas-id'></a> `npm run verify -- --suite demand` runs the corpus checks on a copy of the real mirror; the suite has no budget and prints no warning. *(built, measured)*
  
  - It lists 165 files now, and those have not been timed.
  - Its one timed run was at 89 files, 1349 cases in 125.2 s (the orchestrator, 2026-10-24).
  - When it listed 19 files its 56 cases ran in 73 s and 74 s on two occasions, one by the orchestrator and one by the user.
- **The legacy suite**: <a name='id/BlockNode:00D1D5F64800K' class='aperas-anchor aperas-id'></a> It is retired and deleted, with `verify:legacy` and `verify:legacy:slow`; `package.json` has only `verify` and `verify:processes`, and `monorepo/packages/cli/src/tests/legacy/` no longer exists. *(built)*
  
  - Its steps live on as the standalone files in the groups.
  - `parse/ast.test.ts` does not carry the old "ids unique" line, which the old step only printed.
- **Migration**: <a name='id/BlockNode:00D1D5F64800M' class='aperas-anchor aperas-id'></a> Complete. Steps 1 to 22 of the earlier suite are standalone files in the groups `parse`, `ingest`, `folder`, `store`, `gc`, `links`, `linking`, `corpus` and `runner`. *(built, measured)*
  
  - The earlier suite of 26 steps that took 1,434 s is replaced by the `commit` suite, which takes under a minute (1029 cases in about 18 to 19 s at the time of the migration), plus the on-demand tier on a copy of the real mirror.
  - The split of tests across tiers moves with measured time.
- **The emergency flag**: <a name='id/BlockNode:00D1D5F64800N' class='aperas-anchor aperas-id'></a> The Verify emergency issue was the flag; no flag file exists or was read (`monorepo/verify-emergency.json` was never created) *(read)*. The emergency ended when the legacy suite was retired and `commit` ran under a minute; both hold *(built, measured)*, the issue is resolved and the flag is off.

## Open points <a name='id/BlockNode:00D1D5F64800P' class='aperas-anchor aperas-id'></a>

What the design leaves open or watches: the pause for the service and the margins of two suites.

- **The pause for the service**: <a name='id/BlockNode:00D1D5F64800Q' class='aperas-anchor aperas-id'></a> Whether the service needs the pause beyond the release of the quads that landed is not part of this design. The bare-engine pause experiment that would inform it has not been run.
- **The margin of the `differential` suite (a watch item)**: <a name='id/BlockNode:00D9W84BS0001' class='aperas-anchor aperas-id'></a> [The suite](#id/BlockNode:00D92HTDZG001) took 32.0 s of its 40 s budget on a quiet machine (a load average of 2.5, the orchestrator, 2026-10-24), 32 cases. Nothing is decided: if a run goes past 40 s on a quiet machine, the suite is split or its budget raised, as `tools` was split to make `cutover`.
  
  - The margin shrank as the suite grew and the machine was loaded: it took 26 s to 29 s and 27.8 s when it had 31 cases.
  - Since then, 32 cases took 28.5 s to 29.0 s of the 40 s in the final checks of Batch 17 steps 1 to 3 (the orchestrator, 2026-10-25, load not recorded), a margin of 11 s.
  - On 2026-12-06, 35 cases took 29.4 s of the 40 s in the re-timing that closed step 3b of Batch 17 (the orchestrator, at a load of 2.65 rising to 6.18 on 4 cores), a margin of 10.6 s.
- **The margin of the `service` suite (a watch item)**: <a name='id/BlockNode:00E58PA69G001' class='aperas-anchor aperas-id'></a> [The suite](#id/BlockNode:00DA0NE6XR001) took 37.0 s of its 40 s budget, 93 cases, in the re-timing that closed step 3b of Batch 17, 92% of the budget. The run passed 40 s at 103 cases on 2026-12-11 (46.4 s), and the suite was split into [`service`](#id/BlockNode:00DA0NE6XR001) and [`servicestate`](#id/BlockNode:00E8MYZHWG000), which keeps the margin for the lifecycle files that follow.
  
  - The re-timing was the orchestrator's, 2026-12-06, from `monorepo/`, one suite after another, at a load of 2.65 on 4 cores rising to 6.18 from the suites' own workers.
  - The suite took 25.7 s for 75 cases on 2026-10-25, and 39.0 s after the switch of 2026-10-29 under a load of 2 to 5.
