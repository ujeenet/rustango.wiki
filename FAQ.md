# FAQ

### `save` does not exist on my model. Why?

You built without the `postgres` feature. Today `save`, `insert` and `delete`
take a `PgPool`. On MySQL or SQLite use `save_pool`, `insert_pool` and
`delete_pool`. Reads like `fetch` work on every backend.
See [Backend Support](Backend-Support) and [#1293](https://github.com/ujeenet/rustango/issues/1293).

### `cargo run --features sqlite` does nothing. Why?

That flag turns on a feature of *your* crate, not rustango's. Choose the backend
in your `Cargo.toml`:

```toml
rustango = { version = "0.57", default-features = false, features = ["sqlite", "admin", "manage"] }
```

### Can I use my own axum handlers and middleware?

Yes. Rustango is axum. Its parts are `Router`s and `tower` layers, so any axum
extractor, middleware or crate works next to them.

### Can I use a database I already have?

Yes. `cargo run -- inspectdb` writes `#[derive(Model)]` code for every table.
See the [manage guide](https://github.com/ujeenet/rustango/blob/main/docs/manage.md).

### Which tenancy mode should I use?

Use **database** mode (the default). It works on all backends. Use **schema**
mode only on PostgreSQL with many small tenants, when the number of
connections becomes a problem.

### Is it stable?

Rustango is `0.x`. A minor version (0.56 → 0.57) may break things. Read
[UPGRADING.md](https://github.com/ujeenet/rustango/blob/main/UPGRADING.md)
before you move. It has notes for every version.

### My app does not start after an upgrade.

Check two things first, as UPGRADING.md explains: the session secret, and
whether the new system migration has run on production.

### Do bulk updates fire signals and the audit log?

No. `bulk_insert`, `.update().execute()` and `.delete()` on a queryset run as
one SQL statement. They skip signals, audit, soft-delete and validation. Use
per-row `save` / `delete` when you need those.

### Where do I ask a question or report a bug?

Open an [issue](https://github.com/ujeenet/rustango/issues). For security
problems, use a [private security advisory](https://github.com/ujeenet/rustango/security/advisories/new),
not a public issue.
