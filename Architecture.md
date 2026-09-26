# Architecture

## One model, many outputs

`#[derive(Model)]` is the whole contract. The macro reads the struct and its
`#[rustango(...)]` attributes, and each part of the framework reads what it needs.

```mermaid
flowchart LR
    M["#[derive(Model)]<br/>struct + attributes"] --> S[Model schema<br/>in a global registry]
    S --> ORM[ORM<br/>typed queries, save, FromRow]
    S --> MIG[Migrations<br/>makemigrations diff]
    S --> ADM[Admin<br/>list, edit, filters, audit]
    S --> API[ViewSet + Serializer<br/>REST CRUD, OpenAPI]
    ORM --> P{{Pool}}
    P --> PG[(PostgreSQL)]
    P --> MY[(MySQL 8+)]
    P --> SL[(SQLite 3.35+)]
```

`Pool` is one type for all three databases. The ORM builds a query once and each
dialect writes its own SQL. That is why the same app code boots on any backend
with only a new `DATABASE_URL`.

## It is still axum

Rustango does not hide axum. Handlers are plain axum handlers. Everything the
framework adds is an `axum::Router` or a `tower` layer, so any axum extractor or
middleware works next to it.

```mermaid
flowchart LR
    R[Request] --> MW[tower layers<br/>request id, logs, CSRF,<br/>CSP, rate limit, CORS]
    MW --> T{Tenant resolver<br/>optional}
    T --> RT[axum Router]
    RT --> H1[your handlers]
    RT --> H2[ViewSet routes]
    RT --> H3[admin]
```

## Workspace crates

| Crate | Published | What it is |
|---|---|---|
| `rustango` | yes | The framework. One crate; every feature is a cargo feature. |
| `rustango-macros` | yes | `#[derive(Model)]`, `ViewSet`, `Serializer` and friends. Proc-macros must live in their own crate. |
| `rustango-orm-macros` | yes | The ORM-only subset of the macros. |
| `cargo-rustango` | yes | `cargo rustango new` — the project scaffolder. |
| `rustango-renamed-smoke` | no | Checks the macros still work when you rename the dependency. |

## Cargo features

The ORM, query builder, SQL layer and migrations are always on. Everything else
is a feature you can turn off. The default is `["postgres", "batteries"]`.

A JSON-only API can drop the admin, templates and tenancy at compile time. The
full list is in the [README](https://github.com/ujeenet/rustango#features).

## Multi-tenancy

With the `tenancy` feature, a resolver chain finds the tenant from the
subdomain, a header, the path or the port. Each tenant (`Org`) picks how it is
isolated:

- **database** (default) — own database or SQLite file per tenant. All backends.
- **schema** — one PostgreSQL schema per tenant, one shared pool. PostgreSQL only.

The registry of tenants lives in its own database, apart from tenant data.

## Where to read more

[ORM](https://github.com/ujeenet/rustango/blob/main/docs/orm.md) ·
[models](https://github.com/ujeenet/rustango/blob/main/docs/models.md) ·
[migrations](https://github.com/ujeenet/rustango/blob/main/docs/migrations.md) ·
[middleware](https://github.com/ujeenet/rustango/blob/main/docs/middleware.md) ·
[glossary](https://github.com/ujeenet/rustango/blob/main/docs/glossary.md)
