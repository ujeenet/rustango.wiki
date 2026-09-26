# Release Process

This is a short map. The full steps are in
[RELEASING.md](https://github.com/ujeenet/rustango/blob/main/RELEASING.md).

## Steps

1. **Bump PR** — branch `release/vX.Y.Z` → `develop`.
   ```sh
   bin/bump-version.sh 0.58.0 --dry-run
   bin/bump-version.sh 0.58.0
   ```
   Close the `## [Unreleased]` section of `CHANGELOG.md` by hand.
2. **Release PR** — `develop` → `main`, merged as a **merge commit**, never a squash.
3. **Tag** the merge commit and push the tag:
   ```sh
   git tag -a vX.Y.Z <sha> -m "rustango X.Y.Z"
   git push origin vX.Y.Z
   ```
4. **Publish** in this order:
   ```sh
   cargo publish -p rustango-macros
   cargo publish -p rustango
   cargo publish -p rustango-orm-macros
   cargo publish -p cargo-rustango
   ```

## Traps

- **Stale `main`.** Always `git fetch` and base the release on `origin/main`.
  A local `main` can be far behind.
- **Dirty worktree.** Do not use `--allow-dirty`. Publish from a clean checkout
  of the tag with `git worktree add --detach`.
- **Versions in docs.** The `docs_versions` test fails if a guide still shows the
  old version. The bump script runs it for you.

## Versioning

Rustango is `0.x`:

- **patch** (0.57.11 → 0.57.12) — fixes. Try hard not to break the public API.
- **minor** (0.57 → 0.58) — may break. Each one gets notes in
  [UPGRADING.md](https://github.com/ujeenet/rustango/blob/main/UPGRADING.md).
