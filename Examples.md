# Examples

All examples are in the repo. Most are tested in CI, so the code works with the
current version.

## Start with these

| Example | What it shows |
|---|---|
| [`getting_started_blog`](https://github.com/ujeenet/rustango/tree/main/crates/rustango/examples/getting_started_blog) | The project from the Getting Started guide: model, admin, JSON API, JWT, security middleware, tests. |
| [`cookbook_blog`](https://github.com/ujeenet/rustango/tree/main/crates/rustango/examples/cookbook_blog) | One recipe per feature, with tests, on all three backends. Read [COOKBOOK.md](https://github.com/ujeenet/rustango/blob/main/crates/rustango/examples/cookbook_blog/COOKBOOK.md). |
| [`sqlite_orm_demo.rs`](https://github.com/ujeenet/rustango/blob/main/crates/rustango/examples/sqlite_orm_demo.rs) | The ORM on in-memory SQLite. No Docker, no setup. |

```sh
cargo run -p rustango --example sqlite_orm_demo --features sqlite
```

## By topic

| Example | Topic |
|---|---|
| [`admin_demo`](https://github.com/ujeenet/rustango/tree/main/crates/rustango/examples/admin_demo) | Admin: bulk actions, inlines, audit trail |
| [`auth_demo`](https://github.com/ujeenet/rustango/tree/main/crates/rustango/examples/auth_demo) | Every auth flow from the `auth-*` guides |
| [`orm_cookbook`](https://github.com/ujeenet/rustango/tree/main/crates/rustango/examples/orm_cookbook) | ORM recipes from the ORM guide, on real PostgreSQL |
| [`gfk_demo`](https://github.com/ujeenet/rustango/tree/main/crates/rustango/examples/gfk_demo) | Generic foreign keys |
| [`mcp_demo`](https://github.com/ujeenet/rustango/tree/main/crates/rustango/examples/mcp_demo) | The app as an MCP server for AI agents |
| [`tenant_user_extension`](https://github.com/ujeenet/rustango/tree/main/crates/rustango/examples/tenant_user_extension) | Extra columns on the tenant user model |
| [`sqlite_app_demo.rs`](https://github.com/ujeenet/rustango/blob/main/crates/rustango/examples/sqlite_app_demo.rs) | Smallest `AppBuilder` app |
| [`sqlite_tenant_demo.rs`](https://github.com/ujeenet/rustango/blob/main/crates/rustango/examples/sqlite_tenant_demo.rs) | Multi-tenancy with a SQLite file per tenant |

## Generated projects

These were made by `cargo rustango new`. They show what the scaffolder gives you.

| Example | Template |
|---|---|
| [`platform_commerce`](https://github.com/ujeenet/rustango/tree/main/crates/rustango/examples/platform_commerce) | `fullstack` — ORM + admin |
| [`platform_commerce_saas`](https://github.com/ujeenet/rustango/tree/main/crates/rustango/examples/platform_commerce_saas) | `tenant` — multi-tenancy + operator console |

## Showcase

[`examples/showcase`](https://github.com/ujeenet/rustango/tree/main/examples/showcase)
is a multi-app project that uses every framework surface. It backs the
Playwright end-to-end suite.
