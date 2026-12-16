# Tern DB

[![CI](https://github.com/gossamer-lang/terndb/actions/workflows/ci.yml/badge.svg)](https://github.com/gossamer-lang/terndb/actions/workflows/ci.yml)

A small database that lives inside your program. You talk to it with simple
SQL, and it saves everything to a folder on disk. There is no separate server
to install or run. Written in [Gossamer](https://github.com/gossamer-lang/gossamer).

```sql
CREATE TABLE IF NOT EXISTS users (name TEXT, email TEXT, score FLOAT, active BOOL)
INSERT INTO users VALUES ('ada', 'ada@example.com', 1.5, true)
SELECT name, score FROM users WHERE name = 'ada'
```

## Use it from a program

Add it as a dependency in `project.toml`:

```toml
[dependencies]
"terndb.db/terndb" = { git = "https://github.com/gossamer-lang/terndb", tag = "v0.5.0" }
```

```gossamer
use terndb::codec::Value
use terndb::engine

let mut db = engine::open("data")?
db.exec("CREATE TABLE IF NOT EXISTS users (name TEXT, email TEXT, score FLOAT, active BOOL)")?

// `?` placeholders keep user input out of the SQL text.
db.exec_args("INSERT INTO users VALUES (?, ?, ?, ?)", #[
    Value::text("ada")
    Value::text("ada@example.com")
    Value::float(1.5)
    Value::bool(true)
])?

let result = db.exec("SELECT name, score FROM users WHERE name = 'ada'")?
```

## Use it through `std::database::sql`

terndb registers as a driver for Gossamer's standard SQL interface, under the
name `terndb`, with the folder as its URL:

```gossamer
use std::database::sql
use terndb::driver

driver::register()
let mut db = sql::open(driver::NAME, "data")?
db.execute("INSERT INTO users VALUES (?, ?, ?, ?)", [
    sql::Value::Text("ada"), sql::Value::Text("ada@example.com")
    sql::Value::Float(1.5), sql::Value::Bool(true)
])?
let id = db.last_insert_id()
```

All connections a program opens to one folder share one engine. A
transaction (`db.begin()`) blocks other connections until it ends. Each
statement in it sees the earlier ones; `commit` makes them all durable
together, and `rollback`, or a crash before the commit, undoes all of them. A
`DATETIME` comes back as RFC 3339 text. Binary values are refused, since
terndb has no binary column type.

## Use it from a terminal

```sh
gos build --release                      # builds target/release/terndb

terndb exec  <dir> "<sql>"...            # run statements and print the results
terndb shell <dir>                       # type statements one per line
terndb bench <dir> [keys] [size]         # measure read speed (use an empty folder)
```

## What SQL it understands

- `CREATE TABLE`, `DROP TABLE`, `CREATE INDEX`, `DROP INDEX`
- `CREATE TABLE t (id INT64 PRIMARY KEY, ...)`: `id` is the row id. An `INSERT`
  that leaves it out gets the next id, `SELECT`, `WHERE` and `ORDER BY` read it
  like any column, and `last_insert_id()` returns it
- `CREATE UNIQUE INDEX ON t (a, b)` and `DROP UNIQUE INDEX`: no two rows can
  have the same values in those columns (rows with NULL there are not checked)
- `NOT NULL` and `REFERENCES p [(col)] [ON DELETE RESTRICT | CASCADE | SET NULL]`
  on a column: the value refers to a row of `p` by its primary key, or by the
  given column. Deleting a referenced row is refused (`RESTRICT`), deletes the
  referring rows too (`CASCADE`), or clears their reference (`SET NULL`)
- `ALTER TABLE t ADD COLUMN c TYPE` (NULL in existing rows) and
  `ALTER TABLE t DROP COLUMN c`
- `INSERT`, `UPDATE`, `DELETE`
- `SELECT` with `*` or named columns, `COUNT(*)`, `WHERE`, `ORDER BY`, `LIMIT`, `OFFSET`
- `COMPACT` to reclaim disk space

`WHERE` compares columns with `=`, `!=`, `<`, `>`, `<=`, `>=`, `LIKE` and
`ILIKE`, joined by `AND`; comparisons joined by `OR` go in parentheses:
`WHERE active = true AND (name ILIKE '%ann%' OR email ILIKE '%ann%')`.
Column types are `TEXT`, `BOOL`, `INT8`, `INT16`, `INT32`, `INT64`, `FLOAT32`,
`FLOAT64` and `DATETIME`. Common aliases such as `INT`, `FLOAT` and `VARCHAR`
also work.

Not supported: joins and subqueries.

## Guarantees

- **Each statement is all-or-nothing.** It either fully saves or leaves no trace.
- **Saved means saved.** By default, a statement reports success only after its
  data is on disk.
- **Damage is detected.** Every record carries a checksum, and a record that
  fails it is reported as an error, never silently returned as missing.
- **One writer at a time.** A program writing to a folder locks it. Other
  programs can still open it read-only, and see the data as it was when they
  opened it.

## How it works

New data is always added to the end of a log file, never written over. An
in-memory index remembers where each row sits in that log, so reading a row
takes at most one disk read. Once half the log is old, replaced data, it is
compacted automatically.

## More

- [docs/sql.md](docs/sql.md) - the SQL guide, from a program and from the terminal
- [docs/kv.md](docs/kv.md) - reading a row directly by its id, without SQL
- [examples/](examples) - four runnable programs
- [benchmarks/](benchmarks) - performance measurements
