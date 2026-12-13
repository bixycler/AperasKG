---
description: The 19-step packaging build-out, all done and verified, from the three-package workspace split through the `aperas` dispatcher.
---

# Packaging — Planning <a name='id/BlockNode:00CDDVCDW8001' class='aperas-anchor aperas-id'></a>

The 19-step packaging build-out, all done and verified, from the three-package workspace split through the `aperas` dispatcher.

## Implementation Plan <a name='id/BlockNode:00CDDVCDW8002' class='aperas-anchor aperas-id'></a>

The build-out was broken down below once [the graph-location question](../issues/packaging.md#id/BlockNode:00CDDVC8N0002) had an answer. All 20 numbered steps are done and verified, the last being the completion note (see [history](../history/packaging.md#id/BlockNode:00CDDVCKCG002) for the closing summary).

- **The HTTP API**: <a name='id/BlockNode:00E9EEX20R001' class='aperas-anchor aperas-id'></a> The six questions are settled and recorded in [The HTTP API](../design/packaging.md#id/BlockNode:00E9EEM3DG001), the design of the direction of 2026-12-11. The steps follow in this order and carry no batch number.
  
  - **Tighten the socket**: <a name='id/BlockNode:00E9EEX20R002' class='aperas-anchor aperas-id'></a> Built and verified on 2026-12-13, and running in the real service since its restart ([the issue](../issues/packaging.md#id/BlockNode:00E9EESP1R002), resolved). The run directory is 0700 and the socket 0600, which needs no other step.
  - **The trial**: <a name='id/BlockNode:00E9EEX20R003' class='aperas-anchor aperas-id'></a> A small trial that HTTP runs on the unix socket, with no commitment to a route or a shape.
  - **The design of the API**: <a name='id/BlockNode:00E9EEX20R004' class='aperas-anchor aperas-id'></a> Settled and filed in [the interface of v1](../design/packaging.md#id/BlockNode:00EA1Z9CER001), with the catalog file named `aperas.catalog.json`, a graph named in the route and the shapes of the requests and answers stated.
  
  - **Structured results**: <a name='id/BlockNode:00EA1ZERQG001' class='aperas-anchor aperas-id'></a> The four results that are text for the terminal become data, `conflict` and `linkWarning` are carried to the caller, and the socket's protocol number is raised. The Node CLI builds its own text from the data, and the forms are in [the interface of v1](../design/packaging.md#id/BlockNode:00EA1Z9CER001) ([the issue](../issues/packaging.md#id/BlockNode:00EA1ZDCF0007)).
  - **Paths on every content mirror**: <a name='id/BlockNode:00EA1ZERQG002' class='aperas-anchor aperas-id'></a> The refusal of `notDesignedYet` in `address.ts` is lifted, so that a path resolves inside the graph named in the route ([the issue](../issues/packaging.md#id/BlockNode:00EA1ZDCF0001)).
  - **The route table, errors and version**: <a name='id/BlockNode:00EA1ZERQG003' class='aperas-anchor aperas-id'></a> The routes under `/v1/projects/<projectId>/`, the envelope, the error codes with their statuses, and the 404 `project_mismatch` for another project id.
  - **One door through the queue**: <a name='id/BlockNode:00E9EEX20R005' class='aperas-anchor aperas-id'></a> One handler on the socket and on TCP, every request through the one queue and the handshake check, and one allowlist per caller ([the issue](../issues/packaging.md#id/BlockNode:00E9EESP1G001)).
  - **The durability rule**: <a name='id/BlockNode:00E9EEX20R006' class='aperas-anchor aperas-id'></a> Decide what an acknowledged write promises an API caller ([the issue](../issues/packaging.md#id/BlockNode:00E9EESP20001)).
  - **Graphs created through the API**: <a name='id/BlockNode:00E9EEX20R007' class='aperas-anchor aperas-id'></a> The catalog, the handshake over the union, and a service that rebuilds its identity, timers and locks without a restart ([the issue](../issues/packaging.md#id/BlockNode:00E9EESP1R008)); the drop is refused while views or threads point into the graph.
  - **Search and batch routes**: <a name='id/BlockNode:00EA1ZGSEG001' class='aperas-anchor aperas-id'></a> `search` with its `{search, hits}` answer and the batch of ops in one queue slot, stopping at the first failure ([the interface of v1](../design/packaging.md#id/BlockNode:00EA1Z9CER001)).
  - **TCP with a secret**: <a name='id/BlockNode:00E9EEX20R008' class='aperas-anchor aperas-id'></a> The configured secret and bind address for WeKnora.
  
  - **The OpenAPI file and its test**: <a name='id/BlockNode:00EA1ZGTSG001' class='aperas-anchor aperas-id'></a> A hand-written `openapi.yaml` and a test that every operation has a route and every route is in the spec.
  - **The thin client**: <a name='id/BlockNode:00E9EEX20R009' class='aperas-anchor aperas-id'></a> A Rust client for the hot verbs on the same API, built after the HTTP API and compared output for output with the Node CLI.
  - **Unbuilt features the API rests on**: <a name='id/BlockNode:00EA1ZGTSG002' class='aperas-anchor aperas-id'></a> The survey found 14 designed features that are not built and bear on the API; each is a step above, an open issue, or waits.
    
    - **Steps above**: <a name='id/BlockNode:00EA1ZGTSG003' class='aperas-anchor aperas-id'></a> Several content mirrors with paths, graph create and drop, the handshake for API callers, and the profiles over several mirrors are covered by the paths step, [graphs created through the API](#id/BlockNode:00E9EEX20R007) and the route table.
    - **Open issues**: <a name='id/BlockNode:00EA1ZGTSG004' class='aperas-anchor aperas-id'></a> The queue bypass of `/api/*` ([the issue](../issues/packaging.md#id/BlockNode:00E9EESP1G001)) and the durability answer ([the issue](../issues/packaging.md#id/BlockNode:00E9EESP20001)).
    - **Not yet planned**: <a name='id/BlockNode:00EA1ZGTSG005' class='aperas-anchor aperas-id'></a> The tick channel, the search record, index lag, project-wide search, the settings route, and fold and unfold levels and the shallow write. Each waits for a decision of its own, and the settings route is open in [the design](../design/packaging.md#id/BlockNode:00E9EEM3DG00F).
      
      - **The tick channel**: <a name='id/BlockNode:00EA207RJ8001' class='aperas-anchor aperas-id'></a> A held response that tells the browser the graph changed, in place of today's poll every second.
        
        - **Where**: <a name='id/BlockNode:00EA207RJ8002' class='aperas-anchor aperas-id'></a> [The tick channel](../design/webapp.md#id/BlockNode:00CJ6TGSYG00C) in webapp Slice 4, with [the open box](webapp.md#id/BlockNode:00CJ6V6CH8002) and [the change notification](../design/webapp.md#id/BlockNode:00CJ6TGSYG00B).
        - **Built**: <a name='id/BlockNode:00EA207RJ8003' class='aperas-anchor aperas-id'></a> Not built. The engine has [the change observer](../design/core.md#id/BlockNode:00E87MWY1R001).
        - **Asks of the API**: <a name='id/BlockNode:00EA207RJ8004' class='aperas-anchor aperas-id'></a> A streaming route (NDJSON over a held response, a bare tick, a refetch on reconnect, a distinct 401). It is the first long-lived connection of the service and needs a stream registry per project.
      - **The search record**: <a name='id/BlockNode:00EA207RJ8005' class='aperas-anchor aperas-id'></a> The result of the `search` operation, one record per hit.
        
        - **Where**: <a name='id/BlockNode:00EA207RJ8006' class='aperas-anchor aperas-id'></a> [The `search` operation and its result](../design/scale.md#id/BlockNode:00E9DFN84R01G) in the design, with [the option](../design/scale.md#id/BlockNode:00E9ZFMZE8001) that turns search on.
        - **Built**: <a name='id/BlockNode:00EA207RJ8007' class='aperas-anchor aperas-id'></a> Not built.
        - **Asks of the API**: <a name='id/BlockNode:00EA207RJ8008' class='aperas-anchor aperas-id'></a> A route and an operation, always listed even when the option is off, and an answer with a marked-up field and never a bare word. The `result` shape needs the record: block id, chunk, deep path, snippet and score.
      - **Index lag**: <a name='id/BlockNode:00EA207RJ8009' class='aperas-anchor aperas-id'></a> How far the index worker is behind the graph.
        
        - **Where**: <a name='id/BlockNode:00EA207RJ800A' class='aperas-anchor aperas-id'></a> [Lag of the index worker](../design/scale.md#id/BlockNode:00E9DFN84R00V) in the design ("a query says how far"), and [the status answer shows it](../design/scale.md#id/BlockNode:00E9DFN84R01S).
        - **Built**: <a name='id/BlockNode:00EA207RJ800B' class='aperas-anchor aperas-id'></a> Not built.
        - **Asks of the API**: <a name='id/BlockNode:00EA207RJ800C' class='aperas-anchor aperas-id'></a> A field on search answers and on the status answer.
      - **Project-wide search**: <a name='id/BlockNode:00EA207RJ800D' class='aperas-anchor aperas-id'></a> A search that merges the graphs of a project.
        
        - **Where**: <a name='id/BlockNode:00EA207RJ800E' class='aperas-anchor aperas-id'></a> [A search over the project merges its graphs](../design/scale.md#id/BlockNode:00E9DFN84R01J) in the design.
        - **Built**: <a name='id/BlockNode:00EA207RJ800F' class='aperas-anchor aperas-id'></a> Not built.
        - **Asks of the API**: <a name='id/BlockNode:00EA207RJ800G' class='aperas-anchor aperas-id'></a> A route at the level of the project as well as one at the level of a graph, and a hit that carries the id of its graph.
      - **The settings route**: <a name='id/BlockNode:00EA207RJ800H' class='aperas-anchor aperas-id'></a> A way to set the project options, such as `embedding`, through the API.
        
        - **Where**: <a name='id/BlockNode:00EA207RJ800J' class='aperas-anchor aperas-id'></a> [Settings through the API](../design/scale.md#id/BlockNode:00EA031KY8001) in the design, and open in [the design](../design/packaging.md#id/BlockNode:00E9EEM3DG00F).
        - **Built**: <a name='id/BlockNode:00EA207RJ800K' class='aperas-anchor aperas-id'></a> Not built. The design says the `embedding` option may be set through the HTTP API, and `search` is a project option.
        - **Asks of the API**: <a name='id/BlockNode:00EA207RJ800M' class='aperas-anchor aperas-id'></a> A settings route and a rule of where a set value is kept, because the catalog is machine-written and the config is hand-written.
      - **Fold and unfold levels and the shallow write**: <a name='id/BlockNode:00EA207RJ800N' class='aperas-anchor aperas-id'></a> Two features of the webapp that change operations the API carries.
        
        - **Where**: <a name='id/BlockNode:00EA207RJ800P' class='aperas-anchor aperas-id'></a> [Fold and unfold with levels, and width-derived depth](webapp.md#id/BlockNode:00CMXF6AD8001) (webapp Slices 9 to 15, [Slice 15](webapp.md#id/BlockNode:00CMXF94Z8001) among them), and [the shallow write with link-sweep results](webapp.md#id/BlockNode:00CJ6V6CH8006) (Slice 8).
        - **Built**: <a name='id/BlockNode:00EA207RJ800Q' class='aperas-anchor aperas-id'></a> Not built. The shallow write is host-side `updateText`, and [the sweep result surfacing](../issues/webapp.md#id/BlockNode:00CJ8FEVP0002) is open.
        - **Asks of the API**: <a name='id/BlockNode:00EA207RJ800R' class='aperas-anchor aperas-id'></a> New fields on `fold`, `unfold` and the tree request: `fold` stops cascading and gains `--recursive` and `--stash`, `unfold` gains `--recursive`, `--no-preview` and `--unstash`, and `maxDepth` enters `/api/tree`, so the default of `fold` changes for every caller. A write answer should carry the link findings as the CLI reports them, and the later [deep write by an intent to the agent](../issues/webapp.md#id/BlockNode:00CJ6V6370004) should not be foreclosed by the route shape.
    - **Left out of v1**: <a name='id/BlockNode:00EA1ZGTSG006' class='aperas-anchor aperas-id'></a> The three views and ports, and paging.
  - **Order of building**: <a name='id/BlockNode:00EA1ZGTSG007' class='aperas-anchor aperas-id'></a> The trial of HTTP on the socket, then the route table, errors and auth, then `search`, the batch and the catalog, then the OpenAPI file and its test, then the Rust thin client. The whole follows the atomic mirror write and comes before the log.
  - **Placement**: <a name='id/BlockNode:00E9XY2WVR001' class='aperas-anchor aperas-id'></a> The steps above join the work before the first WeKnora integration, with [the scale entry](#id/BlockNode:00E9XX7HWR001). The order of building them against the other items is open and not decided.
- **Scale: the work before the first WeKnora integration**: <a name='id/BlockNode:00E9XX7HWR001' class='aperas-anchor aperas-id'></a> Booked on 2026-12-13, with no batch number and no design. It sits beside the HTTP API because the durability rule of that plan needs the log, and the first integration needs the other two.
  
  - **Status**: <a name='id/BlockNode:00E9XX7HWR002' class='aperas-anchor aperas-id'></a> The order below is accepted by the user (2026-12-13): the search option, the link index, the atomic mirror write, the HTTP API, the log. The shape of each step is settled with the user before any code, and the settled decisions go to the design in batches.
  - **Search option**: <a name='id/BlockNode:00E9XX7HWR003' class='aperas-anchor aperas-id'></a> The hybrid search becomes optional, since WeKnora has its own search. Off, the service loads no embedder, no vectors and no text index, and its memory is as today plus the link index. The step is a setting, a line in `service status`, an operation that answers "search is off", and a commit-suite test of the memory against a baseline. It comes first because it fixes the invariant before any search code can break it. The gap is in [No search, embedder or text index exists in the code](../issues/core.md#id/BlockNode:00E9XX4Y80002).
  - **Link index**: <a name='id/BlockNode:00E9XX7HWR004' class='aperas-anchor aperas-id'></a> Two caches outside the mirror bring the start from 4.53 s to about 1.6 s on the real copy, the first by block and the second for the whole report. The aim of a start under one second needs more on top (a snapshot of the loaded engine or a lazy threads graph), and the meaning of "under one second" is for the user to settle. The defect is in [A start of the service costs 4.53 s](../issues/linking.md#id/BlockNode:00E9XX4ZK8001).
  - **Atomic mirror write**: <a name='id/BlockNode:00E9XX7HWR005' class='aperas-anchor aperas-id'></a> The flush writes a temporary file, fsyncs it, renames it over the mirror file and fsyncs the directory. It is worth doing alone, since it removes the torn-file risk of today. The defect is in [The mirror is written in place, with no atomic write](../issues/core.md#id/BlockNode:00E9XX4Y7R001).
  - **Appending log**: <a name='id/BlockNode:00E9XX7HWR006' class='aperas-anchor aperas-id'></a> One record kind would do, the after-image of a document by id, appended in the handler before the answer and replayed as a merge before the engine is built. The append is simple and the recovery rules are the work, since a log cannot promise recovery until the flush is atomic. The write-through of the HTTP API is implemented only together with this log, and its crash test needs [a kill at a stated point](../issues/core.md#id/BlockNode:00E9XX4Y7R008).
  - **Order**: <a name='id/BlockNode:00E9XX7HWR007' class='aperas-anchor aperas-id'></a> The search option, then the link index, then the atomic mirror write, then the HTTP API, then the log. The API comes before the log, and the log waits for the atomic write.
  - **The HTTP API**: <a name='id/BlockNode:00E9XY2ZBR001' class='aperas-anchor aperas-id'></a> The user decided on 2026-12-13 that the HTTP API is part of the first integration. Its steps, listed in [the plan of the HTTP API](#id/BlockNode:00E9EEX20R001), join the work before the first integration after the atomic mirror write and before the log, and its design is filed in [the interface of v1](../design/packaging.md#id/BlockNode:00EA1Z9CER001).
  - **Questions to settle**: <a name='id/BlockNode:00E9XX7HWR008' class='aperas-anchor aperas-id'></a> What counts as a start under one second, and which cache location (the XDG cache directory or the run directory) and whether a start-up check "as of the last full sweep of identical files" is accepted. The name and shape of the option, and whether `search` answers "off" in both modes. The promises of the log: a process kill or a power cut, refuse or park the log when the mirror differs from its base, a longer flush interval, and the coverage of the threads and views graphs.
  - **Many projects per service**: <a name='id/BlockNode:00E9XX7HWR009' class='aperas-anchor aperas-id'></a> Booked as a direction and not designed. The baseline of an empty service is about 100 MB of resident memory (46 MB proportional), which is a fixed cost for each project, and many projects in one service attack it. It matters for many small graphs.
  - **Text on disk**: <a name='id/BlockNode:00E9XX7HWR00A' class='aperas-anchor aperas-id'></a> Booked as a refactor and not designed. It attacks the cost that grows with the text, about 14 MB of resident memory for each MB of text, and matters for large graphs. It takes up the memory model that the design of scale defers until a graph exceeds 100 MB.
  - **Questions for the two**: <a name='id/BlockNode:00E9XX7HWR00B' class='aperas-anchor aperas-id'></a> The five questions put to the user, which are open.
    
    - **One crash or many**: <a name='id/BlockNode:00E9XY3228001' class='aperas-anchor aperas-id'></a> May one crash take every project of a service down, or does a service group only the tenants of one customer?
    - **Queue**: <a name='id/BlockNode:00E9XY322G000' class='aperas-anchor aperas-id'></a> One queue for all projects, or one per project?
    - **Idle timeout**: <a name='id/BlockNode:00E9XY322G001' class='aperas-anchor aperas-id'></a> Per project, unloading its graph, or per service?
    - **Heap budget**: <a name='id/BlockNode:00E9XY322G002' class='aperas-anchor aperas-id'></a> A budget per project, or a total cap with eviction of idle graphs?
    - **Together or apart**: <a name='id/BlockNode:00E9XY322G003' class='aperas-anchor aperas-id'></a> Do the two changes go together, or does the text-on-disk change come first?
    - **A project inside a service**: <a name='id/BlockNode:00E9XY322G004' class='aperas-anchor aperas-id'></a> What a project is inside a service, which the five do not ask.
    - **The hot set**: <a name='id/BlockNode:00E9XY322G005' class='aperas-anchor aperas-id'></a> Which part stays in memory (the structure) and which goes aside (the payload).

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
    
    - **`kg:show <ref>`**: <a name='id/BlockNode:00E93EENQR001' class='aperas-anchor aperas-id'></a> Done as [`aperas show <ref>`](treeview.md#id/BlockNode:00CE1GW7CG007). It was previously tracked here and turned out to be a TreeView/node-rendering gap rather than a packaging one, so it moved to `AperasKG/artifacts/archive/Aperas-treeview-design.md` §16 and was built there.
    - **The graph-root gap**: <a name='id/BlockNode:00E93EENQR002' class='aperas-anchor aperas-id'></a> The client-side `getArtifactsDir()` graph-root gap flagged during item 19 has since been closed too.

## Verification Plan <a name='id/BlockNode:00CDDVCDW8004' class='aperas-anchor aperas-id'></a>
