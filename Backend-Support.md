# Backend Support

Rustango supports three databases from the same source:

| Backend | Cargo feature | Minimum version |
|---|---|---|
| PostgreSQL | `postgres` (default) | — (CI uses 16) |
| MySQL | `mysql` | 8.0 |
| SQLite | `sqlite` | 3.35 |

Almost everything works the same on all three. This page lists the parts that
do **not**.

## PostgreSQL only

| What | Why | What to use elsewhere |
|---|---|---|
| Field types `Array<T>`, `Range<T>`, `HStore`, `Vector` (pgvector), `Point` (PostGIS) | No native type on MySQL/SQLite. Migrations write `TEXT`, but reads and writes fail at runtime. | Plain columns or `Json` |
| Tenancy **schema** mode | Uses PostgreSQL schemas and `search_path`. | **database** mode (the default) |
| `bulk_insert`, `upsert` | Take a `PgPool`. | `bulk_upsert_pool`, `bulk_insert_or_ignore_pool` |
| `save`, `insert`, `delete` on a model | Take a `PgPool` today. | `save_pool`, `insert_pool`, `delete_pool` |
| `*_on(executor)` methods | Bound to a Postgres executor. | the bare-name methods on `Pool` |

The write-method split is a known wart, tracked in
[#1293](https://github.com/ujeenet/rustango/issues/1293).

## Behaviour that differs

- **Decimal** — PostgreSQL `NUMERIC` is arbitrary precision. MySQL uses
  `DECIMAL(38,10)`. SQLite uses `NUMERIC` affinity. Use `rust_decimal::Decimal`
  for money.
- **Job queue** — `FOR UPDATE SKIP LOCKED` on PostgreSQL and MySQL 8, a
  transaction-bounded `UPDATE … RETURNING` on SQLite.
- **SQLite defaults** — every connection turns on `foreign_keys = ON`,
  `journal_mode = WAL` (file databases) and `busy_timeout = 5s`.
- **MySQL DDL** — MySQL rejects some things the others accept, like a `TEXT`
  column inside an index. Run the MySQL suite for any schema change (see
  [Development Setup](Development-Setup)).

## Picking a backend

- **PostgreSQL** — the default and the most complete. Pick it if you can.
- **MySQL** — full framework, minus the PostgreSQL-only types above.
- **SQLite** — great for small apps, tests and local tools. No server needed.

```toml
# SQLite
rustango = { version = "0.57", default-features = false, features = ["sqlite", "tenancy", "admin", "manage"] }
```

More: [models — field types](https://github.com/ujeenet/rustango/blob/main/docs/models.md#field-types) ·
[API conventions](https://github.com/ujeenet/rustango/blob/main/docs/api-conventions.md)
