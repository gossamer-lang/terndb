# Examples

Four Gossamer programs. Each is a separate project that uses the library as a
path dependency:

```toml
[dependencies]
"terndb.db/terndb" = { path = "../.." }
```

Run one from its directory. With no argument it uses a temporary directory and
deletes it at the end; with a path it keeps the store there so you can open it
again.

```sh
cd examples/crud && gos run
cd examples/crud && gos run . /tmp/users
```

| Example | What it shows |
|---|---|
| [crud](crud) | `CREATE TABLE`, `CREATE INDEX`, `INSERT`, `SELECT`, `UPDATE`, `DELETE`, `COMPACT`, and reopening the store to show the writes are there |
| [sql-read](sql-read) | four ways to read: parsed each time, with bound values, prepared once, and cached by shape |
| [kv-read](kv-read) | one row by id: through the plan cache, through a prepared `WHERE rowid = ?`, and directly from the store |
| [sql-driver](sql-driver) | terndb through `std::database::sql`: bound values, `last_insert_id`, a unique column, `ALTER TABLE`, a transaction, and a rollback |

`scripts/check-examples.sh` formats, checks and runs all four; CI runs it with
the tests.

## crud

Every terndb statement is a transaction. This example follows the usual order
for building a table: create it, index a column for `WHERE`, insert rows with
literal and bound values, read, update, delete, compact, and reopen the
directory to show that committed writes survived.

One bound `INSERT` writes a name that looks like a SQL injection. It is stored
and read back as an ordinary name, because a bound value is never parsed as
SQL.

## sql-read

The same rows read four ways, which differ only in when the statement is parsed
and planned:

- `db.exec` parses and plans the statement each time. This is what the CLI
  does, and what a program running a statement once should do.
- `db.exec_args` fills a statement's `?` placeholders from the values you pass,
  in order.
- `engine::plan::prepare` builds the whole plan once (table, columns, order,
  limit, and each comparison's column), and `plan.run` only reads.
- `Plans::new` creates a cache, and `cache.exec` reduces a statement to its
  shape, so three statements that differ only in a literal share one plan.

It also shows what each layer refuses: a `run` with the wrong number of
arguments, and a `prepare` of a statement that is not a `SELECT`.

## kv-read

A row written with SQL is stored under the key `<table>/r/<rowid>`, which can
be read directly. The example reads the same rows three ways:

- `cache.row_json` looks up the table once and renders every later row straight
  from the store.
- `engine::plan::prepare` on a `SELECT ... WHERE rowid = ?` is recognised as a
  keyed read: `read_json` returns JSON, `read_row` fills your buffer with typed
  values, and `read_bytes` returns the encoded record. A statement that would
  need a scan is refused instead of scanning.
- `kv::rows` reads a row by table id and row id, and returns `Value`, `Absent`
  or `Fault`. These are distinct: a record that exists but cannot be read is a
  fault, not a missing row.

It ends by using `kv` as a plain key-value store for data that is not a table
row. Rows and plain keys share one log, one index and one commit.
