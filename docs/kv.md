# Reading rows by id, without SQL

A row written with SQL is stored under the key `<table>/r/<rowid>`, and you
can read that key directly. A key-value read returns one row by its id with no
parsing, no planning, no prepared-statement lookup, and no result set.

It reads the same data SQL writes: there is one store and one copy of each row.
Use SQL to change data ([sql.md](sql.md)), and use these reads to fetch a row
whose id you already have, as a request handler usually does.

## One table, read repeatedly

`Plans::new()` creates a cache. `cache.row_json` looks up the table once and
reads every later row straight from the store.

```gossamer
use terndb::engine::cache::Plans

let mut db = engine::open("/var/lib/users", read_only: true)?
let mut cache = Plans::new()

let row = cache.row_json(&mut db, "users", 1)?
// {"id":1,"name":"ada","email":"ada@example.com","score":9.5,"active":true}

if row.len() == 0 { /* no such row */ }
```

An empty string means the row does not exist. A row always starts with `{`,
so the two cannot be confused.

### Through a prepared statement

A `SELECT ... WHERE rowid = ?` is recognised as a keyed read and takes the same
fast path, returning the columns the statement selects:

```gossamer
let mut plan = engine::plan::prepare(&mut db, "SELECT * FROM users WHERE rowid = ?")?

let json = plan.read_json(&mut db, 1)?
```

`read_json` returns JSON; `read_row` returns the typed values instead, into a
buffer you keep and reuse:

```gossamer
let mut vals: Vec<codec::Value> = #[]
if plan.read_row(&mut db, 1, &mut vals)? {
    println("{}", vals[0])   // ada
}
```

`read_json_into` writes into a `String` you keep and returns whether the row
exists, so a loop over many rows stops allocating once the buffer is big enough
for a row:

```gossamer
let mut body = String::with_capacity(256)
for id in 1..1000 {
    body.clear()
    if plan.read_json_into(&mut db, id, &mut body)? {
        println("{}", body)
    }
}
```

`plan.read_bytes(&mut db, id)` returns the encoded record as a `kv::Read`, for
code that decodes it itself. These methods only accept a statement that one read
can satisfy: `read_row`, `read_json`, and `read_json_into` reject a statement that
would need a scan instead of quietly scanning.

### Straight at the store

Below the engine, `kv` reads a row by table id and row id:

```gossamer
let tid = kv::rows::table_id(&mut db.store, "users")
match kv::rows::read(&mut db.store, tid, 1) {
    kv::Read::Value(bytes) => { /* the encoded row */ }
    kv::Read::Absent => { /* not there */ }
    kv::Read::Fault(why) => { /* the store holds it and cannot produce it */ }
}

kv::rows::count(&mut db.store, tid)      // live rows
kv::rows::holds(&mut db.store, tid, 1)   // without reading the value
kv::rows::last_id(&mut db.store, tid)    // the highest id ever assigned
```

A read returns `Absent` for a row that does not exist, and `Fault` for a row
that exists but cannot be read, such as a record that fails its checksum or a
data file that will not open. `cache.row_json` and `SELECT` report faults the
same way, so a damaged row is never mistaken for a missing one.

`kv` is also a general key-value store for data that is not a table row:
`db.store.put`, `.get`, `.delete`, `.contains`, `.len`, and `kv::scan::pairs` /
`kv::scan::keys` over a key prefix. Rows and plain keys share one log, one index
and one commit, so a batch between `kv::batch::begin` and `kv::batch::commit`
covers both.

## Why it is fast

Rows are indexed by row id in a dense `Vec`, three words per row, so a keyed
read builds no key and computes no hash. A store keeps as many sealed
generations in memory as its budget allows (`Engine::set_resident_budget`,
64 MiB by default), and a row in memory is rendered straight from the buffer,
with no disk read and no copy. A row on disk takes one read, checked against
its checksum. A scan over a whole table reads the log a block at a time, and
compaction stores each table in `rowid` order so those blocks are contiguous.

`benchmarks/` measures the cost of the SQL layer on the same store: `gos-sql`
serves a request with a `SELECT`, `gos-kv` with a keyed read, and the
difference between them is the SQL layer.
