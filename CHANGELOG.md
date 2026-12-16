# Changelog

## 0.5.0 - Integer primary keys

- Requires Gossamer 0.93.0.
- `CREATE TABLE t (id INT64 PRIMARY KEY, ...)` makes `id` the row id.
  - An `INSERT` that leaves `id` out, or sets it to NULL, gets the next free id. An `INSERT` that sets it uses that id, from 1 up to the next free one, and is refused if a row already has it.
  - `SELECT id`, `WHERE id = ?`, and `ORDER BY id` read the row id, and `last_insert_id()` returns it.
  - An `UPDATE` cannot change it, and `ALTER TABLE ... DROP COLUMN` cannot drop it.
  - A table has at most one primary key, and it must be `INT64`.
- Reads through the driver run concurrently. A `SELECT` waits only for a write in progress, and a write waits for reads in progress. From its first write until it ends, a transaction blocks reads from other connections.
- The read functions take the engine or store by value instead of `&mut`: `plan::prepare`, `Prepared::read_json`, `read_json_into`, `read_row`, `read_bytes`, and `run`, `index::of`, and `kv::rows::table_id`, `read`, `locate`, `span`, `holds`, and `count`. Pass `eng` or `st` where you passed `&mut eng` or `&mut st`.
- `Engine::plan(src)` prepares a `SELECT`, and `Engine::run_plan(&mut p, args)` runs it. Both only read, so they run alongside other reads.
- The driver URL `ro:<folder>` opens an existing folder read-only. It takes no write lock, so it can read while another process writes the folder; writes through it are refused.
- Transactions can roll back. `Engine::begin`, `commit` and `rollback`, and `begin` on the driver, group several statements into one batch. Each statement sees the earlier ones, `commit` makes them all durable together, and `rollback`, or a crash before the commit, undoes all of them.
- `NOT NULL` columns, and `REFERENCES p [(col)] [ON DELETE RESTRICT | CASCADE | SET NULL]` between tables. A write that refers to no row of `p` is refused with `foreign key violation`, and a delete applies each reference's rule in the same commit. A referencing column is indexed automatically.
- `WHERE` supports `LIKE` and `ILIKE` on `TEXT` columns, and comparisons joined by `OR` in parentheses.
- A unique index on one column speeds up lookups: `WHERE email = ?` reads one row instead of the whole table.
- A comparison with NULL is never true, as in SQL: `WHERE at < '2030-01-01T00:00:00Z'` now skips rows where `at` is NULL.
- Versions before 0.5.0 treat a primary key as an ordinary column, give new rows no id, and ignore `NOT NULL` and references, so only write to a folder with such a table using 0.5.0 or later.

## 0.4.0

- Requires Gossamer 0.90.0.
- terndb is a `std::database::sql` driver: call `driver::register()`, then `sql::open("terndb", folder)`.
  - Connections to the same folder share one engine.
  - A transaction blocks other connections until it ends.
  - `last_insert_id()` returns the row id of the last row an `INSERT` added.
  - A `rollback` after a write returns an error saying the statements stay written.
- `CREATE UNIQUE INDEX [IF NOT EXISTS] ON t (a, ...)` and `DROP UNIQUE INDEX [IF EXISTS] ON t (a, ...)`. An `INSERT` or `UPDATE` that would give two rows the same values in those columns is refused with an error starting `unique violation`, and so is creating a constraint the existing rows already break. Rows with NULL in one of the columns are not checked.
- `ALTER TABLE t ADD [COLUMN] [IF NOT EXISTS] c TYPE` adds a column, NULL in existing rows. `ALTER TABLE t DROP [COLUMN] [IF EXISTS] c` drops a column along with any index or unique constraint on it. Each rewrites the table in one commit.
- `QueryResult::last_rowid` is the row id of the last row an `INSERT` added.
- `Engine::close()` and `kv::Store::close()` make every finished write durable and release the folder, so another writer can open it while the closed engine is still in scope. The driver closes a folder's engine when its last connection closes.
- Prepared statements and the plan cache handle a table that was dropped and created again; they used to read the old table's columns.
- Row ids are never reused: deleting the highest row, compacting, and reopening no longer gives its id to the next `INSERT`.
- A store with a table named `schema`, `index`, `unique`, or `seq` opens correctly; reopening it used to fail.

## 0.3.3

- Requires Gossamer 0.84.0.
- On Gossamer 0.82.2 and later, a row whose checksum, float bits, or narrow integer columns have the high bit set reads correctly instead of stopping with a cast error, and rendering a negative float column as JSON no longer panics.
- Recovery reports a corrupt count or offset as out of range instead of panicking.
- A `--` comment at the very end of a statement is handled without reading past the text.

## 0.3.2

- Requires Gossamer 0.81.1.

## 0.3.1

- Requires Gossamer 0.67.0, whose `std::hash::crc32` returns a `u32`.
- `kv::Entry::crc` is a `u32`, the width of a CRC-32.

## 0.3.0

- Requires Gossamer 0.63.1.
- `plan.read_json_into(&mut db, id, &mut out)` writes a row's JSON into a `String` you keep and returns whether the row exists, so a loop over many rows reuses one buffer. `codec::json::render_window_into` does the same for a row you located yourself.
- `codec::json::render_plan(names)` replaces `codec::json::keys(names)` and is what the render functions take. It prepares a table's column keys once, and writes a `true`, `false`, or `null` column with its key in one step.
- Text columns render through `String::push_json_quoted`, so a row's JSON escapes text exactly as `std::encoding::json` does: `0x08` and `0x0c` become `\b` and `\f` instead of `\u0008` and `\u000c`, and `<`, `>`, `&`, U+2028, and U+2029 become `\u` escapes.
- A statement's records reach the log in one write at commit: a 2,000-row `INSERT` now makes one write instead of 2,003.
- `ORDER BY rowid` is supported, `ASC` or `DESC`, without a sort.
- `ORDER BY <col> LIMIT n` keeps only the leading rows while scanning and fully decodes only the rows it returns. Rows with equal values come back in row-id order, with or without `LIMIT`.
- Table scans (a non-indexed `WHERE`, `ORDER BY`, `UPDATE` and `DELETE` with a filter, and index builds) read the log in blocks instead of one read per row.
- `COMPACT` copies each live record unchanged after checking its checksum, writes in large blocks, and stores each table in row-id order.
- Hint files are written in sections with a trailing checksum. A hint that fails the check is replaced by reading the data file. Hints written by 0.2.0 still open.
- Opening a store loads rows from hints and from the log without decoding their keys.
- Readers and writers keep as many sealed generations in memory as `Engine::set_resident_budget` allows (64 MiB by default), and every read uses them.
- Values built with `Value::int8`, `int16`, `int32`, `float32` and `datetime` are accepted by columns of the same type, and any whole number is accepted as a row id.
- A writer removes a batch left unfinished by a crash before appending, so a later, shorter write no longer makes the next open report a damaged record.
- A writer that opens a log ending in a damaged record writes to a new generation and leaves the damaged one on disk.
- `terndb bench` also measures inserts, scans, ordered reads, `COMPACT` and reopening, and times each phase in nanoseconds so a fast phase no longer shows as 0.

## 0.2.0

- Requires Gossamer 0.58.13.
- Statements are methods on the values they act on: `db.exec(sql)`, `db.exec_args(sql, args)`, `db.sync()`, `db.table_names()`, `db.faults()`, `db.set_durable(d)`, `plan.run(&mut db, args)`, `plan.read_json(&mut db, id)`, `cache.exec(&mut db, sql)`, `cache.row_json(&mut db, table, id)`, and `store.put` / `get` / `delete` / `contains` / `len` / `sync`.
- `exec` returns one `QueryResult` with `cols`, `rows` and `count`, instead of a pair. `query` and `query_args` are removed, and `render` is now `result.render()`.
- `engine::open(dir)` and `kv::open(dir)` open for writing; open a reader with `engine::open(dir, read_only: true)`.
- Values are built from their type: `Value::text`, `Value::bool`, `Value::int`, `Value::float`, `Value::datetime`, `Value::nil`, and `Value::int8` / `int16` / `int32` / `float32`, replacing `codec::v_*`.
- A `Value` implements `Display`, so `{}` and `to_string()` print what the CLI prints. `codec::value_to_string` is removed.
- `CREATE TABLE IF NOT EXISTS` and `CREATE INDEX IF NOT EXISTS` succeed when the table or index already exists, so a program can declare its schema every time it opens.
- `DROP TABLE [IF EXISTS] t` removes a table, its rows and its indexes in one commit. `DROP INDEX [IF EXISTS] ON t (col)` removes an index and keeps the rows.
- `INSERT INTO t (col, ...) VALUES (...)` sets the listed columns and leaves the rest NULL.
- `LIMIT` accepts `OFFSET`, for scans, ordered reads and `COUNT(*)`.
- `<>` works wherever `!=` does.

## 0.1.0 - Initial release

- An embedded key-value store with a small SQL layer, written in Gossamer. It runs inside your process, with no server, socket or wire protocol.
- `CREATE TABLE` / `CREATE INDEX` / `INSERT` / `SELECT` / `UPDATE` / `DELETE` / `COMPACT`, one table per statement.
- `SELECT` supports `*`, named columns, `COUNT(*)`, `WHERE`, `ORDER BY` and `LIMIT`. `WHERE` combines `=` `!=` `<` `>` `<=` `>=` with `AND`.
- Types `TEXT` `BOOL` `INT8`..`INT64` `FLOAT32` `FLOAT64` `DATETIME`, with the usual SQL names as aliases.
- Every statement is a transaction: atomic, type-checked before anything is written, one writer at a time, and synced to disk before it succeeds.
- One writer per directory, enforced by an exclusive lock taken at open. A read-only engine takes no lock, so any number of readers can read a store while it is written.
- After creating, renaming or removing a file, the store also syncs the directory, so the change survives a crash.
- Writes always go to a generation above every sealed one, so a crash during a merge cannot leave the active file behind a sealed one that would be replayed over it.
- A record that fails its checksum is reported, not treated as a missing row, in SQL reads, keyed reads, and compaction. `kv::get` and `kv::rows::read` return `kv::Read`: the value, absent, or a fault.
- A comparison with a value its column cannot hold is refused instead of matching nothing.
- Damaged records skipped while reading the log are reported: `engine::faults` lists them, and the CLI prints them before running a statement.
- A hint file that is incomplete falls back to the data file instead of opening a store with missing keys.
- An append-only log with an in-memory index, hint files for sealed generations, and compaction of mostly dead generations.
- Secondary indexes, stored in the catalogue and rebuilt from the rows at every open.
- Keyed reads that skip the SQL layer: `engine::cache::row_json` and `kv::rows::read`.
- Bound values: `?` can stand for any value and is filled from the arguments to `engine::exec_args` / `engine::query_args`, so statements never need to be built from untrusted text.
- Prepared statements, and a plan cache per caller.
- A CLI over the same library: `exec`, `shell`, `bench`.
- Three runnable programs in `examples/`, using the library as a path dependency: CRUD through SQL; reads parsed, bound, prepared and cached; and reading one row by id through the cache, a prepared statement, and the store.
- The same output on the bytecode VM, the Cranelift JIT and LLVM.
