---
description: The single `aperas` binary as a thin dispatcher over the shared `core` engine, and the three-package (`core`/`cli`/`web`) workspace split behind it.
---

# Packaging — Design <a name='id/BlockNode:00CDDVBXH8001' class='aperas-anchor aperas-id'></a>

## Context <a name='id/BlockNode:00CDDVBXHG000' class='aperas-anchor aperas-id'></a>

- **Discussion**: <a name='id/BlockNode:00CDDVBXHG002' class='aperas-anchor aperas-id'></a> [Motivation and the options considered](../discussion/packaging.md#id/BlockNode:00CDDVC33G006) — why this needs packaging, and why a single dispatcher over many bins.
- **Issues**: <a name='id/BlockNode:00CDDVBXHG003' class='aperas-anchor aperas-id'></a> [Open gaps a real install exposes](../issues/packaging.md#id/BlockNode:00CDDVC8N0002).
- **History**: <a name='id/BlockNode:00CDDVBXHG004' class='aperas-anchor aperas-id'></a> [Planning — nothing shipped yet](../history/packaging.md#id/BlockNode:00CDDVCKCG002).

## Architecture <a name='id/BlockNode:00CDDVBXHG005' class='aperas-anchor aperas-id'></a>

The published CLI is a single `aperas` binary that argv-dispatches to a subcommand per verb (`aperas ingest`, `aperas tree`, `aperas unfold`, ...). Its dispatcher lives in its own package (`packages/cli`), never merged with the graph engine it drives (`packages/core`). See [Topology](#id/BlockNode:00CDGTZHSR001) for the concrete package boundaries this implies.

- **One router**: <a name='id/BlockNode:00E8NCJZHR000' class='aperas-anchor aperas-id'></a> Each verb reuses its existing `run*` function and its `request()` call against the shared ApeironNgn service. Only the argv-parsing and help-printing glue, once duplicated per file, collapses into one router.
- **The engine apart from the dispatcher**: <a name='id/BlockNode:00E8NCJZHR001' class='aperas-anchor aperas-id'></a> The same engine a CLI invocation loads in-process today is what a future UI (`packages/web`) would embed directly. No CLI layer sits between the two.

## Topology <a name='id/BlockNode:00CDGTZHSR001' class='aperas-anchor aperas-id'></a>

An npm workspace under the renamed root `Aperas/monorepo/` holds three packages.

- `packages/core` — the ApeironNgn engine and markdown parsing: <a name='id/BlockNode:00CDGTZHSR002' class='aperas-anchor aperas-id'></a> no process, argv or RPC concerns.
  
  - **Files**: <a name='id/BlockNode:00E8NCK4T0001' class='aperas-anchor aperas-id'></a> `apeironNgn/*` (everything except the service/RPC layer, which is CLI-scoped), `astParser.ts`, `reconcile.ts`, `props.ts`, `project.ts`, `snowflake.ts`, `leadingPart.ts`, `nodeRef.ts`, `lineReader.ts`, `folders.ts`, `artifacts.ts`.
- `packages/cli` — the commands, the service layer and the end-to-end test harness. Depends on `core`.
  
  - **Commands**: <a name='id/BlockNode:00E8NCK89R000' class='aperas-anchor aperas-id'></a> Every `kgX.ts` command, `kgHelp.ts` and `apeironNgnSmokeTest.ts`.
  - **The service layer**: <a name='id/BlockNode:00E8NCK8A0000' class='aperas-anchor aperas-id'></a> `apeironNgn/service.ts`, `serviceClient.ts`, `serviceLock.ts`, `serviceProtocol.ts` and `apeironNgn/codeVersion.ts`. They moved here because the service exists purely to let many short-lived CLI processes share one warm graph, which is a CLI concern and not a core one.
  - **`verify.ts`**: <a name='id/BlockNode:00E8NCK8A0001' class='aperas-anchor aperas-id'></a> The end-to-end test harness. It calls the `run*` functions of `kgX.ts` directly, so it depends on both core and cli and cannot live in core without core depending back on cli.
- `packages/web` — the Solid/Vite app, stripped to a placeholder. Depends on `core`.
  
  - **Placeholder**: <a name='id/BlockNode:00E8NCKBC0001' class='aperas-anchor aperas-id'></a> Its content is 100% unmodified scaffold, never built out.

- **The root's name**: <a name='id/BlockNode:00E8NCKCVR001' class='aperas-anchor aperas-id'></a> `Aperas/monorepo/` replaces `Aperas/web/`. A directory called "web" stopped meaning "the frontend" once it also housed the whole engine and CLI.

Cross-package imports go through each package's own `exports` map (`"./*": "./src/*.ts"`), not relative dot-paths. The root `package.json` no longer carries the old `kg:*` script names, because the `aperas` dispatcher (see [Architecture](#id/BlockNode:00CDDVBXHG005)) covers every verb. Two unused dependencies are dropped rather than assigned to any package.

- **Imports by subpath**: <a name='id/BlockNode:00E8NCKFYR001' class='aperas-anchor aperas-id'></a> `import ... from '@aperas/core/apeironNgn/node'` replaces `'../apeironNgn/node'`. Npm workspace symlinking resolves it, in the same subpath shape the code already used, so the rewrite was a mechanical prefix swap and not a redesign.
- **The old script names**: <a name='id/BlockNode:00E8NCKFZ0000' class='aperas-anchor aperas-id'></a> The dispatcher covers every verb through the same `run*` and `request()` calls the old scripts used. So `npm run kg:X -- <args>` and `npm run aperas -- X <args>` were doing identical work, and the older aliases were dropped rather than kept indefinitely.
- **One command surface**: <a name='id/BlockNode:00E8NCKFZ0001' class='aperas-anchor aperas-id'></a> The dogfooding workflow is `npm run aperas -- <verb> <args>` in a source checkout and the built `aperas <verb>` once installed. That is one command surface in dev and in production, not two.
- **Dropped dependencies**: <a name='id/BlockNode:00E8NCKFZ0002' class='aperas-anchor aperas-id'></a> `terminusdb` and `rehype-stringify`/`remark-rehype` have zero references anywhere in `src/`, which was confirmed before they were dropped.

## Configuration <a name='id/BlockNode:00CDHSJQE8001' class='aperas-anchor aperas-id'></a>

The configuration is two separate files with different lifecycles, never mixed: the machine-local `identity.json` and the shared `aperas.config.json` of the project.

- **`identity.json`**: <a name='id/BlockNode:00CDHSJQEG000' class='aperas-anchor aperas-id'></a> Machine-local and never committed. It lives at `$XDG_CONFIG_HOME/aperas/identity.json`, or at `~/.config/aperas/identity.json` when that variable is unset, the place where any other CLI tool keeps its machine-local preferences. It holds `machineNumber`, which replaces the env-var-only `APERAS_MACHINE_NUMBER`.
  
  - **Why machine-local**: <a name='id/BlockNode:00E8NEASCG001' class='aperas-anchor aperas-id'></a> `machineNumber` must differ across machines by construction. A shared or committed home for it would make every clone inherit the same number and silently collide on generated ids.
- **`aperas.config.json`**: <a name='id/BlockNode:00CDHSJQEG001' class='aperas-anchor aperas-id'></a> Shared, committed and required, and it sits in the project and not in the graph repository. The project is the directory that holds it (for this repository, `Aperas/`), and no command runs without finding one (see [The caller's directory](#id/BlockNode:00DB269S4G001)). It describes the project: the one service it launches, the graphs that service serves, and the project's place in a tree (corp > teams > members, each mergeable into its parent).
  
  - **Keys**: <a name='id/BlockNode:00E8NECRXR001' class='aperas-anchor aperas-id'></a> The keys of the config, one item each:
    
    - **`projectId`**: <a name='id/BlockNode:00E8NECRXR002' class='aperas-anchor aperas-id'></a> Required, the identity of the project (see [The project's id](#id/BlockNode:00DB3856QR001)).
    - **`name`**: <a name='id/BlockNode:00E8NECRXR003' class='aperas-anchor aperas-id'></a> Free-form text for the UI.
    - **`graphs`**: <a name='id/BlockNode:00E8NECRXR004' class='aperas-anchor aperas-id'></a> The list of mirrors, each a record of the pair `apeiron` and `artifacts` (see [The mirrors of a project](#id/BlockNode:00DB386VDG001)).
    - **`default`**: <a name='id/BlockNode:00E8NECRXR005' class='aperas-anchor aperas-id'></a> The id of the graph that a path without a graph means (see [Addressing](core.md#id/BlockNode:00D5AYBPWR001)), since the engine has no default graph and the shell does.
    - **`httpPort`, `runtimeDir`, `threadSizeCap`, `perfLog` and `tombstoneGraceSeconds`**: <a name='id/BlockNode:00E8NECRXR006' class='aperas-anchor aperas-id'></a> The settings of the service (see [Settings of the service](#id/BlockNode:00D9XW062R001)).
    - **`parent`**: <a name='id/BlockNode:00E8NECRXR007' class='aperas-anchor aperas-id'></a> A path or url to the graph above, or absent for a root graph.
  - **No hard-coded root**: <a name='id/BlockNode:00E8NECRXR008' class='aperas-anchor aperas-id'></a> The config names every root, so there is no hard-coded lookup of a graph repository and no fallback root.
  - **The graphs of the project**: <a name='id/BlockNode:00E8NECRXR009' class='aperas-anchor aperas-id'></a> The id of a graph is not in this file (see [The graph id](#id/BlockNode:00DB269S4G002)), and the graphs of the project itself are described in [The project graphs](#id/BlockNode:00DB3874N8001). A service serves all the graphs of its config, the content mirrors and the two project graphs, and a mirror accepts one service at a time (see [The mirror lock](#id/BlockNode:00D9YRDCW0001)).
  - **Finding the config**: <a name='id/BlockNode:00E8NECRXR00A' class='aperas-anchor aperas-id'></a> The config is found the way `git` finds `.git`, by the walk-up of [The caller's directory](#id/BlockNode:00DB269S4G001), and the nearest file wins, so a member's own project is found before its team's, a team's before its corp's.
  - **Examples**: <a name='id/BlockNode:00E8NECRXR00B' class='aperas-anchor aperas-id'></a> The examples are in [Examples of the configs](#id/BlockNode:00DB37ZVA8001).
- **The project's id**: <a name='id/BlockNode:00DB3856QR001' class='aperas-anchor aperas-id'></a> `projectId`, required in the config, is the identity of the project, in the syntax of a domain name like the id of a graph (`aperas.prj`; see [Graphs in memory](core.md#id/BlockNode:00D3CHJXK8003)). It is separate from `name`, the free-form text that a UI shows (for example "AI Twin Brain") and that identifies nothing. A config without `projectId`, or whose `projectId` is not a valid domain name, is refused.
  
  - **Uses**: <a name='id/BlockNode:00E8NEFP40001' class='aperas-anchor aperas-id'></a> Three places read it:
    
    - **Handshake**: <a name='id/BlockNode:00E8NEFP40002' class='aperas-anchor aperas-id'></a> A service is matched by it (see [The service's identity and the handshake](#id/BlockNode:00D9YRBH4G001)).
    - **Run directory**: <a name='id/BlockNode:00E8NEFP40003' class='aperas-anchor aperas-id'></a> The default run directory `<projectId>-aperas-<uid>` is made from it (see [Settings of the service](#id/BlockNode:00D9XW062R001)).
    - **Project graphs**: <a name='id/BlockNode:00E8NEFP40004' class='aperas-anchor aperas-id'></a> Once they are built, the two project graphs are named after it (see [The project graphs](#id/BlockNode:00DB3874N8001)).
  - **`name`**: <a name='id/BlockNode:00E8NEFP40005' class='aperas-anchor aperas-id'></a> Optional, and when the config has none the `name` is the `projectId`.
- **The mirrors of a project**: <a name='id/BlockNode:00DB386VDG001' class='aperas-anchor aperas-id'></a> The key `graphs` lists them, each a record `{ "apeiron": path, "artifacts": path, "flushIntervalMs": n }` with its paths relative to the config. The id of a graph is defined by its mirror (see [The graph id](#id/BlockNode:00DB269S4G002)). The examples are in [Examples of the configs](#id/BlockNode:00DB37ZVA8001).
  
  - **Record fields**: <a name='id/BlockNode:00E8NEFT3G001' class='aperas-anchor aperas-id'></a> The record has three fields:
    
    - **`apeiron`**: <a name='id/BlockNode:00E8NEFT3R000' class='aperas-anchor aperas-id'></a> The directory of the mirror's kind files.
    - **`artifacts`**: <a name='id/BlockNode:00E8NEFT3R001' class='aperas-anchor aperas-id'></a> The directory of its projection, where `""` means that the mirror has no projection.
    - **`flushIntervalMs`**: <a name='id/BlockNode:00E8NEFT3R002' class='aperas-anchor aperas-id'></a> Optional, and the shell's default applies without it. The persistence settings of a graph are the fields of its record, so there is no table of settings keyed by graph name.
  - **Shorthand**: <a name='id/BlockNode:00E8NEFT3R003' class='aperas-anchor aperas-id'></a> A plain path (the shorthand for `Apeiron/` and `artifacts/` directly under it) and a single record stay valid as the shorthand for a list of one mirror.
  - **The old key**: <a name='id/BlockNode:00E8NEFT3R004' class='aperas-anchor aperas-id'></a> The old key `graph` is refused, with a message that names the rename to `graphs`.
  - **`default`**: <a name='id/BlockNode:00E8NEFT3R005' class='aperas-anchor aperas-id'></a> The id of the graph that a path without a graph means (see [Addressing](core.md#id/BlockNode:00D5AYBPWR001)). It is optional when the project has exactly one graph besides its two project graphs (see [The project graphs](#id/BlockNode:00DB3874N8001)), and required otherwise.
- **Several content mirrors and the operations that take a path**: <a name='id/BlockNode:00DB6BBH28001' class='aperas-anchor aperas-id'></a> The service loads every content mirror of the project, dumps each on its own flush interval and locks each (see [The mirror lock](#id/BlockNode:00D9YRDCW0001)). An operation that names a node by its id works on a node of any served mirror, because the engine knows the graph of every id and each mirror's files are written by its own flush. What needs a path, the root folder or the projection works on the default graph and the threads graph only.
  
  - **The operations by id**: <a name='id/BlockNode:00E8NEFXJ0001' class='aperas-anchor aperas-id'></a> They name a node by `aperas://id/<id>` or a full node id: `show`, `unfold`, `fold`, `tree`, `path`, `zoom`, `update`, `insert`, `retype`, `remove` and `backlinks`.
  - **Paths**: <a name='id/BlockNode:00E8NEFXJ8000' class='aperas-anchor aperas-id'></a> A path without a graph means the default graph (see [Addressing](core.md#id/BlockNode:00D5AYBPWR001)), a path equal to or under `.threads` is in the threads graph, and every other content mirror has a path map of its own that no path of the default graph reaches.
  - **The refusal**: <a name='id/BlockNode:00E8NEFXJ8001' class='aperas-anchor aperas-id'></a> An operation of that kind that would act on another content mirror is refused with a message that says it is not designed yet how several content mirrors are addressed and names the graph, and it changes nothing. The operations are `tree`, `resolve` and `unfold` by an address `aperas://<graph id>/…` of the mirror, and `project`, `track` and `ingest` by such an address or by the id of a node of it. A served mirror is addressable by the ids of its nodes and not by a path, and the refusal stays until a design says how a path names one of several content mirrors.
  - **The sweeps**: <a name='id/BlockNode:00E8NEFXJ8002' class='aperas-anchor aperas-id'></a> They are bounded by their scope and not by an argument. `track` and `ingest` with no argument act on the root of the default graph alone and leave the nodes of the other mirrors untouched. `check-links` sweeps the default graph and the threads graph only, so the links of another mirror are not checked (see [The links of a second mirror](#id/BlockNode:00DBMNR0NG001)).

- **The caller's directory**: <a name='id/BlockNode:00DB269S4G001' class='aperas-anchor aperas-id'></a> The CLI starts from `APERAS_CWD` when it is set, else from the working directory, and walks up from there to the nearest `aperas.config.json`. The nearest wins, so a nested project overrides its parent, and the config marks the project boundary, as `.git` or `package.json` do. No config found is an error, in an installed bundle and in a source run alike: the command refuses (see [the item on refusing without a graph](#id/BlockNode:00D9TDWRY0001)).
  
  - **Refusals name the config**: <a name='id/BlockNode:00E8NEKN78001' class='aperas-anchor aperas-id'></a> Every refusal, and `aperas service status`, name the config that was found.
  - **Retired variables**: <a name='id/BlockNode:00E8NEKN78002' class='aperas-anchor aperas-id'></a> `APERAS_APEIRON_ROOT` and `APERAS_ARTIFACTS_ROOT` are retired in favour of the config, because each is specific to one mirror and a service of several graphs needs the config to name them all.
  - **Shims and wrappers**: <a name='id/BlockNode:00E8NEKN78003' class='aperas-anchor aperas-id'></a> A shim or a wrapper either does not change directory, or records `APERAS_CWD` before it does, set for that exec only and never exported into the caller's shell; one that does neither hides the caller's directory and is defective. A caller outside the project sets `APERAS_CWD` by hand, a deliberate and visible choice.
  - **`npm run aperas`**: <a name='id/BlockNode:00E8NEKN78004' class='aperas-anchor aperas-id'></a> It is another way into the CLI, and it always starts in `monorepo/`, whatever the directory it was called from, because npm changes to the directory of the package before it runs a script. The CLI does not read npm's `INIT_CWD`, so a run of the source from another project's directory sets `APERAS_CWD` by hand.
  - **One function**: <a name='id/BlockNode:00E8NEKN78005' class='aperas-anchor aperas-id'></a> Every use of the working directory in the CLI, `aperas init` and `aperas skill install` included, goes through one function that applies this rule.
- **The graph id**: <a name='id/BlockNode:00DB269S4G002' class='aperas-anchor aperas-id'></a> The id of a graph, in the syntax of a domain name (`graph.domain`, see [Graphs in memory](core.md#id/BlockNode:00D3CHJXK8003)), is defined by the mirror itself, in the file `aperas.graph.json` directly in the mirror's `apeiron` directory and not in its `artifacts` directory, so that it is tracked with the data. The file is optional and has the field `graphId`, for example `{ "graphId": "aperas.kg" }`. The project config lists the mirrors and the mirror says which graph it is (see [The mirrors of a project](#id/BlockNode:00DB386VDG001)).
  
  - **No file**: <a name='id/BlockNode:00E8NEKRZ8001' class='aperas-anchor aperas-id'></a> A mirror without the file has the id `tree`, for compatibility with the system as it was. `tree` is an ordinary graph with no special case, and the engine's own first graph, `default`, is dropped by the shell.
  - **Duplicates**: <a name='id/BlockNode:00E8NEKRZ8002' class='aperas-anchor aperas-id'></a> Two graphs with the same id, two mirrors without an id included, are refused wherever the config is read, naming both mirrors. The service refuses to start on such a config, and so does every command.
  - **Valid ids**: <a name='id/BlockNode:00E8NEKRZ8003' class='aperas-anchor aperas-id'></a> A mirror may have any valid id that the other mirrors do not have, `threads.tree` and `treeviews` included. A mirror whose id is `threads.<projectId>` or `views.<projectId>` is the explicit form of a project graph and no content mirror (see [The project graphs](#id/BlockNode:00DB3874N8001)).
  - **The loader**: <a name='id/BlockNode:00E8NEKRZ8004' class='aperas-anchor aperas-id'></a> The loader of a mirror ignores `aperas.graph.json`, which is no kind file.
- **The project graphs**: <a name='id/BlockNode:00DB3874N8001' class='aperas-anchor aperas-id'></a> The project has two graphs of its own, bound to the project and not to a mirror, and each may index many mirrors. Both are git-ignored and lie in the project beside the config. They are implicit by default and explicit as an option.
  
  - **The implicit form**: <a name='id/BlockNode:00E8NEKWX0001' class='aperas-anchor aperas-id'></a> Without a record in `graphs`, the threads graph, `threads.<projectId>`, is the folder `.threads` beside the config, with the normal structure of a mirror, `.threads/Apeiron` for its kind files and `.threads/artifacts` for its projection. The views graph, `views.<projectId>`, is the folder `.views`, whose `apeiron` is the directory itself and which has no projection (the record it stands for is `{ "apeiron": ".views", "artifacts": "" }`). The views graph holds the views of the tree and will hold the other views too (the port view, the search view).
  - **The explicit form**: <a name='id/BlockNode:00E8NEKWX0002' class='aperas-anchor aperas-id'></a> A record listed in `graphs` overrides the default place of the graph it stands for. When the graphs are listed explicitly the id of each record comes from its own `aperas.graph.json`, written by `aperas init` or by hand, like any mirror (see [The graph id](#id/BlockNode:00DB269S4G002)), and is matched by id.
  - **The match**: <a name='id/BlockNode:00E8NEKWX0003' class='aperas-anchor aperas-id'></a> The shell finds the two graphs by their ids, `threads.<projectId>` and `views.<projectId>`, which is the final match. When they are implicit it searches the default folders `.threads` and `.views` first, and their ids are implied, so no `aperas.graph.json` is needed there, and one that exists must have a `graphId` equal to the implied id or the config is refused.
  - **The paths of the threads graph**: <a name='id/BlockNode:00E8NEKWX0004' class='aperas-anchor aperas-id'></a> The threads graph has a root folder of its own, the folder with the path `.`, and its paths are a namespace of their own (see [The address of a thread document](#id/BlockNode:00DB63KR0R001)).
  - **The legacy state**: <a name='id/BlockNode:00E8NEKWX0005' class='aperas-anchor aperas-id'></a> The migration of the legacy `.state/` is a script like the earlier migration scripts, and the service refuses to start while legacy state is present and the new directories are not (see [The migration of the legacy state directory](#id/BlockNode:00DB3889X0001)).
  - **The `.state/` directory**: <a name='id/BlockNode:00E8NEKWX0006' class='aperas-anchor aperas-id'></a> It keeps the mirror lock of a mirror and nothing else (see [The mirror lock](#id/BlockNode:00D9YRDCW0001)). What it held before, the files of the threads graph and `TreeView.jsonld`, is in the project graphs.
  - **Concept graphs**: <a name='id/BlockNode:00E8NEKWX0007' class='aperas-anchor aperas-id'></a> A graph bound to a subject, an agent or a human, is of another kind: a concept graph is `concepts.<subject>` (for example `concepts.will.me`). Its home is not designed and no data exists.
- **The address of a thread document**: <a name='id/BlockNode:00DB63KR0R001' class='aperas-anchor aperas-id'></a> `.threads` is an alias of the address `aperas://threads.<projectId>`: the prefix is stripped on input and added on output. On input `.threads/coder.md`, `aperas://threads.<projectId>/coder.md` and `aperas://<default id>/.threads/coder.md` are the one address; on output a node of the threads graph prints as `aperas://<default id>/.threads/<path>` and resolves back to the same node. `.threads` alone means the root folder of the threads graph, the alias is not applied to a path relative to a `--base`, and `aperas://views.<projectId>/…` is refused, the views graph having no paths.
  
  - **The stored path**: <a name='id/BlockNode:00E8NEM0CR001' class='aperas-anchor aperas-id'></a> The path inside the threads graph is relative to the graph's own artifacts root (`.threads/artifacts`, see [The project graphs](#id/BlockNode:00DB3874N8001)), so the stored path of a thread document is `coder.md`, a path of a namespace of its own that may equal a path of the default graph without colliding. The projected file is `.threads/artifacts/coder.md`, with no double nesting.
  - **The root folder**: <a name='id/BlockNode:00E8NEM0CR002' class='aperas-anchor aperas-id'></a> The threads graph has a root folder of its own, and the main graph holds no reference to a `.threads` folder (see [A reference across graphs](core.md#id/BlockNode:00D4KD44M8001)).
  - **The base of the links**: <a name='id/BlockNode:00E8NEM0CR003' class='aperas-anchor aperas-id'></a> The base of the links of a thread document is its alias path, so `../design/x.md` from a thread still lands in the default graph.
  - **The older layout**: <a name='id/BlockNode:00E8NEM0CR004' class='aperas-anchor aperas-id'></a> A project of the older layout stores the path of a thread document with the prefix `.threads/` and holds the `.threads` folder, which the migration of the legacy state rewrites (see [The migration of the legacy state directory](#id/BlockNode:00DB3889X0001)).
  - **The recipes**: <a name='id/BlockNode:00E8NEM0CR005' class='aperas-anchor aperas-id'></a> The recipes that name `.threads/coder.md` and `.threads/grapher.md` are the alias and stay as they are.
- **Settings of the service**: <a name='id/BlockNode:00D9XW062R001' class='aperas-anchor aperas-id'></a> `aperas.config.json` also holds them for the one service the config launches, and they are shared by every graph it serves. The only setting of a graph is the flush interval of its record (see [The mirrors of a project](#id/BlockNode:00DB386VDG001)). Each setting is read with one precedence, **API, then environment, then config, then default**.
  
  - **The keys**: <a name='id/BlockNode:00E8NEPJS0001' class='aperas-anchor aperas-id'></a> Seven keys, one item each:
    
    - **`httpPort`**: <a name='id/BlockNode:00E8NEPJS0002' class='aperas-anchor aperas-id'></a> The port of the HTTP listener. `APERAS_HTTP_PORT` overrides it, and the built-in default is 2736.
    - **`runtimeDir`**: <a name='id/BlockNode:00E8NEPJS0003' class='aperas-anchor aperas-id'></a> The run directory, which holds the service's runtime lock. `APERAS_RUNTIME_DIR` overrides it, and the default is the run directory below.
    - **`threadSizeCap`**: <a name='id/BlockNode:00E8NEPJS0004' class='aperas-anchor aperas-id'></a> The size cap of a thread (see [Threads](aperas-skill.md#id/BlockNode:00CR3X3N08004)). `APERAS_THREAD_SIZE_CAP` overrides it, and the default is 200.
    - **`perfLog`**: <a name='id/BlockNode:00E8NEPJS0005' class='aperas-anchor aperas-id'></a> Whether the service writes the per-operation performance log, true or false (see [The account and the performance logs](#id/BlockNode:00E7EZJG88001)). `APERAS_PERF_LOG` (`1` or `0`) overrides it, and the default is false.
    - **`tombstoneGraceSeconds`**: <a name='id/BlockNode:00E8NEPJS0006' class='aperas-anchor aperas-id'></a> The grace window of the sweep, in seconds (see [Tombstones](core.md#id/BlockNode:00D24N87SR01V)). `APERAS_TOMBSTONE_GRACE_SECONDS` overrides it, and the default is 86,400, 24 hours.
    - **`heapMb`**: <a name='id/BlockNode:00E9CH3228001' class='aperas-anchor aperas-id'></a> The old-space heap of the service process in MB, given to it as `--max-old-space-size` at a start. `APERAS_HEAP_MB` overrides it and wins over the config, a config value is a whole number of at least 256 MB, and the default is 50% of the machine's memory, between 2,048 and 8,192 MB.
    - **`search`**: <a name='id/BlockNode:00EAJ52XD8001' class='aperas-anchor aperas-id'></a> How much search the service builds: `off`, `text`, `vector` or `hybrid`, with the default `off` (see [The search option](scale.md#id/BlockNode:00E9ZFMZD8001)). `APERAS_SEARCH` overrides it, and the setting is built (2026-12-14) while no index exists, so every value but `off` loads only a placeholder module.
  - **Invalid values**: <a name='id/BlockNode:00E8NEPJS0007' class='aperas-anchor aperas-id'></a> A negative or non-numeric tombstone window is an error that names the file, and so is a `perfLog` that is not true or false. A window of 0 is valid and deletes a tombstone at once. A `search` in the config that is not one of the four values refuses the command and names the file and the values, and an invalid `APERAS_SEARCH` is passed over, as the neighbouring settings are.
  - **The default run directory**: <a name='id/BlockNode:00E8NEPJS0008' class='aperas-anchor aperas-id'></a> It is `${XDG_RUNTIME_DIR:-<temporary directory>}/<projectId>-aperas-<uid>`, where `<temporary directory>` is the machine's temporary directory, `<projectId>` is the `projectId` of the config (see [The project's id](#id/BlockNode:00DB3856QR001)) and `<uid>` the user id, so two projects on one machine do not share a lock.
  - **Several projects**: <a name='id/BlockNode:00E8NEPJS0009' class='aperas-anchor aperas-id'></a> The port is not derived from the project, so when several projects of one user run services side by side, each sets its own `httpPort`.
  - **Where they are read**: <a name='id/BlockNode:00E8NEPJS000A' class='aperas-anchor aperas-id'></a> A command reads the settings from the config that the walk-up finds (see [The caller's directory](#id/BlockNode:00DB269S4G001)) and from no other, and there is no constant fallback.
  - **`aperas service status`**: <a name='id/BlockNode:00E8NEPJS000B' class='aperas-anchor aperas-id'></a> It shows the port, the run directory and the tombstone window, as the line `tombstone window`, each with where it came from (environment, config or default). Its line `performance log` names the directory and says whether `perf.jsonl` is on, or off with the setting `perfLog`. Its line `heap` shows the value a start gives the service and where it came from, which is not the limit of the running process: a service started before the setting keeps its old limit until it is restarted. Its line `search` shows the value a start gives the service and where it came from, and adds the value the running service holds, which it asks the service for through the operation `search`.
- **The account and the performance logs**: <a name='id/BlockNode:00E7EZJG88001' class='aperas-anchor aperas-id'></a> The service keeps an account of its operations, flushes and whole-graph passes (count, total and worst time, each flush's time and size, the link sweep, the collection of tombstones, a reload, the start to ready), and `aperas service status` reads it through the service operation `perf`. A stopped, busy or older service shows none. The account is written to two files in `$XDG_CACHE_HOME/aperas/<projectId>/` (`~/.cache/aperas/<projectId>/`), a cache that can be deleted without loss.
  
  - **`perf-summary.jsonl`**: <a name='id/BlockNode:00E8NEPPGR001' class='aperas-anchor aperas-id'></a> Always on, one line a minute on a timer of 60 s from the start of the process, idle minutes included, with 90 days kept and older lines trimmed at start.
  - **`perf.jsonl`**: <a name='id/BlockNode:00E8NEPPGR002' class='aperas-anchor aperas-id'></a> One line per operation, off by default and rotated at 10 MB with 5 files kept. The setting `perfLog` of `aperas.config.json` (true or false, default off, read like `threadSizeCap`) or the environment variable `APERAS_PERF_LOG` switches it on.
  
  - **Node ids in `perf.jsonl`**: <a name='id/BlockNode:00E87MYW30001' class='aperas-anchor aperas-id'></a> Each operation line names the nodes the operation acted on in a field `ids`, so that a slow operation can be traced to its target. A write names its parent, its anchor and the nodes it created, as a count and the first five ids, and a reference that does not resolve is written as given, cut at 160 characters. An operation that names no node, such as a ping, a flush or an operation of the account, has no `ids`.
  - **`service.log`**: <a name='id/BlockNode:00E8NEPPGR003' class='aperas-anchor aperas-id'></a> It stays the event log of the run directory and takes no per-operation line.
- **The idle timeout**: <a name='id/BlockNode:00E5E33060001' class='aperas-anchor aperas-id'></a> Not a setting. The service stops after 30 minutes with no request, the constant `IDLE_TIMEOUT_MS` in `service.ts`. The settings of the service are `httpPort`, `runtimeDir`, `threadSizeCap`, `tombstoneGraceSeconds` and `perfLog`, so no service, one that a test starts included, can be given another timeout.
  
  - **A test's service**: <a name='id/BlockNode:00E8NERNGG001' class='aperas-anchor aperas-id'></a> A shorter timeout for a test's service would need the setting, and none is decided.

- **The source of the settings**: <a name='id/BlockNode:00DA0NQH4R001' class='aperas-anchor aperas-id'></a> Every reader of a setting takes it from the config that the walk-up of [The caller's directory](#id/BlockNode:00DB269S4G001) found and from no other, not from a config of the working directory when the walk-up started elsewhere and not from the checkout's. A reader that did so would give a service of one project the thread cap, the flush intervals or the name of another. One helper returns that config.
  
  - **The readers**: <a name='id/BlockNode:00E8NERSBG001' class='aperas-anchor aperas-id'></a> Four readers use the helper:
    
    - **Thread size cap**: <a name='id/BlockNode:00E8NERSBG002' class='aperas-anchor aperas-id'></a> `APERAS_THREAD_SIZE_CAP`, then the `threadSizeCap` of that config, else 200: a project config without the key gives 200.
    - **Flush intervals and mirror directories**: <a name='id/BlockNode:00E8NERSBG003' class='aperas-anchor aperas-id'></a> The service reads them from the fields of the records of `graphs`.
    - **The project's id and name**: <a name='id/BlockNode:00E8NERSBG004' class='aperas-anchor aperas-id'></a> The `projectId` and the `name` of the config.
    - **Port and run directory**: <a name='id/BlockNode:00E8NERSBG005' class='aperas-anchor aperas-id'></a> `httpPort` and `runtimeDir`.
  - **A malformed config**: <a name='id/BlockNode:00E8NERSBG006' class='aperas-anchor aperas-id'></a> It makes the readers throw rather than be ignored.
  - **The boot line**: <a name='id/BlockNode:00E8NERSBG007' class='aperas-anchor aperas-id'></a> The service logs `Thread size cap: N blocks.` at boot.
- **The project's id and name**: <a name='id/BlockNode:00DA0NQH4R002' class='aperas-anchor aperas-id'></a> What a service reports to a UI is the `projectId` and the `name` of the config found, and the webapp shows the `name` as its title (see [The project's id](#id/BlockNode:00DB3856QR001)). They are the project's and not a graph's: the id of a graph is defined by its mirror (see [The graph id](#id/BlockNode:00DB269S4G002)). The `name` defaults to the `projectId` when the config has none, so a UI always has a name to show.
  
  - **How the service reads them**: <a name='id/BlockNode:00E8NERWWG001' class='aperas-anchor aperas-id'></a> The service does not start in the project's directory, so the client hands it the directory of the config (`APERAS_CWD`) and the service reads the id and the name from that config.
  - **Removed names**: <a name='id/BlockNode:00E8NERWWG002' class='aperas-anchor aperas-id'></a> The variable `APERAS_GRAPH_NAME` and the function `resolveEffectiveGraphName()` are gone.
- **`aperas init`**: <a name='id/BlockNode:00CP9QMPWR001' class='aperas-anchor aperas-id'></a> Bootstraps a brand-new project in the caller's directory: it creates `aperas.config.json` (with a `projectId`, a `name` and the `graphs`), an empty `Apeiron/` store (`BlockNode`/`ArtifactNode`/`FolderNode`/`Profile` `.jsonld`, each `[]` until the thread documents below are made), and an `artifacts/` tree. It refuses if a config already exists in that directory (see [The caller's directory](#id/BlockNode:00DB269S4G001)) and never overwrites an existing `.jsonld` file. It is the caller of a project that installs Aperas as a dependency (see [The callers of the CLI](aperas-skill.md#id/BlockNode:00D9XVS7J0001)).
  
  - **Why it exists**: <a name='id/BlockNode:00E8NEVYP8001' class='aperas-anchor aperas-id'></a> Without it, `rehydrateStore` (`store.ts`) treats a missing instance file as a real `ENOENT` rather than an empty graph, and the service crashes on startup. `aperas serve` and `aperas service start` can only report that as a generic "did not become ready in time", giving no hint that the real problem is a directory that was never initialized. It was found live installing the published package into a fresh project with no `Apeiron/` at all.
  - **What else it writes**: <a name='id/BlockNode:00E8NEVYP8002' class='aperas-anchor aperas-id'></a> What a project needs to start working, each part skipped when it is already there and none overwritten:
    
    - **Hint keys**: <a name='id/BlockNode:00E8NEVYP8003' class='aperas-anchor aperas-id'></a> In the config, `"//httpPort": 52736`, `"//runtimeDir"`, `"//threadSizeCap"`, `"//perfLog"` and `"//tombstoneGraceSeconds": 86400`, which are valid JSON and ignored by the loader, and which the user turns on by renaming the key (JSON has no comments). The suggested port 52736 differs from the built-in 2736, and the user changes it by hand when several projects exist.
    - **Thread documents**: <a name='id/BlockNode:00E8NEVYP8004' class='aperas-anchor aperas-id'></a> The empty `coder.md` and `grapher.md` of the threads graph (addressed `.threads/coder.md` and `.threads/grapher.md`; the graph is in `.threads/Apeiron` and its projection in `.threads/artifacts`), made with the root folder of the threads graph and the root folder of the main graph, so that `tree` works on a fresh project. The directory `.views` is left to the first flush of the service.
    - **The wrapper**: <a name='id/BlockNode:00E8NEVYP8005' class='aperas-anchor aperas-id'></a> `./aperas` at the project root, written only when `node_modules/.bin/aperas` exists there, an executable `/bin/sh` script that finds its project root from its own location and runs the local install from it. It records the caller's directory first, `APERAS_CWD` unless the caller set one, then changes to the project root and `exec`s the local install with `APERAS_CWD` set for that exec only. The settings live in the config, and the only variable the wrapper sets is `APERAS_CWD`, never exported into the caller's shell.
    - **The `.gitignore`**: <a name='id/BlockNode:00E8NEVYP8006' class='aperas-anchor aperas-id'></a> In the project directory, beside the config: with none, a file of a comment line and the lines `.threads/`, `.views/` and `Apeiron/.state/`; with one, only the lines it lacks, whole, at its end. No other line is rewritten, reordered or removed (a line `artifacts/.threads/` of an older project stays). The entries are what the code keeps git-ignored: the threads graph, the views graph and the mirror lock.
  - **The project id**: <a name='id/BlockNode:00E8NEVYP8007' class='aperas-anchor aperas-id'></a> The `projectId` is derived from `--name` or the name of the directory, or taken from `--project-id` (see [The id that `aperas init` writes](#id/BlockNode:00DB38954G001)). The last line of the screen names the project, its id and the config that configures it.
  - **Project graphs**: <a name='id/BlockNode:00E8NEVYP8008' class='aperas-anchor aperas-id'></a> It lists none in `graphs`, since they are implicit (see [The project graphs](#id/BlockNode:00DB3874N8001)).
- **`aperas skill install` and the project root**: <a name='id/BlockNode:00DB63M24R001' class='aperas-anchor aperas-id'></a> It installs into the project root, which is the directory that holds the nearest `aperas.config.json` found from the caller's directory, and into the caller's directory itself when no config is found above it (a project that has no config yet). It needs no config and runs where no graph exists. `--global` installs into the home directory and looks for no config.
  
  - **What the root decides**: <a name='id/BlockNode:00E8NEW29G001' class='aperas-anchor aperas-id'></a> The project root decides the directory `.<host>/` that receives the skills and the agent definitions, and the directory where an executable `./aperas` is looked for, whose presence adds the caller line to each installed agent definition. So the command can be run from a subdirectory of the project, and in a new directory inside another project it installs into that project's root, the nearest config winning.
  - **The line it prints**: <a name='id/BlockNode:00E8NEW29G002' class='aperas-anchor aperas-id'></a> Before it installs anything it prints one line that names the directory it installs into and how that directory was found. Three forms exist:
    
    - **Project root**: <a name='id/BlockNode:00E8NEW29G003' class='aperas-anchor aperas-id'></a> `[aperas skill] Installing into <root>, the project root: <path of the config>`.
    - **Caller's directory**: <a name='id/BlockNode:00E8NEW29G004' class='aperas-anchor aperas-id'></a> `[aperas skill] Installing into <dir>, the caller's directory: no aperas.config.json found from <dir>`, when no config is found above the caller's directory.
    - **Home directory**: <a name='id/BlockNode:00E8NEW29G005' class='aperas-anchor aperas-id'></a> `[aperas skill] Installing into <home>, the home directory (--global; no aperas.config.json is looked for)`, with `--global`.
  - **The destination lines**: <a name='id/BlockNode:00E8NEW29G006' class='aperas-anchor aperas-id'></a> The `.<host>/` directory under the root appears in the `Installed … -> <dest>` lines.

The config replaces `getArtifactsDir()`'s original `__dirname`-relative hop-counting (correct only for "the CLI's own source sits a fixed number of directories below the one graph it drives" — never true for an installed CLI, and not expressive enough for a tree of graphs regardless), and no path counted from the code remains as a fallback.

### Examples of the configs <a name='id/BlockNode:00DB37ZVA8001' class='aperas-anchor aperas-id'></a>

These are the configs of the rules above. The code reads and serves the mirrors of the project of two mirrors (a node of the second is named by its id, see [Several content mirrors and the operations that take a path](#id/BlockNode:00DB6BBH28001)); the project graphs are served in the implicit form and in the explicit one.

#### This repository, in the implicit form <a name='id/BlockNode:00DB6674YG001' class='aperas-anchor aperas-id'></a>

This is the config of this repository, `Aperas/aperas.config.json`, in the implicit form, the default: it lists the mirror alone. The project graphs are not listed, so the threads graph is `.threads` beside the config (its `Apeiron/` and `artifacts/` inside) and the views graph is `.views` (the directory itself holds the kind files, and it has no projection); their ids, `threads.aperas.prj` and `views.aperas.prj`, are implied, so neither directory needs an `aperas.graph.json` (see [The project graphs](#id/BlockNode:00DB3874N8001)).

```json
{
  "projectId": "aperas.prj",
  "name": "Aperas",
  "graphs": [
    { "apeiron": "AperasKG/Apeiron", "artifacts": "AperasKG/artifacts" }
  ],
  "threadSizeCap": 10000
}
```

The mirror says which graph it is in `AperasKG/Apeiron/aperas.graph.json`, `{ "graphId": "aperas.kg" }`. The graphs are `aperas.kg`, which a path without a graph means, `threads.aperas.prj` and `views.aperas.prj`. The `.state/` directory of each of the three keeps only the mirror lock, `service.lock`.

- **The service**: <a name='id/BlockNode:00E8NEW5J0001' class='aperas-anchor aperas-id'></a> It has the identity `aperas.prj` and the list of the three real pairs, and its default run directory is `${XDG_RUNTIME_DIR:-<temporary directory>}/aperas.prj-aperas-<uid>`.

#### This repository, in the explicit form <a name='id/BlockNode:00DB37ZVA8002' class='aperas-anchor aperas-id'></a>

This is the explicit form, the option: the same project with the two project graphs listed in `graphs` with the mirror, which overrides the default places `.threads` and `.views` (a record may put a project graph elsewhere). The id of each listed record comes from its own `aperas.graph.json`, written by `aperas init` or by hand, and is matched by id (see [The project graphs](#id/BlockNode:00DB3874N8001)).

```json
{
  "projectId": "aperas.prj",
  "name": "Aperas",
  "default": "aperas.kg",
  "graphs": [
    { "apeiron": "AperasKG/Apeiron", "artifacts": "AperasKG/artifacts" },
    { "apeiron": ".threads/Apeiron", "artifacts": ".threads/artifacts" },
    { "apeiron": ".views", "artifacts": "" }
  ],
  "threadSizeCap": 10000
}
```

Each mirror says which graph it is, in the file `aperas.graph.json` directly in its `apeiron` directory. `AperasKG/Apeiron/aperas.graph.json`:

```json
{ "graphId": "aperas.kg" }
```

`.threads/Apeiron/aperas.graph.json`: <a name='id/BlockNode:00DB37ZVAG002' class='aperas-anchor aperas-id'></a>

```json
{ "graphId": "threads.aperas.prj" }
```

`.views/aperas.graph.json`: <a name='id/BlockNode:00DB37ZVAG004' class='aperas-anchor aperas-id'></a>

```json
{ "graphId": "views.aperas.prj" }
```

The graphs are `aperas.kg`, which a path without a graph means, `threads.aperas.prj` and `views.aperas.prj`. The `.state/` directory of each of the three mirrors keeps only the mirror lock, `service.lock`. The service has the identity `aperas.prj` and the list of the three real pairs, and its default run directory is `${XDG_RUNTIME_DIR:-<temporary directory>}/aperas.prj-aperas-<uid>`.

#### A project of two mirrors <a name='id/BlockNode:00DB37ZVAG007' class='aperas-anchor aperas-id'></a>

The same project with a second mirror, whose id is `notes.kg` and whose record sets a flush interval of 5 s. `default` is required now, because the project has two graphs besides its two project graphs, which stay implicit.

```json
{
  "projectId": "aperas.prj",
  "name": "Aperas",
  "default": "aperas.kg",
  "graphs": [
    { "apeiron": "AperasKG/Apeiron", "artifacts": "AperasKG/artifacts" },
    { "apeiron": "../Notes/Apeiron", "artifacts": "../Notes/artifacts", "flushIntervalMs": 5000 }
  ],
  "threadSizeCap": 10000
}
```

The mirror config `../Notes/Apeiron/aperas.graph.json`: <a name='id/BlockNode:00DB37ZVAG009' class='aperas-anchor aperas-id'></a>

```json
{ "graphId": "notes.kg" }
```

The graphs that result: <a name='id/BlockNode:00DB37ZVAG00B' class='aperas-anchor aperas-id'></a>

| Graph id | Defined by | `apeiron` | `artifacts` | Flush interval |
| --- | --- | --- | --- | --- |
| `aperas.kg` | `AperasKG/Apeiron/aperas.graph.json` | `AperasKG/Apeiron` | `AperasKG/artifacts` | the shell's default |
| `notes.kg` | `../Notes/Apeiron/aperas.graph.json` | `../Notes/Apeiron` | `../Notes/artifacts` | 5000 ms |
| `threads.aperas.prj` | implied (the default place) | `.threads/Apeiron` | `.threads/artifacts` | the shell's default |
| `views.aperas.prj` | implied (the default place) | `.views` | none | the shell's default |

A path without a graph means `aperas.kg`; `aperas://notes.kg/…` is refused as not designed yet, and a node of the notes is named by its id (see [Several content mirrors and the operations that take a path](#id/BlockNode:00DB6BBH28001)). The service writes four mirror locks and has the identity `aperas.prj` with the list of the four real pairs.

#### A project of one mirror, without a mirror config <a name='id/BlockNode:00DB37ZVAG00E' class='aperas-anchor aperas-id'></a>

A project whose one mirror has no `aperas.graph.json`. Its graph has the id `tree`, so its addresses begin `aperas://tree/`, and `default` is absent, because the project has one mirror.

```json
{
  "projectId": "notes.prj",
  "name": "Notes",
  "graphs": [
    { "apeiron": "Apeiron", "artifacts": "artifacts" }
  ]
}
```

The graph is `tree`, and `threadSizeCap` is absent and so is 200. The project graphs, `threads.notes.prj` and `views.notes.prj`, are not in this config: they are implicit, `.threads` and `.views` beside the config (see [The project graphs](#id/BlockNode:00DB3874N8001)).

## Workflow <a name='id/BlockNode:00CDY7PGG0001' class='aperas-anchor aperas-id'></a>

The shared ApeironNgn service holds the graphs of one config for its whole lifetime, chosen once and deliberately rather than inherited from whichever command happens to run first. Its items set out how a command finds its project and its service, how the identity is checked, and how the service is built, locked, stopped and restarted.

- **Finding the project**: <a name='id/BlockNode:00CDY7T61R002' class='aperas-anchor aperas-id'></a> Every command starts from the caller's directory, `APERAS_CWD` if set, else the working directory, and walks up to the nearest `aperas.config.json` (see [The caller's directory](#id/BlockNode:00DB269S4G001)). It reads from that config the graphs, the mirrors and the two project graphs, with their real paths, and the settings (see [Configuration](#id/BlockNode:00CDHSJQE8001)). It derives its run directory from the settings, and so finds the runtime lock and the socket.
  
  - **No config**: <a name='id/BlockNode:00E8NGGBW0000' class='aperas-anchor aperas-id'></a> A command that finds no config refuses (see [Refusing without a graph](#id/BlockNode:00D9TDWRY0001) below).
  - **Binding a service**: <a name='id/BlockNode:00E8NGGBW0001' class='aperas-anchor aperas-id'></a> `aperas service start` is the command that binds a service to the mirrors of a config. It spawns the service on that config and binds it for that process's life, and the runtime lock it writes carries the project id, the real pairs of the graphs, the version, the protocol number and the code fingerprint (see [The service's identity and the handshake](#id/BlockNode:00D9YRBH4G001)).
  - **Already running**: <a name='id/BlockNode:00E8NGGBW0002' class='aperas-anchor aperas-id'></a> A start on the same mirrors reports the existing binding instead of starting a second one.
  - **Other mirrors**: <a name='id/BlockNode:00E8NGGBW0003' class='aperas-anchor aperas-id'></a> A runtime lock of other mirrors in the run directory, `ready` or `starting`, is an error with a non-zero status. The message names both and the config keys to set, and it never says "Already running".
- **Refusing without a graph**: <a name='id/BlockNode:00D9TDWRY0001' class='aperas-anchor aperas-id'></a> Every command that needs a graph refuses to run when its walk-up finds no config, in an installed bundle and in a source run alike. The check is made once, where the config is found, so that no verb has a check of its own. A client verb has neither of the two further checks of the start commands below, since it never starts a service (see [The missing directory](#id/BlockNode:00DB387DW8001)).
  
  - **Commands that refuse**: <a name='id/BlockNode:00E8NGGDY0002' class='aperas-anchor aperas-id'></a> The client verbs (`tree`, `show`, `insert` and the others), `service start`, `restart`, `stop`, `status` and `serve`, `check-links`, `project` and the rest.
  - **Commands that do not**: <a name='id/BlockNode:00E8NGGDY0003' class='aperas-anchor aperas-id'></a> `--version`, `--help`, `init`, `skill install` and `identity` need no graph and run without one. `skill install` uses the config when it finds one, to take the project root from it, and does not require it (see [`aperas skill install` and the project root](#id/BlockNode:00DB63M24R001)).
  - **The message**: <a name='id/BlockNode:00E8NGGDY0004' class='aperas-anchor aperas-id'></a> There is no fallback. The message ("There is no graph") names the directory where the walk-up started (`APERAS_CWD` or the working directory) and says to run `aperas init`.
  - **Status and effect**: <a name='id/BlockNode:00E8NGGDY0005' class='aperas-anchor aperas-id'></a> The exit status is 1 and nothing is created or read. `restart` refuses before it stops the running service, and `service status` refuses too and does not read `stopped`, since without a config it has no run directory to read.
  - **A missing directory**: <a name='id/BlockNode:00E8NGGDY0006' class='aperas-anchor aperas-id'></a> `service start`, `restart` and `serve` also refuse when the `apeiron` directory of a mirror that the config names is not a directory. The message gives the path and the config that names it and says to run `aperas init`, the exit status is 1 and nothing is created.
  - **Legacy state**: <a name='id/BlockNode:00E8NGGDY0007' class='aperas-anchor aperas-id'></a> They refuse in the same place, with the same exit status and before any lock is claimed, when the project holds state of the older layout and none of the new directories. The message begins `REFUSING TO START` and names the script that migrates it (see [The migration of the legacy state directory](#id/BlockNode:00DB3889X0001)).
- **Connecting**: <a name='id/BlockNode:00CDY7T61R003' class='aperas-anchor aperas-id'></a> Every command other than `service start` and `restart` connects to whatever is already running, at the location its own settings give. That location is reached through the config the command found as above, and it is never derived from where the code itself is installed. With nothing running the command errors ("no service running — run `aperas service start`") rather than silently starting one bound to an accidental cwd.
  
  - **The run directory**: <a name='id/BlockNode:00E8NGGG1G002' class='aperas-anchor aperas-id'></a> It is the one of the settings (see [Configuration](#id/BlockNode:00CDHSJQE8001)), by default `${XDG_RUNTIME_DIR:-<temporary directory>}/<projectId>-aperas-<uid>` (see [Settings of the service](#id/BlockNode:00D9XW062R001)).
- **The service's identity and the handshake**: <a name='id/BlockNode:00D9YRBH4G001' class='aperas-anchor aperas-id'></a> A service serves the graphs of one config, the ones in its runtime lock, and its identity is checked on every connection, on both sides. The config says where the service lives, `runtimeDir` and `httpPort` (see [Configuration](#id/BlockNode:00CDHSJQE8001)). Which binary runs the service is a matter of version compatibility only, since the same binary serves any graph.
  
  - **What is carried**: <a name='id/BlockNode:00E8NGMSW8002' class='aperas-anchor aperas-id'></a> The lock and the `ping` answer carry the service's `projectId` and the real pairs of its graphs, its version, its protocol number and its code fingerprint. The pairs are the `apeiron` and `artifacts` paths, resolved through symlinks before they are written or compared. Every request carries the client's project id, pairs and protocol number, resolved the same way from the config.
  - **A stale run directory**: <a name='id/BlockNode:00E8NGMSW8003' class='aperas-anchor aperas-id'></a> A stale `APERAS_RUNTIME_DIR` that reaches another service is refused like any other mismatch.
  - **Refusals**: <a name='id/BlockNode:00E8NGMSW8004' class='aperas-anchor aperas-id'></a> The client refuses a service of another project or with other pairs, naming the difference, and one whose answer lacks the fields (the service runs older code; restart it). The service refuses a request without the fields or naming another project or other pairs, so an old client is refused too. A different protocol number is refused on either side.
  - **Another binary**: <a name='id/BlockNode:00E8NGMSW8005' class='aperas-anchor aperas-id'></a> The same graph served by another binary is allowed, with the staleness note of `service status`.
  - **The identity**: <a name='id/BlockNode:00E8NGMSW8006' class='aperas-anchor aperas-id'></a> The identity of a service is its `projectId` (see [The project's id](#id/BlockNode:00DB3856QR001)) and the full list of its real (`apeiron`, `artifacts`) pairs. The list holds the records of `graphs` for the content mirrors, then the threads graph (`apeiron` `.threads/Apeiron`, `artifacts` `.threads/artifacts`), then the views graph (`apeiron` `.views`, `artifacts` empty).
  - **A path not yet there**: <a name='id/BlockNode:00E8NGMSW8007' class='aperas-anchor aperas-id'></a> The real path of a directory that does not exist yet (the projection of the threads graph before its first document, `.views` before its first flush) is that of its nearest existing ancestor with the rest added. It is then the same path through either symlink.
  - **The comparison**: <a name='id/BlockNode:00E8NGMSW8008' class='aperas-anchor aperas-id'></a> The service's list and the client's are compared, and a refusal names the difference. It names the project ids when they differ, else the pairs that one side has and the other has not.
  - **The HTTP channel**: <a name='id/BlockNode:00E8NGMSW8009' class='aperas-anchor aperas-id'></a> It keeps its own guard. The token of the run directory keeps a tab of another project at 401, and a port in use refuses the second start.
  - **The stored shape**: <a name='id/BlockNode:00E8NGMSW800A' class='aperas-anchor aperas-id'></a> `STORED_SHAPE` is a whole number beside `PROTOCOL` that names the shape in which the code reads and writes the stored mirror (the fields of the records, the form of the stored text and links). The lock, the `ping` answer and every request carry it, and a different number is refused on either side with the restart message, so a client and a service of two stored shapes never meet.
    
    - **In the mirror**: <a name='id/BlockNode:00E8NGMSW800B' class='aperas-anchor aperas-id'></a> The mirror carries its own, the optional field `storedShape` of `aperas.graph.json` (see [The graph id](#id/BlockNode:00DB269S4G002)). It is written by `aperas migrate` as its last step and by the creation of a graph, and read by the service at start for every mirror it serves. A mirror with no field has shape 0, the shape from before the number existed.
    - **A mirror of another shape**: <a name='id/BlockNode:00E8NGMSW800C' class='aperas-anchor aperas-id'></a> A service that finds a mirror of a lower shape than its own refuses to start and names `aperas migrate`. One that finds a mirror of a higher shape refuses and says that the mirror is newer than the code and that the service is to be restarted from newer code. Neither writes anything.
    - **A change of the shape**: <a name='id/BlockNode:00E8NGMSW800D' class='aperas-anchor aperas-id'></a> Every change of a stored shape raises the number in the same change as the code that makes it, with the migration step that takes a mirror from the number before to the new one. The first value was 1, the shape of the stored links in the id form and of the path derived from the tree. It is 2 since the links of the descriptions of artifacts and folders are converted too, which the steps of 1 skipped.
- **The code fingerprint, the protocol number and what the handshake does not see**: <a name='id/BlockNode:00E5E32QJ0001' class='aperas-anchor aperas-id'></a> The fingerprint is a hash over the path, size and modification time of every `.ts` file under `packages/cli/src` and `packages/core/src` of the checkout. A bundled build has the fixed value `built`, so it never differs. The service computes it once when it starts and each client computes it again on every ping.
  
  - **Tests left out**: <a name='id/BlockNode:00E8NGMW0R002' class='aperas-anchor aperas-id'></a> `packages/cli/src/tests` is left out of the fingerprint, since the service never loads a test file and a touch of one must not make the service stale.
  - **A differing fingerprint**: <a name='id/BlockNode:00E8NGMW18000' class='aperas-anchor aperas-id'></a> It has one effect, the stale warning that the client prints on stderr and that `service status` repeats. Nothing in the service reloads code, so only a restart brings it in step.
    
    - **The restart**: <a name='id/BlockNode:00E8NGMW18001' class='aperas-anchor aperas-id'></a> The stop takes up to 10 s, and the start waits up to 180 s for the lock to be `ready` after the startup sweep (2.4 s for the graphs of this repository, as `aperas service status` shows it). The idle timer and the in-memory snapshot start again.
  - **What refuses a request**: <a name='id/BlockNode:00E8NGMW18002' class='aperas-anchor aperas-id'></a> The project identity, the protocol number, the set of operations that the service answers and the number of the stored shape.
  - **`SERVICE_OPS`**: <a name='id/BlockNode:00E8NGMW18003' class='aperas-anchor aperas-id'></a> The set of operations is `SERVICE_OPS`, a list checked at compile time against the request type, so that no operation is added or removed without the handshake seeing it. It travels with the stored shape in the identity of the client, the identity of the service, the lock and the ping. A change to an operation is therefore never served by an older service: the old service and the new client refuse each other with the restart message (see [The service's identity and the handshake](#id/BlockNode:00D9YRBH4G001)).
- **The built copy of the service**: <a name='id/BlockNode:00E5EDGKHR001' class='aperas-anchor aperas-id'></a> Built, 2026-12-06. The real service of a project, and every command of it, run from a frozen bundle and not from the source. The tests and the corpus checks keep running against the source.
  
  - **The bundle**: <a name='id/BlockNode:00E8NGVPJG000' class='aperas-anchor aperas-id'></a> It is the same single esbuild file that the release package holds, with no `tsx`. Its fingerprint is the fixed value `built`, so the service is never stale by design, and a source edit reaches it only through a refresh.
  - **Not part of it**: <a name='id/BlockNode:00E8NGVPJG001' class='aperas-anchor aperas-id'></a> A service that restarts or exits by itself when stale.
  
  - **The directory**: <a name='id/BlockNode:00E5EDGKHR002' class='aperas-anchor aperas-id'></a> `monorepo/.built/current/` holds `aperas.js`, a `package.json` with the version (what `--version` reads), a `build.json` with the time of the build and the hash of the source tree it was built from, and `web/` with the webapp's build. `.built/` is ignored by git. It is outside `packages/cli/dist`, which `build:aperas` wipes as the release package.
  - **The shim**: <a name='id/BlockNode:00E5EDGKHR003' class='aperas-anchor aperas-id'></a> `~/.local/bin/aperas` is `node <checkout>/monorepo/.built/current/aperas.js "$@"`, with the same `env -u LD_LIBRARY_PATH` and the same `APERAS_CWD="${APERAS_CWD:-$here}"` as the shim of [Dev environment setup](#id/BlockNode:00CVJH6930001). It has no `cd`, since the bundle reads nothing relative to the workspace.
    
    - **No bundle**: <a name='id/BlockNode:00E8NGVT3R002' class='aperas-anchor aperas-id'></a> When `current/aperas.js` does not exist the shim prints that a refresh is needed and exits non-zero. It never falls back to the source, because a service start picks the source or the bundle by the file next to the running one, and a silent fallback would change which code runs.
    - **The source shim**: <a name='id/BlockNode:00E8NGVT3R003' class='aperas-anchor aperas-id'></a> It stays under another name, `aperas-src`, for a look at the source by hand. A service started from it is a source service, and `service status` names which kind runs, through the fingerprint in the lock.
  - **The refresh**: <a name='id/BlockNode:00E5EDGKJ0000' class='aperas-anchor aperas-id'></a> One command, `npm run refresh:built` in `monorepo/`, builds the bundle and swaps it in. A build, a web build or a smoke test that fails fails the whole refresh: `next/` is discarded and `current` stays as it was, so the service never takes the previous `web/` beside a new bundle. The running service holds its bundle file open and reads only `web/` by path, so a refresh over a running service changes nothing it runs except the files it serves, and it runs the old code until it is restarted.
    
    - **The build**: <a name='id/BlockNode:00E8NGVVP0001' class='aperas-anchor aperas-id'></a> It builds into `.built/next/`, with the esbuild call of `build.mjs` (shared with it and not copied), then the webapp's `vite build` into `next/web/`, unless `--no-web` is given. Then it runs `node next/aperas.js --version` as a smoke test.
    - **The swap**: <a name='id/BlockNode:00E8NGVVP0002' class='aperas-anchor aperas-id'></a> Two renames, `current` to `previous` and `next` to `current`, since a directory does not replace a non-empty directory in one rename. `previous` holds the build before, for one step back.
  - **The restart**: <a name='id/BlockNode:00E5EDGKJ0001' class='aperas-anchor aperas-id'></a> The refresh command only builds and swaps, and says that the running service still runs the previous build. It names the time of the build the service runs and of the one on disk, and the service shows the `build.json` it started from in `service status`, since the fixed fingerprint cannot say it.
    
    - **The flag**: <a name='id/BlockNode:00E8NGVXN0002' class='aperas-anchor aperas-id'></a> `--restart` adds `aperas service restart` after the swap. The restart of a service that answers is the user's to approve, so the flag is given only after the user's yes.
    - **A stopped service**: <a name='id/BlockNode:00E8NGVXN0003' class='aperas-anchor aperas-id'></a> A service that is stopped or has timed out takes the new build at the next `service start`, with no restart.
  - **When it is refreshed**: <a name='id/BlockNode:00E5EDGKJ0002' class='aperas-anchor aperas-id'></a> After a piece whose result the orchestrator has verified and that changes the service, the CLI or a stored shape. It is never made in the middle of a piece, and it is made from the tree as verified. A change of a stored shape (a migration of the mirror, the stored path) is refreshed before the corpus is migrated and not after, so that no service of older code reads the new shape.
  - **What the agents see**: <a name='id/BlockNode:00E5EDGKJ0003' class='aperas-anchor aperas-id'></a> Their own `aperas` calls run the frozen code until a refresh, so a coder checks a change through the tests and not through the shim. The harness of the tests starts services from the source.
  - **What stays open**: <a name='id/BlockNode:00E5EDGKJ0004' class='aperas-anchor aperas-id'></a> The version of the stored shape is in [The service's identity and the handshake](#id/BlockNode:00D9YRBH4G001). The time of the web build is measured: 4.4 s, and the whole refresh 4.6 s.
  
  - **As built**: <a name='id/BlockNode:00E5KB61KG001' class='aperas-anchor aperas-id'></a> Four points differ from the text above, and they follow as (a) to (d).
    
    - **(a) Skills and agents**: <a name='id/BlockNode:00E8NGW40R002' class='aperas-anchor aperas-id'></a> `.built/current/` also holds `skills/` and `agents/`, as `dist/` does, because `aperas skill install` from a bundle there would otherwise look four directories up and fail. A source edit of a skill reaches `skill install` only through a refresh.
    - **(b) The build record**: <a name='id/BlockNode:00E8NGW40R003' class='aperas-anchor aperas-id'></a> The record of the build a service runs is in its lock (`build`: the time and the source hash), which `service status` prints. The status says when a newer build is on disk.
    - **(c) The fingerprint**: <a name='id/BlockNode:00E8NGW40R004' class='aperas-anchor aperas-id'></a> The fingerprint of the bundle is `built` because a `build.json` is beside it, and not only because no source tree is found.
    - **(d) The shim**: <a name='id/BlockNode:00E8NGW40R005' class='aperas-anchor aperas-id'></a> The refresh writes the shim as `.built/aperas.built`, with the path of the checkout in it, and does not write into `~/.local/bin`. The user installs it as `aperas`, with the source shim kept as `aperas-src`.
  - **The workflow**: <a name='id/BlockNode:00E5KB61KG002' class='aperas-anchor aperas-id'></a> The real `aperas` command runs the built bundle, so a source edit changes nothing about the real service or any command of an agent until a refresh. A source client (`aperas-src`) against the built service prints the stale line, and its suggestion to restart is not followed from the source, since that would start a source service.
    
    - **The order**: <a name='id/BlockNode:00E8NGW5N0002' class='aperas-anchor aperas-id'></a> The change is verified (`npm run verify`), then `npm run refresh:built` builds from the verified tree and swaps. The restart of the service, `aperas service restart` from the built shim, is made on the user's yes.
- **The mirror lock**: <a name='id/BlockNode:00D9YRDCW0001' class='aperas-anchor aperas-id'></a> The handshake sees nothing wrong when two services of one graph run through two run directories (a leftover environment variable, or two configs naming one graph), because each client reaches a service of its own graph. So a service also writes a lock in each mirror it serves, at `<apeiron>/.state/service.lock`. A graph accepts one service at a time through it, and it is this lock, not the handshake, that refuses a service started on a scratch run directory and port but on the real graph.
  
  - **The content**: <a name='id/BlockNode:00E8NH73R0002' class='aperas-anchor aperas-id'></a> The lock is the JSON `{ "runDir": "<absolute run directory>" }` and nothing else. It links the mirror to the service instance, and the pid, the version, the ports and the real roots are read from the runtime lock in that run directory (`readLockIn`).
  - **The order of claiming**: <a name='id/BlockNode:00E8NH73R0003' class='aperas-anchor aperas-id'></a> The client claims the runtime lock (`starting`) before it spawns the service, in `start`, `restart` and `serve` alike, so the runtime lock exists when the service writes the mirror locks. A service run directly with no client has none, logs a WARNING that says so and goes on, and another service then finds no holder in its mirror locks. The service reads the lock of every mirror before it writes any (`mirrorLockStanding`).
  - **A live holder**: <a name='id/BlockNode:00E8NH73R0004' class='aperas-anchor aperas-id'></a> A lock whose run directory holds a live service other than this one refuses the start, naming the service by the pid read from its runtime lock and by its run directory. The refusing process writes nothing and clears only the locks that name its own run directory.
    
    - **The messages**: <a name='id/BlockNode:00E8NH73R0005' class='aperas-anchor aperas-id'></a> `REFUSING TO START: another service (pid 4242, run directory /tmp/x/run) serves this mirror; stop it first (its lock is /tmp/x/Apeiron/.state/service.lock)`, and for several mirrors `serves the mirror notes.kg (/…/Notes/Apeiron)`.
  - **A stale lock**: <a name='id/BlockNode:00E8NH73R0006' class='aperas-anchor aperas-id'></a> It is written over, with a line in the log, `A stale service lock beside the mirror (run directory <dir>) is written over: <reason>.` (for several mirrors `beside the mirror <graph id>`). The six stale cases are tested in this order, each with its reason:
    
    - **`unreadable`**: <a name='id/BlockNode:00E8NH73R0007' class='aperas-anchor aperas-id'></a> The file cannot be read or names no run directory (`the lock file cannot be read or names no run directory`).
    - **`ownRunDir`**: <a name='id/BlockNode:00E8NH73R0008' class='aperas-anchor aperas-id'></a> The lock names this process's own run directory (`it names this service's own run directory, so it was left by an earlier service of it that did not stop cleanly (killed, or crashed)`).
    - **`noRunDir`**: <a name='id/BlockNode:00E8NH73R0009' class='aperas-anchor aperas-id'></a> The run directory does not exist (`its run directory does not exist`).
    - **`noRuntimeLock`**: <a name='id/BlockNode:00E8NH73R000A' class='aperas-anchor aperas-id'></a> The runtime lock there is missing or unreadable (`its run directory holds no readable service lock (apeironngn.lock): that service did not stop cleanly (killed, or crashed)`).
    - **`deadPid`**: <a name='id/BlockNode:00E8NH73R000B' class='aperas-anchor aperas-id'></a> The runtime lock names a dead pid, a `starting` lock counting as live by that pid alone (`the service lock of its run directory names a process that is gone (pid N): that service did not stop cleanly (killed, or crashed)`).
    - **`otherMirror`**: <a name='id/BlockNode:00E8NH73R000C' class='aperas-anchor aperas-id'></a> The real `apeiron` of this mirror is not one of the `apeiron` of the `pairs` of that runtime lock, so the mirror is a copy that carried the lock along, and a runtime lock with no `pairs` names no mirror (`the service of its run directory serves other mirrors (<their apeiron directories>), not this one: this mirror is a copy`).
  - **A lock of the own run directory**: <a name='id/BlockNode:00E8NH73R000D' class='aperas-anchor aperas-id'></a> It is never a holder, because the runtime lock of a run directory is claimed exclusively and no other live service can have it. `clearMirrorLock` removes only a lock that names its own run directory, at shutdown or on a refusal, never another service's.
  - **`service status`**: <a name='id/BlockNode:00E8NH73R000E' class='aperas-anchor aperas-id'></a> It only reads, so a stale lock is dumped as it is and left in place.
  - **What `.state/` keeps**: <a name='id/BlockNode:00E8NH73R000F' class='aperas-anchor aperas-id'></a> The mirror lock is all that `.state/` keeps (see [The project graphs](#id/BlockNode:00DB3874N8001)).
  - **The project graphs**: <a name='id/BlockNode:00E8NH73R000G' class='aperas-anchor aperas-id'></a> The threads graph and the views graph have a mirror lock like any mirror, `.threads/Apeiron/.state/service.lock` and `.views/.state/service.lock`. They are written by the same rules (the lock makes its directory when it is not there yet) and cleared at shutdown, so a project always has at least three locks. The wording for several mirrors is the one every refusal and log line uses.
- **A live lock**: <a name='id/BlockNode:00D93A79VR001' class='aperas-anchor aperas-id'></a> A lock whose process is alive is a running service, however busy it is. A service that is loading the mirror or serving a long request does not answer the ping at once, and it is neither cleared nor replaced. Only a lock whose process is dead is cleared, and "No ApeironNgn service running" is said only when no process lives.
  
  - **A start against it**: <a name='id/BlockNode:00E8NH75VG002' class='aperas-anchor aperas-id'></a> `aperas service start` against such a lock waits on it (the `Running (pid N) but busy and not answering yet` line) and then reports the existing binding.
  - **Other commands**: <a name='id/BlockNode:00E8NH75VG003' class='aperas-anchor aperas-id'></a> Every other command waits for it too, up to `APERAS_READY_TIMEOUT_MS` (180 s by default, one setting for every wait), noting every 10 s that the service is busy. Then it fails saying the service is busy and is left running.
  - **Accepted limit**: <a name='id/BlockNode:00E8NH75VG004' class='aperas-anchor aperas-id'></a> A `ready` lock left by a crash whose pid was since taken by another process reads as a busy service until the time out.
- **`aperas service status` only reads**: <a name='id/BlockNode:00D9TDX1D8000' class='aperas-anchor aperas-id'></a> It reads the lock and makes one ping, and it starts, stops and clears nothing (a stale lock is reported and left in place). It prints one state word and details, and its exit code follows the state. The output names the config that was found.
  
  - **The states**: <a name='id/BlockNode:00E8NH77YG002' class='aperas-anchor aperas-id'></a> Five state words, each with its exit code.
    
    - **`ready`**: <a name='id/BlockNode:00E8NH77YG003' class='aperas-anchor aperas-id'></a> A live pid that answers the ping, serving the caller's project. The exit code is 0.
    - **`starting`**: <a name='id/BlockNode:00E8NH77YG004' class='aperas-anchor aperas-id'></a> A `starting` lock with a live pid, no ping. The exit code is 1.
    - **`busy`**: <a name='id/BlockNode:00E8NH77YG005' class='aperas-anchor aperas-id'></a> A live pid, a `ready` lock, the ping unanswered. The exit code is 1.
    - **`other`**: <a name='id/BlockNode:00E8NH77YG006' class='aperas-anchor aperas-id'></a> A live lock whose project is not the caller's (see [The service's identity and the handshake](#id/BlockNode:00D9YRBH4G001)), naming the project the run directory serves. The exit code is 1.
    - **`stopped`**: <a name='id/BlockNode:00E8NH77YG007' class='aperas-anchor aperas-id'></a> No lock, or a dead pid. The exit code is 3.
  - **The details**: <a name='id/BlockNode:00E8NH77YG008' class='aperas-anchor aperas-id'></a> They are the pid, the uptime, the HTTP port and the run directory, each with where its value came from (environment, config or default), the project id and the real pairs of its graphs, and the version of the code the service runs.
  - **The locks**: <a name='id/BlockNode:00E8NH77YG009' class='aperas-anchor aperas-id'></a> Beside the state word, the settings with their sources and the code line, it dumps every field of the run-directory lock under its own name, headed `lock (<path>):`. It dumps the lock of each mirror of the project likewise, one block for each, headed `mirror lock <graph id> (<path>):`, which holds the run directory only (a file that is not JSON is dumped as its text), or `none` when a mirror has no lock.
  - **`--json`**: <a name='id/BlockNode:00E8NH77YG00A' class='aperas-anchor aperas-id'></a> It prints the same as one JSON object, with `lock` and, for the text's heading, `lockPath`, and with `mirrorLocks`, an array of `{ graph, path, lock }` with one element for each mirror and `lock` null when the mirror has none.
  - **The code line**: <a name='id/BlockNode:00E8NH77YG00B' class='aperas-anchor aperas-id'></a> The service's code fingerprint is compared with that of the code on disk. When they differ the output says the service runs older code and to run `aperas service restart` (`codeStale` in the JSON).
- **`aperas service stop`**: <a name='id/BlockNode:00CDY7T61R004' class='aperas-anchor aperas-id'></a> It gracefully stops whatever's running (same SIGTERM-and-wait as the first half of `restart` below) without starting a replacement, the explicit counterpart to finding its pid and killing it by hand. It goes by the lock and the pid, not the socket. Before the SIGTERM it compares the lock's project with the caller's and refuses a service of another project, naming the run directory, both projects and the config keys to set, with a non-zero status.
- **`aperas service restart`**: <a name='id/BlockNode:00CDY7T620000' class='aperas-anchor aperas-id'></a> It stops whatever's running and re-resolves and rebinds from the config that the walk-up of *that* invocation finds (see [The caller's directory](#id/BlockNode:00DB269S4G001)), the way to pick up a change after `npm run refresh:built` has put it into the built copy; a source change alone does not reach the service. Its stop makes the same check as `aperas service stop`: a lock of another project in the run directory is refused before any SIGTERM, so a restart never moves a service to another project. Switching projects is a `stop` from the service's own project and a `start` from the other's.
- **Deliberately no concurrency on a graph**: <a name='id/BlockNode:00CDY7T620001' class='aperas-anchor aperas-id'></a> One service for each mirror (see [The mirror lock](#id/BlockNode:00D9YRDCW0001)) and the mirrors of a service fixed for its life. Several projects of one user run their services side by side, each in its own run directory and on its own port. Two services on one graph never run, and a service that changes graph is a `stop` from the graph it serves and a `start` from the other.
- **Rejected documents**: <a name='id/BlockNode:00D76B1ZTR001' class='aperas-anchor aperas-id'></a> A load that rejects a document is not served silently.
  
  - **The refusal**: <a name='id/BlockNode:00E8NH7EPR002' class='aperas-anchor aperas-id'></a> When the load of the mirror returns `rejected` documents (for instance a repeated `@id`) or `errors`, `aperas service start` refuses to start and `aperas reload` refuses to replace the graph in memory. Both name every rejected file and id in the log and the response.
  - **Warnings**: <a name='id/BlockNode:00E8NH7EPR003' class='aperas-anchor aperas-id'></a> The load's `warnings` are logged and the service starts.
  - **Start anyway**: <a name='id/BlockNode:00E8NH7EPR004' class='aperas-anchor aperas-id'></a> An explicit start-anyway option, the flag `--start-anyway` of `aperas service start`, `aperas service restart` and `aperas reload`, lets the user work on the unaffected parts and fix the affected ones in memory.
    
    - **The side file**: <a name='id/BlockNode:00E8NH7EPR005' class='aperas-anchor aperas-id'></a> When the service accepts the load with the option, and so before any flush can overwrite a file that held a rejected document, it copies the raw documents the load skipped to a side file next to that mirror file, `<file>.rejected-<UTC stamp>.json` (next to the file of a git-ignored graph too). Nothing is lost, and the unaffected files flush as usual. A copy equal to one already there is not written again.
  - **The reason**: <a name='id/BlockNode:00E8NH7EPR006' class='aperas-anchor aperas-id'></a> A refused start says why to the client that started it.
  - **Where the rules are kept**: <a name='id/BlockNode:00E8NH7EPR007' class='aperas-anchor aperas-id'></a> The engine's design leaves the service's lifecycle outside itself ([The service lifecycle](core.md#id/BlockNode:00D24N87T000W)), so this is where the rules of the service are kept.

### The two flows <a name='id/BlockNode:00DACCK52R001' class='aperas-anchor aperas-id'></a>

Two communication diagrams draw the objects a command touches (the caller, the shim or wrapper, the binary, the project with its mirrors and its project graphs, the mirror locks, the run directory and the service), the links between them and the numbered messages they exchange from the caller's working directory to the service's answer. The legend under each diagram names, for each number, the file and function behind the message. Read in them where the config is found and which source wins, where a command that finds no config refuses (message 3 of both flows), where the graphs, the binary and the run directory are, how a client connects, pings and compares the identity, what a start checks before it serves, and the first words of each refusal.

#### A caller of `aperas service start`, `stop`, `restart` or `status` <a name='id/BlockNode:00DACCMKDR001' class='aperas-anchor aperas-id'></a>

```mermaid
flowchart TD
    U["<b>Caller</b><br/>user or agent<br/>working directory C"]
    W["<b>Shim or wrapper</b><br/>records C as APERAS_CWD<br/>(none in a global install,<br/>which keeps C)"]
    B["<b>aperas</b><br/>the binary"]
    P["<b>Project</b><br/>aperas.config.json<br/>the mirrors: Apeiron/ and artifacts/<br/>the project graphs: .threads and .views"]
    M["<b>Mirror locks</b><br/>.state/service.lock<br/>in every graph served"]
    R["<b>Run directory</b><br/>named by the projectId:<br/>lock, socket, token,<br/>service.log"]
    S["<b>Service</b><br/>one process per project,<br/>all its graphs in memory"]

    U -- "1: aperas service start, from C" --> W
    W -- "2: APERAS_CWD=C, then cd and exec" --> B
    B -- "3: walk up from APERAS_CWD to the config, read the graphs and the settings" --> P
    B -- "4: ping with the client identity" --> S
    B -- "5: refuse on a missing directory or legacy state" --> P
    B -- "6: claim the lock (starting)" --> R
    B -- "7: spawn, detached" --> S
    S -- "8: read the config" --> P
    S -- "9: write the token" --> R
    S -- "10: refuse on legacy state, read the graphs" --> P
    S -- "11: check the holders, write the mirror locks" --> M
    S -- "12: bind the port, sweep, bind the socket, mark the lock ready" --> R
    B -- "13: wait: ping until ready" --> S
    B -- "14: Started, or the refusal" --> U
    M --- P
```

1. The caller runs `aperas service start` (or `stop`, `restart`, `status`, or `aperas serve`, which goes through `start` and then prints the URL of the webapp; see the variants below) from the working directory C. The shell finds the binary on the PATH, and it is one of three things.
   
   - **The shims**: <a name='id/BlockNode:00E8NK3340001' class='aperas-anchor aperas-id'></a> `~/.local/bin/aperas` is the shim of the built copy and `aperas-src` is the shim of the source, both for this checkout; `aperas-dev` runs the source of the second checkout (`Aperas.dev/monorepo`). The text of the source shim is in [Dev environment setup](#id/BlockNode:00CVJH6930001). Both of this checkout record C; the built shim then `exec`s `node .built/current/aperas.js`, and the source shim `cd`s to `monorepo/` and `exec`s `tsx packages/cli/src/aperas.ts`.
   - **A local wrapper**: <a name='id/BlockNode:00E8NK3340002' class='aperas-anchor aperas-id'></a> A project's `./aperas` (`WRAPPER_TEXT` of `kgInit.ts`). It records C, `cd`s to the project root, then `exec`s `node_modules/.bin/aperas`, which is `dist/aperas.js`.
   - **A global install**: <a name='id/BlockNode:00E8NK3340003' class='aperas-anchor aperas-id'></a> It runs `aperas.js` as it is, does not change directory and so keeps C.
2. The shim and the wrapper record C in `APERAS_CWD` before they change directory, set for that `exec` only and keeping a value the caller already set; a shim or wrapper that changes directory without recording C hides it and is defective. Then `aperas.ts` `main` runs: the verb is `service`, it imports `kgService.ts`, and `kgService.ts` `main` handles `help` and the subcommand.
3. In every subcommand the binary finds its project and settings. `graphConfig.ts` `resolveProjectConfig` starts from `callerDirectory()`, which is `APERAS_CWD` when it is set and not empty, else the working directory, and `findConfigFile` walks up to the nearest `aperas.config.json`. A walk-up that finds no config ends here (see the notes).
   
   - **Which config wins**: <a name='id/BlockNode:00E8NK36QR001' class='aperas-anchor aperas-id'></a> The nearest one, and there is no environment root and no fallback beside the checkout, in a source run and in an installed bundle alike.
   - **What the config holds**: <a name='id/BlockNode:00E8NK36QR002' class='aperas-anchor aperas-id'></a> `readProjectConfig` reads `projectId` (required, in the syntax of a domain name), `name`, `graphs`, `default`, and the settings `httpPort`, `runtimeDir`, `threadSizeCap`, `perfLog` and `tombstoneGraceSeconds`. The `graphs` are the content mirrors, each `{ apeiron, artifacts, flushIntervalMs }`, the id of each from the `aperas.graph.json` in its `apeiron` directory, else `tree`.
   - **The project graphs**: <a name='id/BlockNode:00E8NK36QR003' class='aperas-anchor aperas-id'></a> The threads graph `threads.<projectId>` and the views graph `views.<projectId>` are the records of `graphs` that stand for them, else the folders `.threads` and `.views` beside the config. `.threads` keeps its kind files in `.threads/Apeiron` and its projection in `.threads/artifacts`; `.views` keeps its kind files in the folder itself and has no projection.
   - **What it refuses**: <a name='id/BlockNode:00E8NK36QR004' class='aperas-anchor aperas-id'></a> A config without a valid `projectId`, the old key `graph`, a `default` that is not a content mirror, and two graphs with one id (two mirrors without an `aperas.graph.json` included). It names the file, or both graphs.
   - **The client identity**: <a name='id/BlockNode:00E8NK36QR005' class='aperas-anchor aperas-id'></a> `serviceClient.ts` `clientIdentity` takes the `projectId` and the real pairs (`serviceLock.ts` `realPairs`: `realpath`, a path not yet made resolved from its nearest existing ancestor) of the content mirrors, then the threads graph, then the views graph (`artifacts` empty for the views graph), with `PROTOCOL = 2` from `serviceProtocol.ts`.
   - **The settings**: <a name='id/BlockNode:00E8NK36QR006' class='aperas-anchor aperas-id'></a> `resolveServiceSettings` reads them from that config. The port is `APERAS_HTTP_PORT`, else the config's `httpPort`, else 2736; the run directory is `APERAS_RUNTIME_DIR`, else the config's `runtimeDir`, else `XDG_RUNTIME_DIR` (or the temporary directory) with `<projectId>-aperas-<uid>` below it. `threadSizeCap` is read later, by the service.
4. For `start` (`kgService.ts` `runStart`, also `aperas serve`) the binary pings the service (`serviceClient.ts` `ping`, `pingIdentity`, `sendRaw`). It connects to the socket and sends the operation `ping` with `client`, its identity (the project id, the real pairs and the protocol), waiting 300 ms.
   
   - A service answers. In `service.ts` `handleConnection`, `serviceProtocol.ts` `clientRefusal(req.client, identity)` checks the client identity against the service's, the pairs as a set, and the service then answers with a refusal or with `ok true`.
     
     - **A refusal**: <a name='id/BlockNode:00E8NK3BG8001' class='aperas-anchor aperas-id'></a> `ok false`, `refused protocol`, with the identity of the service. Its first words are "protocol error: the request carries no client identity", "the caller speaks protocol", "the request names no project id" or "this service serves project".
     - **An answer**: <a name='id/BlockNode:00E8NK3BG8002' class='aperas-anchor aperas-id'></a> `ok true`: `pong`, `projectId`, `pairs`, `version`, `protocol` and `codeFingerprint`. The client then runs `checkedIdentity`.
     - **The client refuses**: <a name='id/BlockNode:00E8NK3BG8003' class='aperas-anchor aperas-id'></a> Exit 1, with "the service in ... runs older code, which does not say which project it serves" (no fields), "the service in ... speaks protocol", "the service in ... serves project" (both projects named, with the difference and `runtimeDir` or `httpPort` to set) or "the service refused the ping".
     - **The client accepts**: <a name='id/BlockNode:00E8NK3BG8004' class='aperas-anchor aperas-id'></a> `start` prints "Already running (pid), bound to project: ..., graphs: ..." and exits 0. When the service's fingerprint is not the code on disk, `warnIfCodeStale` also writes a staleness note to standard error.
   - No answer in 300 ms. The binary checks the project (5), then reads the lock (`serviceLock.ts` `readLock`).
     
     - **A live pid**: <a name='id/BlockNode:00E8NK3EK0001' class='aperas-anchor aperas-id'></a> `assertLockIsMine` refuses, exit 1, when the lock names another project or other pairs ("the service in ... serves project"). A lock saying `starting` gives "Already starting" and joins `waitForReady` (13); a lock saying `ready` with no answer gives "Running ... but busy" and `waitForReady`.
     - **No lock, or a dead pid**: <a name='id/BlockNode:00E8NK3EK0002' class='aperas-anchor aperas-id'></a> `clearLock` clears a stale lock and `start` goes on to 6.
5. The binary checks the project before it claims anything: <a name='id/BlockNode:00DD3M42VG001' class='aperas-anchor aperas-id'></a> `kgService.ts` `refuseWithoutGraph` runs `noGraphMessage` and then `legacyRefusal`. Nothing is created, locked or spawned. `runStart` makes this check once nothing has answered, and `bindAndSpawn` makes it again before it claims.
   
   - **`noGraphMessage`**: <a name='id/BlockNode:00E8NK3HP8001' class='aperas-anchor aperas-id'></a> It refuses with "There is no graph: the Apeiron directory of the graph ... is ..., and it does not exist or is not a directory" when the `apeiron` directory of a content mirror is not a directory. These are the words of the refusal of message 3, ending on `aperas init`.
   - **`legacyRefusal`**: <a name='id/BlockNode:00E8NK3HP8002' class='aperas-anchor aperas-id'></a> It is in `legacyState.ts`, which looks at the file system only. It refuses with "REFUSING TO START: the project <dir> holds state of the older layout (<files>) and none of the new directories (<threads apeiron>, <views apeiron>); migrate it first: python3 <script> <dir> ..." when the `.state/` of a content mirror holds a kind file or `TreeView.jsonld`, or its `artifacts/.threads` holds a file, and neither `.threads/Apeiron` nor `.views` is a directory.
   - **The script**: <a name='id/BlockNode:00E8NK3HP8003' class='aperas-anchor aperas-id'></a> It is named by its absolute path when the running code is a checkout that has it (`migrationScript.ts`) and, in a bundle, by `monorepo/scripts/migrate-project-graphs.py` of the Aperas repository with its URL.
6. The binary claims the lock in the run directory. `bindAndSpawn` resolves the project and its identity (`projectIdentityOf`) and the port (`resolveHttpPort`). `serviceLock.ts` `claimLock` makes the directory and creates `apeironngn.lock` with the flag `wx`, and it refuses when the file exists (`EEXIST`): "Another `aperas service start`/`restart` appears to be in progress".
   
   - **The lock**: <a name='id/BlockNode:00E8NK3MT0001' class='aperas-anchor aperas-id'></a> It holds status `starting`, the claimer's pid, the socket path, `projectId`, the real `pairs`, `httpPort`, `version`, `protocol` and `codeFingerprint`.
7. `serviceClient.ts` `spawnService` starts a detached child. A source run runs `tsx service.ts` in `monorepo/`; a built run runs `node aperas.js --__service` in `dist/`. Then `recordStartingPid` writes the child's pid into the lock.
   
   - **The environment**: <a name='id/BlockNode:00E8NK3QZR001' class='aperas-anchor aperas-id'></a> The child gets `APERAS_CWD` (the directory of the config the claimer found), `APERAS_HTTP_PORT`, `APERAS_RUNTIME_DIR` (the run directory the claimer resolved) and, with `--start-anyway`, `APERAS_START_ANYWAY`. No roots and no name are passed, and the service finds the same config through `resolveProjectConfig`.
8. The service (`service.ts` `main`) reads its config: <a name='id/BlockNode:00E58SMKEG000' class='aperas-anchor aperas-id'></a> `resolveProjectConfig`, from the `APERAS_CWD` of its environment, so it finds the same config as the binary that spawned it. This is all it reads before it writes the token.
9. Then the service writes the token (`serviceLock.ts` `writeToken`, the file `apeironngn.token`, mode 0600) into the run directory. It creates the unix socket later, after the HTTP port is bound and the startup sweep has run (see 12).
10. The service takes its identity (`projectIdentityOf`, the version, the protocol and the code fingerprint) and reads its graphs. Before any graph is opened or lock written it runs `legacyRefusal`, as the client did in 5, and a service run directly meets the same check. Then `graphSettingsOf` makes the settings of every graph and `openDb` reads them all.
    
    - **A legacy refusal**: <a name='id/BlockNode:00E8NK3V48001' class='aperas-anchor aperas-id'></a> It is logged as "REFUSING TO START" and the start ends.
    - **The settings**: <a name='id/BlockNode:00E8NK3V48002' class='aperas-anchor aperas-id'></a> `graphSettingsOf` makes them for the content mirrors in the order of the config, then the threads graph, then the views graph (directory, artifacts root, flush interval, role).
    - **A legacy warning**: <a name='id/BlockNode:00E8NK3V48003' class='aperas-anchor aperas-id'></a> When legacy files are left beside a new directory, `legacyWarning` logs once "WARNING: state of the older layout is left in <files> and is not read; remove it by hand once the migrated state is checked (python3 <script> <dir> is a dry run; it stops while the old files and the new directories stand together)". The service neither reads nor writes them.
    - **A rejected load**: <a name='id/BlockNode:00E8NK3V48004' class='aperas-anchor aperas-id'></a> `openDb` refuses with "REFUSING TO START" and the refused ids, unless `--start-anyway` is given.
11. The service checks the mirror lock of every graph before it writes any: `serviceLock.ts` `mirrorLockStanding` reads `<apeiron>/.state/service.lock` of each graph, which holds the run directory and nothing else, and finds the holder from the runtime lock of that run directory. `writeMirrorLock` then writes `{ "runDir": … }` into the `.state/` of each graph.
    
    - **A live holder**: <a name='id/BlockNode:00E8NK3Y8G001' class='aperas-anchor aperas-id'></a> When a live service other than this one holds any of the locks, the service refuses: "REFUSING TO START: another service (pid, run directory) serves the mirror <graph id> (<path>); stop it first (its lock is <path>)".
    - **A stale lock**: <a name='id/BlockNode:00E8NK3Y8G002' class='aperas-anchor aperas-id'></a> It is written over, with a line in the log that gives the reason.
    - **No runtime lock**: <a name='id/BlockNode:00E8NK3Y8G003' class='aperas-anchor aperas-id'></a> A service run directly, with no runtime lock claimed before it, logs a WARNING that says so.
12. The service binds the HTTP listener on `127.0.0.1` at `httpPort`, runs `startupSweep` and creates the unix socket. `serviceLock.ts` `markReady` then rewrites `apeironngn.lock` with status `ready`, the service's pid and its identity.
    
    - **A port that cannot be bound**: <a name='id/BlockNode:00E8NK41D0001' class='aperas-anchor aperas-id'></a> The service refuses: "REFUSING TO START: the HTTP port ... could not be bound".
    - **The warm-up**: <a name='id/BlockNode:00E8NK41D0002' class='aperas-anchor aperas-id'></a> `startupSweep` ends with it. `warmUp.ts` runs the real `insert` and `update` on a throwaway store in memory for about 0.17 s, so that the first write after a start does not pay the compilation of the write path; `APERAS_TEST_NO_WARMUP=1` turns it off for a test.
13. The binary waits (`serviceClient.ts` `waitForReady`) every 100 ms, up to 180 s (`APERAS_READY_TIMEOUT_MS`), and each time it pings (with the checks of 4), reads the lock and tests `isProcessAlive`. It fails with "ApeironNgn service REFUSING TO START" (the reason read from `service.log`), "process ... died before it was ready", "did not become ready in time" or "is running but busy".
14. `start` prints "Started — bound to project: <a name='id/BlockNode:00DADER4YG004' class='aperas-anchor aperas-id'></a> ..., graphs: ..." and exits 0, or ends with the refusal.

The notes.

- Every "REFUSING TO START" of the service goes to `service.log` in the run directory, clears the mirror locks that name this run directory, the lock, the socket and the token, and exits 1. A refusal of the binary in 3 or 5 prints to standard error, exits 1 and has created nothing.
- A walk-up that finds no `aperas.config.json` gets `NoGraphRootError` from `resolveProjectConfig`, in `status`, `stop`, `start` and `restart` alike, in an installed bundle and in a source run. The command refuses, exit 1, with nothing created or read, and advises `aperas init`. `status` does not read "stopped" here, because it needs the config to know the run directory.
  
  - **The message**: <a name='id/BlockNode:00E8NK6XW8001' class='aperas-anchor aperas-id'></a> "There is no graph: no aperas.config.json was found in <dir> (where the search began: APERAS_CWD or the working directory) or in any directory above it; APERAS_CWD is set to ... or is not set. Nothing was created."
  - **A config that cannot be used**: <a name='id/BlockNode:00E8NK6XW8002' class='aperas-anchor aperas-id'></a> It is refused in the same place, with an error that names the file, and the command ends there.
  - **No graph needed**: <a name='id/BlockNode:00E8NK6XW8003' class='aperas-anchor aperas-id'></a> `init`, `skill`, `identity`, `--version` and `--help`.
- The mirror locks are kept by the service only; no client verb touches them. The run directory is the service's own state, named by the project. Each mirror lock lies in the `.state/` of its graph, under the project (the `Apeiron/.state/` of a content mirror, `.threads/Apeiron/.state/` and `.views/.state/`), so a project has at least three, and `.state/` holds nothing else.

The variants of the same flow, not drawn.

- `status` (`kgService.ts` `serviceStatus`) is read only, and nothing is created, cleared or signalled. It reads the lock (`readLock`) and the lock beside each graph (`mirrorLocks`: `<apeiron>/.state/service.lock` of the content mirrors, then the threads graph, then the views graph, dumped as the files hold them). `formatStatus` prints the state word, the details and every field of both kinds of lock.
  
  - **A live pid**: <a name='id/BlockNode:00E8NK73DR001' class='aperas-anchor aperas-id'></a> `lockIdentity` is compared with the project this command resolved (`sameProject`), and another project is state `other`.
  - **A `ready` lock**: <a name='id/BlockNode:00E8NK73DR002' class='aperas-anchor aperas-id'></a> `pingAnswer` pings on the socket for 300 ms and takes what comes back as it is, without comparing it with the project it resolved: the service's identity, a refusal that carries it, or no answer (state `busy`).
  - **A `starting` lock**: <a name='id/BlockNode:00E8NK73DR003' class='aperas-anchor aperas-id'></a> There is no ping and the state is `starting`.
  - **No lock, or a dead pid**: <a name='id/BlockNode:00E8NK73DR004' class='aperas-anchor aperas-id'></a> The state is `stopped` and a stale lock is reported and left.
  - **The details**: <a name='id/BlockNode:00E8NK73DR005' class='aperas-anchor aperas-id'></a> `formatStatus` prints the pid, the uptime, the HTTP port and the run directory each with where its value came from, the config, the project id, one `graph:` line for each pair, the version and the service code.
  - **The exit codes**: <a name='id/BlockNode:00E8NK73DR006' class='aperas-anchor aperas-id'></a> `ready` 0, `starting` 1, `busy` 1, `other` 1, `stopped` 3.
- `stop` (`kgService.ts` `runStop`, `stopIfRunning`) reads the lock and sends no ping. With a live pid, `assertLockIsMine` runs before the signal and refuses, exit 1, for another project or other pairs ("the service in ... serves project"), and then `process.kill(pid, SIGTERM)` asks the service to end. With no lock, or a dead pid, it clears a stale lock and prints "No running service found".
  
  - **The shutdown**: <a name='id/BlockNode:00E8NK770R001' class='aperas-anchor aperas-id'></a> The service's `shutdown` sweeps, flushes every graph and clears the mirror locks of all its graphs, then `clearLock` removes the lock, the socket and the token, and the service exits.
  - **The wait**: <a name='id/BlockNode:00E8NK770R002' class='aperas-anchor aperas-id'></a> The binary polls `isProcessAlive` every 100 ms for up to 10 s, and fails with "Service (pid) didn't stop within 10s of SIGTERM"; otherwise it prints "Stopped".
- `restart` (`kgService.ts` `runRestart`) runs `refuseWithoutGraph` (5) before anything is stopped, so a restart that could not start again leaves the running service alone. On a live lock it runs `assertLockIsMine` and refuses as `stop` does. Then it stops as `stop` does (`stopIfRunning`) and starts as `start` does (`bindAndSpawn`, from 6 on), from the project that the walk-up of this invocation finds.
  
  - **The output**: <a name='id/BlockNode:00E8NK7A5R001' class='aperas-anchor aperas-id'></a> It prints "Restarted — now running the current on-disk code, bound to project: ..., graphs: ...".

The service verbs are the only ones that start, stop or clear a service or claim a lock (`status` only reads, and prints both kinds of lock). They resolve the settings in full, the port included, where a client verb needs only the run directory. Every one of them first finds the config as a client verb does, and with none refuses there.

The shims and the wrapper record C in `APERAS_CWD` before they change directory, so the walk-up starts from the caller's directory wherever the shim was called from. The local-install wrapper `./aperas` finds the project of C and not the project root it `cd`s to.

#### A caller of a client verb <a name='id/BlockNode:00DACCP498001' class='aperas-anchor aperas-id'></a>

```mermaid
flowchart TD
    U["<b>Caller</b><br/>user or agent<br/>working directory C"]
    W["<b>Shim or wrapper</b><br/>records C as APERAS_CWD<br/>(none in a global install,<br/>which keeps C)"]
    B["<b>aperas</b><br/>the binary"]
    P["<b>Project</b><br/>aperas.config.json<br/>the mirrors: Apeiron/ and artifacts/<br/>the project graphs: .threads and .views"]
    M["<b>Mirror locks</b><br/>.state/service.lock<br/>in every graph served"]
    R["<b>Run directory</b><br/>named by the projectId:<br/>lock, socket, token,<br/>service.log"]
    S["<b>Service</b><br/>one process per project,<br/>all its graphs in memory"]

    U -- "1: aperas verb, from C" --> W
    W -- "2: APERAS_CWD=C, then cd and exec" --> B
    B -- "3: walk up from APERAS_CWD to the config, read the graphs and the settings" --> P
    B -- "4: derive the run directory, read the lock" --> R
    B -- "5: ping with the client identity" --> S
    S -- "6: pong with the service identity, or a refusal" --> B
    B -- "7: the request" --> S
    S -- "8: work on the graphs, flush when asked" --> P
    S -- "9: the result" --> B
    B -- "10: output, exit code" --> U
    S --- R
    S --- M
    M --- P
```

1. The caller runs `aperas <verb>` (`tree`, `show`, `insert`, `update` and the others that use a service) from the working directory C. The shell finds the binary on the PATH, and it is one of three things.
   
   - **The shims**: <a name='id/BlockNode:00E8NKBS60001' class='aperas-anchor aperas-id'></a> `~/.local/bin/aperas` is the shim of the built copy and `aperas-src` is the shim of the source, both for this checkout; `aperas-dev` runs the source of the second checkout (`Aperas.dev/monorepo`). The text of the source shim is in [Dev environment setup](#id/BlockNode:00CVJH6930001). Both of this checkout record C; the built shim then `exec`s `node .built/current/aperas.js`, and the source shim `cd`s to `monorepo/` and `exec`s `tsx packages/cli/src/aperas.ts`.
   - **A local wrapper**: <a name='id/BlockNode:00E8NKBS60002' class='aperas-anchor aperas-id'></a> A project's `./aperas` (`WRAPPER_TEXT` of `kgInit.ts`). It records C, `cd`s to the project root, then `exec`s `node_modules/.bin/aperas`, which is `dist/aperas.js`.
   - **A global install**: <a name='id/BlockNode:00E8NKBS60003' class='aperas-anchor aperas-id'></a> It runs `aperas.js` as it is, does not change directory and so keeps C.
2. The shim and the wrapper record C in `APERAS_CWD` before they change directory, set for that `exec` only and keeping a value the caller already set; a shim or wrapper that changes directory without recording C hides it and is defective. Then `aperas.ts` `main` runs: `COMMANDS[verb].load()` imports `kgTree.ts` (or `kgShow.ts`, `kgInsert.ts` and so on), `process.argv` loses the verb, and the verb's own `main` parses the arguments (`kgInsert.ts` and `kgUpdate.ts` also read the piped standard input).
3. The binary finds its project and settings (`serviceClient.ts` `clientIdentity` and `serviceLock.ts` `getSocketPath`, over `graphConfig.ts`). `resolveProjectConfig` starts from `callerDirectory()`, which is `APERAS_CWD` when it is set and not empty, else the working directory, and `findConfigFile` walks up to the nearest `aperas.config.json`.
   
   - **Which config wins**: <a name='id/BlockNode:00E8NKBWWG001' class='aperas-anchor aperas-id'></a> The nearest one, and there is no environment root and no fallback beside the checkout, in a source run and in an installed bundle alike.
   - **What the config holds**: <a name='id/BlockNode:00E8NKBWWG002' class='aperas-anchor aperas-id'></a> `readProjectConfig` reads `projectId` (required, in the syntax of a domain name), `name`, `graphs`, `default`, and the settings `httpPort`, `runtimeDir`, `threadSizeCap`, `perfLog` and `tombstoneGraceSeconds`. The `graphs` are the content mirrors, each `{ apeiron, artifacts, flushIntervalMs }`, the id of each from the `aperas.graph.json` in its `apeiron` directory, else `tree`.
   - **The project graphs**: <a name='id/BlockNode:00E8NKBWWG003' class='aperas-anchor aperas-id'></a> The threads graph `threads.<projectId>` and the views graph `views.<projectId>` are the records of `graphs` that stand for them, else the folders `.threads` and `.views` beside the config. `.threads` keeps its kind files in `.threads/Apeiron` and its projection in `.threads/artifacts`; `.views` keeps its kind files in the folder itself and has no projection.
   - **What it refuses**: <a name='id/BlockNode:00E8NKBWWG004' class='aperas-anchor aperas-id'></a> A config without a valid `projectId`, the old key `graph`, a `default` that is not a content mirror, and two graphs with one id (two mirrors without an `aperas.graph.json` included). It names the file, or both graphs.
   - **The client identity**: <a name='id/BlockNode:00E8NKBWWG005' class='aperas-anchor aperas-id'></a> It is the `projectId` and the real pairs (`realPairs`: `realpath`, a path not yet made resolved from its nearest existing ancestor) of the content mirrors, then the threads graph, then the views graph (`artifacts` empty for the views graph), with `PROTOCOL = 2` from `serviceProtocol.ts`.
   - **The settings**: <a name='id/BlockNode:00E8NKBWWG006' class='aperas-anchor aperas-id'></a> `resolveServiceSettings` reads them from that config. A verb needs the run directory, and reads `httpPort` too without using it.
4. The binary derives the run directory and the socket. The run directory is the environment variable `APERAS_RUNTIME_DIR`, else the config's `runtimeDir`, else `XDG_RUNTIME_DIR` (or the temporary directory) with `<projectId>-aperas-<uid>` below it; the socket is `apeironngn.sock` in it. The lock `apeironngn.lock` in the run directory is read only when the ping of 5 gets no answer (see 5).
5. The binary pings the service (`serviceClient.ts` `ensureServiceRunning`, `ping`, `pingIdentity`, `sendRaw`). It connects to the socket and sends the operation `ping` with `client`, its identity (the project id, the real pairs and the protocol), waiting 300 ms. When no service answers in 300 ms, or nothing listens, it reads the lock (`serviceLock.ts` `readLock`), with these results.
   
   - With a live pid, `assertLockIsMine` refuses (exit 1) when the lock names another project or other pairs ("the service in ... serves project"). Otherwise `waitForReady` pings again every 100 ms for up to 180 s.
     
     - **The failures**: <a name='id/BlockNode:00E8NKC2PG001' class='aperas-anchor aperas-id'></a> "ApeironNgn service ... stopped while it was not answering", "did not become ready in time" or "is running but busy".
   - with no lock, or a dead pid, it refuses, exit 1: "No ApeironNgn service running. Start one with: aperas service start".
6. The service answers. In `service.ts` `handleConnection`, `serviceProtocol.ts` `clientRefusal(req.client, identity)` checks the client identity against the service's, the pairs as a set, and the service then answers with a refusal or with `ok true`.
   
   - **A refusal**: <a name='id/BlockNode:00E8NKC5SG001' class='aperas-anchor aperas-id'></a> `ok false`, `refused protocol`, with the identity of the service. Its first words are "protocol error: the request carries no client identity", "the caller speaks protocol", "the request names no project id" or "this service serves project".
   - **An answer**: <a name='id/BlockNode:00E8NKC5SG002' class='aperas-anchor aperas-id'></a> `ok true`: `pong`, `projectId`, `pairs`, `version`, `protocol` and `codeFingerprint`. The client then runs `checkedIdentity`.
   - **The client refuses**: <a name='id/BlockNode:00E8NKC5SG003' class='aperas-anchor aperas-id'></a> Exit 1, with "the service in ... runs older code, which does not say which project it serves" (no fields), "the service in ... speaks protocol", "the service in ... serves project" (both projects named, with the difference and `runtimeDir` or `httpPort` to set) or "the service refused the ping".
   - **A stale service**: <a name='id/BlockNode:00E8NKC5SG004' class='aperas-anchor aperas-id'></a> When the service's fingerprint is not the code on disk, `warnIfCodeStale` writes the note "Running code is stale ... Run: aperas service restart" to standard error, and the command goes on.
7. The binary sends the request (`serviceClient.ts` `request`, `sendRaw` with no timeout) with one line of JSON holding the operation's fields (`path`, `markdown`, `flush`, `reload` and the others) and `client`, the client identity resolved again from the same sources.
8. In the service, `handleConnection` puts the request in a queue that serves one request at a time, runs `clientRefusal` again, and then `handle(op)` works on the graphs in memory (`tree`, `show`, `insert` and so on). The service flushes each graph that was written to its own mirror (its kind files, and its projection when it has one) when the operation or the timer of that graph says so.
   
   - **A node by its id**: <a name='id/BlockNode:00E8NKC8Y8001' class='aperas-anchor aperas-id'></a> A node named by its id (`aperas://id/<id>` or a full node id) is looked up in the graph that holds it, whichever graph of the project the service serves.
   - **A path**: <a name='id/BlockNode:00E8NKC8Y8002' class='aperas-anchor aperas-id'></a> A path, the root folder or the projection is looked up in the default graph, or in the threads graph when the path is `.threads` or begins `.threads/`. That is the alias: the prefix is stripped on input and added on output, so a thread document prints as `aperas://<default id>/.threads/<path>`.
   - **A refused path**: <a name='id/BlockNode:00E8NKC8Y8003' class='aperas-anchor aperas-id'></a> A path that names another content mirror (`aperas://<graph id>/...`) is refused, changing nothing, with "How several content mirrors are addressed is not designed yet" and the graph named. `aperas://views.<projectId>/...` is refused, the views graph having no paths.
   - **No path**: <a name='id/BlockNode:00E8NKC8Y8004' class='aperas-anchor aperas-id'></a> `track` and `ingest` with no argument act on the default graph alone, and `check-links` sweeps the default graph and the threads graph.
9. The service answers with one of three results.
   
   - it refuses the request (`ok false`, `refused protocol`, and the text "protocol error", then "this service serves project ..., the caller resolved project ..." with the difference); `request` throws, `aperas.ts` `main` prints `[aperas] Failed: protocol error: ...`, exit 1;
   - the operation fails (`ok false` and `error`, the text of the operation); `request` throws, `main` prints `[aperas] Failed: ...`, exit 1;
   - the operation succeeds (`ok true`, the `result`, and, when they stand, `conflict` and `linkWarning`).
10. On success `reportStanding` (UNRESOLVED CONFLICT, LINK INTEGRITY), `reportLinkBreakage` and `reportThreadSizeWarning` write to standard error; the verb prints the result on standard output and exits 0.
    
    - **What the write reports**: <a name='id/BlockNode:00E7EMPKA0001' class='aperas-anchor aperas-id'></a> The result of a write carries only two findings of the link check, `linkBreakage` (the discrepancies and dead ids the write introduced) and `threadSize`. A placeholder or a non-id form is not reported by a write, because every `[[name]]` made at a write makes a placeholder and a message for each would be noise. A code that a write makes resolvable in a block it did not change is not reported either, and is left to `check-links`.
      
      - **Decided**: <a name='id/BlockNode:00E8NKCC5R001' class='aperas-anchor aperas-id'></a> By the orchestrator, 2026-12-09, Batch 20. It is built, and tested by `linking/writeCheck.test.ts` and `service/ops.test.ts`.

The notes.

- A verb never starts, stops or restarts a service and never claims a lock. `aperas init`, `skill` and `identity` do not use a service at all, nor do `--version` and `--help`, and none of them needs a graph.
- The first check, in 3, is the one check for every verb that needs a graph: a walk-up from `APERAS_CWD` (else the working directory) that finds no `aperas.config.json` gets `NoGraphRootError` from `resolveProjectConfig`, in an installed bundle and in a source run alike. The verb refuses, exit 1, with nothing created or read, and the command ends there. No verb looks at the directories the config names: with no service it ends on "No ApeironNgn service running".
  
  - **The message**: <a name='id/BlockNode:00E8NKCFBG001' class='aperas-anchor aperas-id'></a> "There is no graph: no aperas.config.json was found in <dir> (where the search began: APERAS_CWD or the working directory) or in any directory above it; APERAS_CWD is set to ... or is not set. Nothing was created." It ends with the advice to run `aperas init`.
  - **A config that cannot be used**: <a name='id/BlockNode:00E8NKCFBG002' class='aperas-anchor aperas-id'></a> A config with no valid `projectId`, the old key `graph` or two graphs with one id is refused in the same place, with an error that names the file.
- The mirror locks are kept by the service only; no client verb touches them. The run directory is linked to the service as its own state, named by the project, and each mirror lock lies in the `.state/` of its graph, under the project (the `Apeiron/.state/` of a content mirror, `.threads/Apeiron/.state/` and `.views/.state/`).

A client verb never starts a service: <a name='id/BlockNode:00DACCQB90001' class='aperas-anchor aperas-id'></a> with no config above C it refuses at the first check, before it reads a setting or opens a socket. Otherwise it derives the run directory from the settings of the project it found and pings, and with no service and no live lock it refuses with "No ApeironNgn service running". It sends the request with its own identity, which the service checks again, and it reports the standing conflicts and warnings on stderr.

The shims and the wrapper record C in `APERAS_CWD` here as in the first flow, so the walk-up starts from the caller's directory.

## The HTTP API <a name='id/BlockNode:00E9EEM3DG001' class='aperas-anchor aperas-id'></a>

Settled by the user on 2026-12-12 and not built. One documented HTTP API over the service's operations serves WeKnora and a fast client, and the Node CLI stays as the reference. The section holds the decisions of five of the six questions and of the sixth.

- **One handler, two doors**: <a name='id/BlockNode:00E9EEM3DG002' class='aperas-anchor aperas-id'></a> One handler answers HTTP on the unix socket and on TCP with a secret.
  
  - **The socket**: <a name='id/BlockNode:00E9EEM3DG003' class='aperas-anchor aperas-id'></a> It serves the fast CLI locally, with no token, and access is the socket file's permissions. One socket speaks both protocols: a connection whose first byte is `{` is the Node CLI's NDJSON with its op-list and project handshake, and any other first byte is HTTP with the backend scope. The Node CLI stays on NDJSON, since HTTP adds about 115 µs on a new connection and has no handshake to stop a stale CLI from writing.
  - **TCP**: <a name='id/BlockNode:00E9EEM3DG004' class='aperas-anchor aperas-id'></a> It serves WeKnora with a configured secret, and the browser with its per-run token.
  - **The first step**: <a name='id/BlockNode:00E9EEM3DG005' class='aperas-anchor aperas-id'></a> A small trial shows that HTTP runs on the socket, since the code was read for this and not tried.
- **Two scopes in a single API**: <a name='id/BlockNode:00E9EEM3DG006' class='aperas-anchor aperas-id'></a> Decided (2026-12-14, the user). The v1 API has one set of routes and checks the scope of the caller's credential on every call, with no separate browser route and no separate list for each transport. "Not a proxy onto the service protocol" stays true for the browser because its scope is short.
  
  - **Browser scope**: <a name='id/BlockNode:00EAKED3H8001' class='aperas-anchor aperas-id'></a> The eight operations the webapp calls: `tree`, `unfold`, `fold`, `zoom`, `show`, `backlinks`, `update` and `profileListView`. The request fields are constrained as well as the operation name, so `update` keeps `textOnly` true and no other field is accepted than the call uses, and a field outside the entry or a fixed one with another value is 403 `forbidden`. Its credential is the per-run token that the service's own page hands to the browser in an injected object, and the `Host` check, the `Origin` allowlist and the loopback bind of the webapp design stay in force.
    
    - **Injected object**: <a name='id/BlockNode:00EAM4P928001' class='aperas-anchor aperas-id'></a> The page gets the project id, the default graph id, the project name and the token, so that a route can carry the ids and the page can show the name. No discovery route is added.
  - **Backend scope**: <a name='id/BlockNode:00EAKED3H8002' class='aperas-anchor aperas-id'></a> The 29 operations of the service and the calls that the handler answers itself: `graphs`, `settings`, `batch` and the catalog's create and drop. Its credential is `httpSecret`, sent as a Bearer header, and the fast CLI on the socket holds the same scope, guarded by the socket's permissions.
  - **The check**: <a name='id/BlockNode:00EAKED3H8003' class='aperas-anchor aperas-id'></a> Every call is checked against the scope of its credential, and an operation outside the scope is refused even with a valid credential.
  - **Why**: <a name='id/BlockNode:00EAKED3H8004' class='aperas-anchor aperas-id'></a> The browser is a reading tool, so its purpose needs only the view operations and a shallow write. Its token sits in the page where any script of the page can read it, which a backend secret does not, so the less safe place gets a short-lived token with a small scope and the safer place a long-lived secret with the full scope.
- **One queue per project**: <a name='id/BlockNode:00E9EEM3DG007' class='aperas-anchor aperas-id'></a> Every request, from the socket or from TCP, goes through the queue of its project and the handshake check. A service holds one project today, so it has one queue. A service of many projects would have one queue each, and the graphs of a project share the queue of their project, with no queue per graph.
- **One project per service**: <a name='id/BlockNode:00E9ZQYTC0001' class='aperas-anchor aperas-id'></a> The HTTP API is fixed for one project per service. The routes already name the project and the graph, as `/v1/projects/<projectId>/graphs/<graphId>/<op>` in [the interface of v1](#id/BlockNode:00EA1Z9CER001), so a second project is a second id in the prefix.
- **The socket's permissions**: <a name='id/BlockNode:00E9EEM3DG008' class='aperas-anchor aperas-id'></a> The socket directory is 0700 and the socket is 0600, so the owner alone reaches the door that needs no secret.
- **The handshake over the catalog**: <a name='id/BlockNode:00E9EEM3DG009' class='aperas-anchor aperas-id'></a> The service's graphs are the config's graphs plus the catalog of graphs created through the API.
  
  - **The catalog**: <a name='id/BlockNode:00E9EEM3DG00A' class='aperas-anchor aperas-id'></a> A machine-written file beside `aperas.config.json` holds the graphs created through the API, so they survive a restart and the config stays hand-written.
  - **The pairs**: <a name='id/BlockNode:00E9EEM3DG00B' class='aperas-anchor aperas-id'></a> The check stays an equality over the union of the config and the catalog. The Node CLI reads both files, so a client whose config drifts from the service is still refused. After a create or a drop the service computes the pairs again and writes them into the lock of its run directory.
  - **API callers**: <a name='id/BlockNode:00E9EEM3DG00C' class='aperas-anchor aperas-id'></a> They send the project id and no pairs, and the service answers with its list of graphs.
- **Dropping a graph**: <a name='id/BlockNode:00E9EEM3DG00D' class='aperas-anchor aperas-id'></a> The engine refuses to drop a graph that views or threads point into, and the API reports that refusal to its caller as 409 `graph_in_use`. The whole rule of a drop is under [Catalog](#id/BlockNode:00EA1Z9CG000F).
- **A thin client in Rust, after the HTTP API**: <a name='id/BlockNode:00E9EEM3DG00E' class='aperas-anchor aperas-id'></a> A Rust client for the hot verbs is built after the HTTP API, on the same API, and its output is compared with the Node CLI's output for output. Shrinking the Node bundle is not pursued for this aim.

- **Part of the first integration**: <a name='id/BlockNode:00E9ZFG3G0001' class='aperas-anchor aperas-id'></a> The HTTP API is part of the first WeKnora integration, as the user decided on 2026-12-13. It is built after the search option, the link status and the atomic mirror write, which are built (2026-12-14), and before the Rust thin client and the log.
- **The start target**: <a name='id/BlockNode:00E9ZFG3G0002' class='aperas-anchor aperas-id'></a> "Under one second" means a ready service reached through HTTP, or through a fast CLI that adds only about a dozen milliseconds. It does not mean the wall time of the Node CLI.
  
  - **The figures today**: <a name='id/BlockNode:00E9ZFG3G0003' class='aperas-anchor aperas-id'></a> An empty service is ready in about 0.57 s. A start on a copy of the real mirror takes 4.53 s, of which the link sweep is 2.78 s.
- **The interface of v1**: <a name='id/BlockNode:00EA1Z9CER001' class='aperas-anchor aperas-id'></a> One versioned JSON-over-HTTP API answers on the unix socket and on TCP through one handler, RPC-style with one `POST` per operation. It covers the 29 operations of the service (`search` among them since 2026-12-14) and the calls the handler answers itself: `graphs`, `settings`, a batch and the graph catalog, whose `graphs` path takes `GET`, `POST` and `DELETE`. The browser is a client of the same API and has no routes of its own.
  
  - **Routes**: <a name='id/BlockNode:00EA1Z9CG0000' class='aperas-anchor aperas-id'></a> Every route carries the project id, as `/v1/projects/<projectId>/…`. Project-level calls sit at that prefix, and calls on content sit at `/v1/projects/<projectId>/graphs/<graphId>/<op>`. The route name is the operation name, except for the project-level ones that group several operations: `views/list`, `views/create` and `views/remove`, and `profiles/list`, `profiles/create` and `profiles/remove`. A service holds one project today and answers 404 `project_mismatch` for another id; `graphs` and `settings` are answered by the handler itself, and the catalog path `graphs` is the one with more than `POST` ([Catalog](#id/BlockNode:00EA1Z9CG000F)).
  - **Graph id and paths**: <a name='id/BlockNode:00EA1Z9CG0001' class='aperas-anchor aperas-id'></a> A graph is named by the id it already has, a domain name set by `aperas.graph.json` in its mirror, else `tree`. An operation takes a node id or a path, and a path resolves inside the graph named in the route. The refusal of a path on a content mirror other than the default one is lifted in the resolver and the address code, and not only in the route.
    
    - **Path scope**: <a name='id/BlockNode:00EAM4PBH8001' class='aperas-anchor aperas-id'></a> The resolver and the address code read the graph a route names, held in the field `scope` of the store for the one operation that runs, and with no scope a path is the default graph's, as on the command line. A route naming another graph resolves plain paths, `.`, `..` and the address of its own graph there, and the alias `.threads` and the address of the default graph keep their meaning. The address of a third graph is still refused with the old words, ids work in every graph, and `track`, `trackReverse`, `ingest` and `project` answer 422 `refused` on a route naming another graph.
  - **Requests**: <a name='id/BlockNode:00EA1Z9CG0002' class='aperas-anchor aperas-id'></a> The fields of today's operation without `op`, as the JSON body of the `POST`. There is no per-request `flush` or `reload`, and the operations `flush` and `reload` stay. The view of `tree`, `unfold`, `fold` and `zoom` is the body field `view`, and an unknown, missing or mistyped field answers 400 `bad_request`.
  - **Answers**: <a name='id/BlockNode:00EA1Z9CG0003' class='aperas-anchor aperas-id'></a> The envelope is `{ok, result, conflict?, linkWarning?}`, with `conflict` and `linkWarning` now carried to the caller. Every `result` is structured and none is text for the terminal.
  - **Structured forms**: <a name='id/BlockNode:00EA1Z9CG0004' class='aperas-anchor aperas-id'></a> The results that were text for the terminal become data, and the Node CLI builds its own text from the data, with the socket's protocol number at 4. The CLI's lines are made by `treeLines`, `resolveLines`, `insertLines` and `unfoldLines`, and a golden file of 102 cases of the CLI's text, recorded before the change, requires the text to stay as it was. A call that sends `format` to `tree` answers 400 `bad_request` (403 `forbidden` with the browser token), while the CLI keeps `--format render-tree` as its own choice of what to print, refused without `--view` before the call (decided 2026-12-15, the orchestrator).
    
    - **`tree`**: <a name='id/BlockNode:00EA1Z9CG0005' class='aperas-anchor aperas-id'></a> `{path, address, tree:{kind, id, depth, title, text, tier, hiddenCount, truncated, backlinkCount, children[]}}`, the existing render-tree form, which a plain `tree` with no view answers as well, built by `buildPlainRenderTree`. The `address` is `aperas://<graph id>/<path>`, which the first line of the CLI's text needs, and it is null for a node with no walkable path. Each found item carries `backlinkCount`, one indexed lookup per node, and the request has no `format` field in v1, since the structured tree is the only form.
    - **`resolve`**: <a name='id/BlockNode:00EA1Z9CG0006' class='aperas-anchor aperas-id'></a> `{nodes:[{id, label, title, path?} | {input, refusal}]}`, with the display path in `path` and one entry per input, so that a miss is an `{input, refusal}` entry and the answer is still `ok:true`. The CLI ends with the first refusal and prints nothing, so its text is as before, and only a caller of the wire sees the later entries. The create-holder form still answers an error and adds a `created` field to each node, so that a caller can tell a created holder from a found one.
    - **`insert`**: <a name='id/BlockNode:00EA1Z9CG0007' class='aperas-anchor aperas-id'></a> `{mode, created:[{id, label, title}], linkResolution}`, with `linkBreakage[]` and `threadSize` in the same object. The `mode` is `created`, `promoted` or `moved`, and the entries carry `title`, because the CLI's line prints the title and for a list item the title is its id, so a `text` could not rebuild the line. A `promoted` and a `moved` answer carry their one node as `node` with `created` empty, and a move carries `side` and `anchor`, the id of the anchor.
    - **`path`**: <a name='id/BlockNode:00EA1Z9CG0008' class='aperas-anchor aperas-id'></a> `{id, address}`, with the address as `aperas://<graph id>/<path>`.
    - **`unfold`**: <a name='id/BlockNode:00EA1Z9CG0009' class='aperas-anchor aperas-id'></a> `{id, label, path, address, title, text?, tombstoned?, hiddenCount?, targetId?, children?}`, where each child entry has the same fields. The title and the text are apart and the CLI rebuilds the mark `║`, the hidden count is `hiddenCount` where the CLI prints `[+2]`, a link entry carries `targetId` where the CLI prints the prefix `→ id`, and a target that is not found is an entry with the label `?`. The result of `zoom` is outside this form and still carries `║` in its `title`.
  - **Errors**: <a name='id/BlockNode:00EA1Z9CG000A' class='aperas-anchor aperas-id'></a> An HTTP status and `{ok:false, error:{code, message}}`. The codes are `bad_request` 400, `unauthorized` 401, `forbidden` 403, `not_found` 404, `method_not_allowed` 405 with the methods of the path in `Allow` (`POST`, or those of the catalog paths), `project_mismatch` 404, `conflict` 409, `graph_in_use` 409, `too_large` 413, `refused` 422, `starting` and `busy` 503 with `Retry-After`, and `internal` 500. A valid credential whose scope lacks the operation or the field gets 403 `forbidden`, and so does a wrong `Origin` on the browser token; 401 `unauthorized` is for a missing or wrong credential only. A body that stalls is answered 408 with the code `bad_request`, and the connection is closed. A failed batch answers with the status and code of the failing call, and its `error` adds three fields: `index` (the position of the failing operation), `completed` (the results of the operations that ran before it) and `flushed` (whether what ran was flushed). A flush that fails after the last operation has no `index`.
  - **Auth**: <a name='id/BlockNode:00EA1Z9CG000B' class='aperas-anchor aperas-id'></a> Each call is checked against the scope of its credential ([two scopes in a single API](#id/BlockNode:00E9EEM3DG006)), and the socket, guarded by its 0600 mode, holds the backend scope. TCP takes the browser's per-run token in the `X-Aperas-Token` header with the browser scope, or `Authorization: Bearer <secret>` with the backend scope, and a wrong Bearer is 401 even beside a good token. The config holds `httpBind` (default `127.0.0.1`) and `httpSecret`, which may also come from the environment variable `APERAS_HTTP_SECRET`.
    
    - **Host and Origin**: <a name='id/BlockNode:00EAM4PA98001' class='aperas-anchor aperas-id'></a> The `Host` and `Origin` checks guard the browser's ambient token against DNS rebinding, and a page cannot add a Bearer header without a preflight. So a call with a valid Bearer secret skips both checks, which lets a remote caller reach a wildcard bind, and both stay for the browser token.
  - **Version**: <a name='id/BlockNode:00EA1Z9CG000C' class='aperas-anchor aperas-id'></a> `/v1` is in the path and additions keep v1. HTTP callers have no op-list handshake, they send the project id in the route and no pairs, and `GET .../graphs` lists the graphs.
  - **Search**: <a name='id/BlockNode:00EA1Z9CG000D' class='aperas-anchor aperas-id'></a> `POST .../graphs/<g>/search` takes `{query, limit, mode?}` and answers `{search, indexBuilt, moduleLoaded, hits:[{id, unit, score, path, snippet}], notBuilt}`, with `{search:"off", hits:[]}` when search is off. The fields `indexBuilt`, `moduleLoaded` and `notBuilt` are the marked-up part of the answer, so a caller never reads a bare word. The service operation `search` is built (2026-12-14) and answers these fields with no hit while no index exists. The route is built (2026-12-15, part 5) as an entry of the route table that passes the answer of the operation, and the `aperas search` verb comes with this API.
  - **Batch**: <a name='id/BlockNode:00EA1Z9CG000E' class='aperas-anchor aperas-id'></a> Decided (2026-12-15, the orchestrator), built in part 5. `POST .../graphs/<g>/batch` takes `{ops:[{op, ...fields}]}`, with `op` the route name of a graph route, and runs the operations in one queue slot, in order. It stops at the first failure and names its index, flushes once at the end, and is not atomic.
    
    - **The answer**: <a name='id/BlockNode:00EASQEXQ8001' class='aperas-anchor aperas-id'></a> Success is `{ok:true, result:{results:[...]}}`, with one result for each operation and the conflict and link warning of the last call. A failure keeps the status and code of the failing call and names `error.index`, `error.completed` and `error.flushed`, as in Errors.
    - **Checked before it runs**: <a name='id/BlockNode:00EASQEXQ8002' class='aperas-anchor aperas-id'></a> Every entry is checked first (shape, `op`, fields, and the rule of the files operations on the default graph), and a bad one answers 400 or 422 naming its `index`, so a malformed batch changes nothing.
    - **The flush**: <a name='id/BlockNode:00EASQEXQ8003' class='aperas-anchor aperas-id'></a> Each operation runs with no flush and no reload, and one flush follows. A batch that fails after some operations still flushes what ran, because it is not atomic, and a batch in which nothing ran flushes nothing.
    - **What a batch may contain**: <a name='id/BlockNode:00EASQEXQ8004' class='aperas-anchor aperas-id'></a> Any graph route (`unfold`, `fold`, `zoom`, `resolve`, `insert`, `update`, `remove`, `revive`, `retype`, `show`, `tree`, `path`, `backlinks`, `search`, and the files operations on the default graph). No project-level operation (`reload`, `flush`, `views`, `profiles`, `checkLinks`, `perf`, `ping`, `settings`) and no nested batch, and each answers 400.
    - **No batch for the browser**: <a name='id/BlockNode:00EASQEXQ8005' class='aperas-anchor aperas-id'></a> The batch is a handler route with no entry in the browser scope, so the browser token answers 403 `forbidden` and nothing runs, because the batch must not widen that scope. A scope check for each operation of a batch is not built, and a page that wants several reads in one call waits for one.
  - **Catalog**: <a name='id/BlockNode:00EA1Z9CG000F' class='aperas-anchor aperas-id'></a> `GET .../graphs` lists the content graphs of the project, `POST .../graphs` with a graph id creates one, and `DELETE .../graphs/<graphId>` drops one. The three calls are the backend scope's alone, so the browser's token gets 403, and the catalog file beside the config is `aperas.catalog.json`.
    
    - **Methods and answers**: <a name='id/BlockNode:00EAWME0T0001' class='aperas-anchor aperas-id'></a> `graphs` is the one path of v1 with a method other than `POST`: `GET` lists and `POST` creates on `graphs`, and `DELETE` drops on `graphs/<graphId>`. Any other method is 405 `method_not_allowed` with the methods of the path in `Allow`, and a create and a drop answer 200 with the envelope, as every other operation does.
    - **The list**: <a name='id/BlockNode:00EAWME0T0002' class='aperas-anchor aperas-id'></a> `GET` answers `{graphs: [...]}` with one entry per content mirror, in the order the service serves them: the config's graphs, then the catalog's. Each entry has `graphId`, `default`, `source` (`config` or `catalog`), and its `apeiron` and `artifacts` directories relative to the project.
    - **Create**: <a name='id/BlockNode:00EAWME0T0003' class='aperas-anchor aperas-id'></a> A graph id makes `<project>/graphs/<graphId>/` with an `Apeiron/` of empty kind files, its `aperas.graph.json`, an empty `artifacts/`, and a record in `aperas.catalog.json`. An id that is not a graph name is 400 `bad_request`, and an id the project has already (a config, catalog, threads or views graph) is 409 `conflict`.
    - **No adoption of left files**: <a name='id/BlockNode:00EAWME0T0004' class='aperas-anchor aperas-id'></a> Creating an id whose directory is there already is 409 `conflict` and nothing is changed, because a dropped graph leaves its files and taking them up silently would attach old data to a new request. The answer says to move or remove the directory by hand.
    - **The config is never written**: <a name='id/BlockNode:00EAWME0T0005' class='aperas-anchor aperas-id'></a> The config stays hand-written, and the catalog sits beside it. The config reader merges the two, so the Node CLI and the service compute the same pairs.
    - **The drop rule**: <a name='id/BlockNode:00EAWME0T0006' class='aperas-anchor aperas-id'></a> Six rules hold for a drop, each a sub-item below.
      
      - **Only a catalog graph**: <a name='id/BlockNode:00EAWME0T0007' class='aperas-anchor aperas-id'></a> A graph the config lists, the default graph and the threads and views graphs are 422 `refused`, and the message says to remove it from the config by hand. A graph the project does not have is 404 `not_found`.
      - **Flush first**: <a name='id/BlockNode:00EAWME0T0008' class='aperas-anchor aperas-id'></a> What is pending is flushed before the drop. A flush that is refused for a conflict stops the drop with nothing changed.
      - **The engine's refusal**: <a name='id/BlockNode:00EAWME0T0009' class='aperas-anchor aperas-id'></a> The engine is asked to drop the graph from the live store, and it refuses while any other graph points into it (views, threads, another content mirror). The answer is 409 `graph_in_use`, carrying the engine's sentence and "Nothing was changed".
      - **What leaves**: <a name='id/BlockNode:00EAWME0T000A' class='aperas-anchor aperas-id'></a> On success the record leaves the catalog and the graph leaves the service: its store, identity, flush timer and lock.
      - **No file is deleted**: <a name='id/BlockNode:00EAWME0T000B' class='aperas-anchor aperas-id'></a> The directory `graphs/<graphId>/` with its `Apeiron/` and `artifacts/` stays, and the answer has `filesKept: true`.
      - **The same id again**: <a name='id/BlockNode:00EAWME0T000C' class='aperas-anchor aperas-id'></a> Making the id again is 409 `conflict` while that directory exists.
    - **The rebuild**: <a name='id/BlockNode:00EAWME0T000D' class='aperas-anchor aperas-id'></a> A create or a drop runs the path of `reload` in the queue's slot (the sweep of tombstones, a flush, a read of every mirror and the reconcile of the link status), and so rebuilds the store, the identity, the flush timers and the mirror locks with no restart. It costs about a `reload` of the project, and the queue waits behind it, which is acceptable for a rare administrative call.
    - **The lock of a new graph**: <a name='id/BlockNode:00EAWME0T000E' class='aperas-anchor aperas-id'></a> The lock beside a new mirror is written once the new store is in, and the check for a live holder runs before it. At start the lock is written before the mirror is read.
  - **Settings**: <a name='id/BlockNode:00EAKEF0G0001' class='aperas-anchor aperas-id'></a> Decided (2026-12-14, the user). `POST /v1/projects/<projectId>/settings` is one operation that reads and changes the options of the project, and it needs the backend scope.
    
    - **Read**: <a name='id/BlockNode:00EAKEF0G0002' class='aperas-anchor aperas-id'></a> An empty body answers each key with its value, its source (`api`, `environment`, `config` or `default`) and whether it can be set. A secret is never returned.
    - **Change**: <a name='id/BlockNode:00EAKEF0G0003' class='aperas-anchor aperas-id'></a> `{set: {key: value}, unset: [keys]}` changes values, each checked by the reader the config uses, and a bad value answers 400 `bad_request` that names the allowed values. An `unset` returns the key to the environment or the config.
    - **Where a value is kept**: <a name='id/BlockNode:00EAKEF0G0004' class='aperas-anchor aperas-id'></a> In `aperas.settings.json` beside `aperas.config.json`, a machine-written file that is written atomically. The service never rewrites the hand-written config, and whether the file is tracked in git is left to the project. Decided (2026-12-15, the orchestrator). A damaged file, with bad JSON or a bad value, is passed over with a warning that names the file, and the rungs below it in the precedence apply, so that a damaged file does not stop `status`, `start` or the service.
    - **Precedence**: <a name='id/BlockNode:00EAKEF0G0005' class='aperas-anchor aperas-id'></a> Highest first, a value set through the API, then the environment, then the hand-written config, then the default.
    - **Settable keys**: <a name='id/BlockNode:00EAKEF0G0006' class='aperas-anchor aperas-id'></a> `search`, `embedding`, `perfLog` and `tombstoneGraceSeconds`. The operation lists `embedding` as settable and refuses it with a clear error until a reader of the value exists. `httpPort`, `httpBind`, `httpSecret`, `httpBodyLimitMb`, `httpBodyWaitSeconds`, `httpQueueWaitSeconds`, `heapMb`, `runtimeDir` and `threadSizeCap` stay config-only.
    - **Effect**: <a name='id/BlockNode:00EAKEF0G0007' class='aperas-anchor aperas-id'></a> A set value applies at the next start or at `reload`, which re-reads `search`, `tombstoneGraceSeconds` and `perfLog`. Decided (2026-12-15, the orchestrator). The answer says so with `applied: false, takesEffect: "start or reload"`, and its field is not named `restart`, because a `reload` applies the value too.
    - **The warning**: <a name='id/BlockNode:00EASQG9YG001' class='aperas-anchor aperas-id'></a> Built (2026-12-15). A file that is not JSON, is not an object or holds a bad value is passed over whole, so no value of it is used, not even a good key beside a bad one. One warning names the file, and it reaches the service log at the start and at each `reload`, `aperas service status` (a `warning:` line and the JSON field `warnings`) and the `warnings` field of a read or change of `settings`, present only when there is one. A change replaces a damaged file with one that holds the new values.
    - **The operation as built**: <a name='id/BlockNode:00EASF2ZKR001' class='aperas-anchor aperas-id'></a> The read lists 13 keys, each as `{value, via, source, settable}`; the four settable keys come first, then the config-only ones, and `httpSecret` carries `isSet` and no value. `embedding` is listed as `{value: null, settable: true, note}`.
      
      - **Change**: <a name='id/BlockNode:00EASF2ZKR002' class='aperas-anchor aperas-id'></a> All keys and values of a request are checked first and then one atomic write follows, and the answer is `{settings, changed:{set, unset}, applied, takesEffect}`. A bad value, a config-only key and an unknown key answer 400 `bad_request`, and a set of `embedding` answers 422 `refused`.
      - **Unset**: <a name='id/BlockNode:00EASF2ZKR003' class='aperas-anchor aperas-id'></a> An `unset` of `embedding` is accepted, and an `unset` of a key that is not in the file changes nothing. The file is left as `{}` when its last key goes.
      - **The handler**: <a name='id/BlockNode:00EASF2ZKR004' class='aperas-anchor aperas-id'></a> `settings` is a project-level route answered by the handler and is no entry of `ROUTES` or of the service's operations. The checks run in the order credential, route, method, scope (403 for the browser token), starting, body, parse, queue, then the operation.
      - **Key `perfLog`**: <a name='id/BlockNode:00EASF2ZKR005' class='aperas-anchor aperas-id'></a> It is a setting of the service with the environment variable `APERAS_PERF_LOG` (`1` or `0`), and `aperas service status` prints its source.
  - **Limits**: <a name='id/BlockNode:00EA1Z9CG000G' class='aperas-anchor aperas-id'></a> A body of up to 16 MB, answered 413 `too_large` with the connection closed, a body that stays silent for 30 s, answered 408 with the connection closed, and a wait of 30 s in the queue, then 503 `busy`. The wait in the queue is for the turn and not for the operation, so one that has started is waited for. A body is read before the call enters the queue, so a stalled body never holds the queue and never resets the idle timer. The three limits are keys of the config, `httpBodyLimitMb`, `httpBodyWaitSeconds` and `httpQueueWaitSeconds`, with `APERAS_HTTP_BODY_LIMIT_MB`, `APERAS_HTTP_BODY_WAIT_SECONDS` and `APERAS_HTTP_QUEUE_WAIT_SECONDS` over them.
  - **Documentation**: <a name='id/BlockNode:00EA1Z9CG000H' class='aperas-anchor aperas-id'></a> A hand-written `monorepo/packages/cli/openapi.yaml` describes the 33 paths of v1: the 29 operations of `ROUTES` plus `settings` and `batch`, each with the method `POST`, and the two catalog paths, `graphs` with `GET` and `POST` and `graphs/{graphId}` with `DELETE`. A test keeps it true for the paths and the methods.
    
    - **What the test pins**: <a name='id/BlockNode:00EAT1VQQ0001' class='aperas-anchor aperas-id'></a> `openApiPaths.test.ts`, in the `commit` suite, fails when a route of the handler has no path in the file, when a path of the file is no route of the handler, or when the methods differ. It reads the keys of `paths` with a minimal reader of its own and adds no yaml dependency, and it takes `settings` and `batch` from the handler beside `ROUTES`.
    - **What it leaves open**: <a name='id/BlockNode:00EAT1VQQ0002' class='aperas-anchor aperas-id'></a> The request fields of each route can drift from `ROUTES` with no test failing, and the file schemas the `result` of `batch` and the error shape only. Both are filed as issues, and the catalog paths joined the file with step 4b.
  - **Left out of v1**: <a name='id/BlockNode:00EA1Z9CG000J' class='aperas-anchor aperas-id'></a> The three views and ports, and paging, are to be considered later.

- **The browser uses the same API**: <a name='id/BlockNode:00EA1ZAWJG001' class='aperas-anchor aperas-id'></a> Decided (2026-12-14, the user). The browser calls the v1 HTTP API like any other client, and there is no separate `/api/*` browser route, so no browser route moves onto the queue and the handshake. The `/api/*` routes go away when the API is built (step 4), and until then every path that changes a block passes the write-side check of the link status.
- **Still open**: <a name='id/BlockNode:00E9EEM3DG00F' class='aperas-anchor aperas-id'></a> Nothing of the interface of v1 is open. The settings route is described under [Settings](#id/BlockNode:00EAKEF0G0001) in the interface.

## Durability <a name='id/BlockNode:00E9ZFDXD0001' class='aperas-anchor aperas-id'></a>

An answered write is durable only through an appending log, and the mirror write under it is atomic. The user settled these points on 2026-12-13, and the atomic mirror write is built (2026-12-14), while the log is not.

- **Write-through needs the log**: <a name='id/BlockNode:00E9ZFDXD0002' class='aperas-anchor aperas-id'></a> The write-through of the HTTP API is implemented only together with an appending log. Without the log a write is acknowledged and not yet durable.
- **The atomic mirror write**: <a name='id/BlockNode:00E9ZFDXD0003' class='aperas-anchor aperas-id'></a> Built (2026-12-14). A flush writes a temporary file, fsyncs it, renames it over the mirror file and fsyncs the directory. It is a step of its own that comes before the log, because the write in place of the earlier code could leave a torn file that the next start refuses.
  
  - **Cost**: <a name='id/BlockNode:00E9ZFDXD0004' class='aperas-anchor aperas-id'></a> Three mirror files of 11.8 MB in all take 6.8 ms written in place, 9.1 ms in place with an fsync and 10.4 ms atomically. At 23.6 MB they take 11.5, 15.3 and 17.2 ms.
  
  - **Measured cost**: <a name='id/BlockNode:00EAJ58DC8001' class='aperas-anchor aperas-id'></a> On the 12.6 MB blocks file of a copy of the real mirror, a flush took a median of 13.3 ms in place and 18.2 ms written durably, which is 4.9 ms more (the coder, 2026-12-14, a scratch directory and not the real service).
  - **The helper and its scope**: <a name='id/BlockNode:00EAJ58DC8002' class='aperas-anchor aperas-id'></a> `atomicWriteFile` in `core/src/shell/atomicWrite.ts` writes through a temporary file as above and follows a link to its target, so the rename replaces the file and not the link. `writeGraph` of the service (the content, threads and views mirrors) and `dumpMirror` go through it, and the stamp of a file is taken after the rename, so that the service's own write cannot make its next flush refuse. The empty files of `aperas init`, the `.rejected-` side file, the locks, the config and the projections are written as before.
  - **The leftovers**: <a name='id/BlockNode:00EAJ58DC8003' class='aperas-anchor aperas-id'></a> The temporary file is `<name>.tmp-<pid>`, which no reader takes for a mirror file. A start removes the leftovers of the mirror files once its mirror locks are written, and logs it.
  - **The crash hook**: <a name='id/BlockNode:00EAJ58DC8004' class='aperas-anchor aperas-id'></a> `APERAS_TEST_CRASH_AT=<point>[:<n>]` is a variable for tests only, read where the service writes a graph. It kills the service with `SIGKILL` at one of four points (the temporary file written, before the rename, after the rename, between two files of one flush), at the n-th file of the flush of one graph, and it names no graph.
  - **What the crash test proves**: <a name='id/BlockNode:00EAJ58DC8005' class='aperas-anchor aperas-id'></a> `caches/crashFlush.test.ts` kills at each of the four points and finds every mirror file whole and either the old or the new text, a temporary file left exactly where the kill came before the rename, and a next start that removes it, loads and answers. A `SIGKILL` does not lose the page cache, so the test cannot tell a missing fsync from a present one, and durability against a power cut rests on the sequence.
- **A power cut**: <a name='id/BlockNode:00E9ZFDXD0005' class='aperas-anchor aperas-id'></a> The log survives a power cut as well as a process kill, so it is synced before the service answers.
  
  - **Cost**: <a name='id/BlockNode:00E9ZFDXD0006' class='aperas-anchor aperas-id'></a> On the NVMe drive of the development machine (ext4), a sync of an appended record of 1 to 64 KB takes a median of 0.21 to 0.27 ms on a growing file and 0.11 to 0.13 ms on a preallocated file. A block record has a median of 529 bytes and an insert of 1,224 bytes, so a log that appends by block writes records of 1 to 4 KB.
  - **What it cannot promise**: <a name='id/BlockNode:00E9ZFDXD0007' class='aperas-anchor aperas-id'></a> The drive advertises a volatile write cache, so a sync acknowledged in 0.1 to 0.27 ms cannot be told from a drive that acknowledges early. Only pulling the power tests a power cut.
- **The flush interval**: <a name='id/BlockNode:00E9ZFDXD8000' class='aperas-anchor aperas-id'></a> A graph is flushed when its log reaches 8 MB or 60 s after the graph's last flush, whichever comes first, and on stop and on `aperas flush`. The rule holds for every graph alike, the content graphs, the threads graph and the views graph. It may be this long because the log is the durable copy of a write until the flush.
- **Coverage**: <a name='id/BlockNode:00E9ZFDXD8001' class='aperas-anchor aperas-id'></a> The log covers the threads graph and the views graph as well as the content graphs, since they are written most often.
- **The appending log**: <a name='id/BlockNode:00E9ZFDXD8002' class='aperas-anchor aperas-id'></a> The points below are approved. The log sits in the state directory, and the flush rule is fixed.
  
  - **The record**: <a name='id/BlockNode:00E9ZFDXD8003' class='aperas-anchor aperas-id'></a> One kind of record, the after-image of a document by its id. The handler appends it before the service answers, and the record names its ids, so a replay mints none.
  - **Where it lives**: <a name='id/BlockNode:00E9ZFDXD8004' class='aperas-anchor aperas-id'></a> The XDG state directory, `$XDG_STATE_HOME/aperas`, else `~/.local/state/aperas`. It lies beside the cache directory of the indexes but is not cleaned like it, because a cache is safe to delete and the log is not: it holds acknowledged writes that are not yet in the mirror. The run directory is lost at a reboot, so it cannot hold the log either.
  - **The base**: <a name='id/BlockNode:00E9ZFDXD8005' class='aperas-anchor aperas-id'></a> The log carries the stamps of the mirror files it applies to, taken as the service takes them today. A start whose files do not match the base never applies the log silently.
  - **The order of recovery**: <a name='id/BlockNode:00E9ZFDXD8006' class='aperas-anchor aperas-id'></a> A start reads the mirror files, checks the base of the log against their stamps, and replays the records as a merge before the engine is built.
  - **The cut**: <a name='id/BlockNode:00E9ZFDXD8007' class='aperas-anchor aperas-id'></a> The records of a graph are dropped only after every file of that graph is written, its stamps are taken, and the files and their directory are fsynced. A refused flush drops nothing, because then the log is the only durable copy.
  - **A base mismatch**: <a name='id/BlockNode:00E9ZFDXD8008' class='aperas-anchor aperas-id'></a> The service parks the log: it moves the log aside to a side file and starts from the mirror files. `service status` reports the parked log, and the warnings of answers do too, so the lost records are never silent.
  - **One log per graph**: <a name='id/BlockNode:00E9ZFDXD8009' class='aperas-anchor aperas-id'></a> Each graph has its own log with its own base, and a cut and a recovery of its own. A read waits for an append: the read runs in the queue after the fsynced write of the record.
  - **The drive**: <a name='id/BlockNode:00E9ZFDXD800A' class='aperas-anchor aperas-id'></a> The design rests on the drive's word that a flush is durable, which is an fsync before the answer. This is an assumption: a drive that acknowledges before the data is permanent loses the last writes in a power cut, and nothing in the service can detect it. The measured costs stay under the power cut above.

## Dev environment setup <a name='id/BlockNode:00CVJH6930001' class='aperas-anchor aperas-id'></a>

Developing Aperas from source means running the live TypeScript, not the published bundle. Inside `Aperas/monorepo/` that is `npm run aperas -- <verb> <args>` (see [Topology](#id/BlockNode:00CDGTZHSR001)). A global shim makes bare `aperas <verb> <args>` do the same from any directory inside a project, so a session or an agent harness outside `monorepo/` still drives the checkout's current source and not whatever `npm install -g aperas` last installed.

The installed `aperas` is the shim of the built copy, and `aperas-src` is the shim of the source. This section gives the text of the source shim, `~/.local/bin/aperas-src`:

```sh
#!/bin/sh
here=$(pwd)
cd /home/will/source/Aperas/monorepo && exec env -u LD_LIBRARY_PATH APERAS_CWD="${APERAS_CWD:-$here}" node_modules/.bin/tsx packages/cli/src/aperas.ts "$@"
```

Replace the path with the checkout's own `monorepo/` directory. Each part has a job:

- `here=$(pwd)` and `cd <checkout>/monorepo`: <a name='id/BlockNode:00CVJH6938002' class='aperas-anchor aperas-id'></a> the shim records the caller's directory, then stands in `monorepo/`. The tool and the entry point are relative paths into the workspace, so the shim must stand there before it can run either.
  
  - **Why the directory is recorded**: <a name='id/BlockNode:00E8NN5D90001' class='aperas-anchor aperas-id'></a> The `cd` would hide the caller's directory, so the shim records it first and hands it on as `APERAS_CWD`.
  - **How it is set**: <a name='id/BlockNode:00E8NN5D90002' class='aperas-anchor aperas-id'></a> `APERAS_CWD` is set for that one exec only and never exported into the caller's shell. An `APERAS_CWD` that the caller already set is kept.
  - **What the CLI does with it**: <a name='id/BlockNode:00E8NN5D90003' class='aperas-anchor aperas-id'></a> The CLI starts from that directory and walks up to the project's config (see [The caller's directory](#id/BlockNode:00DB269S4G001)). A service started through the shim binds to the project of the caller's directory, whichever directory the shim was called from.
- `exec` — replaces the shell with the node process instead of running it as a child, so stdin (the `insert`/`update` verbs read piped markdown), signals, and the exit status all pass straight through.
- `env -u LD_LIBRARY_PATH` — unsets `LD_LIBRARY_PATH` for the node process only.
  
  - **Why it is unset**: <a name='id/BlockNode:00E8NN5H8G001' class='aperas-anchor aperas-id'></a> Some hosts (Opcode, for one) export a path to their own bundled libraries, which node picks up in place of the system's.
  - **The symptom**: <a name='id/BlockNode:00E8NN5H8G002' class='aperas-anchor aperas-id'></a> Node then fails at startup with an OpenSSL error that looks like a broken install but is not one.
  - **The cost**: <a name='id/BlockNode:00E8NN5H8G003' class='aperas-anchor aperas-id'></a> Unsetting it costs nothing where it was never set.
- `node_modules/.bin/tsx packages/cli/src/aperas.ts` — runs the CLI entry point's TypeScript source directly through the workspace's own `tsx`.
  
  - **No build step**: <a name='id/BlockNode:00E8NN5MDR001' class='aperas-anchor aperas-id'></a> Every edit to `core` or `cli` is live on the next call.
  - **A running service**: <a name='id/BlockNode:00E8NN5MDR002' class='aperas-anchor aperas-id'></a> A service already running holds the code it started with, so pick up an engine change with `aperas service restart`.
- `"$@"` — forwards every argument unchanged, quoted so arguments containing spaces or shell metacharacters arrive intact.

To install it: <a name='id/BlockNode:00CVJH6938007' class='aperas-anchor aperas-id'></a>

1. Create the directory if it is missing and write the script: `mkdir -p ~/.local/bin`, then save the three lines above as `~/.local/bin/aperas-src`.
2. Mark it executable: <a name='id/BlockNode:00CVJH6938009' class='aperas-anchor aperas-id'></a> `chmod +x ~/.local/bin/aperas-src`.
3. Make sure `~/.local/bin` is on `PATH`.
   
   - **Login shells**: <a name='id/BlockNode:00E8NN5QK8001' class='aperas-anchor aperas-id'></a> Most login shells add it when the directory exists.
   - **A minimal PATH**: <a name='id/BlockNode:00E8NN5QK8002' class='aperas-anchor aperas-id'></a> An environment that sets its own (for example `/usr/local/bin:/usr/bin:/bin`) will not find the shim, and needs the directory added or the shim placed in a directory already on its `PATH`.
4. Dependencies must be installed in the workspace once (`npm install` in `monorepo/`), since the shim relies on its `node_modules/.bin/tsx`. The built copy needs no `tsx`, and `npm run refresh:built` makes it.

A one-command check that it works from a directory inside a project:

```sh
cd <project>/any/subdirectory && aperas-src profile list claude
```

It prints the profile's views of the project's graph, driven by the source checkout. `aperas-src --help` from any directory confirms only that the shim launches, not that the graph is reachable.

- **From a directory in no project**: <a name='id/BlockNode:00E8NN5TR0001' class='aperas-anchor aperas-id'></a> The command refuses, and a caller outside the project sets `APERAS_CWD=<project>` by hand, a deliberate and visible choice.

The shim above runs the source and is installed as `aperas-src`. The installed `aperas` is the shim of [The built copy of the service](#id/BlockNode:00E5EDGKHR001), which runs `.built/current/aperas.js` and not the source; with no built copy it says a refresh is needed and exits 1, and never falls back to the source.

- **The source shim**: <a name='id/BlockNode:00E8NN5XZG001' class='aperas-anchor aperas-id'></a> The shim of this section is installed beside the built one as `aperas-src`, for running the source, for a look at it by hand or for trying a change in a scratch project.

## Distribution <a name='id/BlockNode:00CDW3R42G001' class='aperas-anchor aperas-id'></a>

Publishing is a separate build step, not a second mode of the dev workspace's own `package.json`/`exports`. `esbuild` bundles `packages/cli/src/aperas.ts` (pulling in `core` transitively) into one plain-JavaScript output file with no external dependency, with a `#!/usr/bin/env node` banner. The build also writes its own minimal `package.json` alongside the bundle, with `name` and `version` synced from source, `bin` pointing at the bundle and no dependency, so the output is a self-contained publishable unit that never touches the dev-mode `exports` of `packages/cli/package.json` (which keep pointing at `.ts` source for the workspace).

`aperas` shipped for real: <a name='id/BlockNode:00CP9QR9PG001' class='aperas-anchor aperas-id'></a> it is published on the public npm registry (`0.1.2` through `0.4.0`, `npm publish` from `packages/cli/dist/`), so anyone can `npm install -g aperas` and need not build the bundle locally. Its versioning follows its own scheme, not semver-as-changelog. The package is dedicated to the public domain under The Unlicense (`Unlicense`), with the root `LICENSE` file bundled into `dist/LICENSE` and declared in the package manifest.

- **The version scheme**: <a name='id/BlockNode:00E8NN8X4G001' class='aperas-anchor aperas-id'></a> The middle number is a linear development-phase counter, independent of any other "Phase N" naming used elsewhere in this project, and the last is a build number within that phase.
  
  - **An example**: <a name='id/BlockNode:00E8NN8X4G002' class='aperas-anchor aperas-id'></a> `0.2.1` is phase 2's first published build and `0.2.6` its sixth.
  - **The first release**: <a name='id/BlockNode:00E8NN8X4G003' class='aperas-anchor aperas-id'></a> `0.1.2` predates the scheme.
- **The latest release**: <a name='id/BlockNode:00E8NN8X4G004' class='aperas-anchor aperas-id'></a> `aperas@0.4.0`, built in `monorepo/packages/cli/dist` and tagged `v0.4.0` with its notice.
- **The service of the package**: <a name='id/BlockNode:00E8NN8X4G005' class='aperas-anchor aperas-id'></a> The real service of a project runs from a built copy (see [The built copy of the service](#id/BlockNode:00E5EDGKHR001)).

The published package also carries this project's own end-user-facing skills, copied into `dist/skills/` by the same build step, and the definitions of the two subagents, `aperas-coder.md` and `aperas-grapher.md`. The `aperas skill install` command (`kgSkill.ts`) copies the skills into an agent's `<host>/skills/` directory and, by default, the agent definitions into the directory the host reads for them. Without this, an agent working against an installed `aperas` binary has the CLI but none of the graph-first discipline the skill encodes, as found live installing `aperas` into a project with no skill counterpart at all.

- **The skills that ship**: <a name='id/BlockNode:00E8NN90D8001' class='aperas-anchor aperas-id'></a> `skills/aperas`, `skills/aperas-orchestrator`, `skills/aperas-grapher`, `skills/aperas-coder` and `skills/kg-doc-ingest`. This repo's other, dev-only skills are never bundled.
- **The agent definitions**: <a name='id/BlockNode:00E8NN90D8002' class='aperas-anchor aperas-id'></a> The build copies them for each host into `dist/agents/<host>/` and fails if a listed file is missing.
- **The skills ship no design documents**: <a name='id/BlockNode:00E8NN90D8003' class='aperas-anchor aperas-id'></a> Decided by the user, 2026-12-06. Section 5 of the base skill says that the design documents it names are the Aperas project's own, which a project that installs Aperas does not hold. The build copies `skills/<name>` as it is and adds no document to a skill's `references/`.
- **Where the install puts them**: <a name='id/BlockNode:00E8NN90D8004' class='aperas-anchor aperas-id'></a> The skills go to `.claude/skills/` by default and to `~/.claude/skills/` with `--global`.
  
  - **The agent definitions**: <a name='id/BlockNode:00E8NN90D8005' class='aperas-anchor aperas-id'></a> They go to the directory the host reads for them, `.claude/agents/` for `claude` and `.agents/agents/` for `agents` (Antigravity).
- **Hosts without agent definitions**: <a name='id/BlockNode:00E8NN90D8006' class='aperas-anchor aperas-id'></a> `codex`, `cursor` and `opencode` get the skills only, and the command prints only that no agent definitions are installed for that host. `--no-agents` installs the skills alone.
- **An install is idempotent**: <a name='id/BlockNode:00E8NN90D8007' class='aperas-anchor aperas-id'></a> An installed skill or agent definition of the same name is skipped, with a line on the screen and exit 0, and `--force` overwrites it.
- **The caller line**: <a name='id/BlockNode:00E8NN90D8008' class='aperas-anchor aperas-id'></a> At project level, which is the project root (see [`aperas skill install` and the project root](#id/BlockNode:00DB63M24R001)), with an executable `./aperas` there, each installed agent definition carries the caller line after its frontmatter (see [The callers of the CLI](aperas-skill.md#id/BlockNode:00D9XVS7J0001)). It is never doubled, and `--force` regenerates it.
- **The limit**: <a name='id/BlockNode:00E8NN90D8009' class='aperas-anchor aperas-id'></a> `--host agents --global` installs the skills (into `~/.agents/skills/`) but no agent definitions, because no home-level agent directory is verified for that host, and the command prints the same plain line. Global `claude` and project-level `agents` install the pair.

## Open points <a name='id/BlockNode:00DB267YB0001' class='aperas-anchor aperas-id'></a>

What is not settled about the project config and its graphs; the rules that are settled are in [Configuration](#id/BlockNode:00CDHSJQE8001) and [Workflow](#id/BlockNode:00CDY7PGG0001).

- **The missing directory**: <a name='id/BlockNode:00DB387DW8001' class='aperas-anchor aperas-id'></a> settled as built. `service start`, `restart` and `serve` refuse when the `apeiron` directory of a mirror that the config names is not a directory (see [the item on refusing without a graph](#id/BlockNode:00D9TDWRY0001)). A client verb never looks at the directory and has no check of its own, and none is added.
  
  - **What the check looks at**: <a name='id/BlockNode:00E8NNFRHG001' class='aperas-anchor aperas-id'></a> The `apeiron` directory of each record, and nothing about `artifacts`.
  - **What a client verb does**: <a name='id/BlockNode:00E8NNFRHG002' class='aperas-anchor aperas-id'></a> With no service it says "No ApeironNgn service running. Start one with: aperas service start".
    
    - **`service status`**: <a name='id/BlockNode:00E8NNFRHG003' class='aperas-anchor aperas-id'></a> It reads `stopped` and exits 3.
    - **`service stop`**: <a name='id/BlockNode:00E8NNFRHG004' class='aperas-anchor aperas-id'></a> It finds nothing and exits 0; nothing is created.
- **Whether the project graphs are listed**: <a name='id/BlockNode:00DB387QK8001' class='aperas-anchor aperas-id'></a> settled (the user, 2026-10-26). The project graphs are implicit by default and explicit as an option. `aperas init` lists none.
  
  - **Implicit**: <a name='id/BlockNode:00E8NNFWG8001' class='aperas-anchor aperas-id'></a> Without a record in `graphs` the threads graph is `<config dir>/.threads` (`Apeiron` and `artifacts` inside) and the views graph is `<config dir>/.views` (`apeiron` is the directory itself, no projection).
  - **Explicit**: <a name='id/BlockNode:00E8NNFWG8002' class='aperas-anchor aperas-id'></a> A record listed in `graphs` overrides the default places.
  - **What shows them**: <a name='id/BlockNode:00E8NNFWG8003' class='aperas-anchor aperas-id'></a> `service status` and the pairs of the handshake list the project graphs in either form (see [The project graphs](#id/BlockNode:00DB3874N8001) and [the examples](#id/BlockNode:00DB37ZVA8001)).
- **How the shell finds the project graphs**: <a name='id/BlockNode:00DB3880P8001' class='aperas-anchor aperas-id'></a> settled (the user, 2026-10-26). The final match is by the graph id, `threads.<projectId>` and `views.<projectId>`. Where that id comes from depends on whether the graphs are implicit or listed (see [The project graphs](#id/BlockNode:00DB3874N8001)).
  
  - **Implicit graphs**: <a name='id/BlockNode:00E8NNG018001' class='aperas-anchor aperas-id'></a> The shell searches the default folders `.threads` and `.views` first, and their ids are implied.
    
    - **No `aperas.graph.json` needed**: <a name='id/BlockNode:00E8NNG018002' class='aperas-anchor aperas-id'></a> One that exists must have a `graphId` equal to the implied id, or the config is refused.
  - **Listed graphs**: <a name='id/BlockNode:00E8NNG018003' class='aperas-anchor aperas-id'></a> The id of each record comes from its own `aperas.graph.json`, written by `aperas init` or by hand, and is matched by id.
- **The migration of the legacy state directory**: <a name='id/BlockNode:00DB3889X0001' class='aperas-anchor aperas-id'></a> settled (the user, 2026-10-26). The `Apeiron/.state/` of the earlier layout holds, beside the mirror lock, the files of the threads graph, `TreeView.jsonld` and the captured port views, which must move to the project graphs (see [The project graphs](#id/BlockNode:00DB3874N8001)). It is a script, `monorepo/scripts/migrate-project-graphs.py` (Python 3, standard library only), like the earlier migration scripts.
  
  - **What the script takes**: <a name='id/BlockNode:00E8NNG388001' class='aperas-anchor aperas-id'></a> The project directory, the one that holds `aperas.config.json`.
  - **Its modes**: <a name='id/BlockNode:00E8NNG388002' class='aperas-anchor aperas-id'></a> With no flag it is a dry run that prints what it would do and changes nothing.
    
    - **`--apply`**: <a name='id/BlockNode:00E8NNG388003' class='aperas-anchor aperas-id'></a> It does the migration.
    - **`--dry`**: <a name='id/BlockNode:00E8NNG388004' class='aperas-anchor aperas-id'></a> The explicit dry run, an error with `--apply`.
    - **`--backup <dir>`**: <a name='id/BlockNode:00E8NNG388005' class='aperas-anchor aperas-id'></a> It keeps a copy of every file it removes or rewrites.
  - **What it does**: <a name='id/BlockNode:00E8NNG388006' class='aperas-anchor aperas-id'></a> It refuses a state it does not recognise, listing every stop and exiting 2 with nothing written. It leaves `service.lock` alone and moves `BlockNode.jsonld`, `TreeView.jsonld` and the projections byte for byte. On a project already migrated it says `MIGRATION: nothing to do`.
  - **The refusal to start**: <a name='id/BlockNode:00E8NNG388007' class='aperas-anchor aperas-id'></a> The service, and every command that starts it (`service start`, `restart` and `serve`, and a service run directly; no client verb starts one), refuses to start while legacy state is present and the new directories are not. It refuses before any lock is claimed, any process spawned or any directory made.
    
    - **Legacy state**: <a name='id/BlockNode:00E8NNG388008' class='aperas-anchor aperas-id'></a> The three kind files or `TreeView.jsonld` in the `.state/` of a content mirror, or projections in `artifacts/.threads/`.
    - **The new directories**: <a name='id/BlockNode:00E8NNG388009' class='aperas-anchor aperas-id'></a> The `apeiron` directory of the threads graph and that of the views graph.
    - **The message**: <a name='id/BlockNode:00E8NNG38800A' class='aperas-anchor aperas-id'></a> It begins `REFUSING TO START`, names the project, the files and the script by its absolute path in a checkout, and gives its dry-run command. In an installed bundle it names the script by its place in the Aperas repository with its URL, since the package does not ship it (see [Whether the migration script ships in the package or becomes an `aperas migrate` verb](#id/BlockNode:00DD3G9YW8001)).
  - **A mixed state**: <a name='id/BlockNode:00E8NNG38800B' class='aperas-anchor aperas-id'></a> Once at least one new directory exists and legacy files remain, the service starts and logs one WARNING that names them, and neither reads nor writes them. They are removed by hand once the migrated state is checked, because the script stops while the old files and a new directory stand together.
  - **Stored paths and folders**: <a name='id/BlockNode:00E8NNG38800C' class='aperas-anchor aperas-id'></a> The migration also rewrites the stored path of the thread documents, which loses the `.threads/` prefix. It makes the `.threads` folder the root folder of the threads graph, taking its id out of the `children` of the root folder of the main graph (see [The address of a thread document](#id/BlockNode:00DB63KR0R001)).
- **The `.threads` folder and where `aperas project` writes**: <a name='id/BlockNode:00DB388JW0001' class='aperas-anchor aperas-id'></a> settled. Both parts follow from the `.threads` prefix being the graph id part of the address. The stored paths and the migration are those of [The migration of the legacy state directory](#id/BlockNode:00DB3889X0001).
  
  - **The ghost folder**: <a name='id/BlockNode:00E8NNG6J8001' class='aperas-anchor aperas-id'></a> The reference of the root folder of the main graph to the `.threads` folder, whose document is in the threads graph (see [A reference across graphs](core.md#id/BlockNode:00D4KD44M8001)), disappears with the `.threads` prefix. No folder `.threads` is left in the main graph to refer to.
  - **Where `aperas project` writes**: <a name='id/BlockNode:00E8NNG6J8002' class='aperas-anchor aperas-id'></a> `aperas project .threads/<doc>` writes `<doc>` under the artifacts directory of the threads graph, `.threads/artifacts/<doc>` (see [The address of a thread document](#id/BlockNode:00DB63KR0R001)).
- **The home of subject graphs**: <a name='id/BlockNode:00DB388W28001' class='aperas-anchor aperas-id'></a> not settled. The home and the ownership of a graph bound to a subject (an agent or a human), such as the concept graph `concepts.will.me`, wait for the design of the views (see [The three views and their partitioning](core.md#id/BlockNode:00D9XV0A98001)); no concept graph has data yet.
- **The id that `aperas init` writes**: <a name='id/BlockNode:00DB38954G001' class='aperas-anchor aperas-id'></a> settled as the code does it. The `projectId` of a new project is required (see [The project's id](#id/BlockNode:00DB3856QR001)). `init` derives it from the name or takes `--project-id <id>`, and it does not ask for the id.
  
  - **The derived id**: <a name='id/BlockNode:00E8NNG9R8001' class='aperas-anchor aperas-id'></a> It comes from `--name`, else from the name of the directory: lowercase, each run of other characters as one hyphen.
  - **An explicit id**: <a name='id/BlockNode:00E8NNG9R8002' class='aperas-anchor aperas-id'></a> `--project-id <id>` overrides the derived one.
  - **An invalid id**: <a name='id/BlockNode:00E8NNG9R8003' class='aperas-anchor aperas-id'></a> When no valid id results, `init` refuses before it writes anything.

- **A default mirror with no projection**: <a name='id/BlockNode:00DB5CVF6R001' class='aperas-anchor aperas-id'></a> a note and not a rule. When the record of the default graph has `artifacts: ""`, the service starts and serves it, and everything else works. Whether the service should refuse a default graph with no projection at its start is still open.
  
  - **What refuses**: <a name='id/BlockNode:00E8NNGCZ8001' class='aperas-anchor aperas-id'></a> `track`, `ingest` and `project` by a path refuse with a message that the graph has no artifacts directory (`"artifacts": ""`), so that there is no projection to read or write.
  - **Another mirror**: <a name='id/BlockNode:00E8NNGCZ8002' class='aperas-anchor aperas-id'></a> A mirror other than the default with `artifacts: ""` is not distinguished. No operation reaches its root, since the operations that take a path work on the default graph and the threads graph (see [Several content mirrors and the operations that take a path](#id/BlockNode:00DB6BBH28001)).
- **A lock of older code**: <a name='id/BlockNode:00DB5CVF6R002' class='aperas-anchor aperas-id'></a> a note and not a rule. A runtime lock written by older code, which carries no `projectId` and no pairs, passes the check that a lock is this command's project's (`assertLockIsMine`). It is kept on purpose: a service of older code must be stoppable from the new code.
  
  - **What still acts on it**: <a name='id/BlockNode:00E8NNGGJG001' class='aperas-anchor aperas-id'></a> `stop`, `restart` and the join of a `start`, because they cannot name a project to compare.
  - **The ping**: <a name='id/BlockNode:00E8NNGGJG002' class='aperas-anchor aperas-id'></a> It refuses such a lock, with the word to restart.

- **Profiles with several mirrors**: <a name='id/BlockNode:00DB4BXDKR001' class='aperas-anchor aperas-id'></a> not settled and not designed. Where the `Profile` nodes live in a project of more than one mirror, and in which `Profile.jsonld`, is open. In the code the profiles live in the default graph only.
  
  - **A file in another mirror**: <a name='id/BlockNode:00E8NNGKPG001' class='aperas-anchor aperas-id'></a> A `Profile.jsonld` in another mirror is not in the mapping, so it is neither read nor warned about. `show` and `profile list` do not find its records, and a flush leaves the file byte for byte as it was.
  - **A warning**: <a name='id/BlockNode:00E8NNGKPG002' class='aperas-anchor aperas-id'></a> A warning when the file holds records is one line, if wanted.
- **The links of a second mirror**: <a name='id/BlockNode:00DBMNR0NG001' class='aperas-anchor aperas-id'></a> not settled and not designed. How the links of a second mirror are resolved and how they are checked is open; it goes with the design of how a path names one of several content mirrors. The stored form of a reference, `aperas://id/<ID>`, names a node of any served mirror by its id and is outside this open point, and the path forms of a draft are inside it (see [The stored form and the conversion](linking.md#id/BlockNode:00E599ZN98001)).
  
  - **How a path link resolves**: <a name='id/BlockNode:00E8NNGPV0001' class='aperas-anchor aperas-id'></a> The link codes of a document (`[[design/x.md]]` and `path#id/…`) are resolved by `resolveDeepPath`, which anchors at the root folder of the default graph.
    
    - **The reading**: <a name='id/BlockNode:00E8NNGPV0002' class='aperas-anchor aperas-id'></a> By the coder's reading of the code (`resolveTokens`, `liveAtPath('.')`), not confirmed by a run, a path link in a document of a second mirror therefore resolves at the default root and would link to the default's artifact of that path.
  - **The collision index**: <a name='id/BlockNode:00E8NNGPV0003' class='aperas-anchor aperas-id'></a> The index of full slug paths is per namespace, so a heading of a second mirror may have the name of one in the default. The corpus sweep `check-links` leaves the second mirror out (see [Several content mirrors and the operations that take a path](#id/BlockNode:00DB6BBH28001)).
  - **The relative path of a projection**: <a name='id/BlockNode:00E8NNGPV0004' class='aperas-anchor aperas-id'></a> What a projection writes to a target of another mirror is settled (the user, 2026-12-06) and is outside this open point: `../<graph id>/…`, the other graph's id as a directory beside this one (see [The projection](linking.md#id/BlockNode:00E599ZN98007)).
- **The folder scan skips every dot name**: <a name='id/BlockNode:00DBR0SGT8001' class='aperas-anchor aperas-id'></a> the statement that the scan ignores every dot-name entry is settled in [The folder scan](core.md#id/BlockNode:00E5B9PJ6R001) of `design/core.md`; what stays open here is the one case of a thread document ingested from disk, below.
  
  - **A thread document from disk**: <a name='id/BlockNode:00E5B81NSG002' class='aperas-anchor aperas-id'></a> `track` and `ingest` of `.threads/x.md` track and ingest the node in the threads graph. Nothing attaches such a node under the threads root folder, so it is reached by its id and not by its path until a holder chain exists. Whether the threads graph gets a folder pass of its own is open and not built (see [The project graphs](#id/BlockNode:00DB3874N8001) and [The address of a thread document](#id/BlockNode:00DB63KR0R001)).
    
    - **The file walk**: <a name='id/BlockNode:00E8NNGT0G001' class='aperas-anchor aperas-id'></a> `listArtifactFiles` (`core/src/artifacts.ts`) enters dot directories and skips only dot files.
    - **The holder chain**: <a name='id/BlockNode:00E8NNGT0R000' class='aperas-anchor aperas-id'></a> `resolve --create-holder .threads/x.md`, which `init` and the recipes of the skills use.
- **Whether the migration script ships in the package or becomes an `aperas migrate` verb**: <a name='id/BlockNode:00DD3G9YW8001' class='aperas-anchor aperas-id'></a> settled (the user, 2026-12-06): there are two tools. The layout migration stays a file-level script, because it must run before the service starts and so cannot be a verb of a service that has not started. The link migration is an `aperas migrate` command shipped in the package, because it needs the engine.
  
  - **Why the link migration needs the engine**: <a name='id/BlockNode:00E8NNGX7R001' class='aperas-anchor aperas-id'></a> A whole-file link is resolved against the graph, and a later draft needs the same conversion (see [The migration of the stored text](linking.md#id/BlockNode:00E59SS2Q0006)).
  - **`aperas migrate`**: <a name='id/BlockNode:00E8NNGX80000' class='aperas-anchor aperas-id'></a> It is built, with `--apply` and `--backup <dir>`, and a dry run without them. It runs in its own process with the service stopped and takes the mirror lock itself.
    
    - **Why the service is stopped**: <a name='id/BlockNode:00E8NNGX80001' class='aperas-anchor aperas-id'></a> A service of the new code refuses to start on a mirror of a lower stored shape and names `aperas migrate`.
    - **The order**: <a name='id/BlockNode:00E8NNGX80002' class='aperas-anchor aperas-id'></a> Stop the service, run `aperas migrate`, start the service.
  - **What the package ships**: <a name='id/BlockNode:00E8NNGX80003' class='aperas-anchor aperas-id'></a> The files of the package are `aperas.js`, `web`, `skills`, `agents`, `README.md`, `LICENSE` and `CHANGELOG.md`. It does not ship `monorepo/scripts`, so a user of the package finds no script on disk.
  - **The layout script by URL**: <a name='id/BlockNode:00E8NNGX80004' class='aperas-anchor aperas-id'></a> The refusal to start names it by its place in the Aperas repository with its URL. The user fetches that one file (Python 3, standard library only) and runs it (see [The migration of the legacy state directory](#id/BlockNode:00DB3889X0001)).
  - **For 0.4.0**: <a name='id/BlockNode:00E8NNGX80005' class='aperas-anchor aperas-id'></a> The layout script stays a file fetched by URL, as the orchestrator holds.
