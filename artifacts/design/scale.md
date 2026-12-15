---
description: How the indexes of a graph are built as caches derived from the mirror, so that a project of many bounded graphs can be searched by text and by meaning at the scale of WeKnora.
---

# Scale — Design <a name='id/BlockNode:00E9DFN84G001' class='aperas-anchor aperas-id'></a>

Every index of a graph is a cache derived from the mirror, kept in units of search, keyed by hashes and written by one worker, so that a project of many bounded graphs scales by adding graphs.

## Context <a name='id/BlockNode:00E9DFN84G002' class='aperas-anchor aperas-id'></a>

The documents of scale's other concerns.

- **Discussion**: <a name='id/BlockNode:00E9DFN84G003' class='aperas-anchor aperas-id'></a> [Why these decisions, and what is still open](../discussion/scale.md).

## Architecture <a name='id/BlockNode:00E9DFN84G004' class='aperas-anchor aperas-id'></a>

The design prepares the indexes for corpora much larger than today's, and the HTTP API serves the same use. This first batch holds what the user has settled; the figures of the embedding measurement join it in a later batch.

### The aim and the sizes <a name='id/BlockNode:00E9DFN84G005' class='aperas-anchor aperas-id'></a>

A Wikipedia-sized corpus is a project of many bounded graphs, and the minimum the design must meet is 10 MB of text.

- **The aim**: <a name='id/BlockNode:00E9DFN84G006' class='aperas-anchor aperas-id'></a> WeKnora needs a knowledge graph of the size of Wikipedia, and 10 MB of text is the minimum tier.
- **A graph stays bounded**: <a name='id/BlockNode:00E9DFN84G007' class='aperas-anchor aperas-id'></a> A single graph does not grow too big, and the project grows by adding graphs. The unit of the indexes, the caches and the flush is the graph, and a search over the project merges the results of each graph.
- **The flush per graph**: <a name='id/BlockNode:00E9DFN84R000' class='aperas-anchor aperas-id'></a> Each graph is flushed at an interval of its own, so a write costs the size of the one graph it touches and not of the project. A flush still writes each class file whole.
- **The limits measured**: <a name='id/BlockNode:00E9DFN84R001' class='aperas-anchor aperas-id'></a> The survey found about 30 MB of text in one service comfortable (start 13 s, a write 0.45 s) and about 60 MB at the edge. About 100 MB broke the default heap, and one graph cannot pass about 205 MB because its `BlockNode.jsonld` would exceed 512 MiB, which Node cannot read or write as a string.
- **The curves**: <a name='id/BlockNode:00E9DFN84R002' class='aperas-anchor aperas-id'></a> Memory follows the total text at about 14 MB of resident size per MB, whatever the number of graphs. Load and `reload` follow the total, and a write and its flush follow only the graph touched.
- **The memory model**: <a name='id/BlockNode:00E9DFN84R003' class='aperas-anchor aperas-id'></a> It is decided when a graph exceeds 100 MB, and the design and the implementation now meet the minimum of 10 MB. A raised heap limit is the interim measure.

### The rule <a name='id/BlockNode:00E9DFN84R004' class='aperas-anchor aperas-id'></a>

The mirror is the source, and every index, the text and the vector indexes included, is a cache derived from it.

- **A cache under a condition**: <a name='id/BlockNode:00E9DFN84R005' class='aperas-anchor aperas-id'></a> The rule holds under the condition on a cache, so that a cache can be deleted and rebuilt with no loss.
- **Outside the mirror**: <a name='id/BlockNode:00E9DFN84R006' class='aperas-anchor aperas-id'></a> No index is stored in the mirror, and its snapshots live in the cache directory of the project (see The store and the ports).

## The units of an index <a name='id/BlockNode:00E9DFN84R007' class='aperas-anchor aperas-id'></a>

The unit of the text and the vector indexes is the block, with short leaves compounded and long blocks cut.

- **The block**: <a name='id/BlockNode:00E9DFN84R008' class='aperas-anchor aperas-id'></a> A block of up to 800 characters is a unit, and a hit names the block. A leaf is a block with no children, and a block of 150 characters or more stands alone.
- **The compound**: <a name='id/BlockNode:00E9DFN84R009' class='aperas-anchor aperas-id'></a> Leaves under 150 characters are packed in order under one parent into a compound of at most 800 characters, counting the leaves only. A hit carries the ids of its members, so that a citation names a block.
- **The context**: <a name='id/BlockNode:00E9DFN84R00A' class='aperas-anchor aperas-id'></a> Ahead of the leaves of a compound the input holds the abstract of the parent, cut to its first sentence or about 300 characters, and the deep path. An input is so at most about 1,100 characters, about 300 tokens, under the input limit of the provider.
- **A short tail**: <a name='id/BlockNode:00E9DFN84R00B' class='aperas-anchor aperas-id'></a> When the packing of a parent leaves a last compound under 150 characters, it stays a compound of its own with the context of the parent in front, and does not join the previous one.
- **The chunk of a long block**: <a name='id/BlockNode:00E9DFN84R00C' class='aperas-anchor aperas-id'></a> A block longer than 800 characters is cut at sentence boundaries into chunks of up to 800 characters, with no overlap, because an overlap puts a sentence in two chunks. A sentence over 800 characters is cut at a clause, then by length.
- **The cut is a function of the text**: <a name='id/BlockNode:00E9DFN84R00D' class='aperas-anchor aperas-id'></a> The hash of the block decides all its chunks, and a hit names the block and its chunk.
- **The rule of three sentences is not a guarantee**: <a name='id/BlockNode:00E9DFN84R00E' class='aperas-anchor aperas-id'></a> A paragraph is kept short by the rule and not always, so any block can be longer than the input of the model.
- **The units of the real mirror**: <a name='id/BlockNode:00E9EFY228001' class='aperas-anchor aperas-id'></a> The mirror of this project (15,096 live blocks of 50 artifacts) cuts into 14,277 units: 11,779 single blocks, 822 compounds and 1,676 chunks. They hold 4,090,757 characters, with a mean of 286.5, a median of 240, a 90th percentile of 571 and a largest of 800. For 10 MB of unit text there are 34,901 vectors, which take 143 MB at 32 bits and 71.5 MB at 16 bits.

## The hash and the stamp <a name='id/BlockNode:00E9DFN84R00F' class='aperas-anchor aperas-id'></a>

Each index declares what it hashes, so that a change it does not depend on never invalidates it.

- **Per index**: <a name='id/BlockNode:00E9DFN84R00G' class='aperas-anchor aperas-id'></a> The link status hashes the text of a block, the text index the text and the title, and the vectors the text, the title and the deep path. The position is left out, because the rule of no duplicate deep link makes it redundant.
- **The title and the deep path**: <a name='id/BlockNode:00E9DFN84R00H' class='aperas-anchor aperas-id'></a> A heading has a title of its own, so the title is a part of the hash, and the deep path stays too.
- **The deep path is chained**: <a name='id/BlockNode:00E9DFN84R00J' class='aperas-anchor aperas-id'></a> The hash of a child comes from the hash of its parent and its own title, so it is one hash per block and not a walk up the ancestors.
- **The text**: <a name='id/BlockNode:00E9DFN84R00K' class='aperas-anchor aperas-id'></a> It is the abstract of a node for an index whose unit is a block, and the full text of the subtree for an index whose unit is a subtree.
- **The Merkle hash of a subtree**: <a name='id/BlockNode:00E9DFN84R00M' class='aperas-anchor aperas-id'></a> A node's subtree hash combines its own hash (the text, the title and the deep path) with the subtree hashes of its children in order. A write so changes only the hashes on the path up to the root.
- **The hash of a compound**: <a name='id/BlockNode:00E9DFN84R00N' class='aperas-anchor aperas-id'></a> It combines the hashes of its members in order, so a change in one member embeds the compound again. Packing inside one parent bounds the regrouping to the siblings under it.
- **The stamp of a cache**: <a name='id/BlockNode:00E9DFN84R00P' class='aperas-anchor aperas-id'></a> Each index keeps a stamp of the hash of the mirror, the version of the index and its parameters. For the vectors the parameters are the provider, the model, the dimensions, the prefix scheme and the cut thresholds.

## Where work runs <a name='id/BlockNode:00E9DFN84R00Q' class='aperas-anchor aperas-id'></a>

The write path stays in the service, and the heavy index work runs in one worker thread behind a queue.

- **In the service**: <a name='id/BlockNode:00E9DFN84R00R' class='aperas-anchor aperas-id'></a> The hash, the structure and the link status, on the write path.
- **In the worker**: <a name='id/BlockNode:00E9DFN84R00S' class='aperas-anchor aperas-id'></a> Embedding, the update of the text index, the insert into the vector index and the queries to the large indexes, behind a queue of changed blocks. The worker is the only writer of the cache store.
- **No process per index**: <a name='id/BlockNode:00E9DFN84R00T' class='aperas-anchor aperas-id'></a> For now the indexes share the worker.
- **Allowed to lag**: <a name='id/BlockNode:00E9DFN84R00V' class='aperas-anchor aperas-id'></a> The worker may lag a write, and a query says how far.

## The store and the ports <a name='id/BlockNode:00E9DFN84R00W' class='aperas-anchor aperas-id'></a>

Each index keeps one snapshot file per graph in the cache directory of the project, behind one port.

- **The store**: <a name='id/BlockNode:00E9DFN84R00X' class='aperas-anchor aperas-id'></a> Each graph has a directory in the cache of the project (`~/.cache/aperas/<projectId>/<graphId>/`), which can be deleted without loss. A snapshot is written whole to a temporary file and renamed. A start loads a snapshot whose stamp matches and rebuilds or reconciles one that does not.
- **Where the caches live**: <a name='id/BlockNode:00E9ZFKM4R001' class='aperas-anchor aperas-id'></a> The caches of a project live in the XDG cache directory (`$XDG_CACHE_HOME/aperas/<projectId>`, under `~/.cache` by default). They survive a reboot and are shared by the checkouts of a project. Each cache carries its stamp and is safe to delete, since a missing or mismatched one is rebuilt.
- **The vectors in a snapshot**: <a name='id/BlockNode:00E9DRZPWG001' class='aperas-anchor aperas-id'></a> A snapshot stores each vector as a 16-bit float, about 2 KB for 1,024 dimensions and about 60 MB for 30,000 vectors, and a load converts it to 32 bits. The comparison is made in 32 bits.
- **No disk store at this tier**: <a name='id/BlockNode:00E9DFN84R00Y' class='aperas-anchor aperas-id'></a> No LMDB and no approximate index at the minimum of 10 MB; a larger tier is decided with the memory model past 100 MB.
- **The port**: <a name='id/BlockNode:00E9DFN84R00Z' class='aperas-anchor aperas-id'></a> One interface for every index, with units and no knowledge of the graph. A unit has a key, a text and a hash, and the index declares what the hash covers.
- **The verbs**: <a name='id/BlockNode:00E9DFN84R010' class='aperas-anchor aperas-id'></a> `entries()` gives the keys and hashes the cache holds, `apply(upserts, removes)` changes it, `query(q, k)` searches it, `snapshot()` and `load()` persist it, and `stamp()` names it.
- **The driver**: <a name='id/BlockNode:00E9DFN84R011' class='aperas-anchor aperas-id'></a> One driver in the service builds the units of a graph (the compounds and the chunks), diffs their hashes against `entries()` and sends only the difference.
- **The one observer**: <a name='id/BlockNode:00E9DFN84R012' class='aperas-anchor aperas-id'></a> The driver hears of a write through [`observeChanges`](core.md#id/BlockNode:00E87MWY1R001), the one change observer of the shell, and recomputes the units of the blocks reported, of their compound and of their parent. A start diffs every hash against the snapshots, so a missed event costs staleness until the next pass and never a wrong answer.
- **The indexes**: <a name='id/BlockNode:00E9DFN84R013' class='aperas-anchor aperas-id'></a> The link status is kept in the service, and the text index and the vector index run in the worker.
- **Each graph has its own indexes**: <a name='id/BlockNode:00E9DFN84R014' class='aperas-anchor aperas-id'></a> A search of the project merges the results of each.

## The embedder <a name='id/BlockNode:00E9DFN84R015' class='aperas-anchor aperas-id'></a>

The embedder is a port: the vector index sends units and a role and receives vectors, and a provider fills the port.

- **The port**: <a name='id/BlockNode:00E9DFN84R016' class='aperas-anchor aperas-id'></a> Units and a role, passage or query, go in, and vectors come out. The port assumes nothing about a network, a latency or a concurrency.
- **What a provider declares**: <a name='id/BlockNode:00E9DFN84R017' class='aperas-anchor aperas-id'></a> Its model id, its dimensions, its input limit, and the prefixes and the normalization its model needs. The provider applies them, so a caller sends units and a role and nothing else.
- **The role of a unit**: <a name='id/BlockNode:00E9DFN84R018' class='aperas-anchor aperas-id'></a> A unit is embedded as a passage when it is indexed and as a query when it is searched, and the provider turns the role into what its model needs.
- **The provider in the stamp**: <a name='id/BlockNode:00E9DFN84R019' class='aperas-anchor aperas-id'></a> The provider, the model, the dimensions and the prefix scheme enter the stamp of the vector index, so a change of any one of them rebuilds the vectors.
- **The speed**: <a name='id/BlockNode:00E9DFN84R01A' class='aperas-anchor aperas-id'></a> The embedder is the slow part: at its best setting it embeds 33.7 units a second, so a first pass over 10 MB of text takes about 17 minutes, and about 27 with the context in front. A first pass is therefore a background task, which the worker queue and the resumable snapshot serve, because it can be stopped and resumed.

### The CPU provider <a name='id/BlockNode:00E9ZFKHJ0001' class='aperas-anchor aperas-id'></a>

The provider for small graphs runs the model on the CPU, and the user settled its choice on 2026-12-13. It is not built.

- **The model**: <a name='id/BlockNode:00E9ZFKHJ0002' class='aperas-anchor aperas-id'></a> e5-small in its 8-bit form, a file of 113 MB. On the 37 queries over 14,277 units it reaches a recall at 1, 5 and 10 of .568, .757 and .811, against .486, .838 and .892 for the large model on the GPU; the 8-bit form loses nothing against the 32-bit one.
- **One worker, one thread**: <a name='id/BlockNode:00E9ZFKHJ0003' class='aperas-anchor aperas-id'></a> The provider embeds with one worker, one thread and a batch of 1, at about 60 units a second (58.9 measured) and about 0.6 GB resident (554 MB). A larger batch is slower, because padding costs more than the batch saves, and four threads are 4.5% faster for about 3.5 times the CPU.
  
  - **Why one thread**: <a name='id/BlockNode:00E9ZFKHJ0004' class='aperas-anchor aperas-id'></a> Two workers of one thread reach 89 units a second, but the machine has two physical cores, and the user leaves the second one to other work and processes.
- **No prefixes**: <a name='id/BlockNode:00E9ZFKHJ0005' class='aperas-anchor aperas-id'></a> The provider declares no `query:` or `passage:` prefix. The prefixes lowered the recall at 1 of every e5 model tested (e5-small from .568 to .514), and the user accepts going without them for e5-small for now.
- **The first pass**: <a name='id/BlockNode:00E9ZFKHJ0006' class='aperas-anchor aperas-id'></a> The 14,277 units of the real mirror take about 4 minutes, against about 7 minutes on the endpoint at 33.7 units a second. A graph of a few hundred units takes seconds.
- **The provider for small graphs**: <a name='id/BlockNode:00E9E2AVFR001' class='aperas-anchor aperas-id'></a> Settled by the user on 2026-12-13 and not built. It is the CPU provider above, e5-small in its 8-bit form as one worker with one thread.
- **What selects the provider**: <a name='id/BlockNode:00EA031KY8001' class='aperas-anchor aperas-id'></a> Settled by the user on 2026-12-13 and not built. It is an option of the project, like [the `search` setting](#id/BlockNode:00E9ZFMZD8002), and it is set in the `aperas.config.json` of the project, by an environment variable over it, or through the [settings route](packaging.md#id/BlockNode:00EAKEF0G0001) of the HTTP API over both. The [`embedding` setting](#id/BlockNode:00E9E27Z20004) names the provider and the endpoint, and nothing else chooses between them, neither the size of the graph nor a rule of the service.

### The current configuration <a name='id/BlockNode:00E9E26REG001' class='aperas-anchor aperas-id'></a>

This is the state of the configuration today and not a decision of the design.

- **The server**: <a name='id/BlockNode:00E9E27Z20001' class='aperas-anchor aperas-id'></a> The embedding model runs behind `https://em.quickom.net/v1`, an API of the OpenAI form, the provider is `openai`, and the endpoint needs no key.
- **The model and the dimensions**: <a name='id/BlockNode:00E9E27Z20002' class='aperas-anchor aperas-id'></a> The model is `multilingual-e5-large`, and a vector has 1,024 dimensions, already normalized to length 1 by the server.
- **The input limit**: <a name='id/BlockNode:00E9E2ASNR001' class='aperas-anchor aperas-id'></a> The model takes at most 512 tokens an input, and the server cuts a longer input silently and never refuses it, as tested up to 60,000 characters.
- **The throughput**: <a name='id/BlockNode:00E9EFY9G0001' class='aperas-anchor aperas-id'></a> The best of 12 cells of batch size and concurrency, run on 2,000 units without an error, is a batch of 64 at concurrency 4, at 33.7 units a second. A full pass over the mirror took 419.9 s without the context and 657.4 s with it, and one unit at a time would take about 4 hours.
- **The prefixes and the normalization**: <a name='id/BlockNode:00E9E27Z20003' class='aperas-anchor aperas-id'></a> The model needs the `query: ` and `passage: ` prefixes, and the server gives none. Its normalization is a no-op for this server, which already returns vectors of length 1.
- **The test of the prefixes and the context**: <a name='id/BlockNode:00E9EFYAQ0001' class='aperas-anchor aperas-id'></a> A test of 37 queries over all 14,277 units could not tell the arms apart. The recall at 1, 5 and 10 is 0.486, 0.838 and 0.892 without a prefix, 0.432, 0.838 and 0.892 with the prefixes, and 0.459, 0.811 and 0.865 with the context and the prefixes. One query is worth 0.027 of recall, so these differences are noise, and the decisions the test supports stand.
- **The `embedding` setting**: <a name='id/BlockNode:00E9E27Z20004' class='aperas-anchor aperas-id'></a> `aperas.config.json` holds an `embedding` setting that carries the provider, the endpoint, the model and the dimensions, and it enters the stamp of the vector index. The prefixes and the normalization are not keys of the setting, because they come from the model's profile in the provider.

## The text index and its tokenizer <a name='id/BlockNode:00E9DFN84R01B' class='aperas-anchor aperas-id'></a>

The text index keeps an inverted index of the units, in the worker, with BM25-style scoring.

- **The tokenizer**: <a name='id/BlockNode:00E9DFN84R01C' class='aperas-anchor aperas-id'></a> A plain Unicode word tokenizer with accent folding. Folding merges Vietnamese words that differ only by their tone marks, and the vector search carries the meaning.
- **What it hashes**: <a name='id/BlockNode:00E9DFN84R01D' class='aperas-anchor aperas-id'></a> The text and the title of a unit.

## The hybrid search <a name='id/BlockNode:00E9DFN84R01E' class='aperas-anchor aperas-id'></a>

The hybrid search is a function over the `query` results of the text index and the vector index, merged by rank fusion.

- **The fusion**: <a name='id/BlockNode:00E9DFN84R01F' class='aperas-anchor aperas-id'></a> Weighted reciprocal rank fusion starts at k=60 with weights 0.7 for the vectors and 0.3 for the keywords.
- **The pool**: <a name='id/BlockNode:00E9DRZS4R001' class='aperas-anchor aperas-id'></a> Each of the two searches hands the fusion a pool of candidates of the larger of 50 and five times the number of results requested, at most 500. Both figures are starting values, tuned on the quality of the results.
- **The result**: <a name='id/BlockNode:00E9DFN84R01G' class='aperas-anchor aperas-id'></a> A result is the block id, the chunk, the deep path, a snippet and the score.
- **The verb**: <a name='id/BlockNode:00E9DFN84R01H' class='aperas-anchor aperas-id'></a> A CLI verb gives the result, and the HTTP API later gives the same shape.
- **A project search**: <a name='id/BlockNode:00E9DFN84R01J' class='aperas-anchor aperas-id'></a> It merges the results of the graphs of the project.

## The search option <a name='id/BlockNode:00E9ZFMZD8001' class='aperas-anchor aperas-id'></a>

A project chooses how much search the service builds, and the `search` operation exists in every mode. The user settled these points on 2026-12-13, and the setting, the operation and the proof that `off` loads nothing are built (2026-12-14), while the index itself is not.

- **The setting**: <a name='id/BlockNode:00E9ZFMZD8002' class='aperas-anchor aperas-id'></a> Built (2026-12-14). `search` takes `off`, `text`, `vector` or `hybrid`, the default is `off`, and a project sets it for itself. Each value is to load only what it names: `text` the text index, `vector` the embedder and the vectors, `hybrid` both. Until an index exists the three values load only a placeholder module that sets a flag.
- **Where the setting lives**: <a name='id/BlockNode:00E9ZR273R001' class='aperas-anchor aperas-id'></a> Built (2026-12-14). In the `aperas.config.json` of the project, with the environment variable `APERAS_SEARCH` over it and the default `off` under it. An invalid value of the variable is passed over, like the neighbouring settings, and an invalid value in the config refuses the command and names the file and the four allowed values. The API sets the value over both once the settings route is built.
- **Off loads nothing**: <a name='id/BlockNode:00E9ZFMZE8000' class='aperas-anchor aperas-id'></a> With `off` the service loads no embedder, no vectors and no text index, and its memory is that of the service without search plus the link status. Built (2026-12-14) as a structural test of the `caches` suite: only `service.ts` names the search module, by one dynamic `import()` behind `search !== 'off'`, the stored schema has no search kind or field, and a service started with `off` reports that no module was loaded. The comparison of heap and resident memory with a baseline waits for the first step that adds an index, since until then `off` is the old code.
- **The operation when off**: <a name='id/BlockNode:00E9ZFMZE8001' class='aperas-anchor aperas-id'></a> Built (2026-12-14). `search` is always among the operations, so the handshake's list does not change with the option. It answers `{search, indexBuilt, moduleLoaded, hits, notBuilt}` with `hits` empty and `notBuilt` a sentence that says why, and `aperas service status` asks the running service for the value it holds.

## Link integrity <a name='id/BlockNode:00E9DFN84R01K' class='aperas-anchor aperas-id'></a>

Link integrity is guaranteed within the project, and the standing link status lifts the limit of the sweep.

- **The guarantee**: <a name='id/BlockNode:00E9DFN84R01M' class='aperas-anchor aperas-id'></a> A graph outside the project that cites a graph of the project can still hold broken links.
- **The earlier sweep scope**: <a name='id/BlockNode:00E9DFN84R01N' class='aperas-anchor aperas-id'></a> Until 2026-12-14 the sweeps covered only the default and the threads graphs, as a trade-off for the slow sweep and because the links of the whole world cannot be checked. The link status replaced that scope: `check-links`, the `linkWarning` of the start and the repair now cover every graph of the project, which is the content mirrors, the threads graph and the views graph.
- **The status lifts the limit**: <a name='id/BlockNode:00E9DFN84R01P' class='aperas-anchor aperas-id'></a> Built (2026-12-14). The sweep covers every graph of the project, because a graph that has not changed costs nothing. This replaced the coverage of the default and the threads graphs only.
- **The link status**: <a name='id/BlockNode:00E9ZQYYV0001' class='aperas-anchor aperas-id'></a> Built (2026-12-14). It is a cache of the broken links of each block, keyed by the content hash of the block and derived from the mirror under the rule above.
  
  - **What it holds**: <a name='id/BlockNode:00EAHBHY5R001' class='aperas-anchor aperas-id'></a> Only the broken links of a block, since the resolved ones are the block's own `Link` records. A broken count bubbles up to the root at every write, so a check skips every subtree whose count is zero.
  - **Where it lives**: <a name='id/BlockNode:00EAHBHY5R002' class='aperas-anchor aperas-id'></a> In the XDG cache directory of the project, as the file `link-status.json` (1.55 MB on the real mirror), derived from the mirror and safe to delete. The file is written by the durable helper, saved when the service stops and after any gate that was not coarse, and a missing, unreadable or wrongly stamped file is ignored with its reason logged. The start then makes the status by one full sweep.
  - **Its stamp**: <a name='id/BlockNode:00EAHBHY5R003' class='aperas-anchor aperas-id'></a> One per graph, so the threads graph, which changes in every session, does not force a sweep of a content graph. The stamp is a hash of the code version of the check and of the name and hash of each mirror file of the graph, so a changed check or a changed file gives a stamp that no stored status holds. The code version is a constant that a test pins to the hash of the source files the check reads, so an edit of the check cannot go without a new version.
  - **Its scope**: <a name='id/BlockNode:00EAHBHY5R004' class='aperas-anchor aperas-id'></a> Built (2026-12-14). Every graph of the project, since a graph that has not changed costs nothing.
  - **The write keeps it current**: <a name='id/BlockNode:00EAHBHY5R005' class='aperas-anchor aperas-id'></a> Built (2026-12-14). The write-side check is its incremental update, so a break that a write reports is also recorded. Every path that changes a block reaches the dispatcher through one handler, and one settle at its end brings the status up to date, while the engine's watchers cover the writes that the check does not (`ingest`, `track`, a placeholder made by `resolve`, `project`, `repair` and the sweeps of tombstones).
  - **A reference that is not an id is volatile**: <a name='id/BlockNode:00EAJ4N5M0001' class='aperas-anchor aperas-id'></a> Built (2026-12-14). A block that cites `#anchor` or a path with no `Link` and no id can become a break, or stop being one, when a later write makes the target exist, and nothing in that write points at the citer. The status holds such a block as volatile and makes its findings again at the next read after any write, and in the fine gate whenever anything came or went, so that it always equals a full sweep. It is 8 blocks on the real mirror, and checking them at each write cost 2.4 ms of a 1.4 ms write, which is why the check is lazy.
  - **The sweep catches external changes**: <a name='id/BlockNode:00EAHBHY5R006' class='aperas-anchor aperas-id'></a> Built (2026-12-14). Start and reload are the same sweep, and it has two gates.
    
    - **The coarse gate**: <a name='id/BlockNode:00EAHBHY5R007' class='aperas-anchor aperas-id'></a> Built (2026-12-14). It compares the stamps of the mirror files of a graph; when they are unchanged, nothing is done and the status stored at the root is read back. On a copy of the real mirror (31,699 nodes) it takes 67 to 68 ms, where the sweep took 2.7 to 3.1 s.
    - **The fine gate**: <a name='id/BlockNode:00EAHBHY5R008' class='aperas-anchor aperas-id'></a> Built (2026-12-14). It finds the blocks whose content hash changed and runs the write-side check on each of them, and on no other. With one block of the threads graph changed outside, it checked 9 nodes (the changed block and the 8 volatile ones) in 286 ms.
  
  - **What the status cannot see**: <a name='id/BlockNode:00EAJ4N6Y0001' class='aperas-anchor aperas-id'></a> Built (2026-12-14). The fine gate does not see an outside change that renames a heading or a document in the blocks that cite it by path or title without being volatile or changed. `aperas check-links --full` is the way out: it ignores the stored status, sweeps every graph and saves the status it makes, and deleting `link-status.json` does the same at the next start.
  - **The measured cost**: <a name='id/BlockNode:00EAJ4N6Y0002' class='aperas-anchor aperas-id'></a> Measured (2026-12-14) on a scratch copy of the real mirror (31,699 nodes) by the coder. A start with identical files sweeps in 67 to 68 ms, where it took 2.7 to 3.1 s, and a first start with no file takes a full sweep of 3.3 s once. A write costs the same within 0.2 ms.
- **The report of the whole sweep**: <a name='id/BlockNode:00E9ZQZ04R001' class='aperas-anchor aperas-id'></a> Dropped (2026-12-14). The write-side check kept no record of a break, so a report of a whole sweep would record nothing; the link status keeps that record.

## The load at start <a name='id/BlockNode:00E9ZYT948001' class='aperas-anchor aperas-id'></a>

- **Status**: <a name='id/BlockNode:00E9ZYT948002' class='aperas-anchor aperas-id'></a> This section holds what is known and what is open. The link status is built and measured (2026-12-14), and nothing else in it is decided.
- **The measured start**: <a name='id/BlockNode:00E9ZYT948003' class='aperas-anchor aperas-id'></a> A copy of the real mirror (30,590 blocks) starts in steps, measured on the service side. Node boot takes 0.23 s, the load 0.9 s, the link sweep 2.78 s, the warm-up 0.15 s and the tombstone cleanup 0.11 to 0.15 s. The client's 0.28 s lies outside the target.
- **The measured start with the link status**: <a name='id/BlockNode:00EAJ4QE1R001' class='aperas-anchor aperas-id'></a> Measured (2026-12-14) by the coder on a scratch copy of the real mirror (31,699 nodes), against the same code before the status. The start of the service went from 4.66 s to 1.9 to 2.0 s, with the sweep of a start on identical files at 67 to 68 ms, where it took 2.7 to 3.1 s. A first start with no file takes 3.3 s once, and a start after one changed block of the threads graph takes the fine gate, 286 ms.
- **The target**: <a name='id/BlockNode:00E9ZYT94R000' class='aperas-anchor aperas-id'></a> A service is ready in under one second as a client of HTTP or a fast CLI sees it.
- **What is left**: <a name='id/BlockNode:00E9ZYT94R001' class='aperas-anchor aperas-id'></a> The [link status](#id/BlockNode:00E9ZQYYV0001) removes the link sweep from the start (built, 2026-12-14), since a graph that has not changed is read back at its coarse gate and a changed one is checked block by block. A start on a copy of the real mirror is now 1.9 to 2.0 s, of which the load is 0.9 s. The warm-up and the cleanup still run before the service is ready, and moving them after it is not done.
- **Open: a lazy threads graph**: <a name='id/BlockNode:00E9ZYT94R002' class='aperas-anchor aperas-id'></a> The threads graph is loaded on its first use and not at start. Whether it can be, and what a first use then costs, is not settled.
- **Open: a snapshot of the loaded engine**: <a name='id/BlockNode:00E9ZYT94R003' class='aperas-anchor aperas-id'></a> The start reads a snapshot of the engine's loaded state in place of building it from the mirror files. What the snapshot holds, how it is kept valid against the mirror and where it lives are not settled.
- **The estimate**: <a name='id/BlockNode:00E9ZYT94R004' class='aperas-anchor aperas-id'></a> The coder's untried estimate with both is 0.7 to 1.0 s. It has not been measured.

## Failure and lag <a name='id/BlockNode:00E9DFN84R01Q' class='aperas-anchor aperas-id'></a>

A failure of the embedder never stops the text index, and a lag is visible.

- **A down provider**: <a name='id/BlockNode:00E9DFN84R01R' class='aperas-anchor aperas-id'></a> The text index keeps answering while the vectors queue and retry.
- **The lag is shown**: <a name='id/BlockNode:00E9DFN84R01S' class='aperas-anchor aperas-id'></a> `aperas service status` shows the lag of the worker, and a command rebuilds an index.
- **A missed event**: <a name='id/BlockNode:00E9DFN84R01T' class='aperas-anchor aperas-id'></a> It costs staleness until the next pass over the hashes and never a wrong answer (see The store and the ports).

## The order of building and the tests <a name='id/BlockNode:00E9DFN84R01V' class='aperas-anchor aperas-id'></a>

The indexes are built in the order of what each depends on, and tested against a rebuild.

- **The order**: <a name='id/BlockNode:00E9DFN84R01W' class='aperas-anchor aperas-id'></a> The link status, then the driver and the port, then the text index, then the embedder and the vectors, then the hybrid verb.
- **The order before the first integration**: <a name='id/BlockNode:00E9DFN84R022' class='aperas-anchor aperas-id'></a> The user settled on 2026-12-13 that the work before the first WeKnora integration is built in six steps: 1 the search option, 2 the link status, 3 the atomic mirror write, 4 the HTTP API, 5 the Rust thin client, 6 the log. The first four are built (2026-12-14 and 2026-12-15), and the Rust client and the log remain; the API is in [The HTTP API](packaging.md#id/BlockNode:00E9EEM3DG001), the client in [A thin client in Rust](packaging.md#id/BlockNode:00E9EEM3DG00E) and the log in [Durability](packaging.md#id/BlockNode:00E9ZFDXD0001), all of `design/packaging.md`.
- **The tests**: <a name='id/BlockNode:00E9DFN84R01X' class='aperas-anchor aperas-id'></a> Each test compares a rebuilt index with an incrementally updated one, and the scale bench measures the build time of the indexes.

## Open <a name='id/BlockNode:00E9DFN84R01Y' class='aperas-anchor aperas-id'></a>

What is not yet decided, in one place.

- **The memory model past 100 MB**: <a name='id/BlockNode:00E9DFN84R01Z' class='aperas-anchor aperas-id'></a> Structure in memory with the payload aside, the hot set, a disk store, and the approximate index for the vectors, all decided when a graph exceeds 100 MB.
- **The thresholds**: <a name='id/BlockNode:00E9DFN84R020' class='aperas-anchor aperas-id'></a> The 800 characters, the minimum of 150, the context of about 300 characters, the fusion constants and the tokenizer are starting values, tuned on the quality of the results.
- **The shape of the HTTP API**: <a name='id/BlockNode:00E9DFN84R023' class='aperas-anchor aperas-id'></a> Settled, so no longer open: the routes and their shapes are in [the interface of v1](packaging.md#id/BlockNode:00EA1Z9CER001) of the packaging design. What is left is the build of the search and batch routes, the webapp's move, the OpenAPI file and the graphs created through the API (step 4b), which the plan tracks.
- **Pinning the CPU embedder to a core**: <a name='id/BlockNode:00E9ZFPSXG003' class='aperas-anchor aperas-id'></a> Whether the provider pins its thread to one core, since the operating system may place other work on the other thread of the same core. The pinning is not measured.
