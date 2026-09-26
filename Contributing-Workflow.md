# Contributing Workflow

## Branches

```mermaid
flowchart LR
    F[fix/123-short-name] -->|PR, squash merge| D[develop]
    D -->|release PR, merge commit| M[main]
    M -->|tag vX.Y.Z| C[crates.io]
```

- **`develop`** is the working branch. Every PR targets it.
- **`main`** holds released code only. It is updated from `develop` at release time.
- Name the branch after the issue: `fix/1661-query-ir-constructors`,
  `feat/…`, `docs/…`, `chore/…`.
- Do not rewrite pushed history: no force-push, no rebase of shared branches.
  To update a branch, merge `develop` into it.

## Pull requests

1. Open or pick an issue. Say in it that you are working on it.
2. Branch from `develop`.
3. Keep the PR to one change. Link the issue with `Fixes #123`.
4. Add the **`ci`** label. Without it, only the quick checks run (fmt,
   clippy, guards), not the full test matrix.
5. Wait for CI to pass on all three databases.

If your PR builds on another open PR, branch from that PR's branch and set it
as the base. Retarget to `develop` after the lower PR is merged.

## Commit messages

Conventional style, short, with the issue number:

```
fix(html): one HTML escaper; two copies skipped the quote (#1663)
```

## What reviewers check

- It works on **PostgreSQL, MySQL and SQLite**, or it says clearly that it does not.
- Queries use the ORM, not hand-written SQL.
- A new test fails without the fix.
- Public API changes follow the semver rules for a `0.x` crate.
- Docs match the code. A code change that makes a guide wrong updates the guide
  in all four languages.

## Licence

Contributions are dual-licensed under MIT and Apache-2.0, like the project.
