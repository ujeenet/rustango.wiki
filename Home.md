<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ujeenet/rustango/main/docs/rustango_dark.png">
    <img src="https://raw.githubusercontent.com/ujeenet/rustango/main/docs/rustango_light.png" alt="Rustango" width="520">
  </picture>
</p>

# Rustango wiki

Rustango is a batteries-included web framework for Rust, built on axum and tokio.
You declare a model once with `#[derive(Model)]`. From it you get an ORM,
auto-migrations, an admin, multi-tenancy and a REST API. The same code runs on
**PostgreSQL, MySQL and SQLite**.

This wiki is the map of the project. The guides themselves live on
[rustango.com](https://rustango.com), so there is one copy of each.

## Start here

| I want to... | Go to |
|---|---|
| Build my first app | [Getting started](https://rustango.com) · [Quick start in the README](https://github.com/ujeenet/rustango#quick-start) |
| See how the pieces fit | [Architecture](Architecture) |
| Know what works on my database | [Backend Support](Backend-Support) |
| Run working code | [Examples](Examples) |
| Find an answer fast | [FAQ](FAQ) |
| Hack on the framework | [Development Setup](Development-Setup) · [Contributing Workflow](Contributing-Workflow) |
| Cut a release | [Release Process](Release-Process) |

## Links

- **Guides:** [rustango.com](https://rustango.com) (also in Deutsch, Español, Français)
- **API reference:** [docs.rs/rustango](https://docs.rs/rustango)
- **Cookbook:** [COOKBOOK.md](https://github.com/ujeenet/rustango/blob/main/crates/rustango/examples/cookbook_blog/COOKBOOK.md) — one tested recipe per feature
- **Changes:** [CHANGELOG](https://github.com/ujeenet/rustango/blob/main/CHANGELOG.md) · [UPGRADING](https://github.com/ujeenet/rustango/blob/main/UPGRADING.md)
- **Crates:** [rustango](https://crates.io/crates/rustango) · [cargo-rustango](https://crates.io/crates/cargo-rustango)
