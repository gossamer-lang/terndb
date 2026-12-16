# terndb benchmarks

Two benchmarks over the same seeded dataset, so the numbers are comparable.

- **`./run.sh`** measures concurrent reads through one GET endpoint, **over
  HTTP**, with the store embedded in the web server's process (terndb only
  runs embedded).
- **`./embedded.sh`** measures the same keyed read with **no HTTP**: one thread
  calling the store it links, in a loop. It shows what the read itself costs
  without the web layer.

## What every server implements

- `GET /user/{id}` -> `200` with
  `{"id":1,"name":"user-1","email":"user-1@example.com","score":1.5,"active":true}`,
  or `404` with `{"error":"not found"}`.
- `GET /health` -> `200 ok`, used to wait until the server is ready.
- The dataset is `N` rows with ids `1..N`, seeded the same way everywhere.
  There is one store per engine (`bench.sqlite`, `bench.terndb`, `bench.redb`,
  `bench.rocksdb`, `bench.lmdb`, `bench.pogreb`, `bench.bbolt`), and all the
  terndb servers read the same `bench.terndb`, whether through a `SELECT` or a
  keyed get.
- Every stack looks up the row by primary key: `rowid` for terndb, the
  `INTEGER PRIMARY KEY` for SQLite, and the key for redb, RocksDB, LMDB,
  pogreb, and bbolt. No server scans, so the benchmark measures reads, not a
  missing index.

## Target names

Every target is named in the same order:

```
<language>-<tool>-<deployment>-<query>[-<variant>]

gos-terndb-embedded-kv           Gos terndb Embedded: KV
rust-sqlite-embedded-sql         Rust SQLite Embedded: SQL
rust-redb-embedded-kv-typed      Rust redb (typed) Embedded: KV
gos-terndb-embedded-sql-gos-run  Gos terndb (gos run) Embedded: SQL
```

- **language**: `gos`, `rust`, `go`, `python`, `cpp`, `c`.
- **tool**: the store: `terndb`, `sqlite`, `redb`, `rocksdb`, `lmdb`, `pogreb`, `bbolt`.
- **deployment**: `embedded`, the store inside the caller's process.
- **query**: `kv`, a row read by id, or `sql`, a row read through a statement.
- **variant**: the same read under another condition: `gos-run` for
  `gos run` (the bytecode VM, from source), and `typed` for redb storing typed
  columns instead of finished JSON.

`ONLY=` takes these ids, the logs and `results.json` use them as keys, and
every chart label comes from the id, so a target has the same name everywhere.

## What is compared over HTTP

Every stack runs the same deployment: the store inside the web server's process
(`web-embedded-db-*`). The targets are `gos-terndb-embedded-sql`,
`gos-terndb-embedded-kv`, `rust-redb-embedded-kv`, `c-lmdb-embedded-kv`,
`cpp-rocksdb-embedded-kv`, `go-pogreb-embedded-kv`, `go-bbolt-embedded-kv`,
`rust-sqlite-embedded-sql`, `go-sqlite-embedded-sql`,
`python-sqlite-embedded-sql`, and the two terndb servers again under `gos run`
(`gos-terndb-embedded-sql-gos-run`, `gos-terndb-embedded-kv-gos-run`).

The terndb targets read the same store and the same bytes: the row stored under
`users/r/<id>`, decoded and rendered on each request. The `kv` target skips the
SQL layer (no parse, no plan, no prepared-statement lookup), so the difference
between the two is the cost of that layer.

redb, RocksDB, LMDB, pogreb, and bbolt store data the way a key-value store
usually does: each row's finished JSON under its id, returned as is. They do no
row decoding, so keep that in mind when comparing them with
`gos-terndb-embedded-kv`: the comparison is of key-value reads, not of equal
amounts of work.

RocksDB is the C++ LSM store, used from C++ with its default options: the row's
JSON under an 8-byte big-endian key, one `Get` per request, and the store opened
read-only, as the terndb servers open theirs. The HTTP server is cpp-httplib
with one worker per hardware thread. Both are fetched at pinned tags and built
by CMake with the target, so a run needs a C++20 compiler and CMake but nothing
installed system-wide. The first build compiles RocksDB and takes several
minutes.

LMDB is the C memory-mapped B+tree store, used from C: the row's JSON under the
same 8-byte big-endian key, a read transaction per request (as redb takes a
snapshot per request), and the environment opened read-only. The HTTP server is
CivetWeb with one worker per hardware thread. LMDB and CivetWeb are fetched at
pinned tags and compiled by CMake with the target.

pogreb is a Go store with a hash index over an append-only log, used from Go
through `net/http`: the row's JSON under the same 8-byte big-endian key, one
`Get` per request, which returns a copy of the value.

bbolt is etcd's B+tree store for Go, used from Go through `net/http`: the row's
JSON under the same key in a `users` bucket, a read transaction per request (as
redb takes a snapshot per request), the value copied out before the transaction
ends, and the file opened read-only.

## What is compared without HTTP (`query-only-*`)

`./embedded.sh` links each store into a single-threaded program that reads a
row by primary key over and over for a fixed time. `run.sh` seeds the stores, so
run it first; `embedded.sh` reads the same dataset instead of creating its own.
There is no socket, web framework, or load generator involved, so the number is
just the read and the JSON rendering.

Ten targets, each rendering the same 90-byte row and reporting queries per
second and peak resident memory:

- `gos-terndb-embedded-sql`: a prepared `SELECT ... WHERE rowid = ?`.
- `gos-terndb-embedded-kv`: the keyed get, with no SQL layer.
- `rust-sqlite-embedded-sql`: rusqlite, one prepared statement.
- `go-sqlite-embedded-sql`: `database/sql` over the pure-Go driver, one
  prepared statement, one connection.
- `rust-redb-embedded-kv`: a read snapshot per query, as its HTTP server takes
  per request, with the stored text copied into an owned `String` so it returns
  the same thing as the others.
- `rust-redb-embedded-kv-typed`: the same store doing what the SQL stores do:
  four typed columns in a second table, decoded and rendered per query.
- `cpp-rocksdb-embedded-kv`: one `Get` per query into an owned `std::string`,
  as its HTTP server does per request.
- `c-lmdb-embedded-kv`: a read transaction per query, with the row copied from
  the map into a buffer, as the others return an owned string.
- `go-pogreb-embedded-kv`: one `Get` per query, which returns a copy of the
  stored value.
- `go-bbolt-embedded-kv`: a read transaction per query, with the value copied
  into a slice.

The typed target seeds its table into the same file and runs after
`rust-redb-embedded-kv`, so the plain target is measured against the store as
it was seeded.

### Why redb's number is so much larger

redb serves far more queries per second than the SQLite stores because of what
it stores, not how fast it reads. Its table holds each row's **finished JSON**
under the row's id, so a query is a B-tree lookup in its page cache followed by
returning bytes that are already the response. It never calls the kernel, never
checks a record, and never formats a value. `rust-redb-embedded-kv-typed` is the
same engine doing the decoding and rendering, and is the fair comparison for a
SQL store: terndb serves 3 474 022 queries a second to its 1 804 314.

The SQL stores do more work. `gos-terndb-embedded-sql`,
`rust-sqlite-embedded-sql` and `go-sqlite-embedded-sql` store four typed
columns, and every query reads them, checks them, and formats the JSON, including
the float, the most expensive field to format. terndb also does one disk read
per row, where redb and SQLite read from their own cache.

So the result does not mean redb does the same work faster: a store that keeps
the finished response beats one that builds it, and that is the trade-off between
the two designs. For a like-for-like number, compare `gos-terndb-embedded-sql`
with `rust-sqlite-embedded-sql`, which both decode typed columns and render
them; compare it with `gos-terndb-embedded-kv` to see the cost of the SQL layer.

Every target reads the same id sequence, `(i * 2654435761) % rows + 1`, so each
decodes the same rows in the same order and none gets an easier access pattern.
Each runs eight warmup batches before timing starts, and each reports the number
of JSON bytes it returned. The counts match exactly across all targets, which
shows they all did the same work.

## Running

```sh
./run.sh                 # everything over HTTP, default 50000 rows
ROWS=200000 ./run.sh     # a larger dataset
ONLY=gos-terndb-embedded-kv,rust-redb-embedded-kv ./run.sh

./embedded.sh            # the same dataset, no HTTP
```

`DATA=` and `RESULTS=` set where the stores and results are written, so a short
run can check the scripts without touching the dataset and the recorded
numbers:

```sh
DATA=/tmp/bench RESULTS=/tmp/bench/results.json ROWS=2000 SECONDS_PER=1 ./run.sh
```

They write `results.json` and `embedded.json` and print a summary. Then:

```sh
uv run chart.py results.json
```

writes five charts and `charts/index.html`, which shows them above a table of
every measurement:

- `web-embedded-db-{response-rate,cpu,memory}`: a web server with the store in
  its process.
- `query-only-{queries,memory}`: no web layer, just one thread reading the store
  it links.

Each read path keeps one colour in every chart, and a variant uses that colour
with hatching. The palette has eight colours, so the Go stores after the first
share Go's colour with a pattern: dots for pogreb, lines for bbolt.

## Which numbers to read

An HTTP target has three numbers and a no-HTTP target two. Nothing else is
reported, because nothing else decides between two stores.

**Response rate** is what the deployment serves. Read it with the next column:
the load generator is Go's standard `http.Client`, driven by `WORKERS`
goroutines on the same machine as the server, and it tops out at a little over
200 000 requests per second. Any target at or near that number is limited by the
client, not by itself; a Gossamer server whose handler returns a constant body
reaches the same rate as one that reads a row.

**CPU per request** tells apart the targets the response rate cannot. It is the
CPU time the server's processes spent per request served, from `utime + stime`
before and after the measured window. `WORKERS=32 ./run.sh` pushes the client
harder if you want to see where the spare capacity goes; the ranking by CPU per
request stays the same.

**Memory** is the peak resident set of the whole process tree, from the
kernel's high-water mark. That is one process, since the web server holds the
store. The no-HTTP benchmark reports the same for its one process, which shows
what the store costs on its own.

**Queries per second** is the no-HTTP rate: one thread, no socket, no HTTP.

Each target's resident memory is also sampled before and after the load, and the
load runs twice so a filling cache is not mistaken for a leak: the first run fills
the caches, and the second is the one reported. A target that still grows by more
than `LEAK_LIMIT_BYTES` (8) bytes per request in the second run is recorded as a
failure and marked `LEAKING`, because its other numbers describe a process that
cannot run for long. This is a check on the measurement, not a ranking.

## Reading the results

- The no-HTTP benchmark uses one thread on purpose: it measures the cost per
  query, not peak throughput, which would mostly measure this machine's core
  count. Read it alongside `cpu_us_per_request` from the HTTP run, which
  measures the same cost from the other side.
- redb takes a read snapshot per query, as its HTTP server does. A program that
  kept one snapshot for many reads would see a fixed view and pay less, but that
  is a different behaviour, not a faster one.
- Everything runs on one machine, so the client and the servers compete for
  cores. The load generator uses fewer workers than the machine has cores, which
  is why the response rates tie at the top and the CPU numbers do not.
- Page caches are warm by the time measuring starts; this measures the code, not
  the disk.
- SQLite runs with WAL and a handle per connection, its fastest read setup.
- Every SQL server prepares its statement once: `prepare_cached` for rusqlite
  and a prepared statement for terndb. Parsing on every request used to take
  about 34 us of the 41 us each request spent outside HTTP.
