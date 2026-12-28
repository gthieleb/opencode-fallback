# Fork note (gthieleb)

This repository is a fork of
[youngbinkim0/opencode-fallback](https://github.com/youngbinkim0/opencode-fallback).
`main` carries the upstream code plus the local compaction fixes described in the
[README fork note](README.md#fork-note-gthieleb-2026-12-28).

## Install into OpenCode

Load the plugin straight from git, pinned to a release tag:

```json
{ "package": "opencode-runtime-fallback@git+https://github.com/gthieleb/opencode-fallback.git#v0.3.2" }
```

Use the tag (`#v0.3.2`), not `main`. A bare `main` ref works as well, but the tag keeps the
config stable while `main` keeps moving.

`dist/` is committed prebuilt, so no build step runs at install time.

## Why the release branch differs from `main`

`main` keeps `scripts` (build, test) and `devDependencies` for development. npm prepares
git-installed packages as soon as a `package.json` carries a script such as `build`; in the
OpenCode plugin loader that preparation ends up in the built `opencode` binary instead of npm
and aborts with `Unrecognized flag: --force` / `--cache`.

Every release therefore lives on a `release/vX.Y.Z` branch with the same package.json
slimmed down:

- `scripts` removed
- `devDependencies` removed
- `dependencies`, `peerDependencies`, `main`, `types`, `exports` and `files` unchanged
- `dist/` committed from the current build

## Maintenance for later versions

1. Land fixes on `main` (never rebase or rewrite pushed commits).
2. Bump `version` in `package.json` on `main`.
3. Build in the container, commit `dist/` on `main`.
4. Create `release/vX.Y.Z` from `main`, remove `scripts` and `devDependencies` there, commit.
5. Tag `vX.Y.Z` on that commit, push the branch and the tag.
6. Raise the tag in the OpenCode config to the new version.
