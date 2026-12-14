---
description: The full packaging effort, done with no open gaps — dispatcher, workspace split, configuration, build, and the explicit-start service redesign all shipped.
---

# Packaging — History <a name='id/BlockNode:00CDDVCKCG001' class='aperas-anchor aperas-id'></a>

The full packaging effort, done with no open gaps: dispatcher, workspace split, configuration, build, and the explicit-start service redesign all shipped.

## Current Status <a name='id/BlockNode:00CDDVCKCG002' class='aperas-anchor aperas-id'></a>

The full packaging effort is done, with no open gaps, and every part of it is shipped and verified.

- **Shipped parts**: <a name='id/BlockNode:00E93MPECG001' class='aperas-anchor aperas-id'></a> The rename to `packaging.md`, the 3-way workspace split, the `aperas` dispatcher, `identity.json`/`aperas.config.json` configuration (including two independent path roots), a real build-to-`bin`, and the explicit-start service redesign. See [Configuration](../design/packaging.md#id/BlockNode:00CDHSJQE8001), [Workflow](../design/packaging.md#id/BlockNode:00CDY7PGG0001), and [Distribution](../design/packaging.md#id/BlockNode:00CDW3R42G001).
- **`kg:show <ref>`**: <a name='id/BlockNode:00E93MPECG002' class='aperas-anchor aperas-id'></a> A raw single-node inspection command, once tracked here. It turned out to be a TreeView/node-rendering gap rather than a packaging one, and moved to `AperasKG/artifacts/archive/Aperas-treeview-design.md`.

## Milestones <a name='id/BlockNode:00CDDVCKCG003' class='aperas-anchor aperas-id'></a>

- **Workspace split**: <a name='id/BlockNode:00CDH1CNN8002' class='aperas-anchor aperas-id'></a> `packages/core`/`cli`/`web` under `Aperas/monorepo/`. All three type-check clean, and the full `npm run verify` harness (18 checks) passes end-to-end from the new location.

- **`aperas` dispatcher**: <a name='id/BlockNode:00CDHAY1P8002' class='aperas-anchor aperas-id'></a> Every `kgX.ts` exports its own `main()`, and a static verb table in `packages/cli/src/aperas.ts` argv-dispatches to it. `npm run aperas -- <verb> <args>` is verified identical to the matching `kg:<verb>` script for several read/write verbs, and the full `verify` harness still passes. It was not yet an installable global binary: that was [the runtime question](../discussion/packaging.md#id/BlockNode:00CDDVC33G009), deliberately untouched.

- **Identity and help text**: <a name='id/BlockNode:00CDY84BJ8002' class='aperas-anchor aperas-id'></a> The machine-local `machineNumber` moved out of the env-var-only `APERAS_MACHINE_NUMBER` lookup into `$XDG_CONFIG_HOME/aperas/identity.json`, with a reader/writer plus `aperas identity show`/`set <n>`. Every `kgX.ts`'s own `--help`/missing-arg usage line was rewritten from `kg:X --` to `aperas <verb>`. The full `verify` suite still passes.

- **Build-to-`bin`**: <a name='id/BlockNode:00CDY85ZQG002' class='aperas-anchor aperas-id'></a> `packages/cli/build.mjs` (`esbuild`, `oxigraph` external) produces a self-contained `packages/cli/dist/`, with the bundle plus a generated minimal `package.json` that has a real `bin` entry. It is verified running standalone via plain `node`, no `tsx`, against the real graph. It resolves [the runtime question](../discussion/packaging.md#id/BlockNode:00CDDVC33G009).

- **Explicit-start service redesign**: <a name='id/BlockNode:00CDY87KN8001' class='aperas-anchor aperas-id'></a> `ensureServiceRunning()` no longer auto-spawns, so the service is started and stopped only by explicit commands. It is verified live in dev and built-bundle modes, with the full `verify` suite clean. It resolves [the graph-location question](../discussion/packaging.md#id/BlockNode:00CDDVC33G00A).
  
  - **Commands**: <a name='id/BlockNode:00E93MYTTG002' class='aperas-anchor aperas-id'></a> `aperas service start`/`stop`/`restart` (`kgService.ts`) are the only commands touching the service process directly. `start`/`restart` are the only place `process.cwd()` is read to resolve and bind a graph.
  - **Lock and socket**: <a name='id/BlockNode:00E93MYTTG003' class='aperas-anchor aperas-id'></a> Moved to a fixed `$XDG_RUNTIME_DIR`-based location.

- **`aperas.config.json`**: <a name='id/BlockNode:00CDY8A3KG002' class='aperas-anchor aperas-id'></a> Created at `AperasKG/aperas.config.json` (`{ "graph": "." }`), marking `AperasKG` as its own graph root. The design doc's [Configuration](../design/packaging.md#id/BlockNode:00CDHSJQE8001) and [Workflow](../design/packaging.md#id/BlockNode:00CDY7PGG0001) sections were written up to match. It is verified live.
  
  - **Verified live**: <a name='id/BlockNode:00E93MYX08002' class='aperas-anchor aperas-id'></a> The service was stopped and the built bundle cold-started from a cwd deep inside `AperasKG/artifacts/`. It discovered the config by walking up (not the dev fallback) and bound to the real path. An ordinary command run from an unrelated cwd (`monorepo/`) still connected correctly through the fixed-location socket.

- **Two-path graph config**: <a name='id/BlockNode:00CDZQWM0G002' class='aperas-anchor aperas-id'></a> Gap closed. The `graph` field of `aperas.config.json` now takes either a plain path (shorthand) or `{ "apeiron": "...", "artifacts": "..." }` (independent roots). It closes the one gap flagged in the previous milestone.
  
  - **Callers**: <a name='id/BlockNode:00E93MYYQ8000' class='aperas-anchor aperas-id'></a> `getArtifactsDir()`'s remaining callers (`runTrack`/`runIngest`/`runProject`, the shared `apeironNgn/artifacts.ts`/`folders.ts`/`node.ts` helpers) now resolve correctly via an env-var-first default (`APERAS_ARTIFACTS_ROOT`, set alongside `APERAS_APEIRON_ROOT` at `aperas service start`/`restart` time), with zero signature changes anywhere.
  - **Verified live**: <a name='id/BlockNode:00E93MYYQ8001' class='aperas-anchor aperas-id'></a> The built bundle was cold-started from a cwd deep inside `AperasKG/`, and the lock recorded the real discovered paths for both roots (not the coincidental fallback). `aperas project` then ran from an unrelated cwd and read and wrote against the correctly-bound `artifacts/`.

- **Published to npm**: <a name='id/BlockNode:00CP9QYPN8001' class='aperas-anchor aperas-id'></a> `aperas` shipped for real on the public npm registry (`0.1.2` through `0.2.6`). It closed the gap between "builds to a real `bin`" and "an end user can actually get it" (see [Distribution](../design/packaging.md#id/BlockNode:00CDW3R42G001)).
- **`aperas init`**: <a name='id/BlockNode:00CP9QYPNG000' class='aperas-anchor aperas-id'></a> Added, because a fresh graph directory had no way to bootstrap `aperas.config.json`/`Apeiron/`/`artifacts/`. It was found live installing the published package into a brand-new project, whose service crashed on startup with a misleading generic timeout rather than a real "this directory was never initialized" error. The fix is a new command of this name (see [Configuration](../design/packaging.md#id/BlockNode:00CDHSJQE8001)).
- **`aperas skill install`**: <a name='id/BlockNode:00CP9QYPNG001' class='aperas-anchor aperas-id'></a> Added, because an agent working against an installed `aperas` binary had the CLI but none of the graph-first discipline that this project's own `aperas`/`kg-doc-ingest` skills encode, which only ever lived in this repo's own `.claude/skills/`. Both skills are bundled into the published package, and the command copies them into an agent's own skill directory (see [Distribution](../design/packaging.md#id/BlockNode:00CDW3R42G001)).
- **The handshake and the built copy**: <a name='id/BlockNode:00E5KQM18R001' class='aperas-anchor aperas-id'></a> 2026-12-06. [Batch 19](../planning/core.md#id/BlockNode:00E5E3DXX0001) is built.
  
  - **Handshake**: <a name='id/BlockNode:00E93MZ5DG002' class='aperas-anchor aperas-id'></a> The handshake of the service carries the set of its operations and the stored shape of the mirror, so an old service and a new client refuse each other with the restart message ([the identity and the handshake](../design/packaging.md#id/BlockNode:00D9YRBH4G001)).
  - **Fingerprint**: <a name='id/BlockNode:00E93MZ5DG003' class='aperas-anchor aperas-id'></a> The fingerprint of the code leaves out the tests.
  - **Built copy**: <a name='id/BlockNode:00E93MZ5DG004' class='aperas-anchor aperas-id'></a> The real service runs from a built copy of the bundle, renewed by `npm run refresh:built` ([the built copy](../design/packaging.md#id/BlockNode:00E5EDGKHR001)).
- **The socket and its run directory tightened**: <a name='id/BlockNode:00E9ZK41DG000' class='aperas-anchor aperas-id'></a> 2026-12-13. The change closes [the issue](../issues/packaging.md#id/BlockNode:00E9EESP1R002), and it is built, verified and running in the real service since its restart.
  
  - **Modes**: <a name='id/BlockNode:00E9ZK41DR000' class='aperas-anchor aperas-id'></a> The run directory is made at 0700 and a wider existing one is tightened at start, and the socket is 0600 as the bind completes. A test in the service suite checks both.
  - **Checks**: <a name='id/BlockNode:00E9ZK41DR001' class='aperas-anchor aperas-id'></a> The commit suite passed 1483 of 1483 and the processes suite 28 of 28.
- **The first three steps of the work before the first integration**: <a name='id/BlockNode:00EAJ6TDZG001' class='aperas-anchor aperas-id'></a> 2026-12-14. The search option, the link status and the atomic mirror write were built and verified, and on that day the real service still ran the build before them.
  
  - **The search option**: <a name='id/BlockNode:00EAJ6TDZG002' class='aperas-anchor aperas-id'></a> The setting `search` (default `off`, `APERAS_SEARCH`), the always-listed operation `search`, the status line and the structural test that `off` loads no search module. See [The search option](../design/scale.md#id/BlockNode:00E9ZFMZD8001).
  - **The link status**: <a name='id/BlockNode:00EAJ6TDZG003' class='aperas-anchor aperas-id'></a> A standing status of the broken links of every graph, stamped per graph and kept current by the writes, with a coarse and a fine gate at start and reload and `check-links --full`. On a copy of the real mirror (31,699 nodes) a start went from 4.66 s to 1.9 to 2.0 s, and the sweep of a start on identical files from 2.7 to 3.1 s to 67 to 68 ms. See [The link status](../design/scale.md#id/BlockNode:00E9ZQYYV0001).
  - **The atomic mirror write**: <a name='id/BlockNode:00EAJ6TDZG004' class='aperas-anchor aperas-id'></a> `writeGraph` and `dumpMirror` write through a temporary file, an fsync, a rename and an fsync of the directory, a crash hook kills the service at four points of a flush, and the start removes the leftovers. A flush of the 12.6 MB blocks file costs 4.9 ms more. See [The atomic mirror write](../design/packaging.md#id/BlockNode:00E9ZFDXD0003).
  - **Checks**: <a name='id/BlockNode:00EAJ6TDZG005' class='aperas-anchor aperas-id'></a> `commit` 1,509 of 1,509 cases in 41.9 s of 60, `processes` 28 of 28 in 22.3 s of 30 and the new suite `caches` 13 of 13 in 15.6 s of 25, with `tsc --noEmit` clean on both packages (the orchestrator). See [The suites](../planning/packaging.md#id/BlockNode:00EAHCBJA8001) and [the `caches` suite](../design/testing.md#id/BlockNode:00EAJ5GMDG001).
  - **Issues resolved**: <a name='id/BlockNode:00EAJ6TDZG006' class='aperas-anchor aperas-id'></a> [The mirror is written in place](../issues/core.md#id/BlockNode:00E9XX4Y7R001), [No kill at a stated point](../issues/core.md#id/BlockNode:00E9XX4Y7R008) and [The sweeps cover two graphs only](../issues/core.md#id/BlockNode:00E9C4B5NG007).
