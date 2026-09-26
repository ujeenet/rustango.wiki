# Development Setup

How to build and test the framework itself.

## 1. Toolchain

The repo pins Rust **1.88** in `rust-toolchain.toml`, and rustup picks it up.

> On macOS, a Homebrew `rust` can shadow rustup. If `cargo --version` is not
> 1.88, put rustup first: `export PATH="$HOME/.cargo/bin:$PATH"`.

Install the test runner. Pin this version — newer ones need a newer rustc:

```sh
cargo install cargo-nextest --version 0.9.114 --locked
```

## 2. Git hooks

```sh
bin/install-hooks.sh
```

- **pre-commit** — `cargo fmt` and a scan for secrets and debris.
- **pre-push** — `cargo check --all-features`, clippy and lib tests.
  Skip one step with `PREPUSH_SKIP_CHECK=1`, `PREPUSH_SKIP_CLIPPY=1` or
  `PREPUSH_SKIP_TESTS=1`.

## 3. Databases

```sh
docker compose up -d postgres mysql
export DATABASE_URL=postgres://rustango:rustango@127.0.0.1:5432/rustango_test
export MYSQL_TEST_URL=mysql://rustango:rustango@127.0.0.1:3406/rustango_test
```

- PostgreSQL uses the `pgvector/pgvector:pg16` image, so the vector tests run.
- MySQL listens on **3406**, so it does not clash with a local MySQL.
- Live tests **skip** when their URL is not set. A green run without the URLs
  did not test that backend.

## 4. Run tests

```sh
cargo nextest run -p rustango --all-features     # unit + integration tests
cargo test --doc -p rustango --all-features      # doctests (nextest skips them)
```

Before you push a change to a public API, build every test target:

```sh
cargo test --workspace --all-features --no-run
```

Builds with only some features can miss `#[cfg]`-gated tests that CI will run.

Check that the backends still build alone:

```sh
cargo build -p rustango --no-default-features --features sqlite,tenancy
cargo build -p rustango --no-default-features --features mysql,tenancy
```

## 5. Examples

```sh
bin/examples.sh
```

The standalone examples share one target directory, because each one alone is
over 1 GB.

## Tips

- nextest runs each test in its own process, so tests that touch global state
  do not affect each other. Under `cargo test`, such tests need a shared mutex.
- Schema or DDL change? Run the MySQL suite. MySQL rejects some DDL that
  PostgreSQL and SQLite accept.
