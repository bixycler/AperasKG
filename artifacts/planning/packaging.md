---
description: The 19-step packaging build-out, all done and verified, from the three-package workspace split through the `aperas` dispatcher.
---

# Packaging — Planning <a name='id/BlockNode:00CDDVCDW8001' class='aperas-anchor aperas-id'></a>

The 19-step packaging build-out, all done and verified, from the three-package workspace split through the `aperas` dispatcher.

## Implementation Plan <a name='id/BlockNode:00CDDVCDW8002' class='aperas-anchor aperas-id'></a>

The build-out was broken down below once [the graph-location question](../issues/packaging.md#id/BlockNode:00CDDVC8N0002) had an answer. All 19 numbered steps are done and verified (see [history](../history/packaging.md#id/BlockNode:00CDDVCKCG002) for the closing summary).

## Task Breakdown <a name='id/BlockNode:00CDDVCDW8003' class='aperas-anchor aperas-id'></a>

1. [x] Create `packages/{core,cli,web}` with their own `package.json`/`tsconfig.json`, matching the file assignment in [Workspace Split](../design/packaging.md#id/BlockNode:00CDGTZHSR001).
2. [x] Move files via `git mv` (preserve history), rewrite cross-package imports to the `@aperas/core/...` subpath form.
3. [x] Root `package.json`: <a name='id/BlockNode:00CDGV1RKR001' class='aperas-anchor aperas-id'></a> workspaces field, updated `kg:*` script paths, dropped dead deps.
4. [x] Rename `Aperas/web/` -> `Aperas/monorepo/`; update `skills/kg-doc-ingest/SKILL.md`'s path references (the only other place in the repo naming this directory).
5. [x] `npm install` at the new root (materializes workspace symlinks), `npx tsc --noEmit` in each package.
6. [x] Smoke-test: <a name='id/BlockNode:00CDGV1RKR004' class='aperas-anchor aperas-id'></a> restart the ApeironNgn service and run a couple of real `kg:*` commands (`kg:tree`, `kg:backlinks`) from the new location against the real graph, confirm output matches pre-split.
7. [x] Export `main` from every `kgX.ts` (leaving the existing `if (process.argv[1]?.endsWith(...)) main()` self-invocation guard untouched underneath it).
8. [x] **Add `packages/cli/src/aperas.ts`**: <a name='id/BlockNode:00CDH90MNG003' class='aperas-anchor aperas-id'></a> It is the dispatcher, with three parts.
   
   - **Verb table**: <a name='id/BlockNode:00E93E49NR001' class='aperas-anchor aperas-id'></a> A static verb-to-module table, which also doubles as the top-level `--help` and no-args listing.
   - **Argv**: <a name='id/BlockNode:00E93E49NR002' class='aperas-anchor aperas-id'></a> Argv is re-sliced before the target's `main()` is called.
   - **Unknown verb**: <a name='id/BlockNode:00E93E49NR003' class='aperas-anchor aperas-id'></a> A clean error lists the valid verbs.
9. [x] **Root `package.json`**: <a name='id/BlockNode:00CDH90MNG004' class='aperas-anchor aperas-id'></a> Add an `"aperas": "tsx packages/cli/src/aperas.ts"` script.
   
   - **Not a `bin` yet**: <a name='id/BlockNode:00E93E5CRG001' class='aperas-anchor aperas-id'></a> It is deliberately not a real `bin` or build yet (see [the runtime question](../discussion/packaging.md#id/BlockNode:00CDDVC33G009), still open).
10. [x] Spot-check a handful of verbs through `aperas <verb>` against their `kg:<verb>` equivalent, confirm identical output.
11. [x] **Re-run `npm run verify`**: <a name='id/BlockNode:00CDH90MNG006' class='aperas-anchor aperas-id'></a> It calls `run*` directly, so it should be unaffected either way. A regression there means something broke in a shared file, not the dispatcher.
12. [x] Add `identity.json` (machine-local, gitignored) reader/writer replacing `APERAS_MACHINE_NUMBER` env-var-only lookup in `snowflake.ts`.
13. [x] **Add `aperas.config.json` discovery**: <a name='id/BlockNode:00CDHSZ05G003' class='aperas-anchor aperas-id'></a> It has a search and a fallback.
    
    - **Search**: <a name='id/BlockNode:00E93E7QWR001' class='aperas-anchor aperas-id'></a> An upward search from cwd, resolving `graph`/`parent` pointers.
    - **Fallback**: <a name='id/BlockNode:00E93E7QWR002' class='aperas-anchor aperas-id'></a> When no config is found, fall back to today's hop-counted `getArtifactsDir()`, so this repo's own dev setup keeps working unmigrated.
14. [x] **Verify**: <a name='id/BlockNode:00CDHSZ05G004' class='aperas-anchor aperas-id'></a> Two cases hold.
    
    - **Config-free checkout**: <a name='id/BlockNode:00E93E8T90001' class='aperas-anchor aperas-id'></a> This repo, for now, still resolves the graph exactly as before.
    - **Nested config**: <a name='id/BlockNode:00E93E8T90002' class='aperas-anchor aperas-id'></a> A synthetic one, a fake team/member pair of directories, resolves both levels and their `parent` link correctly.
15. [x] **Build script (e.g. `packages/cli/build.mjs`)**: <a name='id/BlockNode:00CDW3XN08002' class='aperas-anchor aperas-id'></a> It has two outputs (see [Distribution](../design/packaging.md#id/BlockNode:00CDW3R42G001)).
    
    - **Bundle**: <a name='id/BlockNode:00E93E9YHG001' class='aperas-anchor aperas-id'></a> `esbuild` bundles `aperas.ts` to `packages/cli/dist/aperas.js`, with `--external:oxigraph` and a `#!/usr/bin/env node` banner.
    - **Package file**: <a name='id/BlockNode:00E93E9YHG002' class='aperas-anchor aperas-id'></a> A generated minimal `dist/package.json` holds `bin`, the synced `name` and `version`, and `oxigraph` as a real dependency.
16. [x] Verify the built bundle standalone: <a name='id/BlockNode:00CDW3XN08003' class='aperas-anchor aperas-id'></a> `node packages/cli/dist/aperas.js tree --depth 1` (no `tsx`) against the real graph, confirm it matches the dev-mode dispatcher's output.
17. [x] Rewrite each `kgX.ts`'s own `printHelp({ usage: ... })` string(s) from `kg:X --` to `aperas <verb>`, dropping the npm-script-only ` --` separator that `aperas` doesn't need.
18. [x] **Verify the help labels**: <a name='id/BlockNode:00CDW3XN08005' class='aperas-anchor aperas-id'></a> `aperas <verb> --help` for a handful of commands now shows `aperas <verb> ...` as its usage line.
    
    - **The `kg:X` scripts**: <a name='id/BlockNode:00E93EC32G001' class='aperas-anchor aperas-id'></a> The `kg:X` npm scripts, still pointing at the same files directly, are unaffected, since this only changes the printed label, not the actual argv parsing.
19. [x] **Explicit-start service redesign**: <a name='id/BlockNode:00CDX7VWY0002' class='aperas-anchor aperas-id'></a> Done, shipped.
    
    - **Auto-spawn dropped**: <a name='id/BlockNode:00E93EDBYG001' class='aperas-anchor aperas-id'></a> `ensureServiceRunning()` no longer spawns the service. It errors, pointing at `aperas service start`.
    - **`aperas service start`**: <a name='id/BlockNode:00E93EDBYG002' class='aperas-anchor aperas-id'></a> It binds a fresh service to the graph resolved from that invocation's own cwd. `restart` is updated to re-resolve and rebind the same way.
    - **Lock and socket**: <a name='id/BlockNode:00E93EDBYG003' class='aperas-anchor aperas-id'></a> They moved to a fixed `$XDG_RUNTIME_DIR`-based location, independent of cwd and code install path.
    - **Verified**: <a name='id/BlockNode:00E93EDBYG004' class='aperas-anchor aperas-id'></a> Live in dev and built-bundle modes, with the full `npm run verify` suite still clean (see [Resolved](../discussion/packaging.md#id/BlockNode:00CDXFWK3R001)).
    - **The gap left**: <a name='id/BlockNode:00E93EDBYG005' class='aperas-anchor aperas-id'></a> Client-side `getArtifactsDir()` callers not honoring the bound graph root were the one gap this pass left. A follow-up pass closed it (see [Resolved: two-path graph config](../discussion/packaging.md#id/BlockNode:00CDZM30JG001)).
20. [x] **This Task Breakdown is complete**: <a name='id/BlockNode:00CDX7VWY8000' class='aperas-anchor aperas-id'></a> Done, with no open gaps (see [history](../history/packaging.md#id/BlockNode:00CDDVCKCG002) for the closing summary).
    
    - **`kg:show <ref>`**: <a name='id/BlockNode:00E93EENQR001' class='aperas-anchor aperas-id'></a> It was previously tracked here and turned out to be a TreeView/node-rendering gap rather than a packaging one. It moved to `AperasKG/artifacts/archive/Aperas-treeview-design.md` §16, to be picked up when that document itself gets migrated.
    - **The graph-root gap**: <a name='id/BlockNode:00E93EENQR002' class='aperas-anchor aperas-id'></a> The client-side `getArtifactsDir()` graph-root gap flagged during item 19 has since been closed too.

## Verification Plan <a name='id/BlockNode:00CDDVCDW8004' class='aperas-anchor aperas-id'></a>
