# CRUD with SQL

Every write to terndb is a SQL statement, and every statement is a
transaction: it applies completely or not at all, its types are checked before
anything is written, and its data is synced to disk before it reports success.
There is one writer and any number of readers; see
[what a statement guarantees](#what-a-statement-guarantees).

You can run statements from the embedded library or from the CLI built on it.
The store runs inside the process that opens it; there is no server.

## The table

```sql
CREATE TABLE users (name TEXT, email TEXT, score FLOAT, active BOOL)
CREATE INDEX ON users (name)
```

`CREATE TABLE IF NOT EXISTS` and `CREATE INDEX IF NOT EXISTS` succeed when the
table or index already exists, so a program can declare its schema every time
it opens. `DROP TABLE users` removes a table, its rows and its indexes in one
commit, and `DROP INDEX ON users (name)` removes an index and keeps the rows.
Both accept `IF EXISTS`.

Types: `TEXT` `BOOL` `INT8` `INT16` `INT32` `INT64` `FLOAT32` `FLOAT64`
`DATETIME`. The usual SQL names work as aliases: `INT` and `INTEGER` are
`INT32`, `BIGINT` is `INT64`, `FLOAT` and `DOUBLE` are `FLOAT64`, `REAL` is
`FLOAT32`, `VARCHAR` and `STRING` are `TEXT`, and `TIMESTAMP` is `DATETIME`.
Type names, like keywords, are case-insensitive.

Every table has a hidden `rowid`, assigned in insertion order and never reused:
if you delete row 2, the next insert still gets row 3. The key-value reads in
[kv.md](kv.md) find rows by it. A `WHERE` can compare against `rowid`, but a
`SELECT` cannot list it, because it identifies the row and is not one of its
columns.

To make the row id a named column, declare an `INT64 PRIMARY KEY`:

```sql
CREATE TABLE posts (id INT64 PRIMARY KEY, title TEXT)
```

An `INSERT` that leaves `id` out, or sets it to NULL, gets the next free id; an
`INSERT` that sets it uses that id, and is refused if a row already has it.
`SELECT id`, `WHERE id = ?` and `ORDER BY id` read the row id, and
`last_insert_id()` returns it. An `UPDATE` cannot change it, and a table has at
most one.

Index declarations are stored, and the index is rebuilt from the rows at every
open, so an index can never be out of date. Add one for a column you filter on
often: `WHERE name = 'ada'` is a lookup with an index and a full scan without
one.

### Unique columns

```sql
CREATE UNIQUE INDEX ON users (email)
CREATE UNIQUE INDEX IF NOT EXISTS ON members (org, name)
DROP UNIQUE INDEX ON users (email)
```

No two rows can have the same values in a unique index's columns. An
`INSERT` or `UPDATE` that would break this is refused entirely, with an error
that starts `unique violation`, and creating a unique index that the existing
rows already break is refused too. As in SQL, rows with NULL in one of the
columns are not checked. A unique index on one column also speeds up lookups:
`WHERE email = ?` reads just that row. Like other indexes, it is rebuilt from
the rows at every open. Column order does not matter: `(org, name)` and
`(name, org)` are the same constraint.

### Required columns and references

```sql
CREATE TABLE posts (
    id INT64 PRIMARY KEY,
    author INT64 NOT NULL REFERENCES users ON DELETE CASCADE,
    editor INT64 REFERENCES users (id) ON DELETE SET NULL,
    title TEXT NOT NULL
)
```

A `NOT NULL` column refuses NULL, with an error that starts
`not null violation`. A column that `REFERENCES` a table must be NULL or match
a row of that table, by its primary key or by the named column. A write that
breaks this is refused entirely, with an error that starts
`foreign key violation`. A table can refer to itself, and to rows in the same
`INSERT`. Deleting a referenced row follows each referencing column's rule:
`RESTRICT` (the default, also spelled `NO ACTION`) refuses the delete,
`CASCADE` deletes the referencing rows too, and `SET NULL` clears their
reference, all in the same commit. An update that would change a referenced
value is refused, and so is dropping a table or column that another table
refers to. Referencing columns are indexed automatically, so finding the rows
that refer to a row is a lookup.

### Changing a table's columns

```sql
ALTER TABLE users ADD COLUMN city TEXT
ALTER TABLE users DROP COLUMN city
```

An added column goes last and is NULL in existing rows, so a `NOT NULL`
column can only be added to an empty table. An added column can have
`REFERENCES`. The two statements accept `IF NOT EXISTS` / `IF EXISTS`, and
`COLUMN` is optional. Dropping a column also drops any index or unique index
on it, and a table must keep at least one column. Each statement rewrites the
whole table in one commit.

## Create, read, update, delete

```sql
INSERT INTO users VALUES ('ada', 'ada@example.com', 1.5, true)
INSERT INTO users VALUES ('grace', 'grace@example.com', 2.5, true), ('alan', 'alan@example.com', 3.5, false)
INSERT INTO users (name, email) VALUES ('edsger', 'edsger@example.com')

SELECT * FROM users
SELECT name, score FROM users WHERE name = 'ada'
SELECT COUNT(*) FROM users WHERE score > 2.0
SELECT name FROM users WHERE active = true ORDER BY score DESC LIMIT 10
SELECT name FROM users ORDER BY name LIMIT 10 OFFSET 20

UPDATE users SET score = 9.5 WHERE name = 'ada'

DELETE FROM users WHERE score < 2.0

COMPACT
```

An `INSERT` that lists columns sets those and leaves the rest `NULL`; one
that lists none sets every column in declaration order.

Each statement uses one table. `WHERE` combines comparisons with `AND`: `=`,
`!=` (or `<>`), `<`, `>`, `<=` and `>=` against a column or `rowid`, and
`LIKE` and `ILIKE` against a `TEXT` column. In a pattern, `%` matches any
number of characters, `_` matches one, and `\` makes the next character
literal; `ILIKE` ignores case. Comparisons joined by `OR` go in parentheses,
as one term of the `AND`: `WHERE active = true AND (name LIKE 'a%' OR rowid = 7)`.
As in SQL, a comparison with NULL is never true: `WHERE score < 2.0` and
`WHERE score != 2.0` both skip rows where `score` is NULL. `ORDER BY` takes
one column or `rowid`, and rows with equal values come back in `rowid` order.
`OFFSET` after `LIMIT` skips that many matching rows first. There are no joins
and no subqueries.

`INSERT` returns the number of rows written, `UPDATE` and `DELETE` the number
of rows changed, and `SELECT` its rows. `COMPACT` rewrites the log without
replaced data. A commit already compacts automatically once half the log is
replaced data, so `COMPACT` is only for reclaiming space on demand.

## From the command line

```sh
terndb exec /var/lib/users \
  "CREATE TABLE users (name TEXT, email TEXT, score FLOAT, active BOOL)" \
  "INSERT INTO users VALUES ('ada', 'ada@example.com', 1.5, true)" \
  "SELECT name, score FROM users WHERE name = 'ada'"
```

```
OK 0
OK 1
name|score
ada|1.5
```

A statement without rows prints `OK <n>`; one with rows prints the column
names and then one pipe-separated line per row. A rejected statement prints
`ERR <message>` to stderr, and the other statements still run, so stdout holds
only results. The exit code is 1 if any statement was rejected, and 2 if the
command line itself is invalid.

`terndb shell <dir>` reads the same statements from stdin, one per line.

## Embedded

The store runs inside your process:

```gossamer
use terndb::codec::Value
use terndb::engine

let mut db = engine::open("/var/lib/users")?

let created = db.exec_args("INSERT INTO users VALUES (?, ?, ?, ?)"
    #[Value::text(name), Value::text(email), Value::float(score), Value::bool(true)])?

let found = db.exec_args("SELECT name, score FROM users WHERE name = ?", #[Value::text(name)])?
println("{}", found.cols.join("|"))
for line in found.render() { println("{}", line) }

let updated = db.exec_args("UPDATE users SET score = ? WHERE name = ?"
    #[Value::float(9.5), Value::text(name)])?
let deleted = db.exec("DELETE FROM users WHERE score < 2.0")?

db.sync()?
```

`engine::open(dir)` returns an `Engine`; `engine::open(dir, read_only: true)`
returns a reader that cannot write. `exec` returns a `QueryResult` with
`cols`, `rows` and `count`, where `count` is the number of rows an `INSERT` /
`UPDATE` / `DELETE` changed or the result of a `COUNT(*)`.
`result.render()` gives the pipe-separated lines the CLI prints;
`result.rows[i].vals` holds the typed `codec::Value`s, and `{}` prints one as
the CLI does.

`db.table_names()` lists the tables. `db.sync()` flushes to disk.
`db.set_durable(false)` skips the sync after each commit, which is faster for a
store you can rebuild.

### Values a caller supplies

A `?` can stand for any value: in the rows of an `INSERT`, the assignments of
an `UPDATE`, or either side of a `WHERE` comparison. `db.exec_args(src, args)`
fills the placeholders from `args` in order.

```gossamer
let name = "ada'); DELETE FROM users; --"
let found = db.exec_args("SELECT score FROM users WHERE name = ?", #[Value::text(name)])?
```

That name is only ever a name: a bound value is never parsed as SQL, so user
input cannot change the statement. Use placeholders instead of building SQL
from strings.

The arguments are `codec::Value`s: `Value::text`, `Value::bool`, `Value::int`,
`Value::float`, `Value::datetime`, `Value::nil`, and `Value::int8` through
`Value::int32` and `Value::float32` for the narrower types. Each is converted to
its column's type like a literal, so a `DATETIME` column accepts
`Value::datetime` or the same text a literal would use, and an `INT32` column
refuses a value outside its range. A statement whose number of placeholders
differs from `args` is refused before it reads or writes, and so is a `?` passed
to `exec`, which has no arguments.

### A statement run more than once

Parse and plan it once:

```gossamer
let mut plan = engine::plan::prepare(&mut db, "SELECT name, score FROM users WHERE score > ?")?
let res = plan.run(&mut db, #[Value::float(2.0)])?
```

`prepare` handles reads only. Writes are planned when they run, since writing
and syncing the log costs far more than parsing.

For code that serves many requests, `engine::cache::Plans::new()` creates a plan
cache, and `cache.exec(&mut db, src)` reuses the plan for a statement it has
seen before. Each worker or request handler keeps its own cache, so using it
needs no lock.

## What a statement guarantees

- **Atomic.** A statement's records and its commit record are written
  together, and the index changes only once the commit is on disk. When the
  store reopens, it applies records up to the last commit, so a statement cut
  off by a crash leaves nothing behind, and the next writer removes its partial
  bytes before appending. A write that fails part-way rolls the log back, and
  if that rollback also fails, both errors are reported.
- **Consistent.** Types, column counts and value ranges are checked before
  anything is written, and a comparison with a value its column cannot hold is
  refused instead of matching nothing. Every record has a checksum over its key
  and value, checked on read: a record that fails is reported as an error,
  never returned as a missing row.
- **Isolated.** There is one writer, enforced by an exclusive lock on the
  directory while the store is open, so a second process cannot open it for
  writing. A statement's changes are staged and applied together, so nothing
  sees a statement half done. A read-only engine takes no lock, any number of
  them can open one store, and each reads the store as of its last commit when
  it opened. To see later writes, open it again.
- **Durable.** A commit is synced to disk with `sync_all` before it reports
  success, and after creating, renaming or removing a file the store also syncs
  the directory. `db.set_durable(false)` skips the sync for faster bulk loads
  and keeps the other three guarantees; do not use it for a store that serves
  requests.

The unit of atomicity is a statement, or a transaction around several. The SQL
has no savepoints and no `BEGIN`/`COMMIT`: start a transaction with
`Engine::begin`, `commit` and `rollback`, or with `begin` on the
`std::database::sql` driver. Its statements form one batch in the log: each sees
the earlier ones, `commit` makes them durable together with one sync, and
`rollback`, or a crash before the commit, undoes all of them. A statement the
transaction refuses undoes only itself. Other connections' writes wait from the
transaction's `begin`, and their reads wait from its first write, until it ends,
so no one sees a half-written transaction.

If the log ends in a record that fails its check, the store opens with
everything up to the last good commit, since a store that recovers is more
useful than one that refuses to open. The skipped records are reported:
`db.faults()` lists them, and the CLI prints them before running a statement.
