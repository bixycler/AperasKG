---
description: The design of the ApeironNgn engine, the generic in-memory graph the service holds as a reflection of the mirror, and of the shell that calls it: the engine's meta-model, index, ordering, identity rules and interface, and the shell's Aperas schema, mirror format and persistence.
---

# Core — Design <a name='id/BlockNode:00D24N87SR001' class='aperas-anchor aperas-id'></a>

The design of the ApeironNgn engine, the generic in-memory graph the service holds as a reflection of the mirror, and of the shell that calls it.

## Context <a name='id/BlockNode:00D24N87SR002' class='aperas-anchor aperas-id'></a>

The discussion, issues and history that this design rests on.

- **Discussion**: <a name='id/BlockNode:00D253P17R001' class='aperas-anchor aperas-id'></a> [Core — Discussion](../discussion/core.md#id/BlockNode:00CF1WZE10001), the freeflow record of the core engine, with its scope and the sequencing of its issues, design and history.

- **Issues**: <a name='id/BlockNode:00D24N87SR003' class='aperas-anchor aperas-id'></a> The gap this document fills, and the issues that its rules answer.
  
  - **The gap**: <a name='id/BlockNode:00E8N6FNEG002' class='aperas-anchor aperas-id'></a> [No design for the store, hydration or the service lifecycle](../issues/core.md#id/BlockNode:00D0W07DRR000) is the gap this document fills for the store and its mirror, and the service lifecycle stays outside it.
  - **The rules that answer an issue**: <a name='id/BlockNode:00E8N6FNEG003' class='aperas-anchor aperas-id'></a> Five issues, each with the section that answers it.
    
    - **First-match path lookup**: <a name='id/BlockNode:00E8N6FNEG004' class='aperas-anchor aperas-id'></a> [`findByExactPath` takes the first node found at a path](../issues/core.md#id/BlockNode:00D22ZMTKG001), answered in Lookups by a literal value.
    - **Newest-first links**: <a name='id/BlockNode:00E8N6FNEG005' class='aperas-anchor aperas-id'></a> [the tree view lists a block's links newest first](../issues/core.md#id/BlockNode:00D22ZK7C8001), answered in Ordering.
    - **Any key as a predicate**: <a name='id/BlockNode:00E8N6FNEG006' class='aperas-anchor aperas-id'></a> [`encodeDoc` and `mintEmbedded` write any key as a predicate](../issues/core.md#id/BlockNode:00D22ZWZMR001), answered in The data model and Open points.
    - **Full-store scans**: <a name='id/BlockNode:00E8N6FNEG007' class='aperas-anchor aperas-id'></a> [full-store scans](../issues/core.md#id/BlockNode:00D0W02KPG001), answered in The data model and The index.
    - **Two documents under one id**: <a name='id/BlockNode:00E8N6FNEG008' class='aperas-anchor aperas-id'></a> [two documents under one `@id`](../issues/core.md#id/BlockNode:00CHXSZ56R001), answered in The load and the flush.
- **History**: <a name='id/BlockNode:00D24N87SR004' class='aperas-anchor aperas-id'></a> [Core — History](../history/core.md#id/BlockNode:00D21FP4Z0001), which records the substrates the engine has had (TerminusDB, then Oxigraph), the reasons for each move, the rollout of ApeironNgn and the performance work on the Oxigraph store.

## Status <a name='id/BlockNode:00D24N87SR005' class='aperas-anchor aperas-id'></a>

A draft of rules the engine must satisfy, with each difference of the code from a rule filed as an issue.

A draft, written with the user from 2026-10-12 to 2026-10-16 and fact-checked against the code and against the mirror on 2026-10-12. The statements are rules the engine must satisfy, not a description of today's code.

- **Differences from the code**: <a name='id/BlockNode:00E8N632X0003' class='aperas-anchor aperas-id'></a> Where the code differs from a rule the difference is filed as an issue, and these are the ones filed.
  
  - [tombstoning leaves content on the node](../issues/core.md#id/BlockNode:00D252W7VG001)
  - [sibling indexes are not kept dense](../issues/core.md#id/BlockNode:00D252Y7WR001)
  
  - [a child can end with two `parent` pairs](../issues/core.md#id/BlockNode:00D2532JJR001)
  - [the kind of an id and an id-like string](../issues/core.md#id/BlockNode:00D2534RSG001)
  - [the store is read outside the helpers](../issues/core.md#id/BlockNode:00D2536E1R001)
  - [the loader writes `parent` from its own pair](../issues/core.md#id/BlockNode:00D2538VKR001)
  - [the scans behind every list of the ids of a kind](../issues/core.md#id/BlockNode:00D0W02KPG001)
  - [artifacts ingested without a `type`](../issues/core.md#id/BlockNode:00D253D680001)
  - [the first-match lookup of a path](../issues/core.md#id/BlockNode:00D22ZMTKG001)
  - [the order of a block's links](../issues/core.md#id/BlockNode:00D22ZK7C8001)
  - [`danglingRefs` computed and not read by the service](../issues/core.md#id/BlockNode:00D258W098001)
  - [the thread-scope test inside the engine's directory](../issues/core.md#id/BlockNode:00D2590B2R001)
  - [the code differs from the boundary](../issues/core.md#id/BlockNode:00D4NBNCF8001)
  - [the first-match `ownerOfLink`](../issues/core.md#id/BlockNode:00D2593220001)
  - [a repeated `@id` that is logged and merged](../issues/core.md#id/BlockNode:00D2595QAG001)

What is not decided is listed under [Open points](#id/BlockNode:00D24N87T000J), and the Open points are the work that remains.

The engine of this design has been the working service's since the cutover of 2026-10-24 ([the record](../planning/core.md#id/BlockNode:00D9QVYM5R001)). The old engine stays in `Aperas/` on its branch as the reference, and the deliberate differences of the new engine from it are Layer 4 of the [Verification Plan](../planning/core.md#id/BlockNode:00D3XQW6AR002).

## Purpose and scope <a name='id/BlockNode:00D24N87SR006' class='aperas-anchor aperas-id'></a>

The engine is the graph the service holds in memory, between the mirror on disk and the commands that read and change the graph.

- **The boundary**: <a name='id/BlockNode:00D3CJFB7G001' class='aperas-anchor aperas-id'></a> The engine and the shell split the work, and this document follows that split: the engine, in memory, then the shell, on disk.
  
  - **What the engine manages**: <a name='id/BlockNode:00E8N6FTN0002' class='aperas-anchor aperas-id'></a> In memory, the records of the nodes and the forward and reverse sides of their reference and embed fields, with their ports, the ordered and partitioning fields, the tombstones and several graphs, under the schema it is given (see [The meta-model](#id/BlockNode:00D4MYZ6Q0000)).
  - **What the shell does**: <a name='id/BlockNode:00E8N6FTN0003' class='aperas-anchor aperas-id'></a> The shell is the part that calls the engine ([the shell](#id/BlockNode:00D4M7YEZG001)). Dehydrating the records to disk and rehydrating them are the shell's: the mirror, its format, the load, the flush and the maps for lookups by a literal value make up the shell's persistence. It builds the engine's graphs and reads them out through the engine's [persistence API](#id/BlockNode:00D4MZ7DZG001).
  - **The folders**: <a name='id/BlockNode:00E8N6FTN0004' class='aperas-anchor aperas-id'></a> The code follows the boundary: `monorepo/packages/core/src/apeironNgn/` is the engine, in memory, and `monorepo/packages/core/src/shell/` is the shell, on disk. The engine's directory imports only files inside it: no `node:` module and no package at all, so nothing of the shell, no file system and no store library.

- **A reflection of the mirror**: <a name='id/BlockNode:00D24N87SR007' class='aperas-anchor aperas-id'></a> The JSON-LD files under `Apeiron/`, tracked in git, are the source of truth. The engine holds nothing that a fresh load of the mirror would not rebuild.
  
  - **No persistence of its own**: <a name='id/BlockNode:00E8N6FWA8002' class='aperas-anchor aperas-id'></a> The shell's persistence builds the engine from the mirror when the service starts or reloads, and reads it out to the mirror when it flushes, through the engine's [persistence API](#id/BlockNode:00D4MZ7DZG001) (see [The shell, on disk](#id/BlockNode:00D3CHMYQG001)).
- **One schema, handed in at construction**: <a name='id/BlockNode:00D24N87SR008' class='aperas-anchor aperas-id'></a> The fields a node can have are declared once for each kind, in the schema that the shell passes to the engine when it constructs it (see [The meta-model](#id/BlockNode:00D4MYZ6Q0000)), and that declaration is the only schema.
  
  - **No second schema**: <a name='id/BlockNode:00E8N6FYA8002' class='aperas-anchor aperas-id'></a> There is no schema language beside it and no query surface that shapes the data differently from it. The accessors of a field, in the shell's classes, go through the schema, which knows the field's cardinality and storage kind.
  - **Every write is held**: <a name='id/BlockNode:00E8N6FYA8003' class='aperas-anchor aperas-id'></a> The engine holds every write to the schema, including the two paths that take keys from outside it, the load of a mirror document and the minting of an embedded node (see [Enforcement](#id/BlockNode:00D24N87T000M)).
- **Versioning is git**: <a name='id/BlockNode:00D24N87SR009' class='aperas-anchor aperas-id'></a> A write to the mirror followed by an ordinary commit is the version control. The engine has no commit layer, and merging work from another copy is git's merge on the mirror.
- **No concurrent access**: <a name='id/BlockNode:00D24N87SR00A' class='aperas-anchor aperas-id'></a> One process owns the engine and handles one request at a time. The engine has no locks, no transactions and no isolation of its own.
- **Search is not here**: <a name='id/BlockNode:00D24N87SR00B' class='aperas-anchor aperas-id'></a> Free-text and pattern search have no index-servable shortcut in any engine and need a secondary index of their own, which this document does not describe (see [Open points](#id/BlockNode:00D24N87T000J)).
- **Why a node-based engine**: <a name='id/BlockNode:00D39EJSZ8001' class='aperas-anchor aperas-id'></a> The workload is node-heavy, so the properties of a node live on its record and only the relations between nodes are pairs (see [The data model](#id/BlockNode:00D24N87SR00D)).
  
  - **The workload**: <a name='id/BlockNode:00E8N6G4M0002' class='aperas-anchor aperas-id'></a> Commands read whole nodes, render trees of them, and write the mirror by a dump at each flush.
  - **The edge layout**: <a name='id/BlockNode:00E8N6G4M0003' class='aperas-anchor aperas-id'></a> An edge layout, which holds every property as a statement of its own, pays a lookup for each property read. It suits arbitrary pattern queries over an open vocabulary, and Aperas has neither: its vocabulary is closed and the shell asks no such query (see [Closed vocabulary](#id/BlockNode:00D24N87SR00E) and [Not offered](#id/BlockNode:00D24N87T000H)).
  - **The evidence**: <a name='id/BlockNode:00E8N6G4M0004' class='aperas-anchor aperas-id'></a> It is filed in [the full-store scans](../issues/core.md#id/BlockNode:00D0W02KPG001) and [the cost of a write](../issues/core.md#id/BlockNode:00D22Z1HJ8001), and the move away from the edge layout is recorded in [the history](../history/core.md#id/BlockNode:00D21FP4ZG009).
- **Outside this document**: <a name='id/BlockNode:00D24N87SR00C' class='aperas-anchor aperas-id'></a> The service lifecycle, the mapping of markdown, the addressing grammar and the views are left out, and each consumes the engine without changing its rules.
  
  - **The service lifecycle**: <a name='id/BlockNode:00E8N6G658002' class='aperas-anchor aperas-id'></a> Start, stop, the timing and the guard of a flush, ownership of the process, recovery and the waits of the client.
  - **The mapping of markdown**: <a name='id/BlockNode:00E8N6G658003' class='aperas-anchor aperas-id'></a> Into blocks and back, a part of the shell ([the shell](#id/BlockNode:00D4M7YEZG001)).
  - **The addressing grammar**: <a name='id/BlockNode:00E8N6G658004' class='aperas-anchor aperas-id'></a> [linking](linking.md#id/BlockNode:00CDBYV4T0001), a part of the shell.
  - **The views**: <a name='id/BlockNode:00E8N6G658005' class='aperas-anchor aperas-id'></a> [treeview](treeview.md#id/BlockNode:00CE1GW4Y8001), a part of the shell.

## The engine, in memory <a name='id/BlockNode:00D3CHJXK0001' class='aperas-anchor aperas-id'></a>

The generic graph the service holds in memory: its data model, index, tombstones and graphs, then its ordering, identity and interface.

### The data model <a name='id/BlockNode:00D24N87SR00D' class='aperas-anchor aperas-id'></a>

The engine's data are pairs of a fixed relation for each field, and each pair sits on two records.

The engine stores pairs. Each field is a fixed relation, and a pair (s, v) is one link of that relation from a subject s to a value v. In RDF terms these are triples (subject, field, value) whose predicate, the field, never varies.

The field is fixed first, and pairs are managed field by field. On a node n each field has two sides: the forward side holds the pairs n → v, where n is the subject, and the reverse side holds the pairs s → n, where n is the value. Each pair sits on two records, on its subject's forward side and on its value's reverse side.

Only reference and embed fields hold pairs (see [Literal fields are properties of the record](#id/BlockNode:00D39DRYB0001)).

- **The meta-model**: <a name='id/BlockNode:00D4MYZ6Q0000' class='aperas-anchor aperas-id'></a> The engine is generic and names no class or field of its own. The shell passes it a schema when it constructs it, and the schema is closed at construction, fixed for the engine's life. The schema is written in the engine's meta-model, which declares the parts below.
  
  - **Kinds**: <a name='id/BlockNode:00E8N6MKE8001' class='aperas-anchor aperas-id'></a> Each kind can extend another and inherit its fields.
  - **Fields**: <a name='id/BlockNode:00E8N6MKE8002' class='aperas-anchor aperas-id'></a> For each field of a kind, its [storage kind](#id/BlockNode:00D24N87SR00H) and its [cardinality](#id/BlockNode:00D24N87SR00G). A literal field declares no type, since its value is a string, a number or a boolean, and an embed field names the kind it embeds, which the embedded node's id carries.
  - **Reference and embed fields**: <a name='id/BlockNode:00E8N6MKE8003' class='aperas-anchor aperas-id'></a> Their pairs are the ones the engine keeps, each with the name of its reverse side where the engine must expose that side as a field. The name is optional, and every other reverse side is read by the field and the value (see [A field is a relation](#id/BlockNode:00D24N87SR00F)). A reverse name takes a place in the field order of the kinds that have it, as a derived entry that the engine reads from the reverse side and for which it stores no pair.
  - **Ordered and partitioning fields**: <a name='id/BlockNode:00E8N6MKE8004' class='aperas-anchor aperas-id'></a> The [ordered](#id/BlockNode:00D255WVK0001) and [partitioning](#id/BlockNode:00D3CJDGH8001) fields.
  - **Containment**: <a name='id/BlockNode:00E8N6MKE8005' class='aperas-anchor aperas-id'></a> The field of [containment](#id/BlockNode:00D24N87SR00Z).
  - **The tombstone marker**: <a name='id/BlockNode:00E8N6MKE8006' class='aperas-anchor aperas-id'></a> The field that marks a [tombstone](#id/BlockNode:00D24N87SR01V).
  - **Dropped references**: <a name='id/BlockNode:00E8N6MKE8007' class='aperas-anchor aperas-id'></a> The reference fields whose value is dropped when its target is removed (see [Embedded nodes have ids and are removed outright](#id/BlockNode:00D24N87SR013)).
  - **The sweep**: <a name='id/BlockNode:00E8N6MKE8008' class='aperas-anchor aperas-id'></a> The root kinds of [the sweep](#id/BlockNode:00D3CHJXK8001) and the fields it follows.
  - **Roles**: <a name='id/BlockNode:00E8N6MKE8009' class='aperas-anchor aperas-id'></a> A rule of the engine that needs a particular field names the role that the schema assigns, and which field holds the role is the schema's choice. The Aperas schema, its classes and their fields, is the shell's (see [The Aperas schema](#id/BlockNode:00D4MZ15AR001)).

- **Closed vocabulary**: <a name='id/BlockNode:00D24N87SR00E' class='aperas-anchor aperas-id'></a> Every field of a record is one that the schema declares for its subject's kind, and nothing else is stored. Containment is the field to which the schema assigns that role, and the parent is its reverse (see [Containment](#id/BlockNode:00D24N87SR00Z)). That the vocabulary is closed is a property of the data, and the engine refuses a write that names a field outside it (see [Enforcement](#id/BlockNode:00D24N87T000M)).
- **A field is a relation**: <a name='id/BlockNode:00D24N87SR00F' class='aperas-anchor aperas-id'></a> A reference or embed field relates subjects to the nodes that are their values. It has a forward side (the values of field F of subject S) and a reverse side (the subjects whose field F holds node V). The reverse side exists for every such field, and which reverse sides the shell uses is the shell's choice, so the engine keeps no list of the fields that have one.
- **Literal fields are properties of the record**: <a name='id/BlockNode:00D39DRYB0001' class='aperas-anchor aperas-id'></a> A literal field is a plain property of its node's record, read and written there, with no pairs and no reverse side. The engine manages pairs for reference and embed fields only. A lookup by the value of a literal field is served by a map that the shell adds and keeps, and the engine keeps no such map.
  
  - **The lookups**: <a name='id/BlockNode:00E8N6MRMG002' class='aperas-anchor aperas-id'></a> A profile by its `handle`, a view by its `name`, an artifact or a folder by its stored `path` as long as it is stored.
  - **The derived path**: <a name='id/BlockNode:00E8N6MRMG003' class='aperas-anchor aperas-id'></a> Once the path is derived, the same map is keyed by the derived path, which no field holds (see [The path is derived from the parent chain](#id/BlockNode:00D24N87SR01S)).
- **Cardinalities**: <a name='id/BlockNode:00D24N87SR00G' class='aperas-anchor aperas-id'></a> A field has one of four cardinalities, declared in the schema for each field of each kind and never inferred from the data.
  
  - **`one`**: <a name='id/BlockNode:00E8N6MTA0002' class='aperas-anchor aperas-id'></a> Exactly one value.
  - **`optional`**: <a name='id/BlockNode:00E8N6MTA0003' class='aperas-anchor aperas-id'></a> At most one value.
  - **`set`**: <a name='id/BlockNode:00E8N6MTA0004' class='aperas-anchor aperas-id'></a> Any number of values, unordered.
  - **`ordered`**: <a name='id/BlockNode:00E8N6MTA0005' class='aperas-anchor aperas-id'></a> A set with an order (see [Ordered fields](#id/BlockNode:00D255WVK0001)).
  - **Why declared**: <a name='id/BlockNode:00E8N6MTA0006' class='aperas-anchor aperas-id'></a> A set field that holds one value must stay distinguishable from an optional field that happens to be set, which counting the values cannot tell.
- **Storage kinds**: <a name='id/BlockNode:00D24N87SR00H' class='aperas-anchor aperas-id'></a> A field is stored as one of three kinds.
  
  - **`literal`**: <a name='id/BlockNode:00E8N6MVWR002' class='aperas-anchor aperas-id'></a> A plain value.
  - **`reference`**: <a name='id/BlockNode:00E8N6MVWR003' class='aperas-anchor aperas-id'></a> The id of another node, which the field does not own.
  - **`embed`**: <a name='id/BlockNode:00E8N6MVWR004' class='aperas-anchor aperas-id'></a> A node the field owns: it has an id of its own, is written inside its owner's document in the mirror and is removed with its owner.
- **Literal types**: <a name='id/BlockNode:00D24N87SR00J' class='aperas-anchor aperas-id'></a> String, integer and boolean, kept as their JavaScript types, so the string "1" and the number 1 are different values. A string that looks like a date stays a plain string, because typing it as a date would let a store rewrite its text.
- **Enforcement**: <a name='id/BlockNode:00D24N87T000M' class='aperas-anchor aperas-id'></a> The engine enforces the cardinalities and the closed vocabulary from the schema (see [Cardinalities](#id/BlockNode:00D24N87SR00G) and [Closed vocabulary](#id/BlockNode:00D24N87SR00E)), and the shell does not have to.
  
  - **Refused writes**: <a name='id/BlockNode:00E8N6MZ28002' class='aperas-anchor aperas-id'></a> A write is refused, and changes nothing, in any of three cases.
    
    - **An undeclared field**: <a name='id/BlockNode:00E8N6MZ28003' class='aperas-anchor aperas-id'></a> The write names a field the schema does not declare for the kind of the subject.
    - **The wrong sort of value**: <a name='id/BlockNode:00E8N6MZ28004' class='aperas-anchor aperas-id'></a> Its value is of the wrong sort for the field, an id for a reference or embed field or a value of the declared type for a literal field (see [Storage kinds](#id/BlockNode:00D24N87SR00H) and [Literal types](#id/BlockNode:00D24N87SR00J)).
    - **A second value**: <a name='id/BlockNode:00E8N6MZ28005' class='aperas-anchor aperas-id'></a> It adds a second value to a `one` or `optional` field.
  - **Replacing a value**: <a name='id/BlockNode:00E8N6MZ28006' class='aperas-anchor aperas-id'></a> Replacing the value of such a field is a clear and then an add (see [Writes](#id/BlockNode:00D24N87T000C)).
  - **Every write**: <a name='id/BlockNode:00E8N6MZ28007' class='aperas-anchor aperas-id'></a> The rule holds for every write, including the two paths that take keys from outside the schema, the load of a mirror document and the minting of an embedded node ([the issue](../issues/core.md#id/BlockNode:00D22ZWZMR001)), and so for the tests that write made-up predicates on scratch stores ([the stale smoke test](../issues/core.md#id/BlockNode:00D22ZV0FG001)).
  - **Partitioning**: <a name='id/BlockNode:00E8N6MZ28008' class='aperas-anchor aperas-id'></a> For a field marked partitioning the engine ensures the mark and refuses the writes that would break it (see [Partitioning fields](#id/BlockNode:00D3CJDGH8001)).
- **Ports, the two ends of a pair**: <a name='id/BlockNode:00D3CJCK10001' class='aperas-anchor aperas-id'></a> A port is a sub-address of a node that continues its deep path, and a pair joins an outgoing port of its subject to an incoming port of its object. "Port" is one notion with these two ends.
  
  - **The outgoing port**: <a name='id/BlockNode:00E8N6N0Q0002' class='aperas-anchor aperas-id'></a> Of the subject, such as an embedded node that holds a reference (a `Link` in the Aperas schema) or an item's place in an ordered list.
  - **The incoming port**: <a name='id/BlockNode:00E8N6N0Q0003' class='aperas-anchor aperas-id'></a> Of the object, the partition of its reverse side where the entry lands (see [Ports](#id/BlockNode:00D2T5VG08001)).
- **Ordered fields**: <a name='id/BlockNode:00D255WVK0001' class='aperas-anchor aperas-id'></a> A field can be declared ordered. Its forward side is then a list on its host: a set plus an order, so an item appears in it at most once.
  
  - **The port of an item**: <a name='id/BlockNode:00E8N6N2A0002' class='aperas-anchor aperas-id'></a> It is `host:item`, keyed by the item's own id, and the reverse of the item points at that port.
  - **Where the order lives**: <a name='id/BlockNode:00E8N6N2A0003' class='aperas-anchor aperas-id'></a> The order is kept only in the live list, and a reader that needs an item's place asks its port, which reads it from the host's list on demand.
  - **The cost of a change**: <a name='id/BlockNode:00E8N6N2A0004' class='aperas-anchor aperas-id'></a> There is no sibling index and no order key, so an insertion or a move is one splice of the list and no reverse entry changes.
- **Partitioning fields**: <a name='id/BlockNode:00D3CJDGH8001' class='aperas-anchor aperas-id'></a> A field can be marked partitioning in the schema, closed at construction and never at run time, and the engine ensures the mark: each node has at most one value on the side that is climbed, and the relation has no cycle.
  
  - **The climb**: <a name='id/BlockNode:00E8N6N3Y0002' class='aperas-anchor aperas-id'></a> The mark names no direction, and the engine derives the climb from the field's cardinality.
    
    - **A single-valued field**: <a name='id/BlockNode:00E8N6N3Y0003' class='aperas-anchor aperas-id'></a> A field of cardinality `one` or `optional` is climbed forward, from a node to its value, and its cardinality already bounds each node to at most one value on that side.
    - **A many-valued field**: <a name='id/BlockNode:00E8N6N3Y0004' class='aperas-anchor aperas-id'></a> It is climbed on its reverse side, from a node to the subjects whose field holds it, and there the engine checks that a node has one subject at most. Containment is such a field: a node is in one container's list.
  - **The cycle check**: <a name='id/BlockNode:00E8N6N3Y0005' class='aperas-anchor aperas-id'></a> It follows the climb.
  - **The ports**: <a name='id/BlockNode:00E8N6N3Y0006' class='aperas-anchor aperas-id'></a> They use a partitioning field as the hierarchy of a split (see [A partition hierarchy](#id/BlockNode:00D2T5XBH0001)).
- **Containment**: <a name='id/BlockNode:00D24N87SR00Z' class='aperas-anchor aperas-id'></a> The field to which the schema assigns that role is declared ordered and partitioning (see [Ordered fields](#id/BlockNode:00D255WVK0001) and [Partitioning fields](#id/BlockNode:00D3CJDGH8001)).
  
  - **The field**: <a name='id/BlockNode:00E8N6RX30002' class='aperas-anchor aperas-id'></a> It is `children` in the Aperas schema, declared on `TreeNode`, so that a block, an artifact and a folder all hold children. Containment is written through the containment field.
  - **The list**: <a name='id/BlockNode:00E8N6RX38000' class='aperas-anchor aperas-id'></a> The list of a container holds its children in order. A node is in at most one container's list, and containment has no cycle.
  - **The parent**: <a name='id/BlockNode:00E8N6RX38001' class='aperas-anchor aperas-id'></a> The reverse of the containment field at a node is its port in its container's list, which gives the node's parent and its place. The parent is read from that reverse, under the name the schema gives the reverse side (`parent` in the Aperas schema), and the engine keeps it consistent with the lists on every write. A node has at most one parent.
  - **Not ownership**: <a name='id/BlockNode:00E8N6RX38002' class='aperas-anchor aperas-id'></a> Taking a node out of its container's list detaches it and does not delete it. A node is owned or contained, never both: an id of the embedded shape (`owner:field:Kind:snowflake`, see [Ids](#id/BlockNode:00D24N87SR01N)) cannot be listed in a containment field, so the node that an owner embeds has no place in any container's list and a node has one place in the tree.
  - **A tombstone**: <a name='id/BlockNode:00E8N6RX38003' class='aperas-anchor aperas-id'></a> It is in no container's list (see [Tombstones](#id/BlockNode:00D3CHJXK8000)).
- **Where a node's parent comes from**: <a name='id/BlockNode:00D2562RC8001' class='aperas-anchor aperas-id'></a> The order of the children lives in the stored containment list of their container, whose positions are the order, so the list is not derived from the parent.
  
  - **Today's code**: <a name='id/BlockNode:00E8N6RYP0002' class='aperas-anchor aperas-id'></a> It extracts a sibling index for each child from the stored `children` at load, keeps it with the child's `parent`, and derives `children` from them afterwards. A file whose `parent` and `children` disagree loads as it stands ([the issue](../issues/core.md#id/BlockNode:00D2538VKR001)).
  - **The engine**: <a name='id/BlockNode:00E8N6RYP0003' class='aperas-anchor aperas-id'></a> It keeps the order in the list itself and reads an item's place from its port (see [Ordered fields](#id/BlockNode:00D255WVK0001)).
  - **The mirror**: <a name='id/BlockNode:00E8N6RYP0004' class='aperas-anchor aperas-id'></a> It states containment twice, in the container's `children` and in the child's `parent`, redundantly, for clarity. When the two disagree, the shell's load applies its rule (see [A file whose `parent` and `children` disagree](#id/BlockNode:00D2PV8GC0001)).
- **Records follow containment**: <a name='id/BlockNode:00D2T5P9Y8001' class='aperas-anchor aperas-id'></a> The records are arranged in the containment tree, a node's record under its container's, as the documents are in the mirror, and not in one flat table of all subjects.
  
  - **Two hierarchies**: <a name='id/BlockNode:00E8N6S0N8002' class='aperas-anchor aperas-id'></a> The forward hierarchy is authored (containment), and the reverse hierarchy, the ports, is made by the engine (see [Ports](#id/BlockNode:00D2T5VG08001)).
  - **Close to the document**: <a name='id/BlockNode:00E8N6S0N8003' class='aperas-anchor aperas-id'></a> The engine aims to keep a node's record as close as possible to its document in the mirror, to reduce the shell's work: its literal fields as plain properties, the values of its reference fields, and its embedded nodes nested in the fields that own them. This is an aim and not a guarantee, and the shell always bridges the gap between a record and its document.
  - **What a record adds**: <a name='id/BlockNode:00E8N6S0N8004' class='aperas-anchor aperas-id'></a> A record also carries what the file does not hold: the reverse sides of its fields, with their ports, each built the first time the field is asked in reverse (see [Reverse, for each field, built on first use](#id/BlockNode:00D24N87SR017)).
  - **The master map**: <a name='id/BlockNode:00E8N6S0N8005' class='aperas-anchor aperas-id'></a> One master map from id to record sits beside the tree as an aid for direct access and does not replace the tree. It serves every graph, since an id is unique across all graphs (see [Ids](#id/BlockNode:00D24N87SR01N)).
- **Records by kind and by graph**: <a name='id/BlockNode:00D24N87SR018' class='aperas-anchor aperas-id'></a> The kind of a node is not a pair; it is read from the prefix of its id, and its graph is held in two folds.
  
  - **In memory**: <a name='id/BlockNode:00E8N6S26R002' class='aperas-anchor aperas-id'></a> The graph is a field: the record carries its `graph` and is filed in the collection of its graph and kind, with the master map from id to record across graphs beside the tree, so `graphOf` reads the field of the record that the master map finds.
  - **In the mirror**: <a name='id/BlockNode:00E8N6S26R003' class='aperas-anchor aperas-id'></a> The graph is file containment: a document has no `graph` field, and the file for its graph and kind holds it. The load gives each record the graph of the file it reads, and the dump writes each record to the file of its graph and kind (see [Written by graph and kind](#id/BlockNode:00D24N87SR01Y)).
  - **The collections**: <a name='id/BlockNode:00E8N6S26R004' class='aperas-anchor aperas-id'></a> The engine keeps one collection for each graph and each kind of the schema, a set of the records themselves, and no separate set of ids. Creating a node adds its record to its collection and deleting the node removes it, and a dump or a sweep iterates the collection for all the nodes of a kind in a graph.
  - **Their order**: <a name='id/BlockNode:00E8N6S26R005' class='aperas-anchor aperas-id'></a> The natural order of a collection is the order of insertion, which follows the increasing codes of the ids and so makes the shell's sort at a dump cheap (see [Orders in the mirror](#id/BlockNode:00D24N87SR01G)). It is promised to no reader.
- **No set of live ids**: <a name='id/BlockNode:00D24N87T000X' class='aperas-anchor aperas-id'></a> The engine keeps no set of live ids beside the collection of each kind (see [Records by kind and by graph](#id/BlockNode:00D24N87SR018)), because none of its operations needs one. The sweep walks reachability from the roots, the dump needs every id, and the lookups of live nodes are the shell's maps. The shell's `liveIdsOfKind` filters the tombstoned ids out of the collection of the kind, for the callers of "all ids of kind K" that need live nodes only.

- **Existence**: <a name='id/BlockNode:00D24N87T000K' class='aperas-anchor aperas-id'></a> A node exists if it has a record in a graph, and not otherwise: existence is the record, as in a labelled property graph, and not the appearance of the id in a pair, as in RDF.
  
  - **The engine's tests**: <a name='id/BlockNode:00E8N6S5YR002' class='aperas-anchor aperas-id'></a> The engine's `exists(id)` is "has a record", and `size` is the number of records over all graphs. `graphOf(id)` (see [Reads](#id/BlockNode:00D24N87T0004)) is the same test and names the graph.
  - **A dangling reference**: <a name='id/BlockNode:00E8N6S5YR003' class='aperas-anchor aperas-id'></a> A node that has incoming pairs and no record is a dangling reference, not an existing node, and it is what the engine reports as an id referenced and never defined. It arises when a build accepts a reference to a node not yet built ([Build](#id/BlockNode:00D4MZ7DZG002)) and when a removal leaves the references to the node removed ([Embedded nodes have ids and are removed outright](#id/BlockNode:00D24N87SR013)). The reverse side such a node has ([Reverse, for each field, built on first use](#id/BlockNode:00D24N87SR017)) is not to be read as its existence.
  - **Refused writes**: <a name='id/BlockNode:00E8N6S5YR004' class='aperas-anchor aperas-id'></a> A write whose subject has no record is refused: adding or removing a pair, clearing a field, splicing an ordered field, removing the node and tombstoning it.
  - **The shell's test**: <a name='id/BlockNode:00E8N6S5YR005' class='aperas-anchor aperas-id'></a> The shell's `nodeExists` is `graphOf(id) !== undefined` (see [A node exists when a document stands for it](#id/BlockNode:00D76AAE8G001)), the same test.
- **Embedded nodes have ids and are removed outright**: <a name='id/BlockNode:00D24N87SR013' class='aperas-anchor aperas-id'></a> An embedded node (a `Link` or a `StringProp` in the Aperas schema) has an id of its own and can be addressed, but it has no tombstone.
  
  - **Removing a pair**: <a name='id/BlockNode:00E8N6S7J0002' class='aperas-anchor aperas-id'></a> Removing a pair of an embed field (`removePair`) removes, recursively, the embedded node the pair names, so no orphan stays in the store. The embedded nodes of a removed one go with it, as the props of a `Link` do.
  - **Keeping some**: <a name='id/BlockNode:00E8N6S7J0003' class='aperas-anchor aperas-id'></a> A write of an embed field that keeps some of its embedded nodes is `removePair` for each value it drops and `addPair` for each value it adds, so the nodes it keeps keep their ids (see [Writes](#id/BlockNode:00D24N87T000C)).
  - **Dropped with the target**: <a name='id/BlockNode:00E8N6S7J0004' class='aperas-anchor aperas-id'></a> Removing any node also drops it from every reference field to which the schema assigns the role of a value dropped with its target (`unfolds` in the Aperas schema).
  - **Other incoming references**: <a name='id/BlockNode:00E8N6S7J0005' class='aperas-anchor aperas-id'></a> A link's target, a parent or a profile is not removed by deleting the node, and keeping none of them dangling is the work of the sweeps of the service. The engine answers the ids that are referenced and never defined, which the shell asks once it has built a graph (see [Persistence](#id/BlockNode:00D4MZ7DZG001)), and what is done with them belongs to the service lifecycle.

### The index <a name='id/BlockNode:00D24N87SR015' class='aperas-anchor aperas-id'></a>

Every lookup the shell makes binds either the subject or the field and the value, so the engine answers them from the forward and reverse sides of its records, iterates the collection of a kind when all the nodes of that kind are asked for, and traverses the whole store only for the check the shell asks at load, the ids that are referenced and never defined.

- **Forward, the record of each subject**: <a name='id/BlockNode:00D24N87SR016' class='aperas-anchor aperas-id'></a> The forward side of a node's fields is its record (see [Records follow containment](#id/BlockNode:00D2T5P9Y8001)). The values of field F of subject S are read from the record, and the whole record of S (what a flush or a wrapper needs) is read whole, with no lookup for each field.
- **Reverse, for each field, built on first use**: <a name='id/BlockNode:00D24N87SR017' class='aperas-anchor aperas-id'></a> The reverse of a field is built the first time the field is asked in reverse and kept up to date by every write afterwards, so the engine supports reversal for every reference and embed field without paying for the fields nobody reverses.
  
  - **Where it is held**: <a name='id/BlockNode:00E8N6YNX8002' class='aperas-anchor aperas-id'></a> On the record of each object (see [Records follow containment](#id/BlockNode:00D2T5P9Y8001)), not in a table of its own. The bucket of an object for a field, the subjects whose field holds that object, is a leaf or a split record of ports (see [Ports](#id/BlockNode:00D2T5VG08001)).
  - **A leaf is a set**: <a name='id/BlockNode:00E8N6YNX8003' class='aperas-anchor aperas-id'></a> It is a set for the cost of removal and of membership. A bucket can hold thousands of subjects, and taking one out or asking whether one is present must not scan the rest.
  
  - **Built at load where the graph holds a pair**: <a name='id/BlockNode:00E87MYR78001' class='aperas-anchor aperas-id'></a> After the load of a graph, the shell has the engine build the reverse of every field that some record of the graph holds a value of, so that the first writes after a start pay no build. A field that the graph holds no value of is still built on first use. The engine reads the fields that have a reverse from the schema and names none of them (see [`buildReverses`](#id/BlockNode:00E87MWY1R002)).
- **Ports**: <a name='id/BlockNode:00D2T5VG08001' class='aperas-anchor aperas-id'></a> A bucket is split into incoming ports (see [Ports, the two ends of a pair](#id/BlockNode:00D3CJCK10001)) when it outgrows the cap set for its field.
  
  - **Who sets what**: <a name='id/BlockNode:00E8N6YQG0002' class='aperas-anchor aperas-id'></a> The shell sets the cap of each field and names the [partitioning field](#id/BlockNode:00D3CJDGH8001) of the sources that the split follows, such as containment for the tree of blocks. The engine chooses the levels.
  - **The levels**: <a name='id/BlockNode:00E8N6YQG0003' class='aperas-anchor aperas-id'></a> A bucket over the cap is split by the ancestors of its sources at the next level of that hierarchy, and a port still over the cap is split at the level below, so each branch goes only as deep as its own pairs need.
  - **Merging back**: <a name='id/BlockNode:00E8N6YQG0004' class='aperas-anchor aperas-id'></a> A split merges back only when its count falls well below the cap, so the ports do not change back and forth around it.
  - **The cap is soft**: <a name='id/BlockNode:00E8N6YQG0005' class='aperas-anchor aperas-id'></a> Pairs that the hierarchy cannot tell apart (sources with the same deepest ancestor, or with no place in the hierarchy) stay together in one port, the residue, even above the cap.
  - **Not stored**: <a name='id/BlockNode:00E8N6YQG0006' class='aperas-anchor aperas-id'></a> The shape of the ports follows from the current pairs and the caps.
- **A partition hierarchy**: <a name='id/BlockNode:00D2T5XBH0001' class='aperas-anchor aperas-id'></a> A field can serve as the hierarchy of a split only if it is marked partitioning (see [Partitioning fields](#id/BlockNode:00D3CJDGH8001)), so that every pair falls into exactly one port.
  
  - **The mark**: <a name='id/BlockNode:00E8N6YSB0002' class='aperas-anchor aperas-id'></a> It is set in the schema, and the engine refuses every write that would give a node a second value on the climbed side or close a cycle. The climbed side follows from the field's cardinality, with no direction on the mark.
  - **For IS-A**: <a name='id/BlockNode:00E8N6YSB0003' class='aperas-anchor aperas-id'></a> A tag may have several supertags, so the data keeps the many-valued relation for its meaning and adds a single-valued primary-supertag field, which is the tree the partition follows, climbed forward from a tag to its primary supertag by its cardinality. A secondary supertag edge is marked as such when it is written, and the partition ignores it, so nothing is trimmed.
- **Captured port views**: <a name='id/BlockNode:00D2T5Z6J0001' class='aperas-anchor aperas-id'></a> The engine shows the port tree of a bucket as it currently is, and the shell can capture it as a view, which stays still while the engine's own ports go on changing.
  
  - **What it keeps**: <a name='id/BlockNode:00E8N6YTYG002' class='aperas-anchor aperas-id'></a> Only the shape, the boundary node of each port. Its contents are recomputed from the current pairs whenever it is used, and the engine answers through it by merging its own finer ports or sorting a coarser one on the fly.
  - **Its kind**: <a name='id/BlockNode:00E8N6YTYG003' class='aperas-anchor aperas-id'></a> It is a kind of view of its own, distinct from the shell's views (`TreeView` in the Aperas schema).
  - **Where it lives**: <a name='id/BlockNode:00E8N6YTYG004' class='aperas-anchor aperas-id'></a> The shell keeps it on disk (see [Files](#id/BlockNode:00D24N87SR01X)), and it is removed only by hand, as it was captured by hand.
  - **Its name**: <a name='id/BlockNode:00E8N6YTYG005' class='aperas-anchor aperas-id'></a> What it is called is an Open point (see [The name of a captured port view](#id/BlockNode:00D2T6X3CG001)).
- **Writes**: <a name='id/BlockNode:00D24N87SR019' class='aperas-anchor aperas-id'></a> Writing a field of a node updates that node's pairs of that field: its new values replace its old ones, and the reverse entries of the old values are updated. A write of an ordered field is one splice of its list (see [Ordered fields](#id/BlockNode:00D255WVK0001)). Adding a pair that is already present changes nothing, which is a property of the structure and not a promise the shell relies on.
  
  - **Removing a node**: <a name='id/BlockNode:00E8N6YWFR002' class='aperas-anchor aperas-id'></a> It removes all the node's pairs, its record from its kind's collection and its entries in every reverse side that was built.
- **The index is private**: <a name='id/BlockNode:00D24N87SR01A' class='aperas-anchor aperas-id'></a> The shell sees plain strings, numbers and booleans and never a pair (see [The engine's interface](#id/BlockNode:00D24N87T0003)).
- **Layout**: <a name='id/BlockNode:00D24N87SR01B' class='aperas-anchor aperas-id'></a> The forward side is a record for each subject and not a table for each field, for the reasons given in [Why a node-based engine](#id/BlockNode:00D39EJSZ8001).
  
  - **The aim**: <a name='id/BlockNode:00E8N6Z00G002' class='aperas-anchor aperas-id'></a> The engine aims to keep each record as close as possible to its document in the mirror, without guaranteeing it, the shell bridging the gap. The records are arranged in the containment tree (see [Records follow containment](#id/BlockNode:00D2T5P9Y8001)).
  - **Why records**: <a name='id/BlockNode:00E8N6Z00G003' class='aperas-anchor aperas-id'></a> The layout is chosen for modularity, because the engine serves several graphs (see [Several graphs](#id/BlockNode:00D3CHJXK8002)).
  - **The reverse**: <a name='id/BlockNode:00E8N6Z00G004' class='aperas-anchor aperas-id'></a> It stays built on first use and is held on the records of the objects, and the layout does not change what the shell sees.

### Tombstones <a name='id/BlockNode:00D3CHJXK8000' class='aperas-anchor aperas-id'></a>

A tombstone marks a removed node so that the links to it do not dangle, until the sweep deletes it.

- **Tombstones**: <a name='id/BlockNode:00D24N87SR01V' class='aperas-anchor aperas-id'></a> The engine manages tombstones, since a tombstone is part of the meaning of a reference.
  
  - **The operation**: <a name='id/BlockNode:00E8N6Z370002' class='aperas-anchor aperas-id'></a> Tombstoning is the engine's operation. A tombstoned node gets a timestamp, a string that the shell passes in so that the engine needs no clock, in the field to which the schema assigns the role of the tombstone marker (`tombstonedAt` in the Aperas schema), and a node is live when that field is unset.
  - **What a tombstone keeps**: <a name='id/BlockNode:00E8N6Z370003' class='aperas-anchor aperas-id'></a> A tombstone loses all its references, its parent included, and keeps its literal properties, so that stale incoming links can check its content to update their reference. In the Aperas schema one of them is `formerParent`, the id of the container it was removed from (see [A removed node leaves its container](#id/BlockNode:00D24N87T000R)).
  - **The scope**: <a name='id/BlockNode:00E8N6Z370004' class='aperas-anchor aperas-id'></a> The engine tombstones one node, or a subtree over containment, and the rule that a removed artifact tombstones its whole subtree is the shell's.
  - **Why it stays**: <a name='id/BlockNode:00E8N6Z370005' class='aperas-anchor aperas-id'></a> A tombstone stays only to catch incoming links, so that they do not dangle.
  - **What the commands show**: <a name='id/BlockNode:00E8N6Z370006' class='aperas-anchor aperas-id'></a> Which commands show a tombstoned node, and how they mark it, belongs to the commands and not to the engine. The shell's rules for a removed node are under [A removed node leaves its container](#id/BlockNode:00D24N87T000R).
  - **A recorded gap**: <a name='id/BlockNode:00E8N6Z370007' class='aperas-anchor aperas-id'></a> [A block that is unreachable and was never tombstoned is never collected](../issues/core.md#id/BlockNode:00D1A2AY68001).
  - **Revive and the grace window**: <a name='id/BlockNode:00E8N6Z370008' class='aperas-anchor aperas-id'></a> The engine has a `revive`, symmetric to `tombstone`, and its sweep keeps a young tombstone for a grace window. Both follow as sub-items.
  
  - **Revive**: <a name='id/BlockNode:00E8MDT6GR000' class='aperas-anchor aperas-id'></a> `revive(graph, id, host, at?)` is the engine's way back, symmetric to `tombstone`, and it works by the schema roles `containment` and `formerContainer`, with no field name in it. It clears the marker and the former container of the node and lists it in `host`, at the place `at` or at the end.
    
    - **Refusals**: <a name='id/BlockNode:00E8N6Z4TR002' class='aperas-anchor aperas-id'></a> It is checked before any write and refuses a live node, a tombstone host, a place out of range and a host in another graph than the node, and a refusal changes nothing.
    - **What returns**: <a name='id/BlockNode:00E8N6Z4TR003' class='aperas-anchor aperas-id'></a> Only the node returns. Its references and `props` are not restored, and each child of a tombstone is revived on its own, since nothing a tombstone keeps holds the order of its children.
    - **The shell's call**: <a name='id/BlockNode:00E8N6Z4TR004' class='aperas-anchor aperas-id'></a> The shell's `reviveNode` calls it (see [A removed node leaves its container](#id/BlockNode:00D24N87T000R)). `reviveNode` returns `{ parent, skipped }`, the links of the block that it had to leave out, and `aperas revive` prints each one with its reason.
  - **The sweep's grace window**: <a name='id/BlockNode:00E8MDT6H0000' class='aperas-anchor aperas-id'></a> `sweep(graph, olderThan?)` deletes a tombstone stamped strictly before the cutoff and keeps one stamped at the cutoff or later. With no cutoff it deletes every tombstone that nothing reaches, as before.
    
    - **The cutoff**: <a name='id/BlockNode:00E8N6Z6EG002' class='aperas-anchor aperas-id'></a> The service makes it once per sweeping call from the setting `tombstoneGraceSeconds` (see [Settings of the service](packaging.md#id/BlockNode:00D9XW062R001)), and a window of 0 passes none.
    - **A kept tombstone**: <a name='id/BlockNode:00E8N6Z6EG003' class='aperas-anchor aperas-id'></a> It can be revived until it ages out.
- **A removed node leaves its container**: <a name='id/BlockNode:00D24N87T000R' class='aperas-anchor aperas-id'></a> A tombstoned node loses its parent, so it is taken out of its container's list, and a container lists live nodes only.
  
  - **The former parent**: <a name='id/BlockNode:00E8N6Z82G001' class='aperas-anchor aperas-id'></a> The node keeps `formerParent`, the id of the container it was removed from, a literal and not a reference, written when the node is tombstoned (see [Deriving the path](#id/BlockNode:00D25698B0001)).
  - **Its path**: <a name='id/BlockNode:00E8N6Z82G002' class='aperas-anchor aperas-id'></a> Once the path is derived, the path of a tombstone is derived through `formerParent` and the kept titles, but a tombstone is in no path map, and the titles of live siblings alone decide which node a path names.
  - **In the shell**: <a name='id/BlockNode:00E8N6Z82G003' class='aperas-anchor aperas-id'></a> A removal has three consequences.
    
    - **What is shown**: <a name='id/BlockNode:00E8N6Z82G004' class='aperas-anchor aperas-id'></a> `tree --tombstoned` shows nothing for a removed child in its place, since its container no longer lists it. It keeps the `(tombstoned)` tag on a link whose target is tombstoned, and the commands keep a way to show a tombstone by its id.
    - **Vacuous containers**: <a name='id/BlockNode:00E8N6Z82G005' class='aperas-anchor aperas-id'></a> A removal that empties a textless `listItem` or a `list` tombstones that container in the same write, a rule applied at the time of the removal. The boot sweep `tombstoneVacuousContainers` keeps the same rule over a container that has no live child.
    - **The path of a tombstone**: <a name='id/BlockNode:00E8N6Z82G006' class='aperas-anchor aperas-id'></a> `toPath()` of a tombstone derives its path through `formerParent` and the kept titles, and is `null` only where a pruned ancestor breaks the chain. The path follows the rename of a live ancestor made after the removal, since the chain is read when the path is asked for and not frozen at the removal.
  - **The way back**: <a name='id/BlockNode:00E8N6Z82G007' class='aperas-anchor aperas-id'></a> A tombstone comes back through `aperas revive <id> [--after <sibling>]`, which clears the marker and `formerParent` and lists the block again, at the end of its former container or after the named live block.
    
    - **What returns**: <a name='id/BlockNode:00E8N6Z82G008' class='aperas-anchor aperas-id'></a> Only that block returns, and its children stay tombstones, each revived on its own. The `props` are not restored, and `aperas revive` says so.
    - **Refusals**: <a name='id/BlockNode:00E8N6Z82G009' class='aperas-anchor aperas-id'></a> The verb refuses a live node, a former container that is gone or a tombstone, and a listing that would give a block below it a path that a live block holds.
    - **The shell's call**: <a name='id/BlockNode:00E8N6Z82G00A' class='aperas-anchor aperas-id'></a> The shell's `reviveNode` calls the engine's `revive` (see [Tombstones](#id/BlockNode:00D24N87SR01V)) after its own checks, and then makes the links of the block again from its text, with the extraction that `update` and `insert` use.
    - **A dead link**: <a name='id/BlockNode:00E8N6Z82G00B' class='aperas-anchor aperas-id'></a> A link to a node that is gone is skipped and warned in the service log, and the block is revived anyway, so that a block is never left unrecoverable by a dead link. `aperas check-links` names the dead link.
    - **What is reported**: <a name='id/BlockNode:00E8N6Z82G00C' class='aperas-anchor aperas-id'></a> `resolveBlockLinks` returns each skipped link with its reason as `skipped`, `reviveNode` returns `{ parent, skipped }`, and `aperas revive` prints one line `Link skipped — "<link>" <reason>.` for each, while the skip stays as broad as it was.

- **The sweep**: <a name='id/BlockNode:00D3CHJXK8001' class='aperas-anchor aperas-id'></a> A tombstone is deleted outright once no reference from a node reachable from the roots points at it.
  
  - **The mark**: <a name='id/BlockNode:00E8N6Z9N0002' class='aperas-anchor aperas-id'></a> It runs from every live node of the root kinds that the schema marks, through the fields that the schema marks for the sweep to follow (in the Aperas schema, every live `ArtifactNode` and `FolderNode`, through `children` and the targets of links), and a sweep deletes every tombstone left unmarked.
  - **Dead islands**: <a name='id/BlockNode:00E8N6Z9N0003' class='aperas-anchor aperas-id'></a> A dead island of nodes that point only at each other goes too, which a count of incoming references would keep alive.
  - **One graph**: <a name='id/BlockNode:00E8N6Z9N0004' class='aperas-anchor aperas-id'></a> A sweep deals within one graph: the mark and the sweep read only the graph it names, so a live node of another graph does not keep a tombstone alive (see [Reads and rules across graphs](#id/BlockNode:00D5AYGHJ0001)).
  - **When**: <a name='id/BlockNode:00E8N6Z9N0005' class='aperas-anchor aperas-id'></a> When the sweep runs belongs to the service lifecycle.

### Several graphs <a name='id/BlockNode:00D3CHJXK8002' class='aperas-anchor aperas-id'></a>

The engine holds several graphs, each named by a `graph.domain`, with an id that is unique across them and rules that read within or across a graph.

- **Graphs in memory**: <a name='id/BlockNode:00D3CHJXK8003' class='aperas-anchor aperas-id'></a> The engine holds several graphs in memory, in a map keyed by the graph's name, its `graph.domain`.
  
  - **The settings are the shell's**: <a name='id/BlockNode:00E8N72PSR002' class='aperas-anchor aperas-id'></a> The engine holds no settings of a graph. The persistence settings (where the mirror is, the flush interval) are the shell's, the fields of the graph's record in the `graphs` list of the project config (see [Addressing](#id/BlockNode:00D5AYBPWR001)). The shell reads the settings of the graph of each mirror from its record (its directory and its `flushIntervalMs`), and those of the two project graphs from their records or their default folders (see [The project graphs](packaging.md#id/BlockNode:00DB3874N8001)).
  - **Two folds**: <a name='id/BlockNode:00E8N72PSR003' class='aperas-anchor aperas-id'></a> A graph has two folds: the engine's, in memory, and the shell's, on disk, which is its mirror (see [Files](#id/BlockNode:00D24N87SR01X)).
  - **The grammar of a name**: <a name='id/BlockNode:00E8N72PSR004' class='aperas-anchor aperas-id'></a> The grammar of a `graph.domain` is that of the host of a URL authority, normally a (sub)domain name such as `my.graph.myhost`: lowercase DNS labels joined by dots, with letters, digits and hyphens inside a label, and no hyphen at either end of a label and no dot at either end of the name. The engine enforces the grammar and refuses a name that fails it.
  - **Names with a meaning**: <a name='id/BlockNode:00E8N72PSR005' class='aperas-anchor aperas-id'></a> The engine refuses the name `id`, the one reserved authority, since `aperas://id/` gives it a fixed meaning (see [Addressing](#id/BlockNode:00D5AYBPWR001)). It gives no other name a special case: the graph that exists at the start is a normal graph, with no default graph. It does not refuse the name `tree`, which is the id of a mirror that defines none (see [The graph id](packaging.md#id/BlockNode:00DB269S4G002)).
  - **Beyond this document**: <a name='id/BlockNode:00E8N72PSR006' class='aperas-anchor aperas-id'></a> The rest of multi-graph modularity is a design of its own, outside this document.
- **Dropping a graph**: <a name='id/BlockNode:00D3CHJXK8004' class='aperas-anchor aperas-id'></a> A graph can be dropped only if no pair from the remaining graphs points into it, and on dropping it the engine removes its records from the master map and its outgoing pairs from the reverse records of the nodes that remain. The check reads across graphs (see [Reads and rules across graphs](#id/BlockNode:00D5AYGHJ0001)). The views graph is never refused, since nothing points into it (see [Addressing](#id/BlockNode:00D5AYBPWR001)).
- **Reads and rules across graphs**: <a name='id/BlockNode:00D5AYGHJ0001' class='aperas-anchor aperas-id'></a> An id is unique across all graphs, a pair may join a node of one graph to a node of another, and every read and write names the graph it acts on.
  
  - **Filtered reads**: <a name='id/BlockNode:00E8N72TWG002' class='aperas-anchor aperas-id'></a> The reads that give a node's relations are filtered to the graph they name: the subjects of a reverse side, their first one and their count, the derived entry of a node and the tree.
  - **Rules of the whole store**: <a name='id/BlockNode:00E8N72TWG003' class='aperas-anchor aperas-id'></a> The rules that guard an invariant of the whole store read across graphs: a node has one container and containment has no cycle (the same second-value and cycle rule of any partitioning field), and the check of dropping a graph. The drop of a value with its target (see [The roles it assigns](#id/BlockNode:00D4NB5FSR001)) reads across graphs too, so a node removed from one graph leaves the `unfolds` of the views of every graph.
  - **The sweep**: <a name='id/BlockNode:00E8N72TWG004' class='aperas-anchor aperas-id'></a> A sweep deals within one graph and never keeps another graph's tombstone alive (see [The sweep](#id/BlockNode:00D3CHJXK8001)). Another graph that points at the tombstone may not be loaded, so it cannot be known, and a tombstone kept for it would stay for ever and could never be cleaned up. So a reference across graphs may dangle after the sweep of the graph it points into.
- **A reference across graphs**: <a name='id/BlockNode:00D4KD44M8001' class='aperas-anchor aperas-id'></a> The engine keeps a pair across graphs working, as [Reads and rules across graphs](#id/BlockNode:00D5AYGHJ0001) states, and for the same reason it refuses to drop a graph while a pair from another graph points into it (see [Dropping a graph](#id/BlockNode:00D3CHJXK8004)).
  
  - **The threads graph**: <a name='id/BlockNode:00E8N72WF0002' class='aperas-anchor aperas-id'></a> The main graph holds no reference into the threads graph. The root folder of the main graph has no `children` entry for a `.threads` folder, because the prefix `.threads` is the alias of the address of the threads graph, which has a root folder of its own (see [The address of a thread document](packaging.md#id/BlockNode:00DB63KR0R001)).
  - **The older layout**: <a name='id/BlockNode:00E8N72WF0003' class='aperas-anchor aperas-id'></a> A project of the older layout still holds that reference, [the ghost folder](../issues/core.md#id/BlockNode:00D417WK80001), until the migration of the legacy state takes it out (see [The migration of the legacy state directory](packaging.md#id/BlockNode:00DB3889X0001)).

### Ordering <a name='id/BlockNode:00D24N87SR01C' class='aperas-anchor aperas-id'></a>

The engine promises an order only for ordered fields; every other order is the reader's sort.

- **Sets are unordered**: <a name='id/BlockNode:00D24N87SR01D' class='aperas-anchor aperas-id'></a> The values of a set field and the subjects of a reverse lookup come back in no promised order.
  
  - **Incidental order**: <a name='id/BlockNode:00E8N8SN08002' class='aperas-anchor aperas-id'></a> The order in which the engine happens to return them may differ between implementations, and nothing may rely on it.
  - **The reader's part**: <a name='id/BlockNode:00E8N8SN08003' class='aperas-anchor aperas-id'></a> A reader that needs an order sorts for itself.
- **Where an order shows**: <a name='id/BlockNode:00D24N87SR01E' class='aperas-anchor aperas-id'></a> The items of an ordered field come in the order of its list, as the children of a node do. Every other order is the reader's sort (see [Sets are unordered](#id/BlockNode:00D24N87SR01D)).
  
  - **In the Aperas schema**: <a name='id/BlockNode:00E8N8SPYG002' class='aperas-anchor aperas-id'></a> The `links` of a block are ordered by `position`, and anything else (props, unfolded ids, backlinks, the views of a profile, any other set) by id.
  - **Equal keys**: <a name='id/BlockNode:00E8N8SPYG003' class='aperas-anchor aperas-id'></a> Wherever equal keys occur (props with the same key) the tie is broken by id.
  - **Unfolded ids**: <a name='id/BlockNode:00E8N8SPYG004' class='aperas-anchor aperas-id'></a> The listing of the unfolded ids of a view is ordered by id.
- **The order of links without a position**: <a name='id/BlockNode:00D24N87T000P' class='aperas-anchor aperas-id'></a> The `links` of a block are listed by `position`, then by id, and a link that carries no `position` sorts after those that do (see [Where an order shows](#id/BlockNode:00D24N87SR01E)).
  
  - **Several without one**: <a name='id/BlockNode:00E8N8SRZR002' class='aperas-anchor aperas-id'></a> They sort by id, so the two kinds mix in a total order.
  - **Several positions**: <a name='id/BlockNode:00E8N8SRZR003' class='aperas-anchor aperas-id'></a> A link with several positions (a link of two occurrences of its target) is ordered by its smallest, as a number.
  - **Whether a link can lack a position**: <a name='id/BlockNode:00E8N8SRZR004' class='aperas-anchor aperas-id'></a> Open. It waits for the linking design that is to give the types of links (see [Links are outgoing ports](#id/BlockNode:00D24N87SR011)), and every wikilink has one today.
- **Ids give a stable order**: <a name='id/BlockNode:00D24N87SR01F' class='aperas-anchor aperas-id'></a> Ids compare as strings by plain code point, a total order that depends on no engine and no locale.
  
  - **In practice**: <a name='id/BlockNode:00E8N8SV2R002' class='aperas-anchor aperas-id'></a> Ids are issued in increasing order in time, but nothing relies on that.
- **A lookup does not depend on first match**: <a name='id/BlockNode:00D24N87SR01H' class='aperas-anchor aperas-id'></a> A lookup that names one node returns the live node (see [Lookups by a literal value](#id/BlockNode:00D3CHMYQG004)).
  
  - **For a path**: <a name='id/BlockNode:00E8N8SX20002' class='aperas-anchor aperas-id'></a> The lookup is the one primitive that [How a path names one node](#id/BlockNode:00D25686RR001) states.
  - **A single-valued field**: <a name='id/BlockNode:00E8N8SX2G000' class='aperas-anchor aperas-id'></a> Its first or only value is order-free as long as the cardinality is respected.
- **The canonical place in the render**: <a name='id/BlockNode:00D24N87T000Q' class='aperas-anchor aperas-id'></a> The render keeps one canonical place for a node reached through several unfolded links.
  
  - **Which place**: <a name='id/BlockNode:00E8N8SZ4R002' class='aperas-anchor aperas-id'></a> It is the first in code-point order of the unfolded ids (see [Ids give a stable order](#id/BlockNode:00D24N87SR01F)).
  - **The effect**: <a name='id/BlockNode:00E8N8SZ4R003' class='aperas-anchor aperas-id'></a> The rendered tree depends on no order that is only listed by id.
- **A failing test**: <a name='id/BlockNode:00D24N87SR01K' class='aperas-anchor aperas-id'></a> When a test fails on an order, the rule is to check whether it caught a true bug or held a wrong assumption, and then to fix the code or the test.

### Identity and uniqueness <a name='id/BlockNode:00D24N87SR01M' class='aperas-anchor aperas-id'></a>

Every node has one id, whose grammar the engine checks and which the shell mints.

- **Ids**: <a name='id/BlockNode:00D24N87SR01N' class='aperas-anchor aperas-id'></a> A node id is the kind and a snowflake, `Kind:snowflake`, unique across all graphs. An embedded node's id carries its owner and field in front, `owner:field:Kind:snowflake`, and nests further for the props of a link. The kind of any id is read from its last `field:Kind:` segment, or from its prefix when it has none.
  
  - **The grammar**: <a name='id/BlockNode:00E8N8WE9R002' class='aperas-anchor aperas-id'></a> It is the engine's, and the engine checks the grammar and the uniqueness of each id and refuses one that fails the grammar. The shell mints the ids and passes them in.
  - **The bare id**: <a name='id/BlockNode:00E8N8WE9R003' class='aperas-anchor aperas-id'></a> The engine keeps the bare id, with no IRI or term encoding of its own, and the mirror stores the bare id as `@id`.
  - **The canonical address**: <a name='id/BlockNode:00E8N8WE9R004' class='aperas-anchor aperas-id'></a> The address of a node is `aperas://id/` and the id, which belongs to the shell's addressing (see [Addressing](#id/BlockNode:00D5AYBPWR001) and [node-ID addressing](linking.md#id/BlockNode:00CDBYV4T800B)).
  - **What counts as an id**: <a name='id/BlockNode:00E8N8WE9R005' class='aperas-anchor aperas-id'></a> The resolvers of an address count a string as an id only if a valid snowflake follows `Kind:`, so a folder or an artifact named after a kind is never taken for an id. The load does not, since the storage kind of a field decides (see [An id-like string at load](#id/BlockNode:00D256098G001)).
  - **Deep paths**: <a name='id/BlockNode:00E8N8WE9R006' class='aperas-anchor aperas-id'></a> The address `aperas://graph.domain/` and a deep path (`aperas://tree/` for a mirror that defines no id) is resolved at lookup time and never stored. The stored form of a reference is `aperas://id/<ID>`, and a deep path written in a draft is converted to it by ingest, `insert` and `update` ([linking](linking.md#id/BlockNode:00CDBYV4T0001), [the stored form and the conversion](linking.md#id/BlockNode:00E599ZN98001)).
- **An id-like string at load**: <a name='id/BlockNode:00D256098G001' class='aperas-anchor aperas-id'></a> The storage kind of a field decides what its value is, and the content of a string does not.
  
  - **A literal field**: <a name='id/BlockNode:00E8N8WG08002' class='aperas-anchor aperas-id'></a> It holds a string as a string, whatever it looks like (a title or a text that begins `BlockNode:` is a string).
  - **A reference or embed field**: <a name='id/BlockNode:00E8N8WG08003' class='aperas-anchor aperas-id'></a> It holds an id (see [Storage kinds](#id/BlockNode:00D24N87SR00H)).
  - **No test of the resolvers**: <a name='id/BlockNode:00E8N8WG08004' class='aperas-anchor aperas-id'></a> The load applies none to a string, so a malformed value in a reference field is accepted as it is. It shows in the load's list of ids referenced and never defined (see [Persistence](#id/BlockNode:00D4MZ7DZG001)).

### The engine's interface <a name='id/BlockNode:00D24N87T0003' class='aperas-anchor aperas-id'></a>

The shell constructs the engine with its schema (see [The meta-model](#id/BlockNode:00D4MYZ6Q0000)) and then asks for the following and nothing else. Every read and write names the graph it acts on (see [Several graphs](#id/BlockNode:00D3CHJXK8002)), and every value the shell receives is a plain string, number, boolean or row, never a term.

- **Reads**: <a name='id/BlockNode:00D24N87T0004' class='aperas-anchor aperas-id'></a> What the shell may read: values, subjects of a reverse lookup, ordered items, the ids of a kind, the size of the store and the graph of a node.
  
  - The values of field F of subject S, unordered.
  - The first or only value of a single-valued field, as a literal or as a reference.
  - The subjects whose reference or embed field F holds node V, with their first one and their count. The first one is the first in no promised order; the shell, when it must name one node, asks for the live one.
  - The items of an ordered field in order, such as the children of a node, and the place of an item in an ordered field, read from its port.
  - All ids of a kind, an iteration over the collection of the kind, and the existence of a node.
  - The size of the store, the number of records (see [Existence](#id/BlockNode:00D24N87T000K)).
  - **The graph of a node**: <a name='id/BlockNode:00D5AYTCJR001' class='aperas-anchor aperas-id'></a> `graphOf(id)` answers the graph whose record has the id, through the master map, or nothing when no graph holds one.
    
    - **Where it reads**: <a name='id/BlockNode:00E8N8ZFB8002' class='aperas-anchor aperas-id'></a> It reads the `graph` field of the engine's record (`Rec.graph` in `records.ts`), which already exists.
    - **Why it is needed**: <a name='id/BlockNode:00E8N8ZFB8003' class='aperas-anchor aperas-id'></a> An id does not say its graph (`Kind:snowflake` carries none), so the read is from an id to its record's graph. It lets `aperas://id/<ID>` resolve through the engine without naming the graph first (see [Addressing](#id/BlockNode:00D5AYBPWR001)).
    - **Confirmation**: <a name='id/BlockNode:00E8N8ZFB8004' class='aperas-anchor aperas-id'></a> Confirmed by the user on 2026-10-20.
- **Writes**: <a name='id/BlockNode:00D24N87T000C' class='aperas-anchor aperas-id'></a> What the shell may change: nodes, pairs, the items of ordered fields, tombstones, the sweep and graphs.
  
  - Create a node with the id that the shell mints, its kind and its graph; the engine checks the id's grammar and uniqueness (see [Ids](#id/BlockNode:00D24N87SR01N)).
  
  - Add a pair; adding a pair that is already present changes nothing, a property of the structure and not a promise the shell relies on (see [Writes](#id/BlockNode:00D24N87SR019)).
  - **Clearing a field**: <a name='id/BlockNode:00D24N87T000E' class='aperas-anchor aperas-id'></a> The engine clears a field of a subject, which a write of a `one` or `optional` field does before it adds the new value.
    
    - **Why first**: <a name='id/BlockNode:00E8N8ZJWG002' class='aperas-anchor aperas-id'></a> Those cardinalities refuse a second value, so changing the value means clearing the field first.
    - **The plain operation**: <a name='id/BlockNode:00E8N8ZJWG003' class='aperas-anchor aperas-id'></a> A clear is the plain operation for a caller that holds the new value and not the old.
    - **Not the reverse side**: <a name='id/BlockNode:00E8N8ZJWG004' class='aperas-anchor aperas-id'></a> The reverse side is not the reason, since every pair the engine adds or removes keeps it in step.
  - Remove a pair, `removePair(graph, subject, field, value)`: <a name='id/BlockNode:00D4R9WX7R001' class='aperas-anchor aperas-id'></a> it removes the pair and, on an embed field, the embedded node the pair names, recursively (see [Embedded nodes have ids and are removed outright](#id/BlockNode:00D24N87SR013)). A write of an embed field that keeps some of its values is `removePair` for the values it drops and `addPair` for the new ones.
  - Remove a node, all of its pairs at once.
  - Insert, move or remove an item of an ordered field, as one splice of its list (see [Ordered fields](#id/BlockNode:00D255WVK0001)).
  - Tombstone a node, or a subtree over containment, with the timestamp the shell passes in; a tombstone loses all its references and keeps its literal properties (see [Tombstones](#id/BlockNode:00D3CHJXK8000)).
  - **Reviving a node**: <a name='id/BlockNode:00E8N8ZP50001' class='aperas-anchor aperas-id'></a> `revive(graph, id, host, at?)` makes a tombstone a live node again, listed in the containment field of `host` at `at`, or at the end when `at` is omitted (see [Revive](#id/BlockNode:00E8MDT6GR000)).
    
    - **What it clears**: <a name='id/BlockNode:00E8N8ZP50002' class='aperas-anchor aperas-id'></a> The marker and the former container of the node.
    - **What does not return**: <a name='id/BlockNode:00E8N8ZP50003' class='aperas-anchor aperas-id'></a> What the tombstone released (its list, its references and its embedded nodes) does not come back.
    - **Refusals**: <a name='id/BlockNode:00E8N8ZP50004' class='aperas-anchor aperas-id'></a> A node that is not a tombstone, a host with no live record in the graph, a role left unassigned and every refusal of `insertItem` are refused, all checked before the first change.
  - **Sweeping a graph**: <a name='id/BlockNode:00D4T7VE70001' class='aperas-anchor aperas-id'></a> `sweep(graph, olderThan?)` deletes outright every tombstone that the mark does not reach, and gives the ids removed, sorted by code point (see [The sweep](#id/BlockNode:00D3CHJXK8001)).
    
    - **The mark**: <a name='id/BlockNode:00E8N8ZMGG002' class='aperas-anchor aperas-id'></a> It runs from the live nodes of the schema's root kinds, through the schema's followed fields.
    - **With a cutoff**: <a name='id/BlockNode:00E8N8ZMGG003' class='aperas-anchor aperas-id'></a> A tombstone stamped strictly before `olderThan` is deleted, and one stamped at the cutoff or later is kept for a later sweep (see [The sweep's grace window](#id/BlockNode:00E8MDT6H0000)).
    - **Without a cutoff**: <a name='id/BlockNode:00E8N8ZMGG004' class='aperas-anchor aperas-id'></a> Every tombstone that nothing reaches is deleted.
    - **When it runs**: <a name='id/BlockNode:00E8N8ZMGG005' class='aperas-anchor aperas-id'></a> It belongs to the service lifecycle.
  - Create a graph, and drop one, which the engine does only if no pair from the remaining graphs points into it (see [Dropping a graph](#id/BlockNode:00D3CHJXK8004)).
- **Persistence**: <a name='id/BlockNode:00D4MZ7DZG001' class='aperas-anchor aperas-id'></a> The API that the shell's persistence uses to build the engine's graphs from the mirror and to read them out at a flush. The engine does not care how the data is got or where it goes.
  
  - Build: <a name='id/BlockNode:00D4MZ7DZG002' class='aperas-anchor aperas-id'></a> one operation that creates a node with a given id, kind and graph and sets its fields; a reference to a node not yet built is accepted. A `parent` that a build supplies is an assertion by the shell and never a stored pair: the parent of a node is read from the `children` that hold it.
  - Build the reverses, `buildReverses(graph)`: <a name='id/BlockNode:00E87MWY1R002' class='aperas-anchor aperas-id'></a> the shell calls it for each graph after the load, and it builds the reverse of every field of the schema that some record of the graph holds a value of ([Built at load where the graph holds a pair](#id/BlockNode:00E87MYR78001)). It names no field of its own.
  - Read out: <a name='id/BlockNode:00D4MZ7DZR000' class='aperas-anchor aperas-id'></a> all ids of a kind in a graph, and the record of a node, its fields in the order the schema declares them, `parent` among them at its place, read from the reverse side of `children`.
  - **Ids referenced and never defined**: <a name='id/BlockNode:00D24N87T000A' class='aperas-anchor aperas-id'></a> The shell asks for them once it has built a graph.
    
    - **What counts**: <a name='id/BlockNode:00E8N8ZSW8000' class='aperas-anchor aperas-id'></a> The ids that a pair of the graph references and that no graph defines, an id defined in any graph counting as defined (see [A reference across graphs](#id/BlockNode:00D4KD44M8001)).
    - **A `parent` with no document**: <a name='id/BlockNode:00E8N8ZSW8001' class='aperas-anchor aperas-id'></a> A `parent` that a build supplies is not a pair, so this read does not see an id that a `parent` names with no document. The load returns that id in a list of its own (see [A file whose `parent` and `children` disagree](#id/BlockNode:00D2PV8GC0001)).
- **Ports and captured port views**: <a name='id/BlockNode:00D2T6KMXR001' class='aperas-anchor aperas-id'></a> the shell sets the cap of a field and names the partitioning field its reverse is split along, asks for the current port tree of a bucket, captures it as a port view, reads a bucket through a captured port view and removes a captured port view (see [The index](#id/BlockNode:00D24N87SR015)).

- **Change observers, `observeChanges(observer)`**: <a name='id/BlockNode:00E87MWY1R001' class='aperas-anchor aperas-id'></a> The shell registers an observer, and each write tells it the graph and the id of every node whose record the write may have changed, the engine's own side effects included. It is the one callback of the interface, kept by the rule [No abuse of callbacks](#id/BlockNode:00DB164NTR002).
  
  - **Who follows it**: <a name='id/BlockNode:00E8N91YK8002' class='aperas-anchor aperas-id'></a> [The dump cache](#id/BlockNode:00E87MYT4R001) of the flush follows the graph by it, and so do the live block counts of the threads graph (`liveCounts.ts`).
  - **The counts**: <a name='id/BlockNode:00E8N91YK8003' class='aperas-anchor aperas-id'></a> They are counted once when a store opens and then moved by each write, so that the thread-size warning reads a count and does not walk the thread.
  
  - **In the code**: <a name='id/BlockNode:00E898NGF8001' class='aperas-anchor aperas-id'></a> Since 2026-12-11 `observeChanges` is a method of the engine, in the group `EngineObservers` of `interface.ts`, and [`buildReverses`](#id/BlockNode:00E87MWY1R002) a method in `EnginePersistence`. The engine module exports neither as a function. The test oracle implements both, with a `buildReverses` that does nothing and an `observeChanges` that throws `NotBuilt`, which no test reaches.
- **Not offered**: <a name='id/BlockNode:00D24N87T000H' class='aperas-anchor aperas-id'></a> The engine has no pattern match over an unbound field beyond all the pairs of one subject (read together, or removed with the node) and the two traversals listed under Reads.
  
  - **No other match**: <a name='id/BlockNode:00E8N92088002' class='aperas-anchor aperas-id'></a> There is no match on the object alone, no graph position and no query language.
  - **No load or dump**: <a name='id/BlockNode:00E8N92088003' class='aperas-anchor aperas-id'></a> The engine has none of its own. The shell loads the mirror and builds the engine's graphs through the [persistence API](#id/BlockNode:00D4MZ7DZG001), and at a flush reads the records out and dumps them (see [The shell, on disk](#id/BlockNode:00D3CHMYQG001)).
- **Three rules of the interface**: <a name='id/BlockNode:00DB164NTR001' class='aperas-anchor aperas-id'></a> The interface is closed, so that the engine can be replaced behind it by a native one without a change in how the shell uses it.
  
  - **The native engine**: <a name='id/BlockNode:00E8N921RR002' class='aperas-anchor aperas-id'></a> It is the engine that [the direction](../planning/core.md#id/BlockNode:00DB0G1190001) names for a later time.
  - **Who is bound**: <a name='id/BlockNode:00E8N921RR003' class='aperas-anchor aperas-id'></a> The engine today, the in-house JavaScript ApeironNgn, is bound by all three rules.
  
  - **No abuse of callbacks**: <a name='id/BlockNode:00DB164NTR002' class='aperas-anchor aperas-id'></a> An interface that reduces callbacks is considered first. Where that reduction would hurt performance or make things more complicated, the engine calls into shell code through a callback the shell registers, as [the change observer](#id/BlockNode:00E87MWY1R001) does. The schema needs no callback, since it reaches the engine as data when the shell constructs it (see [The meta-model](#id/BlockNode:00D4MYZ6Q0000)).
    
    - **The change observer, weighed 2026-12-11**: <a name='id/BlockNode:00E898KX7G001' class='aperas-anchor aperas-id'></a> Writes that return the ids they changed were measured against the observer, and the observer stays. A returned list is no faster on any request and slower in bulk, and it needs more code in more places.
      
      - **The figures**: <a name='id/BlockNode:00E898KX7G002' class='aperas-anchor aperas-id'></a> Per request the two are within the noise of each other: an in-process update takes 1.27 to 1.30 ms with the observer and 1.26 to 1.44 ms with returned lists, and an insert of 11 nodes 3.6 to 3.8 ms against 3.5 to 4.8 ms. In bulk, 200,000 writes through the write layer take 24 to 30 ms with the observer and 57 to 72 ms with a log of returned lists. The log keeps each write's list until a reader pulls it, where the dump cache's set keeps each id once.
      - **The complications of returned lists**: <a name='id/BlockNode:00E898KX7G003' class='aperas-anchor aperas-id'></a> Five, each absent with the observer.
        
        - **Every write site**: <a name='id/BlockNode:00E898KX7G004' class='aperas-anchor aperas-id'></a> Every engine write in the shell must pass its list on, the write layer's 14 calls and also the load, `mirrorFiles.ts` and the release in `db.ts`. One missed call leaves the dump cache stale, and a flush then writes stale bytes with no error.
        - **Two readers**: <a name='id/BlockNode:00E898KX7G005' class='aperas-anchor aperas-id'></a> The dump cache and the live block counts need a log with a cursor each, with registration and trimming. A fan-out in the shell instead only moves the callback out of the engine.
        - **`sweep`**: <a name='id/BlockNode:00E898KX7G006' class='aperas-anchor aperas-id'></a> It already returns the ids it removed, so its signature would change.
        - **A failed write**: <a name='id/BlockNode:00E898KX7G007' class='aperas-anchor aperas-id'></a> A write that throws part way loses the list of what it had changed, unless the list rides on the error. The observer is told as each change happens.
        - **A reverse built by a read**: <a name='id/BlockNode:00E898KX7G008' class='aperas-anchor aperas-id'></a> A read that builds a reverse on first use tells the observer of the items it touched, which no return value of a read can carry.
  - **No reaching past the interface**: <a name='id/BlockNode:00DB164NTR003' class='aperas-anchor aperas-id'></a> The shell uses the engine only through its interface, the reads, the writes, the persistence API, the ports and captured port views and the change observers listed here, and never through its records or any other internal. This is the other side of the rule that [every value the shell receives is a plain string, number, boolean or row, never a term](#id/BlockNode:00D24N87T0003).
  - **One handle**: <a name='id/BlockNode:00DB189720001' class='aperas-anchor aperas-id'></a> The shell holds one object, the engine, for the life of the service, and everything else that crosses the interface is plain data: string ids, numbers, booleans, and rows or arrays of them.
    
    - **The one exception**: <a name='id/BlockNode:00E8N925A8002' class='aperas-anchor aperas-id'></a> A [change observer](#id/BlockNode:00E87MWY1R001) that the shell registers with `observeChanges` is a function of the shell that the engine holds and calls with plain data, as [No abuse of callbacks](#id/BlockNode:00DB164NTR002) allows.
    - **No objects of their own**: <a name='id/BlockNode:00E8N925A8003' class='aperas-anchor aperas-id'></a> No node, record, field, view or other part of the graph is an object with a lifetime of its own on the shell's side.
    - **Batches**: <a name='id/BlockNode:00E8N925A8004' class='aperas-anchor aperas-id'></a> A read that needs many values is answered as one batch (the record of a node, the ids of a kind in a graph), not as one object for each value.
    - **Why**: <a name='id/BlockNode:00E8N925A8005' class='aperas-anchor aperas-id'></a> A native engine, the one that [the direction](../planning/core.md#id/BlockNode:00DB0G1190001) names, can then cross the boundary with one pointer and plain values. The wrapper objects of the earlier store, one for each quad and term ([the wasm boundary](../history/core.md#id/BlockNode:00D39EQJY0002)), are why the rule exists.
- **Outside the interface**: <a name='id/BlockNode:00E87MWY1R000' class='aperas-anchor aperas-id'></a> The engine module exports one function beside the interface, for the tests only.
  
  - **`inspectEngine`**: <a name='id/BlockNode:00E87MWY1R003' class='aperas-anchor aperas-id'></a> The tests read the engine's registry through it, and the service does not call it.

## The shell, on disk <a name='id/BlockNode:00D3CHMYQG001' class='aperas-anchor aperas-id'></a>

The shell holds the Aperas schema, the mirror files, the folder scan, the load and the flush, and the lookups of a node by a literal value.

- **The shell**: <a name='id/BlockNode:00D4M7YEZG001' class='aperas-anchor aperas-id'></a> The part that calls the engine, with `wrap`, the class hierarchy, the Aperas schema that it hands to the engine (see [The Aperas schema](#id/BlockNode:00D4MZ15AR001)), and all the code that calls the engine: persistence, ingest and project, resolve, render, link integrity, the sweeps of the service and the views.
  
  - **Place**: <a name='id/BlockNode:00E8NB5020002' class='aperas-anchor aperas-id'></a> It lives in `monorepo/packages/core/src/shell/`, beside the engine's directory `monorepo/packages/core/src/apeironNgn/`. The shell calls the engine.
  - **The boundary**: <a name='id/BlockNode:00E8NB5020003' class='aperas-anchor aperas-id'></a> The engine's directory imports only files inside it: no `node:` module and no package at all, so nothing of the shell, no file system and no store library (see [The boundary](#id/BlockNode:00D3CJFB7G001)).
- **Addressing**: <a name='id/BlockNode:00D5AYBPWR001' class='aperas-anchor aperas-id'></a> The shell reads an `aperas://` string and resolves it, and the engine does not. There are two forms, `aperas://id/<ID>` and `aperas://graph.domain/<deep_path>`.
  
  - **The id form**: <a name='id/BlockNode:00E8NB51FG002' class='aperas-anchor aperas-id'></a> `aperas://id/<ID>` names a node by its id. The shell resolves it through the engine, which finds the record by the master map and answers the graph that holds it (see [Reads](#id/BlockNode:00D24N87T0004)), so the reference need not name the graph.
  - **The path form**: <a name='id/BlockNode:00E8NB51FG003' class='aperas-anchor aperas-id'></a> `aperas://graph.domain/<deep_path>` names a node by a deep path inside the graph that the domain names, and the shell resolves the path inside that graph. The first segment is the graph's name, so the name `id` is reserved for the first form and the engine refuses it as the name of a graph (see [Graphs in memory](#id/BlockNode:00D3CHJXK8003)).
  - **The stored form**: <a name='id/BlockNode:00E8NB51FG004' class='aperas-anchor aperas-id'></a> A reference in the text of a block is stored in the first form only, `aperas://id/<ID>`. The path form and the compatible link are input of a draft, converted to it by ingest, `insert` and `update` (see [The stored form and the conversion](linking.md#id/BlockNode:00E599ZN98001)).
  - **The graphs of the shell**: <a name='id/BlockNode:00E8NB51FG005' class='aperas-anchor aperas-id'></a> They are those of the project config (see [The mirrors of a project](packaging.md#id/BlockNode:00DB386VDG001)): the mirrors that its `graphs` list names, each with the id that its mirror defines (see [The graph id](packaging.md#id/BlockNode:00DB269S4G002)), and the two project graphs, `threads.<projectId>` and `views.<projectId>` (see [The project graphs](packaging.md#id/BlockNode:00DB3874N8001)).
  - **A mirror's graph id**: <a name='id/BlockNode:00E8NB51FG006' class='aperas-anchor aperas-id'></a> A mirror that defines no id has the id `tree`, for compatibility, so that its addresses begin `aperas://tree/`; `tree` is an ordinary graph. A mirror may have any valid id that the other mirrors do not have, `threads.tree` and `treeviews` included. A mirror whose id is `threads.<projectId>` or `views.<projectId>` is the explicit form of a project graph (see [The project graphs](packaging.md#id/BlockNode:00DB3874N8001)), and a duplicate id is refused where the config is read.
  - **Printed addresses**: <a name='id/BlockNode:00E8NB51FG007' class='aperas-anchor aperas-id'></a> The shell prints the address of a node of the default graph with the id of the default graph, `aperas://<default id>/<path>`. It prints the address of a node of the threads graph as `aperas://<default id>/.threads/<path>` (the alias below, added on output; the `path` op answers it, the results of `unfold` and `zoom` carry it as `address`, and the breadcrumbs of a render print it; for a mirror with no id it is `aperas://tree/…`, unchanged). The address of a node of another content mirror carries its own graph id, an address that the input refuses (see [Several content mirrors and the operations that take a path](packaging.md#id/BlockNode:00DB6BBH28001)).
  - **Reading an address**: <a name='id/BlockNode:00E8NB51FG008' class='aperas-anchor aperas-id'></a> On input the id of the default graph resolves a path in the default graph, and so does `aperas://tree/…` when the default graph has another id, unless another content mirror has the id `tree`. The codes stored before the graphs had ids stay readable. A first segment that is the id of no graph of the project is read as it always was.
  - **The `.threads` alias**: <a name='id/BlockNode:00E8NB51FG009' class='aperas-anchor aperas-id'></a> The prefix `.threads` of a path is an alias of `aperas://threads.<projectId>`, the graph id part of the address. It is stripped on input and added on output (see [The address of a thread document](packaging.md#id/BlockNode:00DB63KR0R001)).
  - **The default graph**: <a name='id/BlockNode:00E8NB51FG00A' class='aperas-anchor aperas-id'></a> The engine has no default graph and the shell has one. The `default` of the project config names the graph that a path without a graph means, and it is optional when the project has one graph besides its two project graphs.
  - **The order of the graphs**: <a name='id/BlockNode:00E8NB51FG00B' class='aperas-anchor aperas-id'></a> In the order of the linking topology (design, then issues, planning and history, then discussions, then threads, then views) the graphs are the mirrors, then the threads graph, then the views graph. A graph points only at the graphs before it (see [A reference across graphs](#id/BlockNode:00D4KD44M8001)). At start the shell creates the graphs in that order and drops the engine's first graph, `default` (see [Graphs in memory](#id/BlockNode:00D3CHJXK8003)).
  - **The views graph**: <a name='id/BlockNode:00E8NB51FG00C' class='aperas-anchor aperas-id'></a> It points at every other graph, through a view's profile, the nodes it unfolds and its root, and nothing points into it, so it can be dropped freely (see [Dropping a graph](#id/BlockNode:00D3CHJXK8004)). A view can index many graphs, which is why it is a graph of the project and not of one mirror.
  - **The settings of a graph**: <a name='id/BlockNode:00E8NB51FG00D' class='aperas-anchor aperas-id'></a> The shell keeps them in the graph's record in the project config. They are the directory of the mirror, which is the record's `apeiron`, and the flush interval, which is the record's `flushIntervalMs`, else the shell's default (10 s for a mirror, 3 s for a project graph).
- **Ids are stable**: <a name='id/BlockNode:00D24N87SR01Q' class='aperas-anchor aperas-id'></a> The shell mints the ids (see [Ids](#id/BlockNode:00D24N87SR01N)), and an operation that leaves content unchanged leaves them unchanged. Blocks keep their ids through reconciliation.
  
  - **A prop**: <a name='id/BlockNode:00E8NB52TG002' class='aperas-anchor aperas-id'></a> It keeps its id only if its key and its value both stay.
  - **A wikilink `Link`**: <a name='id/BlockNode:00E8NB52TG003' class='aperas-anchor aperas-id'></a> It keeps its id while its target stays in the block's text, and a change of positions rewrites its props and not the link.
- **A node exists when a document stands for it**: <a name='id/BlockNode:00D76AAE8G001' class='aperas-anchor aperas-id'></a> A graph holds a record with the id. The shell asks the engine with one function, `nodeExists(id)`, which is `graphOf(id) !== undefined` (see [Reads](#id/BlockNode:00D24N87T0004)), so a change of the engine's answer changes one line.
  
  - **A ghost**: <a name='id/BlockNode:00E8NB541G002' class='aperas-anchor aperas-id'></a> An id that only a container's `children` names, with no document of its own, does not exist. The load returns such ids in the list of ids referenced and never defined (see [Persistence](#id/BlockNode:00D4MZ7DZG001)).
  - **A dangling reference**: <a name='id/BlockNode:00E8NB541G003' class='aperas-anchor aperas-id'></a> The engine's `exists` is the same test, and a node that has incoming pairs and no record is a dangling reference and does not exist (see [Existence](#id/BlockNode:00D24N87T000K)).

### The Aperas schema <a name='id/BlockNode:00D4MZ15AR001' class='aperas-anchor aperas-id'></a>

The shell holds the schema that it hands to the engine, with the fields of each class, the roles it assigns, the artifact as a root document and the links as ports.

- **Handed to the engine**: <a name='id/BlockNode:00D4MZ15AR002' class='aperas-anchor aperas-id'></a> The shell holds the Aperas schema and passes it to the engine when it constructs it, closed for the engine's life (see [The meta-model](#id/BlockNode:00D4MYZ6Q0000)). The schema is written in the engine's meta-model, and the shell's classes (`wrap` and a class for each kind) read and write their fields through the engine.
- **Fields per class**: <a name='id/BlockNode:00D24N87SR00M' class='aperas-anchor aperas-id'></a> The fields that the schema declares for each class, one item to a class, and the rule for a field declared `one`.
  
  - **`BaseNode`**: <a name='id/BlockNode:00D24N87SR00N' class='aperas-anchor aperas-id'></a> Shared by every tree node, with `links` (set, embed, `Link`), `props` (set, embed, `StringProp`), `tombstonedAt` (optional literal), `formerParent` (optional literal) and `holder` (optional boolean).
  - **`TreeNode`**: <a name='id/BlockNode:00D24N87SR00P' class='aperas-anchor aperas-id'></a> Extends `BaseNode` with `title` (one), `text` (optional), `children` (ordered and partitioning reference, to blocks, folders and artifacts mixed: see [Containment](#id/BlockNode:00D24N87SR00Z)) and `parent` (optional reference).
    
    - **The `parent` field**: <a name='id/BlockNode:00E8NBB00R002' class='aperas-anchor aperas-id'></a> It is the reverse of `children`, kept consistent by the engine and never stored as a pair. It is a derived entry of the field order, read from the reverse side of `children` (see [Containment](#id/BlockNode:00D24N87SR00Z) and [Persistence](#id/BlockNode:00D4MZ7DZG001)).
  - **`BlockNode`**: <a name='id/BlockNode:00D24N87SR00Q' class='aperas-anchor aperas-id'></a> Extends `TreeNode` with `type` (one: the kind of block, such as heading, paragraph or list item), the only field it adds; no other class has a `type`. Its `title` is the text of the heading or of the block.
  - **`ArtifactNode`**: <a name='id/BlockNode:00D24N87SR00R' class='aperas-anchor aperas-id'></a> Extends `TreeNode` and is its own root document. It adds five optional fields, `fileHash`, `lastTrackedAt`, `ingestedHash`, `lastIngestedAt` and `projectedHash`, which are set when the document is tracked, ingested or projected and are absent before, and it has no `type`.
    
    - **Title**: <a name='id/BlockNode:00E8NBB2H0002' class='aperas-anchor aperas-id'></a> Its `title` is the name of its file, extension included (the artifact `design/core.md` is titled `core.md`), the identity that the path is built from (see [The title of an artifact or a folder is its name](#id/BlockNode:00D4RSAZ3G001)).
    - **No stored path**: <a name='id/BlockNode:00E8NBB2H0003' class='aperas-anchor aperas-id'></a> It stores no `path`, since the shell derives the path from the parent chain (see [The path is derived from the parent chain](#id/BlockNode:00D24N87SR01S) and [Deriving the path](#id/BlockNode:00D25698B0001)). A mirror that still stores one is refused at the start with the name of `aperas migrate`.
  - **`FolderNode`**: <a name='id/BlockNode:00D24N87SR00S' class='aperas-anchor aperas-id'></a> Extends `TreeNode` with the marker of the root folder and `projectedHash` (optional: set when the folder is projected, and absent before). Its `title` is the name of its directory (the folder of `design/core.md` is titled `design`), the identity that the path is built from (see [The title of an artifact or a folder is its name](#id/BlockNode:00D4RSAZ3G001)).
    
    - **No stored path**: <a name='id/BlockNode:00E8NBB3S0002' class='aperas-anchor aperas-id'></a> It stores no `path`, as an `ArtifactNode` stores none, and a mirror that still stores one is refused at the start with the name of `aperas migrate`.
  - **`Link`**: <a name='id/BlockNode:00D24N87SR00T' class='aperas-anchor aperas-id'></a> Embedded, with `target` (one, reference) and `props` (set, embed, `StringProp`).
  - **`StringProp`**: <a name='id/BlockNode:00D24N87SR00V' class='aperas-anchor aperas-id'></a> Embedded, with `key` and `value`.
  - **`Profile`**: <a name='id/BlockNode:00D24N87SR00W' class='aperas-anchor aperas-id'></a> Has `handle`, `name` (optional), `kind` (optional: the `default` profile is the auto-generated fallback for everyone and cannot know its kind) and `preferences` (set, embed, `StringProp`).
  - **`TreeView`**: <a name='id/BlockNode:00D24N87SR00X' class='aperas-anchor aperas-id'></a> Has `profile` (reference), `name`, `unfolds` (set, reference) and `root` (optional reference).
  - **A field declared `one`**: <a name='id/BlockNode:00D24N87SR00Y' class='aperas-anchor aperas-id'></a> The shapes so declare `title`, `path`, `handle`, `profile` and the `name` of a `TreeView`, and such a field is present on every document of its class.
- **The roles it assigns**: <a name='id/BlockNode:00D4NB5FSR001' class='aperas-anchor aperas-id'></a> The schema assigns a role to each field or kind that the engine treats by role, as the items below name them.
  
  - **Containment**: <a name='id/BlockNode:00E8NBBB7G002' class='aperas-anchor aperas-id'></a> It goes to `children`, ordered and partitioning, whose reverse side is named `parent` (see [Containment](#id/BlockNode:00D24N87SR00Z)).
  - **The tombstone marker**: <a name='id/BlockNode:00E8NBBB7G003' class='aperas-anchor aperas-id'></a> It goes to `tombstonedAt` (see [Tombstones](#id/BlockNode:00D24N87SR01V)).
  - **The former container**: <a name='id/BlockNode:00E8NBBB7G004' class='aperas-anchor aperas-id'></a> It goes to `formerParent`, an optional literal that the shell writes in the one place every tombstone passes and that the engine does not set (see [A removed node leaves its container](#id/BlockNode:00D24N87T000R)). A schema that assigns this role declares its field as an optional literal wherever it is declared, and refuses to load otherwise.
  - **The drop with its target**: <a name='id/BlockNode:00E8NBBB7G005' class='aperas-anchor aperas-id'></a> The drop of a value with its target goes to `unfolds` (see [Embedded nodes have ids and are removed outright](#id/BlockNode:00D24N87SR013)).
  - **The roots of the sweep**: <a name='id/BlockNode:00E8NBBB7G006' class='aperas-anchor aperas-id'></a> For [the sweep](#id/BlockNode:00D3CHJXK8001), the roles are the root kinds `ArtifactNode` and `FolderNode` and the fields `children`, `links` and the `target` of a `Link`.
- **The artifact is its own root document**: <a name='id/BlockNode:00D24N87SR010' class='aperas-anchor aperas-id'></a> No synthetic root block exists. The top-level blocks of a document (its top-level headings, and any block before the first heading) are ordinary children of its `ArtifactNode`; how the blocks below nest is the mapping of markdown, outside this document.
  
  - **The abstract**: <a name='id/BlockNode:00E8NBBCF8002' class='aperas-anchor aperas-id'></a> The abstract of an artifact or a folder is its frontmatter `description`, which is also its `text`, the value the rename check compares.
  - **No description**: <a name='id/BlockNode:00E8NBBCF8003' class='aperas-anchor aperas-id'></a> An artifact or a folder without a `description` has no basis for a rename, and no rename of it is detected.
- **Links are outgoing ports**: <a name='id/BlockNode:00D24N87SR011' class='aperas-anchor aperas-id'></a> An outgoing reference of a node is a `Link` in its `links`, which has a `target` and no predicate. The backlinks of a node are the `Link`s whose `target` is the node, each reported with its owner.
  
  - **A wikilink**: <a name='id/BlockNode:00E8NBBDQ8002' class='aperas-anchor aperas-id'></a> A block has one wikilink `Link` for each distinct target, whose `props` hold one `position` for each occurrence of the target in the block's text, as a start offset relative to the block's own text.
  - **Several links to one target**: <a name='id/BlockNode:00E8NBBDQ8003' class='aperas-anchor aperas-id'></a> A block that cites one target through more than one `Link` has a `Link` subject for each, every one with its own `target` pair, so the multiplicity is of subjects and never of a repeated pair.
  - **The types of links**: <a name='id/BlockNode:00E8NBBDQ8004' class='aperas-anchor aperas-id'></a> They are to be given by a linking design of their own, through containment and not through a predicate, and the metadata of a link sits in the content of the block that holds it.
  - **A claim that links two nodes**: <a name='id/BlockNode:00E8NBBDQ8005' class='aperas-anchor aperas-id'></a> It is content, a block in prose holding a link, and there is no edge class with a justification field of its own.

### The mirror <a name='id/BlockNode:00D24N87SR01W' class='aperas-anchor aperas-id'></a>

The shell keeps a mirror of each graph on disk, one JSON array for each kind, in a format that loads and writes back byte for byte.

- **Files**: <a name='id/BlockNode:00D24N87SR01X' class='aperas-anchor aperas-id'></a> The shell keeps a mirror for each graph, one JSON array for each kind, in the directory that the `apeiron` of the graph's record in the project config names (see [Written by graph and kind](#id/BlockNode:00D24N87SR01Y)). `Link` and `StringProp` have no file: they are embedded in the document of their owner.
  
  - **The tracked mirror**: <a name='id/BlockNode:00E8NBFZGR002' class='aperas-anchor aperas-id'></a> The graph of a mirror holds the tracked kinds, and its `ArtifactNode.jsonld`, `FolderNode.jsonld`, `BlockNode.jsonld` and `Profile.jsonld` are tracked in git in that directory. The file `aperas.graph.json` is the mirror's own config and no kind file (see [The graph id](packaging.md#id/BlockNode:00DB269S4G002)).
  - **The project graphs**: <a name='id/BlockNode:00E8NBFZGR003' class='aperas-anchor aperas-id'></a> The two project graphs are git-ignored and lie in the project. The threads graph is in `.threads/Apeiron`, with the `ArtifactNode.jsonld`, `FolderNode.jsonld` and `BlockNode.jsonld` of the thread-scoped nodes. The views graph is in `.views`, with `TreeView.jsonld` and the captured port views (see [Captured port views](#id/BlockNode:00D2T5Z6J0001) and [The project graphs](packaging.md#id/BlockNode:00DB3874N8001)).
  - **The state directory**: <a name='id/BlockNode:00E8NBFZGR004' class='aperas-anchor aperas-id'></a> The `.state/` directory of a mirror keeps only the mirror lock, `service.lock`.
  - **The `.gitignore`**: <a name='id/BlockNode:00E8NBFZGR005' class='aperas-anchor aperas-id'></a> `aperas init` writes the project's `.gitignore`, or adds the lines it lacks to the one there, whole, at its end, and it changes no other line (see [`aperas init`](packaging.md#id/BlockNode:00CP9QMPWR001)). The lines are `.threads/`, `.views/` and `Apeiron/.state/`, which are what the code keeps git-ignored: the threads graph, the views graph and the mirror lock.
- **Written by graph and kind**: <a name='id/BlockNode:00D24N87SR01Y' class='aperas-anchor aperas-id'></a> The file of a graph and a kind is a function of the graph alone, through its record in the project config: the directory that its `apeiron` names, with the name of the kind and the `.jsonld` ending. What a graph holds follows its role.
  
  - **A mirror's graph**: <a name='id/BlockNode:00E8NBG0VG002' class='aperas-anchor aperas-id'></a> It holds the tracked kinds (`ArtifactNode`, `FolderNode`, `BlockNode` and `Profile`).
  - **The threads graph**: <a name='id/BlockNode:00E8NBG0VR000' class='aperas-anchor aperas-id'></a> `threads.<projectId>` holds the thread-scoped nodes of the three tree kinds, since the threads are a graph of their own and the scope test of a node is the graph it belongs to.
  - **The views graph**: <a name='id/BlockNode:00E8NBG0VR001' class='aperas-anchor aperas-id'></a> `views.<projectId>` holds the `TreeView` nodes (see [Addressing](#id/BlockNode:00D5AYBPWR001) for the names and their order).
  - **Reading out**: <a name='id/BlockNode:00E8NBG0VR002' class='aperas-anchor aperas-id'></a> The shell reads out the records of each kind in each graph through the engine's [persistence API](#id/BlockNode:00D4MZ7DZG001).
  - **No `graph` field**: <a name='id/BlockNode:00E8NBG0VR003' class='aperas-anchor aperas-id'></a> A document in the mirror has no `graph` field, since the file that holds it gives the graph of a record. The load gives each record the graph of the file it reads, and the dump writes each record to the file of its graph and kind; in memory the record carries its `graph` as a field (see [Records by kind and by graph](#id/BlockNode:00D24N87SR018), which states the two folds side by side).
- **Format**: <a name='id/BlockNode:00D24N87SR01Z' class='aperas-anchor aperas-id'></a> Documents are sorted by `@id`, indented by two spaces and end with a newline. A document lists `@id` and `@type` and then its fields in the order the class shape declares.
  
  - **Unset fields**: <a name='id/BlockNode:00E8NBG258002' class='aperas-anchor aperas-id'></a> A field that is unset or an empty set is left out, except `children`, which is always written, as an empty array when empty.
  - **The field order**: <a name='id/BlockNode:00E8NBG258003' class='aperas-anchor aperas-id'></a> It is given for each kind in the items below.
  
  - `BlockNode`: <a name='id/BlockNode:00D24N87SR020' class='aperas-anchor aperas-id'></a> `links`, `props`, `tombstonedAt`, `formerParent`, `holder`, `title`, `text`, `parent`, `type`, `children`.
  - `ArtifactNode`: <a name='id/BlockNode:00D24N87SR021' class='aperas-anchor aperas-id'></a> `links`, `props`, `tombstonedAt`, `formerParent`, `holder`, `title`, `text`, `parent`, `children`, `path`, `fileHash`, `lastTrackedAt`, `ingestedHash`, `lastIngestedAt`, `projectedHash`.
  - `FolderNode`: <a name='id/BlockNode:00D24N87SR022' class='aperas-anchor aperas-id'></a> `links`, `props`, `tombstonedAt`, `formerParent`, `holder`, `title`, `text`, `parent`, `path`, `children`, `projectedHash`.
  - `Profile`: <a name='id/BlockNode:00D24N87SR023' class='aperas-anchor aperas-id'></a> `handle`, `name`, `kind`, `preferences`.
  - `TreeView`: <a name='id/BlockNode:00D24N87SR024' class='aperas-anchor aperas-id'></a> `profile`, `name`, `unfolds`, `root`.
  - **Embedded entries**: <a name='id/BlockNode:00D24N87SR025' class='aperas-anchor aperas-id'></a> An embedded `Link` lists `@id`, `@type`, `target`, `props`; an embedded `StringProp` lists `@id`, `@type`, `key`, `value`. The embedded entries of a field are sorted by `@id`.
- **Orders in the mirror**: <a name='id/BlockNode:00D24N87SR01G' class='aperas-anchor aperas-id'></a> The children of a container are in the order of its list, which the engine keeps as an ordered field (see [Ordered fields](#id/BlockNode:00D255WVK0001)). Everything else is in id order, by plain code-point comparison, and the shell sorts it at a dump (see [A flush is a dump](#id/BlockNode:00D39EAKW0001)).
  
  - **What is in id order**: <a name='id/BlockNode:00E8NBG4G0002' class='aperas-anchor aperas-id'></a> The documents within a file, the embedded entries of a set field and the values of a reference set field, such as `unfolds`.
- **Containment in the file**: <a name='id/BlockNode:00D24N87T0000' class='aperas-anchor aperas-id'></a> The file states containment twice, redundantly, for clarity: the `children` array of a container, whose positions are the order, and the `parent` of each child. The load fills the engine's lists from them (see [A file whose `parent` and `children` disagree](#id/BlockNode:00D2PV8GC0001)), and the dump writes both from the engine's lists.
- **The round trip is exact**: <a name='id/BlockNode:00D24N87T0001' class='aperas-anchor aperas-id'></a> Loading the mirror and writing it back returns the files byte for byte, so a flush with nothing changed leaves git clean. Every ordering above exists to keep this true.
  
  - **Values as read**: <a name='id/BlockNode:00E8NBG5P0002' class='aperas-anchor aperas-id'></a> A value must be written as it was read: strings unchanged, integers in their canonical text.
  - **Tests**: <a name='id/BlockNode:00E8NBG5P0003' class='aperas-anchor aperas-id'></a> [The tests](testing.md#id/BlockNode:00D1D5F63R001) cover it.
- **Writers**: <a name='id/BlockNode:00D24N87T0002' class='aperas-anchor aperas-id'></a> Only the service writes the mirror, and a flush rewrites a whole class file. The guard against overwriting a file that changed on disk belongs to the service lifecycle.

### The folder scan <a name='id/BlockNode:00E5B9PJ6R001' class='aperas-anchor aperas-id'></a>

The scan that builds the folder tree skips every dot name, and the file walk differs from it in one case.

- **Dot names are skipped**: <a name='id/BlockNode:00E5B9PJ6R002' class='aperas-anchor aperas-id'></a> The scan that builds the folder tree (`buildFolderTree`, `core/src/folders.ts`) ignores any entry whose name starts with a dot, in every graph, so it never builds a `FolderNode` for `.threads` or any other dot directory.
  
  - **The threads graph**: <a name='id/BlockNode:00E8NBG820002' class='aperas-anchor aperas-id'></a> It has a root of its own, `.threads/artifacts/`, and the scan of its folders starts inside it, so the skip costs it nothing; `aperas tree .threads` shows that `FolderNode`.
- **A behaviour, not a defect**: <a name='id/BlockNode:00E5B9PJ6R003' class='aperas-anchor aperas-id'></a> The skip is meant (see [the issue of the dot-name skip](../issues/core.md#id/BlockNode:00D79JHQ40001), resolved).
- **The file walk differs**: <a name='id/BlockNode:00E5B9PJ6R004' class='aperas-anchor aperas-id'></a> `listArtifactFiles` (`core/src/artifacts.ts`) enters dot directories and skips only dot files, which leaves one case open (see [The folder scan skips every dot name](packaging.md#id/BlockNode:00DBR0SGT8001)).

### The load and the flush <a name='id/BlockNode:00D3CHMYQG002' class='aperas-anchor aperas-id'></a>

The load rejects a repeated `@id` and settles a file whose `parent` and `children` disagree, and a flush is a dump of the engine's records.

- **An `@id` names one document**: <a name='id/BlockNode:00D24N87SR01P' class='aperas-anchor aperas-id'></a> No two documents may share one, and the load rejects a repeat (see [A repeated `@id` at load](#id/BlockNode:00D2PC3ZG8001); [the issue](../issues/core.md#id/BlockNode:00CHXSZ56R001)).
- **A repeated `@id` at load**: <a name='id/BlockNode:00D2PC3ZG8001' class='aperas-anchor aperas-id'></a> The load rejects every document that carries a repeated `@id`, keeps none of them, reports the id, and goes on with the other documents.
- **A file whose `parent` and `children` disagree**: <a name='id/BlockNode:00D2PV8GC0001' class='aperas-anchor aperas-id'></a> The `parent` wins when it and the `children` array of the node's container state different containments. Since it carries no place, the load appends the node at the end of the `children` of the container that its `parent` names, drops its entry from the `children` of the other container, and warns, naming both containers.
  
  - **A `parent` with no document**: <a name='id/BlockNode:00E8NBGAF0001' class='aperas-anchor aperas-id'></a> A `parent` that names an id with no document leaves the node with no container, and the load warns. The load returns that id in a list of its own, together with the ids referenced and never defined that the engine gives (see [Persistence](#id/BlockNode:00D4MZ7DZG001)).
  - **Why the engine does not see it**: <a name='id/BlockNode:00E8NBGAF0002' class='aperas-anchor aperas-id'></a> The engine's `danglingRefs` does not see such an id, because the `parent` that a build supplies is an assertion of the shell and never a stored pair, and a derived entry is not read as a reference.
  - **A node without a `parent`**: <a name='id/BlockNode:00E8NBGAF0003' class='aperas-anchor aperas-id'></a> A node that a container lists and that has no `parent` of its own stays in that container: the list is the source.
- **A flush is a dump**: <a name='id/BlockNode:00D39EAKW0001' class='aperas-anchor aperas-id'></a> The engine aims to keep a node's record close to its document (see [Records follow containment](#id/BlockNode:00D2T5P9Y8001)), so a flush serializes the engine's records of each file and rebuilds nothing from pairs. The aim is not a guarantee, and the dump bridges whatever differs between a record and its document, the orders of the file among it.
  
  - **The sort**: <a name='id/BlockNode:00E8NBGBMR002' class='aperas-anchor aperas-id'></a> The shell sorts the documents of a file and the embedded entries of each set field by id, and writes the children of each container in the order of its list (see [Orders in the mirror](#id/BlockNode:00D24N87SR01G)).
  - **The interval**: <a name='id/BlockNode:00E8NBGBMR003' class='aperas-anchor aperas-id'></a> Each graph is flushed at an interval of its own.
  - **Partitioned files**: <a name='id/BlockNode:00E8NBGBMR004' class='aperas-anchor aperas-id'></a> A flush still writes each class file whole; partitioning the files, so that a flush writes only what changed, comes later, and it changes the mirror's format.
  
  - **The dump cache**: <a name='id/BlockNode:00E87MYT4R001' class='aperas-anchor aperas-id'></a> The shell keeps the serialized text of each document of a file, and a flush serializes again only the documents whose nodes [`observeChanges`](#id/BlockNode:00E87MWY1R001) reported, with their owners, and joins the rest from the cache. The bytes written are those of a dump of every record. The stamp of a written file is the hash of the text just written, with nothing read back, and a flush hashes a file on disk only when its size, times or inode differ from the stamp.

### Lookups by a literal value <a name='id/BlockNode:00D3CHMYQG004' class='aperas-anchor aperas-id'></a>

The shell keeps maps from a literal value to an id, for handles, names and paths, and derives the path of an artifact or a folder from the parent chain.

- **Handles and names**: <a name='id/BlockNode:00D24N87SR01T' class='aperas-anchor aperas-id'></a> A profile's `handle` is unique and a view's `name` is unique among views. The `name` field is shared by profiles and views, so a lookup by name filters the kind. A lookup by `handle` or by `name` is served by a map that the shell adds and keeps, not by the engine (see [Literal fields are properties of the record](#id/BlockNode:00D39DRYB0001)).
- **The shell's map goes to an id**: <a name='id/BlockNode:00D6HT5PP8001' class='aperas-anchor aperas-id'></a> The engine has no map from a literal to a record, and its reads answer for an id (see [Literal fields are properties of the record](#id/BlockNode:00D39DRYB0001)). A literal value leads through the shell's map to an id, and the shell then reads the record from the engine by that id.
- **The path is derived from the parent chain**: <a name='id/BlockNode:00D24N87SR01S' class='aperas-anchor aperas-id'></a> The path of an artifact or a folder is stored nowhere: the Aperas schema keeps no `path`, and a mirror that still stores one is refused at the start, naming `aperas migrate` (see [Deriving the path](#id/BlockNode:00D25698B0001)). It is the chain of the node's `title`s (an artifact's or a folder's is its name, see [The title of an artifact or a folder is its name](#id/BlockNode:00D4RSAZ3G001)) along its parent chain, from the root folder down to the node, and the shell derives it over the engine's reads of `parent` and `title`.
  
  - **The root folder**: <a name='id/BlockNode:00E8NBNKEG002' class='aperas-anchor aperas-id'></a> It is `.`, and its place is the directory that `graph.artifacts` in the configuration names.
  - **A block's path**: <a name='id/BlockNode:00E8NBNKEG003' class='aperas-anchor aperas-id'></a> It is built from its nearest artifact's path and the slugs of the titles above it.
  - **What the path serves**: <a name='id/BlockNode:00E8NBNKEG004' class='aperas-anchor aperas-id'></a> The derived path serves the lookup of a node for a path (ingest, track, project, link integrity, the anchor of reference resolution), the deep path of a block and the tie to the file on disk. The scope test of a node does not need it, since it is the graph the node belongs to (see [Written by graph and kind](#id/BlockNode:00D24N87SR01Y)).
  - **The path map**: <a name='id/BlockNode:00E8NBNKEG005' class='aperas-anchor aperas-id'></a> A lookup by path is served by a map that the shell keeps, holding only the live nodes' ids (see [How a path names one node](#id/BlockNode:00D25686RR001)), keyed by the derived path (see [Literal fields are properties of the record](#id/BlockNode:00D39DRYB0001)).
  - **One node for a path**: <a name='id/BlockNode:00E8NBNKEG006' class='aperas-anchor aperas-id'></a> A path names one node as long as live siblings under one parent have distinct titles.
- **How a path names one node**: <a name='id/BlockNode:00D25686RR001' class='aperas-anchor aperas-id'></a> The path map holds only live nodes' ids, and every lookup by path goes through one primitive, "the live node at this path", with an optional kind and an optional graph, so that the answer does not depend on the order of the store (see [A lookup does not depend on first match](#id/BlockNode:00D24N87SR01H)).
  
  - **While the path is stored**: <a name='id/BlockNode:00E8NBNMMR002' class='aperas-anchor aperas-id'></a> A removed node keeps it, as a tombstone keeps its literal properties (see [Tombstones](#id/BlockNode:00D3CHJXK8000)), so two nodes may hold one path and only one of them is live. The tombstone is never in the map.
  - **Once the path is derived**: <a name='id/BlockNode:00E8NBNMN0000' class='aperas-anchor aperas-id'></a> The path of a tombstone is derived through `formerParent` (see [A removed node leaves its container](#id/BlockNode:00D24N87T000R)), but the tombstone is never in the map.

- **A key held by two live nodes**: <a name='id/BlockNode:00D6J3N65R001' class='aperas-anchor aperas-id'></a> A mirror edited by hand or a failed ingest can hold a key twice among live nodes, though a handle and a view name are unique by design and a path names one node while live siblings have distinct titles (see [How a path names one node](#id/BlockNode:00D25686RR001)). The real mirror has no such repeat today.
  
  - **The map**: <a name='id/BlockNode:00E8NBNNW0002' class='aperas-anchor aperas-id'></a> It keeps every live holder of a key in `compareIds` order and answers the first, so the answer never depends on the order of the store. It lists the keys that have more than one holder, for the load to warn about.
  - **The load**: <a name='id/BlockNode:00E8NBNNW0003' class='aperas-anchor aperas-id'></a> It does not refuse the mirror, and a later write does not win.
  - **A view with a live name**: <a name='id/BlockNode:00E8NBNNW0004' class='aperas-anchor aperas-id'></a> A view created with the name of a live view is refused, as the code refuses it today.

- **The title of an artifact or a folder is its name**: <a name='id/BlockNode:00D4RSAZ3G001' class='aperas-anchor aperas-id'></a> The `title` of an `ArtifactNode` is the name of its file, extension included, and the `title` of a `FolderNode` is the name of its directory (the artifact `design/core.md` is titled `core.md`, and its folder `design`), as [Fields per class](#id/BlockNode:00D24N87SR00M) states.
  
  - **The identity of the path**: <a name='id/BlockNode:00E8NBNQ1R002' class='aperas-anchor aperas-id'></a> It is the identity that [the path derived from the parent chain](#id/BlockNode:00D24N87SR01S) is built from, since that path is the chain of these titles.
  - **Where the shell sets it**: <a name='id/BlockNode:00E8NBNQ1R003' class='aperas-anchor aperas-id'></a> The shell sets the `title` of an artifact or a folder only from that name, never from pushed text: a rename of the file or of the directory is the only change of it.
  - **The engine**: <a name='id/BlockNode:00E8NBNQ1R004' class='aperas-anchor aperas-id'></a> It knows nothing of the rule, since it is the shell's: to the engine `title` is a literal field like another.

- **A path that cannot be derived**: <a name='id/BlockNode:00D4R9VPGR001' class='aperas-anchor aperas-id'></a> The shell refuses to give the path of a node whose parent chain does not reach the root folder. Ingest and project throw "path undeterminable: no parent" when they are asked for it, and the load warns once, listing every such node.
  
  - **Cases**: <a name='id/BlockNode:00E8NBNR88002' class='aperas-anchor aperas-id'></a> `concepts.md`, the one artifact at the root with no parent, is such a case, and it is kept as a test of the refusal. A tombstone whose chain through `formerParent` is broken by a pruned ancestor is another (see [Deriving the path](#id/BlockNode:00D25698B0001)).
- **Deriving the path**: <a name='id/BlockNode:00D25698B0001' class='aperas-anchor aperas-id'></a> Decided (the target on 2026-10-16, the five holes of the removal on 2026-12-06). The target is that the shell takes the path of an artifact or a folder from the parent chain, as [The path is derived from the parent chain](#id/BlockNode:00D24N87SR01S) states, and refuses a path that cannot be derived ([A path that cannot be derived](#id/BlockNode:00D4R9VPGR001)).
  
  - **The root folder**: <a name='id/BlockNode:00E8NBNSE8002' class='aperas-anchor aperas-id'></a> It is marked and not found by lacking a parent, and its place is the directory that the `artifacts` of its mirror's record in `graphs` in the configuration names.
  - **The READMEs**: <a name='id/BlockNode:00E8NBNSE8003' class='aperas-anchor aperas-id'></a> The `README.md` files are not artifacts: the content of a README is the sub-blocks of its folder.
  - **The stored `path`**: <a name='id/BlockNode:00E8NBNSE8004' class='aperas-anchor aperas-id'></a> It is removed by [Batch 16](../planning/core.md#id/BlockNode:00D4RNDQVG001) ([Fields per class](#id/BlockNode:00D24N87SR00M)). The load then refuses a mirror that still stores one and names `aperas migrate`, decided by the user on 2026-12-06, and the five holes that its removal found are decided below.
  
  - **Hole 1, the tracked artifact with no parent**: <a name='id/BlockNode:00E5BY6VBR001' class='aperas-anchor aperas-id'></a> Decided on 2026-10-16. `track` attaches the artifact at once and creates the folder chain, as the creation of a holder does, so the intermediate state never exists, and a file whose chain cannot reach the root is refused. The other ways out, a second stored field that keeps the identity of an unattached node (which defeats removing `path`) and a folder ingest that always follows `track`, are not taken.
  - **Hole 2, the tombstones**: <a name='id/BlockNode:00E5BY72TR001' class='aperas-anchor aperas-id'></a> Decided on 2026-12-06. Every tombstone, a block included, keeps the id of the container it was removed from, so that its path, a block's deep path included, can still be derived.
    
    - **The literal**: <a name='id/BlockNode:00E8NBNTMG002' class='aperas-anchor aperas-id'></a> It is a separate literal, `formerParent`, written when the node is tombstoned, an id string and not a reference, so the rule that a tombstone loses its references and the prune of unreachable tombstones stay as they are.
    - **Live nodes**: <a name='id/BlockNode:00E8NBNTMG003' class='aperas-anchor aperas-id'></a> `parent` of a live node stays the reverse of `children`, and a container still lists live nodes only.
    - **The path of a tombstone**: <a name='id/BlockNode:00E8NBNTMG004' class='aperas-anchor aperas-id'></a> It is derived through `formerParent` and the kept titles, and a chain broken by a pruned ancestor is a path that cannot be derived and is refused. `staleOnDisk` derives the path of a removed file through the chain without reading the stored `path`.
  - **Side effect of hole 2**: <a name='id/BlockNode:00E5BY7A2G001' class='aperas-anchor aperas-id'></a> Recorded, as the user asked, on 2026-12-06. The derived path of a tombstone follows the rename of a live ancestor made after the removal, since the chain is read when the path is asked for and not frozen at the removal.
  - **Hole 3, the thread scope**: <a name='id/BlockNode:00E5BY7J00001' class='aperas-anchor aperas-id'></a> Dropped on 2026-12-06. The scope of a node is the graph it belongs to (`isThreadScoped` is `graphOfId(db, id) === db.threadsGraph`), so no walk over the path is needed, and the hole described the layout from before the threads graph had its own root.
  - **Hole 4, the parentless artifacts**: <a name='id/BlockNode:00E5BY7WCR001' class='aperas-anchor aperas-id'></a> Decided on 2026-12-06. The six `README.md` artifacts are gone, and the mirror holds 49 artifacts (counted on 2026-12-12), all live, none a README. One live artifact has no parent, `concepts.md`, which stays as the test of the refusal.
  - **Hole 5, the root folder**: <a name='id/BlockNode:00E5BY85MR001' class='aperas-anchor aperas-id'></a> Decided on 2026-12-06. A marker defines the root, and "the live folder with no parent" does not, because a folder holder or a ghost folder can lack a parent too. The field and the form of the marker are the batch's to choose.
    
    - **The missing root**: <a name='id/BlockNode:00E5DE2MDG001' class='aperas-anchor aperas-id'></a> Decided on 2026-12-06. A graph that has no marked root folder when `track` attaches its first artifact gets one: `track` makes the root folder, marked `root`, with the title `Artifacts`, as the creation of a holder does for the threads graph, and it refuses only a path that cannot reach the root (an empty, `.` or `..` segment, or a directory segment held by an artifact). `aperas migrate` marks the root of existing graphs.
    - **The explicit `ingest` of a README**: <a name='id/BlockNode:00E5DKGB7R001' class='aperas-anchor aperas-id'></a> Decided on 2026-12-06. A README is the organic part of its folder, absorbed by the folder scan and never an artifact, and `track` leaves it out; `ingest` does the same: `runIngest` drops README paths from the explicit ones and prints the same "absorbed into its FolderNode" line, and the content of the README is still ingested by the folder step. So no README ever makes an `ArtifactNode` with no container, and the refusal of a node whose chain cannot be derived never meets one ([A path that cannot be derived](#id/BlockNode:00D4R9VPGR001)).
  - **The stored path while it is written**: <a name='id/BlockNode:00E5DE4A40001' class='aperas-anchor aperas-id'></a> Decided on 2026-12-06. Until the batch that removes it, `track` and the walk of the folders still write the stored `path`, and the folder step reads it only where the parent chain is broken; every other reader takes the derived path.

## Open points <a name='id/BlockNode:00D24N87T000J' class='aperas-anchor aperas-id'></a>

The questions the design leaves open: the size of the mirror, the search index, the service lifecycle, the project graphs and the views.

- **An invalid id and a non-canonical integer**: <a name='id/BlockNode:00D24N87T000S' class='aperas-anchor aperas-id'></a> The engine refuses an id that fails the grammar (see [Ids](#id/BlockNode:00D24N87SR01N)), which settles the first half; whether it rewrites a non-canonical integer into its canonical form is not decided.
- **Size**: <a name='id/BlockNode:00D24N87T000T' class='aperas-anchor aperas-id'></a> What happens when the mirror outgrows memory, since the engine holds it all and loads it all at start. The answer is deferred until the size is a problem.
- **Secondary index for search**: <a name='id/BlockNode:00D24N87T000V' class='aperas-anchor aperas-id'></a> What pairs with the engine for free-text and pattern search, a hand-built index over the pairs or an embeddable engine.
- **The service lifecycle**: <a name='id/BlockNode:00D24N87T000W' class='aperas-anchor aperas-id'></a> Outside this document. The design of the repository keeps what it states of the service in [Packaging — Design](packaging.md#id/BlockNode:00CDY7PGG0001).
  
  - **The rule for a rejected document**: <a name='id/BlockNode:00E8NBNX2G002' class='aperas-anchor aperas-id'></a> The service refuses to start, a reload refuses to replace the graph, and an explicit start-anyway option lets the user work on the unaffected parts, with a side copy of the raw rejected documents before the first flush overwrites their file ([the rule](packaging.md#id/BlockNode:00D76B1ZTR001)).

- **The project graphs**: <a name='id/BlockNode:00DB294WP0001' class='aperas-anchor aperas-id'></a> The principles are decided; what is open is how the project graphs are listed and found, the migration of the legacy `.state/`, and the home of subject graphs, which are listed in the [Open points of Packaging](packaging.md#id/BlockNode:00DB267YB0001).
  
  - **The graph id**: <a name='id/BlockNode:00E8NBNY80002' class='aperas-anchor aperas-id'></a> It is defined by its mirror, in `aperas.graph.json` ([The graph id](packaging.md#id/BlockNode:00DB269S4G002)).
  - **The settings**: <a name='id/BlockNode:00E8NBNY80003' class='aperas-anchor aperas-id'></a> The settings of a graph are the fields of its record in the project config ([The mirrors of a project](packaging.md#id/BlockNode:00DB386VDG001)).
  - **Threads and views**: <a name='id/BlockNode:00E8NBNY80004' class='aperas-anchor aperas-id'></a> They are two graphs of the project, outside the mirrors ([The project graphs](packaging.md#id/BlockNode:00DB3874N8001)).
- **The name of a captured port view**: <a name='id/BlockNode:00D2T6X3CG001' class='aperas-anchor aperas-id'></a> What the kind of view that captures a port tree (see [Captured port views](#id/BlockNode:00D2T5Z6J0001)) is called. It depends on [The three views and their partitioning](#id/BlockNode:00D9XV0A98001): if the tree view, the port view and the search result view are one kind of view with a field for the semantics, the port view needs no new kind and no new name.

- **The three views and their partitioning**: <a name='id/BlockNode:00D9XV0A98001' class='aperas-anchor aperas-id'></a> Not settled. The user's statement (2026-10-24): the tree view, the port view and the search result view have the same partitioning as the tree view and differ only in semantics.
  
  - **The reading**: <a name='id/BlockNode:00E8NBNZSR002' class='aperas-anchor aperas-id'></a> The reading put to the user, not yet confirmed: a view is a tree of boundary nodes over a set of items, grouped by one partitioning hierarchy, containment (see [A partition hierarchy](#id/BlockNode:00D2T5XBH0001)). What differs between the three is the set the tree is built over: for the tree view all the descendants of a block, for a port view the sources of a reverse bucket (see [Ports](#id/BlockNode:00D2T5VG08001)), for a search result view the hits.
  - **Consequence**: <a name='id/BlockNode:00E8NBNZSR003' class='aperas-anchor aperas-id'></a> For [The name of a captured port view](#id/BlockNode:00D2T6X3CG001): if that reading holds, there is one kind of view with a field for the semantics, and a captured port view is a value of that field and not a new kind.
  - **Questions**: <a name='id/BlockNode:00E8NBNZSR004' class='aperas-anchor aperas-id'></a> Three are open: (1) is that the reading; (2) where the generic partition operation lives, in the engine (the partitioning of the ports) or in the shell; (3) whether the webapp gets a port view and a search view.
  - **The remark of the user**: <a name='id/BlockNode:00E8NBNZSR005' class='aperas-anchor aperas-id'></a> The largest reverse bucket of the real mirror is some dozens, so a small cap tests the function of the partitioning on the real mirror, and it is meaningful in the UI.
  - **What waits**: <a name='id/BlockNode:00E8NBNZSR006' class='aperas-anchor aperas-id'></a> The points are for the user to discuss later, and the ports of [Batch 14](../planning/core.md#id/BlockNode:00D3XQQ2W0019) wait for this point.
