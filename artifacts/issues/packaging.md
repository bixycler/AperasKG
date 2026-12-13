---
description: Two open, the module-load cost of the client and build scripts outside the source hash, and no pending tasks; eleven resolved, from the build to a `bin` and the explicit-start service to four gaps of the 0.3.0 package.
---

# Packaging — Issues <a name='id/BlockNode:00CDDVC8N0001' class='aperas-anchor aperas-id'></a>

## Open Issues <a name='id/BlockNode:00CDDVC8N0002' class='aperas-anchor aperas-id'></a>

- **Module-load cost of the client**: <a name='id/BlockNode:00E87N4ZY0001' class='aperas-anchor aperas-id'></a> 58 of the 115 ms of `aperas --version` is Node loading its own modules, which a client verb does not use.
  
  - **Symptom**: <a name='id/BlockNode:00E87N4ZY0002' class='aperas-anchor aperas-id'></a> A cpu profile of `--version` shows `node:http` loading undici for 32 ms, `node:fs` streams for 7 ms and `node:http2` for 6 ms. A client verb talks to the service over a unix socket and needs none of them.
  - **Cause**: <a name='id/BlockNode:00E87N4ZY0003' class='aperas-anchor aperas-id'></a> Not found. The modules are named in the code of the service and of `aperas serve`, and esbuild joins the client and the service into one `aperas.js`, although the entry loads each verb by `import()`.
  - **Fix directions**: <a name='id/BlockNode:00E87N4ZY0004' class='aperas-anchor aperas-id'></a> Two, neither decided. Move the imports that pull them in to dynamic `import()` on the paths that serve, an estimated 40 ms that is not measured, or split the bundle into a client file and a service file.
  - **Tried and dropped**: <a name='id/BlockNode:00E87N4ZY0005' class='aperas-anchor aperas-id'></a> Node's compile cache, through a launcher file, gained 8 to 15 ms of about 140 ms, and the user dropped it on 2026-12-10. V8 compiles lazily, and the cache does not reach the loading of Node's modules.
  - **The thin client does not wait for it**: <a name='id/BlockNode:00E9EEVH3R001' class='aperas-anchor aperas-id'></a> Shrinking the Node bundle is not pursued for the aim of a faster client, since Node alone costs about 63 ms and the bundle about 72 ms of a call of about 150 ms. The non-Node client for the hot verbs is in Rust and follows the HTTP API ([The HTTP API](../design/packaging.md#id/BlockNode:00E9EEM3DG001)), and this issue stays open for the Node CLI as the reference. Each verb file also holds the server half, so the client imports the engine.
  - **Source**: <a name='id/BlockNode:00E87N4ZY0006' class='aperas-anchor aperas-id'></a> The coder's trial of the compile cache, 2026-12-10. Filed 2026-12-11.
- **Build scripts outside the source hash**: <a name='id/BlockNode:00E87N4ZY0007' class='aperas-anchor aperas-id'></a> `sourceTreeHash` does not cover `bundle.mjs` or `buildPlan.mjs`, so a change to them alone leaves the `sourceHash` of `build.json` as it was.
  
  - **Symptom**: <a name='id/BlockNode:00E87N4ZY0008' class='aperas-anchor aperas-id'></a> The hash takes `cli/src` without its tests, `core/src`, `web/src` and the `package.json` of each package (`packages/cli/buildPlan.mjs`). A built copy made after a change to the bundling alone carries the hash of the copy before it.
  - **Fix directions**: <a name='id/BlockNode:00E87N4ZY0009' class='aperas-anchor aperas-id'></a> One listed, not chosen. Add the build scripts of `packages/cli` to the hash.
  - **Source**: <a name='id/BlockNode:00E87N4ZY000A' class='aperas-anchor aperas-id'></a> Noted by the coder in its trial of the compile cache, 2026-12-10, when the launcher was also outside the hash. The launcher is gone and the two scripts remain. Filed 2026-12-11.

- **The HTTP path bypasses the queue**: <a name='id/BlockNode:00E9EESP1G001' class='aperas-anchor aperas-id'></a> The listener runs an operation at once and skips the one queue, the handshake check, the idle timer and the standing conflict and link warning on answers.
  
  - **Symptom**: <a name='id/BlockNode:00E9EESP1G002' class='aperas-anchor aperas-id'></a> An HTTP request is not ordered after the socket jobs queued before it, and a write that arrives by HTTP can run after the shutdown's queued flush.
  - **Cause**: <a name='id/BlockNode:00E9EESP1G003' class='aperas-anchor aperas-id'></a> `handleApiRoute(..., (r) => handle(r))` calls `handle` in process and does not call `enqueue`. It is correct only while `dispatch` has no `await`, so an operation ends within one turn of the event loop; a streamed body, or a flush made async for a slow disk, would break that and no test would fail.
  - **Also**: <a name='id/BlockNode:00E9EESP1G004' class='aperas-anchor aperas-id'></a> The route flags are hardcoded: `/api/update` always sends `textOnly` and `flush`, and `/api/fold` and `/api/zoom` never flush.
  - **Wanted**: <a name='id/BlockNode:00E9EESP1G005' class='aperas-anchor aperas-id'></a> Every request goes through the one queue and the handshake check, as the user decided for the HTTP API ([The HTTP API](../design/packaging.md#id/BlockNode:00E9EEM3DG001)).
  - **Closing condition**: <a name='id/BlockNode:00E9EESP1R000' class='aperas-anchor aperas-id'></a> A test shows an HTTP write queued behind a slow socket job, and the idle timer reset by an HTTP request.
  - **Source**: <a name='id/BlockNode:00E9EESP1R001' class='aperas-anchor aperas-id'></a> The coder's code map of the network API, 2026-12-11 (the `/api/*` listener and the queue). Filed 2026-12-12.
- **The service reads the config once**: <a name='id/BlockNode:00E9EESP1R008' class='aperas-anchor aperas-id'></a> A graph added to or removed from the config reaches no running service, and every client is refused until the service restarts.
  
  - **Symptom**: <a name='id/BlockNode:00E9EESP1R009' class='aperas-anchor aperas-id'></a> After an edit of `graphs`, a client builds its pairs from the new config and the service compares them with its startup pairs, so every request is refused with "has other graphs". A restart is the user's to approve.
  - **Cause**: <a name='id/BlockNode:00E9EESP1R00A' class='aperas-anchor aperas-id'></a> `main()` reads the config once and builds the identity, the settings, the store, the flush timers and the mirror locks from it as constants. A reload builds again from the same settings and does not see a changed `graphs`, and a new graph's directory has no lock until a restart.
  - **Wanted**: <a name='id/BlockNode:00E9EESP1R00B' class='aperas-anchor aperas-id'></a> The service rebuilds the identity, the settings, the timers and the locks when a graph is created or dropped through the API, with the catalog beside the config ([The HTTP API](../design/packaging.md#id/BlockNode:00E9EEM3DG001)).
  - **Closing condition**: <a name='id/BlockNode:00E9EESP1R00C' class='aperas-anchor aperas-id'></a> A graph created through the API is served, flushed and locked without a restart, and a dropped graph leaves no timer or lock.
  - **Source**: <a name='id/BlockNode:00E9EESP20000' class='aperas-anchor aperas-id'></a> The coder's code map of the network API, 2026-12-11 (creating or dropping a graph through the service). Filed 2026-12-12.
- **No rule that an acknowledged write is persisted**: <a name='id/BlockNode:00E9EESP20001' class='aperas-anchor aperas-id'></a> A write is answered after the change in memory, and after the flush only when the request sends `flush`.
  
  - **Symptom**: <a name='id/BlockNode:00E9EESP20002' class='aperas-anchor aperas-id'></a> Otherwise a timer writes it, every 10 seconds for a content graph and 3 seconds for threads and views, so a death of the service in between loses an acknowledged write. A flush refused for a divergence on disk throws after the change is in memory: the caller gets an error, the change stays pending, and the conflict rides on every later answer.
  - **Cause**: <a name='id/BlockNode:00E9EESP20003' class='aperas-anchor aperas-id'></a> The design records flush by operation or by timer and states no durability rule; no backup design exists beyond `aperas migrate --backup`. WeKnora asks that each acknowledged write is persisted.
  - **Wanted**: <a name='id/BlockNode:00E9EESP20004' class='aperas-anchor aperas-id'></a> A decision on the durability the API promises, such as flush before the answer for the API's writes, and what a refused flush reports to an API caller.
  - **Closing condition**: <a name='id/BlockNode:00E9EESP20005' class='aperas-anchor aperas-id'></a> The decision is in [The HTTP API](../design/packaging.md#id/BlockNode:00E9EEM3DG001) and a test kills the service after an acknowledged write.
  - **Source**: <a name='id/BlockNode:00E9EESP20006' class='aperas-anchor aperas-id'></a> The coder's code map of the network API and the grapher's survey, 2026-12-11 (acknowledged against flushed). Filed 2026-12-12.
- **The config is read four times per call**: <a name='id/BlockNode:00E9EESP20007' class='aperas-anchor aperas-id'></a> A client resolves the project from the working directory again at each step and caches nothing.
  
  - **Symptom**: <a name='id/BlockNode:00E9EESP20008' class='aperas-anchor aperas-id'></a> One `aperas show` opens the config 4 times, the graph files 12 times and the socket twice, for about 1 ms of about 150 ms.
  - **Cause**: <a name='id/BlockNode:00E9EESP20009' class='aperas-anchor aperas-id'></a> `clientIdentity()` runs twice per call, and `getSocketPath()` and `resolveServiceSettings()` each resolve again in `sendRaw`.
  - **Wanted**: <a name='id/BlockNode:00E9EESP2000A' class='aperas-anchor aperas-id'></a> One resolution per call. The gain is small, and a thin client replaces the code that does it ([The HTTP API](../design/packaging.md#id/BlockNode:00E9EEM3DG001)).
  - **Source**: <a name='id/BlockNode:00E9EESP2000B' class='aperas-anchor aperas-id'></a> The coder's code map of the network API, 2026-12-11 (project resolution from the working directory). Filed 2026-12-12.

- **One content mirror takes no path**: <a name='id/BlockNode:00EA1ZDCF0001' class='aperas-anchor aperas-id'></a> A path on a content mirror other than the default one is refused, though most operations work there by node id.
  
  - **Symptom**: <a name='id/BlockNode:00EA1ZDCF0002' class='aperas-anchor aperas-id'></a> A path on a second content mirror is answered by the refusal of `notDesignedYet`.
  - **Cause**: <a name='id/BlockNode:00EA1ZDCF0003' class='aperas-anchor aperas-id'></a> One function, `notDesignedYet` in `address.ts`, refuses it, at line 82 for the address and at line 120 for a node id in `track`, `ingest` and `project`.
  - **Wanted**: <a name='id/BlockNode:00EA1ZDCF0004' class='aperas-anchor aperas-id'></a> A path resolves inside the graph named in the route of [The HTTP API](../design/packaging.md#id/BlockNode:00E9EEM3DG001), so the refusal is lifted for the API.
  - **Closing condition**: <a name='id/BlockNode:00EA1ZDCF0005' class='aperas-anchor aperas-id'></a> A test resolves a path and runs an operation on a second content mirror through the API.
  - **Source**: <a name='id/BlockNode:00EA1ZDCF0006' class='aperas-anchor aperas-id'></a> The Coder's survey of the results of the operations, 2026-12-12, on a scratch project with two content mirrors. Filed 2026-12-13.
- **Results made for the terminal**: <a name='id/BlockNode:00EA1ZDCF0007' class='aperas-anchor aperas-id'></a> Four results are text, and `conflict` and `linkWarning` reach no caller as data, so a caller other than the Node CLI cannot read them as structure.
  
  - **Symptom**: <a name='id/BlockNode:00EA1ZDCF0008' class='aperas-anchor aperas-id'></a> `tree` by default, `resolve`, the `lines` of `insert` and `path` return text made for the terminal, and a refusal is one string with no code.
  - **Cause**: <a name='id/BlockNode:00EA1ZDCF0009' class='aperas-anchor aperas-id'></a> `conflict` and `linkWarning` ride beside `result` on the socket and the client prints them to stderr.
  - **Wanted**: <a name='id/BlockNode:00EA1ZDCF000A' class='aperas-anchor aperas-id'></a> Every `result` is structured as the forms of [The HTTP API](../design/packaging.md#id/BlockNode:00E9EEM3DG001) state, with the fields carried to the caller and a refusal with a code.
  - **Closing condition**: <a name='id/BlockNode:00EA1ZDCF000B' class='aperas-anchor aperas-id'></a> A test reads each of the four results as data over HTTP, and the Node CLI prints the same text as before from that data.
  - **Source**: <a name='id/BlockNode:00EA1ZDCF000C' class='aperas-anchor aperas-id'></a> The Coder's survey of the results of the operations, 2026-12-12, about 110 real calls on a scratch project. Filed 2026-12-13.

## Pending Tasks <a name='id/BlockNode:00CDDVC8N0006' class='aperas-anchor aperas-id'></a>

None.

## Resolved <a name='id/BlockNode:00CDDVC8N0007' class='aperas-anchor aperas-id'></a>

- **Usage lines of the commands**: <a name='id/BlockNode:00CDWQ0V88002' class='aperas-anchor aperas-id'></a> Each command's own `--help` usage line prints `aperas <verb>` instead of `kg:X --`, and so does its fallback for a missing required argument. The rewrite covers all 18 `kgX.ts` files.
- **Build to a `bin`**: <a name='id/BlockNode:00CDWQ0V88003' class='aperas-anchor aperas-id'></a> `packages/cli/build.mjs` (`esbuild`, `oxigraph` external) produces a self-contained `packages/cli/dist/`, a bundle and a minimal `package.json` with a `bin` entry. It was verified running standalone through plain `node`, with no `tsx`, against the real graph.
  
  - **Discussion**: <a name='id/BlockNode:00E80Q251R002' class='aperas-anchor aperas-id'></a> [Freeflow](../discussion/packaging.md#id/BlockNode:00CDWP69B8001).

- **Explicit-start service**: <a name='id/BlockNode:00CDXG7H30002' class='aperas-anchor aperas-id'></a> The redesign shipped, and `ensureServiceRunning()` errors instead of auto-spawning. It was verified live in both the dev and the built-bundle modes.
  
  - **Commands**: <a name='id/BlockNode:00E80Q26A0002' class='aperas-anchor aperas-id'></a> `aperas service start`, `stop` and `restart` (`kgService.ts`) are the only places that read `process.cwd()` to resolve and bind the graph. `stop` does not read it itself, but completes the trio with the two that do.
  - **Lock and socket**: <a name='id/BlockNode:00E80Q26A0003' class='aperas-anchor aperas-id'></a> They moved to a fixed location under `$XDG_RUNTIME_DIR`, independent of both the cwd and the install path of the code.
  - **Discussion**: <a name='id/BlockNode:00E80Q26A0004' class='aperas-anchor aperas-id'></a> [Freeflow](../discussion/packaging.md#id/BlockNode:00CDXFWK3R001).

- **`kg:show <ref>`**: <a name='id/BlockNode:00CDY7A3P0002' class='aperas-anchor aperas-id'></a> Relocated, not implemented. On reflection it is a gap of TreeView and node rendering, not of packaging, so it moved to `AperasKG/artifacts/archive/Aperas-treeview-design.md` §16. It is to be picked up when that document is migrated into the graph.
  
  - **Discussion**: <a name='id/BlockNode:00E80Q27HR002' class='aperas-anchor aperas-id'></a> [Freeflow](../discussion/packaging.md#id/BlockNode:00CDWB1Y6R001) holds the original write-up of the gap.

- **Client-side graph root**: <a name='id/BlockNode:00CDZQJVG8002' class='aperas-anchor aperas-id'></a> The `graph` field of `aperas.config.json` takes either a plain path, as a shorthand, or `{ "apeiron": "...", "artifacts": "..." }` for independent roots. It was verified live from the built bundle.
  
  - **Resolution**: <a name='id/BlockNode:00E80Q28T8002' class='aperas-anchor aperas-id'></a> `resolveEffectiveApeironRoot()` and `resolveEffectiveArtifactsRoot()` (`graphConfig.ts`) each check their own variable before config discovery and the fallback. The variables are `APERAS_APEIRON_ROOT` and `APERAS_ARTIFACTS_ROOT`, set by `aperas service start` and `restart`.
  - **Callers**: <a name='id/BlockNode:00E80Q28T8003' class='aperas-anchor aperas-id'></a> The existing callers of `getArtifactsDir()` needed no change of signature at all. They are `runTrack`, `runIngest` and `runProject`, and the shared helpers `apeironNgn/artifacts.ts`, `folders.ts` and `node.ts`.
  - **Verification**: <a name='id/BlockNode:00E80Q28T8004' class='aperas-anchor aperas-id'></a> The built bundle was cold-started from a cwd deep inside `AperasKG/`, and the lock recorded the real discovered paths of both roots, not the fallback. `aperas project` was then run from an unrelated cwd (`monorepo/`), and it read and wrote the correctly bound `artifacts/`.
  - **Discussion**: <a name='id/BlockNode:00E80Q28T8005' class='aperas-anchor aperas-id'></a> [Freeflow](../discussion/packaging.md#id/BlockNode:00CDZM30JG001).

- **Missing bootstrap for a brand-new graph**: <a name='id/BlockNode:00CP9R475R001' class='aperas-anchor aperas-id'></a> `rehydrateStore` (`store.ts`) treats a missing `Apeiron/*.jsonld` instance file as `ENOENT`, not as an empty graph, so a fresh directory with no store files crashed the service on startup. Found live installing the published `aperas` package into a brand-new project.
  
  - **Symptom**: <a name='id/BlockNode:00E80Q2ASG002' class='aperas-anchor aperas-id'></a> Only the generic "did not become ready in time" of `aperas serve` and `aperas service start` showed, and nothing pointed at the real cause.
  - **Fix**: <a name='id/BlockNode:00E80Q2ASG003' class='aperas-anchor aperas-id'></a> A new `aperas init` command creates `aperas.config.json`, the four empty instance files and `artifacts/`, as [history](../history/packaging.md#id/BlockNode:00CP9QYPNG000) records.
- **No skill counterpart for an installed `aperas`**: <a name='id/BlockNode:00CP9R475R002' class='aperas-anchor aperas-id'></a> This project's `aperas` and `kg-doc-ingest` skills only ever lived in this repository's `.claude/skills/`. So an agent working against a plain `npm install -g aperas` had the CLI with none of the graph-first discipline that the skill encodes.
  
  - **Fix**: <a name='id/BlockNode:00E80Q2C28002' class='aperas-anchor aperas-id'></a> Both skills are bundled into the published package (`dist/skills/`), and `aperas skill install` copies them into an agent's own `.claude/skills/`, as [history](../history/packaging.md#id/BlockNode:00CP9QYPNG001) records.
- **Contents and fields of the 0.3.0 package**: <a name='id/BlockNode:00D9S4Y1H000H' class='aperas-anchor aperas-id'></a> The build ships a `__pycache__` file, and the package lacks `engines`, `repository`, `homepage`, `bugs`, `files` and the changelog. Filed 2026-10-24, from the survey of the 0.3.0 package.
  
  - **Symptom**: <a name='id/BlockNode:00D9S4Y1H000J' class='aperas-anchor aperas-id'></a> `npm pack --dry-run` and `npm publish --dry-run` give `aperas@0.3.0`, 178 files, 2.5 MB packed and 7.4 MB unpacked, tag `latest`. One file should not ship, `skills/aperas/scripts/__pycache__/skill_drift.cpython-314.pyc`. The `package.json` of `packages/cli` has no `engines`, `repository`, `homepage`, `bugs` or `files`, and `CHANGELOG.md` is not in `dist`.
  - **Wanted**: <a name='id/BlockNode:00D9S4Y1H000K' class='aperas-anchor aperas-id'></a> Decided by the orchestrator on 2026-10-24. The build skips `__pycache__` when it copies the skills, and copies `CHANGELOG.md` into `dist`. The package gets `engines` (`node >=22`, the only version run), `repository`, `homepage`, `bugs` and `files`.
  - **Source**: <a name='id/BlockNode:00D9S4Y1H000M' class='aperas-anchor aperas-id'></a> The coder's Turn 55 survey, its dry runs. Built by the coder's Turn 57.
  - **Closing condition**: <a name='id/BlockNode:00D9S4Y1H000N' class='aperas-anchor aperas-id'></a> `npm pack --dry-run` lists no `.pyc` file and lists the changelog, and the fields are present in the published `package.json`. The orchestrator and the user read the dry run again before the publish.
  - **Resolution**: <a name='id/BlockNode:00D9TGC5D8001' class='aperas-anchor aperas-id'></a> Built by the coder's Turn 57 on 2026-10-24. `buildPlan.mjs`, new and used by `build.mjs`, gives `dist/package.json` the missing fields, copies the skills without `__pycache__` and `*.pyc`, and copies `CHANGELOG.md` into `dist`.
    
    - **Fields**: <a name='id/BlockNode:00E80Q3790002' class='aperas-anchor aperas-id'></a> `engines` (`node >=22`), `repository`, `homepage`, `bugs` and an explicit `files` list (`aperas.js`, `web`, `skills`, `README.md`, `LICENSE`, `CHANGELOG.md`). The build fails when a name of `files` is missing.
    - **Proof**: <a name='id/BlockNode:00E80Q3790003' class='aperas-anchor aperas-id'></a> A stray `.pyc` was placed in `skills/aperas/scripts/` before the build, and `npm pack --dry-run` shows none. It gives 178 files (177 plus the changelog), 2.5 MB packed and 7.4 MB unpacked.
    - **Test**: <a name='id/BlockNode:00E80Q3790004' class='aperas-anchor aperas-id'></a> `tests/shell/buildPlan.test.ts`, 3 cases in `commit`: the fields of the package, the skills copied without `__pycache__` and `.pyc`, and the files copied from the repository.
    - **Checks**: <a name='id/BlockNode:00E80Q3790005' class='aperas-anchor aperas-id'></a> After the turn, `tsc` clean for core, cli and web; `essential` 74 of 74 (3.4 s); `commit` 1109 of 1109 (43.6 s of 60); `tools` 15 of 15; `cutover` 18 of 18 (22.5 s of 40); `models` 187 of 187; `differential` 31 of 31 (26.8 s of 40).
    - **Still to do**: <a name='id/BlockNode:00E80Q3790006' class='aperas-anchor aperas-id'></a> From the closing condition, the dry run read again by the orchestrator and the user before the publish (the coder's Turn 60, then step 7).
- **Fallback root of an installed package**: <a name='id/BlockNode:00D9S4Y1H000P' class='aperas-anchor aperas-id'></a> An installed package with no config and no variables binds to a path four directories above the install, and the first write fails with ENOENT. Filed 2026-10-24, from the survey of the 0.3.0 package.
  
  - **Symptom**: <a name='id/BlockNode:00D9S4Y1H000Q' class='aperas-anchor aperas-id'></a> With no `aperas.config.json` and none of the root variables set, the installed package takes the graph roots from a path four directories above its own install. The first write then fails with ENOENT, and nothing says what to do.
  - **Wanted**: <a name='id/BlockNode:00D9S4Y1H000R' class='aperas-anchor aperas-id'></a> Decided by the orchestrator on 2026-10-24. It refuses to start and tells the user to run `aperas init`.
  - **Source**: <a name='id/BlockNode:00D9S4Y1H000S' class='aperas-anchor aperas-id'></a> The coder's Turn 55 survey. Built by the coder's Turn 57.
  - **Closing condition**: <a name='id/BlockNode:00D9S4Y1H000T' class='aperas-anchor aperas-id'></a> A test of an installed package with no config and no variables exits non-zero with a message that names `aperas init`, and creates nothing on disk. For the rest of the run the two root variables are set to scratch roots (see the last entry of this list).
  - **Resolution**: <a name='id/BlockNode:00D9TGE6J8001' class='aperas-anchor aperas-id'></a> Built by the coder's Turn 57 on 2026-10-24. `service start`, `restart` and `serve` refuse when the resolved Apeiron root is not a directory, with exit 1 and nothing created.
    
    - **Message**: <a name='id/BlockNode:00E80Q38M0002' class='aperas-anchor aperas-id'></a> It gives the path and how it was resolved (a variable, a config file or the fallback), and says to run `aperas init`. `restart` refuses before it stops the running service.
    - **Decision**: <a name='id/BlockNode:00E80Q38M0003' class='aperas-anchor aperas-id'></a> Taken on the coder's Question. Any resolved root that is not a directory is refused, a config that points at a missing directory included, since a config pointing nowhere is as much an error as no config. In a checkout the fallback `<checkout>/AperasKG` stays when it exists.
    - **Tests**: <a name='id/BlockNode:00E80Q38M0004' class='aperas-anchor aperas-id'></a> `tests/service/noGraph.test.ts`, 6 cases in `commit`. They cover the variable (the message names the path, the variable and `aperas init`; exit 1; nothing created), a path that is a file, and the message function for the variable and the config file. They also cover the checkout's fallback not refused, the installed bundle with no variable and no config (the fallback named, exit 1, nothing created), and `aperas init` in a scratch directory followed by `service start`, `status` and `stop`.
    - **Bundle test**: <a name='id/BlockNode:00E80Q38M0005' class='aperas-anchor aperas-id'></a> It leaves the two root variables unset on purpose, because the resolution is under test. A check that no `aperas.config.json` exists above the scratch bundle guards it, and this was accepted.
    - **Checks**: <a name='id/BlockNode:00E80Q38M0006' class='aperas-anchor aperas-id'></a> Those of [the package entry](#id/BlockNode:00D9S4Y1H000H).
    - **Design**: <a name='id/BlockNode:00E80Q38M0007' class='aperas-anchor aperas-id'></a> The rule is in [the service lifecycle](../design/packaging.md#id/BlockNode:00D9TDWRY0001).
- **Default rules of the migration scripts**: <a name='id/BlockNode:00D9S4Y1H000V' class='aperas-anchor aperas-id'></a> `migrate-mirror.py` and `verify-migration.py` stop by default on any graph but this project's own. Filed 2026-10-24, from the survey of the 0.3.0 package.
  
  - **Symptom**: <a name='id/BlockNode:00D9S4Y1H000W' class='aperas-anchor aperas-id'></a> Two of the six rules of the two scripts hold only for this project's graph, and a run on another graph stops on them.
  - **Wanted**: <a name='id/BlockNode:00D9S4Y1H000X' class='aperas-anchor aperas-id'></a> Decided by the user on 2026-10-24. The default becomes the general rules 1, 2, 5 and 6, and the two project-specific ones (3 and 4) are opt-in, with `--rules 123456` for all six.
  - **Source**: <a name='id/BlockNode:00D9S4Y1H000Y' class='aperas-anchor aperas-id'></a> The coder's Turn 55 survey and the decision of the user. Built by the coder's Turn 57.
  - **Related**: <a name='id/BlockNode:00D9S4Y1H000Z' class='aperas-anchor aperas-id'></a> [`migrate-mirror.py --help` is taken as the graph root](core.md#id/BlockNode:00D9R319TR001), the other point of the same scripts, resolved on 2026-10-24 by Turns 57 and 61.
  - **Closing condition**: <a name='id/BlockNode:00D9S4Y1H0010' class='aperas-anchor aperas-id'></a> Both scripts run to the end on a graph that is not this project's, with no `--rules`, and `--rules 123456` gives the old behaviour on this project's own mirror. The usage text says which rules are the default.
  - **Resolution**: <a name='id/BlockNode:00D9TGFRH8001' class='aperas-anchor aperas-id'></a> Built by the coder's Turn 57 on 2026-10-24. Both scripts default to the general rules 1, 2, 5 and 6, and `--rules 123456` (all six) or `--rules 34` opts in to the project's own. The usage text says which rules are the default.
    
    - **Callers**: <a name='id/BlockNode:00E80Q39XR002' class='aperas-anchor aperas-id'></a> `cutover-rehearsal.py` passes `--rules 123456`. The differential tools and the three corpus tests keep `--rules 123456` too, because they migrate this project's graph, as decided on the coder's Question.
    - **Usage error**: <a name='id/BlockNode:00E80Q39XR003' class='aperas-anchor aperas-id'></a> In the same turn a first argument that starts with `-` or is not a directory became a usage error, with exit 2 and nothing read or written. See [the entry on `--help`](core.md#id/BlockNode:00D9R319TR001), which stays open for two small points.
    - **Proof**: <a name='id/BlockNode:00E80Q39XR004' class='aperas-anchor aperas-id'></a> On a scratch copy of the pre-migration backup, 6 files and `UNEXPECTED differences: 0`. A second run changes 0 files, and the rehearsal passes 7 of 7.
    - **Test**: <a name='id/BlockNode:00E80Q39XR005' class='aperas-anchor aperas-id'></a> `rehearsal/migrationScripts.test.ts`, 5 cases in `cutover`. A graph without the project documents migrates under the default and the checker passes, and the default leaves the project documents alone, with rules 3 and 4 opt-in. Rule 4 on a graph without the profile stops and writes nothing, and each script gives its usage error.
    - **Checks**: <a name='id/BlockNode:00E80Q39XR006' class='aperas-anchor aperas-id'></a> `cutover` 18 of 18 (22.5 s of 40), and the others as in [the package entry](#id/BlockNode:00D9S4Y1H000H).
- **Refused ids on stderr**: <a name='id/BlockNode:00D9S4Y1H0011' class='aperas-anchor aperas-id'></a> The refusal of an unmigrated mirror prints every one of them, 72.8 KB on stderr. Filed 2026-10-24, from the survey of the 0.3.0 package.
  
  - **Symptom**: <a name='id/BlockNode:00D9S4Y1H0012' class='aperas-anchor aperas-id'></a> The service's refusal to load an unmigrated mirror lists each refused id on stderr, 72.8 KB in the case seen. It buries the message of what to do.
  - **Wanted**: <a name='id/BlockNode:00D9S4Y1H0013' class='aperas-anchor aperas-id'></a> Decided by the orchestrator on 2026-10-24. At most 20 ids and the count go on stderr, and the full list goes in `service.log`.
  - **Source**: <a name='id/BlockNode:00D9S4Y1H0014' class='aperas-anchor aperas-id'></a> The coder's Turn 55 survey. Built by the coder's Turn 57.
  - **Closing condition**: <a name='id/BlockNode:00D9S4Y1H0015' class='aperas-anchor aperas-id'></a> A test on an unmigrated scratch mirror finds at most 20 ids and the count on stderr, and the whole list in `service.log`. The refusal status is the same as before.
  - **Resolution**: <a name='id/BlockNode:00D9TGGR38001' class='aperas-anchor aperas-id'></a> Built by the coder's Turn 57 on 2026-10-24. The refusal of an unmigrated mirror names at most 20 ids and the count, and says that the full list is in the log. The full list goes to `<run dir>/service.log`.
    
    - **Tests**: <a name='id/BlockNode:00E80Q3B90002' class='aperas-anchor aperas-id'></a> `tests/service/refusalLength.test.ts`, 2 cases in `commit`, on a scratch mirror with more than 20 refused documents. The start names at most 20 ids and the count, says where the whole list is, and the log holds them all. A refused `reload` says the same in the same few lines and keeps the graph.
    - **Checks**: <a name='id/BlockNode:00E80Q3B90003' class='aperas-anchor aperas-id'></a> As in [the package entry](#id/BlockNode:00D9S4Y1H000H).
- **The socket and its directory are open to the group**: <a name='id/BlockNode:00E9EESP1R002' class='aperas-anchor aperas-id'></a> The unix socket and its run directory are group-readable and group-writable.
  
  - **Symptom**: <a name='id/BlockNode:00E9EESP1R003' class='aperas-anchor aperas-id'></a> On this machine the socket is `srwxrwxr-x` and the directory is `drwxrwxr-x`, and the handshake is not a credential.
  - **Cause**: <a name='id/BlockNode:00E9EESP1R004' class='aperas-anchor aperas-id'></a> The service sets no mode on either. This mattered little while a bare socket gave the operations of one project; it matters once the socket answers every operation over HTTP.
  - **Wanted**: <a name='id/BlockNode:00E9EESP1R005' class='aperas-anchor aperas-id'></a> The directory is 0700 and the socket is 0600 ([The HTTP API](../design/packaging.md#id/BlockNode:00E9EEM3DG001)).
  - **Closing condition**: <a name='id/BlockNode:00E9EESP1R006' class='aperas-anchor aperas-id'></a> A test creates the run directory and the socket and checks both modes.
  - **Resolution**: <a name='id/BlockNode:00E9ZJY68G001' class='aperas-anchor aperas-id'></a> Changed, built and verified on 2026-12-13, and running in the real service since its restart that day. The run directory is made at 0700 and a wider existing one is tightened at start (`ensureRunDir` in `serviceLock.ts`), and the socket is set to 0600 as the bind completes (`service.ts`). The test `socketModes.test.ts`, named in the service suite, checks both modes and the tightening, and the commit suite passed 1483 of 1483 in 42.6 s and the processes suite 28 of 28 in 22.7 s.
    
    - **Not yet running**: <a name='id/BlockNode:00E9ZJY68G002' class='aperas-anchor aperas-id'></a> The real service takes the change only after `npm run refresh:built` and a restart that the user approves.
    - **A directory not the user's**: <a name='id/BlockNode:00E9ZJY68G003' class='aperas-anchor aperas-id'></a> A start does not refuse when the run directory is not the user's. The chmod fails with EPERM, the failure is tolerated and the socket is still 0600, and refusing would break a `runtimeDir` the user points at a shared place.
    - **Files of the run directory**: <a name='id/BlockNode:00E9ZJY68G004' class='aperas-anchor aperas-id'></a> The lock, token and log keep their own modes and are protected by the directory.
  - **Source**: <a name='id/BlockNode:00E9EESP1R007' class='aperas-anchor aperas-id'></a> The coder's code map of the network API, 2026-12-11 (the access control of the unix socket), read as a mode on the running service and not changed. Filed 2026-12-12.
