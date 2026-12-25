# RecursiveQueueReceipt

[配布ZIPをダウンロード](./RecursiveQueueReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


日本語（配布ZIP内: `README.ja.md`）

Free offline CLI for reviewing a bounded SQLite recursive common table
expression (CTE) traversal before changing queue priority, duplicate handling,
depth cap, LIMIT or OFFSET. It compares exact output rows and occurrence
counts on synthetic or explicitly supplied small graph contracts, searches
only authorized settings, and emits a verified SQL witness.

## Why

An organization hierarchy, component reference graph or catalogue dependency
walk may contain converging paths, multiple roots and cycles. Changing
UNION ALL to UNION does not necessarily remove repeated *nodes* when the
recursive row includes a depth column. The same node at different depths is
a different row. OFFSET suppresses rows from the result but those rows
still participate in the recursive step; it is not a way to skip expanding
the root. LIMIT inside the recursive CTE bounds the recursive output.
Changing recursive ORDER BY can change which rows fall into that window.

For example, use root 0 with edges 0→1, 0→2, 1→3 and 2→3.
Breadth-priority, UNION ALL, depth cap 3 gives the rows
(0,0), (1,1), (2,1), (3,2), (3,2). UNION retains one (3,2).
With OFFSET 1 and LIMIT 2, breadth-priority returns (1,1), (2,1),
while depth-priority returns (1,1), (3,2). Root 0 was not emitted but
was expanded. Compare the provided diamond/offset examples.

This tool does not assume that equal totals, equal sets, equal row bags
and equal stream order are interchangeable. It records all those
diagnostics and lets you choose the real requirement.

## Run

Python 3.10+ standard library only. No packages, external service, real
database or network are used. The native witness uses the installed Python
sqlite3 module with SQLite 3.46.1 or 3.55.0. Other versions are refused by
the native witness because the observed stream is version-scoped.

    python recursive_queue.py plan examples/breadth-depth-window/contract.json --output proposal.json
    python recursive_queue.py check examples/breadth-depth-window/contract.json proposal.json --sql witness.sql
    python native_check.py examples/breadth-depth-window/contract.json proposal.json

plan prints a JSON receipt and creates a new proposal only if feasible.
check re-runs the full finite optimization, verifies exact canonical
proposal equality and optionally exports its parameterized query.
native_check executes actual recursive CTEs and a separate SQL aggregate
consumer in in-memory SQLite databases for old/candidate/repair. It also
checks reversed insertion order and reverse_unordered_selects on the same
synthetic graph. Omit the proposal to observe old/candidate only, including
hold cases.

Exit codes: 0 ready/checked/native match; 1 invalid input, I/O or native
failure; 2 hold (plan only). Output paths must be new. Existing files and
symlinks are not overwritten.

## Input

Each contract contains exactly profile, old, candidate, allowed, observe,
scenarios. Use the 36 complete JSON examples to get started.

- profile: sqlite-recursive-queue-3.46.1-3.55.0-v1
- old / candidate: exactly order, union, max_depth, limit, offset
- order: breadth (depth ASC, node ASC) or depth (depth DESC, node ASC)
- union: all (UNION ALL) or distinct_row (UNION on the full node/depth row)
- max_depth: integer 0..6. Roots have depth 0. Every recursive expansion
  increments depth by one and may not extend a row at the cap.
- limit: -1 (unlimited under depth cap), 0 (empty output), or 1..256
- offset: integer 0..256
- allowed: same five fields, each a list of 1–8 unique valid choices,
  including the candidate's setting
- observe: stream, row_bag, node_counts or node_set
- scenarios: 1–12 objects, each exactly id, nodes, roots, edges.
  nodes is 1–12 objects {"id":0,"weight":3} with unique integer IDs 0..99
  and integer weights -1000..1000. roots is 1–4 distinct existing node IDs.
  edges is an array of 0–36 distinct directed [source,destination] pairs
  referencing existing nodes, with maximum out-degree 3. Self loops and
  other cycles are allowed because max_depth is mandatory. Scenario IDs
  are unique 1–32 ASCII characters beginning with a letter, followed by
  letters/digits/underscore/hyphen.

Example settings:

    {"order":"breadth","union":"distinct_row","max_depth":3,
     "limit":2,"offset":1}

Graph scenarios are identical on both sides; only the finite query
settings may vary. JSON is UTF-8, maximum 256,000 bytes, exact fields,
no duplicate keys or nonfinite values. Grid capped at 4096. A further
conservative work bound (grid times summed maximum possible emitted rows,
estimated from roots, maximum out-degree, depth and limit) must not exceed
5,000,000. All numeric values are bounded integers; no arbitrary SQL input,
file paths or real database access.

## CTE and observation rules

Generated query shape (example breadth + UNION):

    WITH RECURSIVE walk(node,depth) AS (
      SELECT node,0 FROM roots
      UNION
      SELECT edges.dst,walk.depth+1 FROM walk JOIN edges ON edges.src=walk.node
      WHERE walk.depth < :cap
      ORDER BY 2 ASC,1 ASC
      LIMIT :lim OFFSET :off
    )
    SELECT node,depth FROM walk;

The fixed schema is:

    CREATE TABLE nodes(node INTEGER PRIMARY KEY,weight INTEGER NOT NULL);
    CREATE TABLE roots(node INTEGER PRIMARY KEY);
    CREATE TABLE edges(src INTEGER,dst INTEGER,PRIMARY KEY(src,dst)) WITHOUT ROWID;

The proposal contains parameter bindings cap/lim/off and the aggregate
query. Query text is generated only from validated enum choices; limit,
offset and cap are bound parameters. Do not interpret the witness as a patch
to arbitrary SQL or execute it against a different schema without review.

Queue priority is depth ASC or DESC, then integer node ASC. Duplicate
node/depth rows have identical continuation and no hidden path identity.
This is a depth-priority queue, not a general graph DFS algorithm.
UNION checks full rows ever enqueued; it does not trim all repetitions of
the same node. For the supported row shape it is not a cycle breaker.
The depth cap always bounds both modes.

The recursive ORDER BY controls extraction from SQLite's queue. The exact
sequence reported by the direct outer SELECT is an **observed stream**
on the two tested engines, not a portable guarantee of relational result
order: an outer SELECT without its own ORDER BY has no general order
guarantee. Such a stream can be tested against the provided implementation,
but do not rely on it across query changes, platforms or database versions.
For a consumer that uses sets or counts, select an appropriate order-free
observation. An outer ORDER BY would sort emitted rows but would not change
which rows the recursive LIMIT/OFFSET selects.

| Observe | Required equality in every scenario |
|---|---|
| stream | Exact sequence of (node,depth) rows |
| row_bag | All (node,depth) rows and their multiplicities, regardless of sequence |
| node_counts | Counts per node, ignoring depth and order |
| node_set | Distinct emitted node IDs, ignoring counts, depth and order |

Receipts always include rows, row/node multiplicities, emitted count,
distinct nodes, weighted sums by occurrence and by distinct node, lost/gained
rows, per-node delta and weighted delta. Equality of weighted sums can hide
different nodes and repeated counts. Weight is only a diagnostic integer
supplied with the graph; it is not a component-quantity model or finance tool.
No aggregate-only equality policy is offered.

For a given (order,union,max_depth), the model generates the entire bounded
queue extraction stream once. Skipped rows still expand, and LIMIT stops
after emitted rows, so the emitted sequence is the contiguous slice
full[offset:offset+limit] (or full[offset:] for -1). LIMIT 0 always returns
empty. The model caches the unlimited stream and slices for each permitted
window, rather than re-traversing the same bounded graph. Prefix/tail counts
and potential_nodes_not_emitted are **conceptual diagnostics relative to
that complete capped stream**; they are not counts of actual internal SQL
queue contents or executed steps. In particular, LIMIT 0 need not process
the conceptual offset prefix.

The optimizer enumerates all allowed settings that preserve the selected
observation in every graph. Cost is one per field changed from the candidate.
Minimum cost wins; ties compare the setting tuple (order,union,max_depth,
limit,offset) lexicographically, strings lexically and integers numerically.
Reports include authorized, feasible and optimal counts and the number of
actual cached streams. No repair => hold. SHA-256 binds canonical JSON
for exact deterministic rechecking, not an electronic signature.

Use by transcribing the intended bounded query shape and small representative
graphs including convergence, cycles, multiple roots, boundary limits and
offsets. Choose your actual observation policy and explicitly allowed settings.
Review unselected differences and separately validate the real application
before applying any proposed settings.

## Scope

A single recursive CTE, one nonrecursive SELECT (roots), one recursive
SELECT (edge join), exactly two non-null integer output columns, explicit
recursive priority on depth/node, no negative offset, bounded unconditional
depth cap, small fixed directed graph, no duplicate edges, fixed integer
weights. No path identity, shortest-path or graph-global visited-node
algorithm, recursive UNION on different columns, arbitrary SQL parsing,
external SQLite file, custom collations/types, NULL, nondeterminism,
outer WHERE or JOIN except the fixed aggregate witness, outer ORDER BY,
transactions over live data, window functions, multiple recursive branches,
performance benchmark for real workloads, cross-engine guarantee, real
business data, demand or patent claims.

## Official sources and distinction

- SQLite [WITH clause](https://www.sqlite.org/lang_with.html), sections 3
  and 3.4: recursion queue, UNION/UNION ALL duplicate semantics, LIMIT/OFFSET
  and depth-priority extraction.
- SQLite [SELECT reference](https://www.sqlite.org/lang_select.html),
  ORDER BY: relational ordering boundary.
- SQLite version-tagged source [3.46.1](https://raw.githubusercontent.com/sqlite/sqlite/version-3.46.1/src/select.c)
  and [3.55.0](https://raw.githubusercontent.com/sqlite/sqlite/version-3.55.0/src/select.c),
  generateWithRecursiveQuery: queue/seen-table processing, offset skip and
  limit accounting. Source and actual installed engine behavior were
  inspected. No SQLite source is copied into this project.
- Existing SQL recursive CTEs and ordinary database unit tests are the
  authoritative execution mechanisms. This tool adds comparable window
  evidence across fixed graphs, explicit interpretation policies, finite
  minimum setting repair and a reproducible native SQL/aggregate witness.
- Portfolio screening found FindTraversalReceipt (GNU find traversal),
  QueueFolio/TillQueue (unrelated queue tools), and QueryBindingReceipt
  (query binding). RecursiveQueueReceipt instead targets SQLite recursive
  queue priority, full-row deduplication and window slicing.

## Verification

The independent oracle uses a list queue with direct extraction, tracks every
enqueued row for UNION, consumes OFFSET while expanding skipped rows, and
stops at the LIMIT. It does not use the application's heap/full-stream
cache. Full Cartesian enumeration checks the optimal settings/counts across
152 contracts and 307 small graphs. Dense windows exercise all directed
graphs on two and three nodes (self-loops included). All two-node dense
cases and all random/curated grid scenarios run actual SQLite CTE and
aggregate consumers. The 36 example packs execute the public CLI, SQL
export, native queries and reverse-unordered-selects cross-check.

    python -B tests/oracle.py
    python -B tests/oracle.py --pure
    python -B tests/guards.py

Regenerate examples in a fresh extraction:

    mv examples examples-original
    python -B tests/fixtures.py
    diff -r examples-original examples

Reports in verification/ are deterministic. Linux Python 3.12/SQLite
3.55.0 and Python 3.13/SQLite 3.46.1 tested. All examples are synthetic.
MIT license.
