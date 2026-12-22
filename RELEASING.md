# Releasing jev-triage

GitHub runs the action from the committed `dist/`, so a release is a tag on
`main`. There is no publish step and no token involved.

## Before tagging

1. Bump `version` in `package.json`.
2. Run `bun run build` and commit `dist/`. CI fails if a fresh build differs from
   the committed one.
3. Merge that to `main` through a pull request and wait for CI on `main` to pass.

An update to a bundled runtime dependency is a release too: users only get it
through a new `dist/`.

## Tag and release

On the merge commit:

```sh
git tag vX.Y.Z
git push origin vX.Y.Z
gh release create vX.Y.Z --verify-tag --title vX.Y.Z --notes-file notes.md
```

Releases are immutable: once published, the tag cannot move or be reused. Fix a
bad release with a new patch version.

## Move the major tag

Workflows use `danfry1/jev-triage@v0`. Point it at the release:

```sh
git tag -f v0 vX.Y.Z
git push -f origin v0
```

`v0` is a pointer by design, so the tag ruleset leaves it out. Never create a
GitHub release for `v0`: an immutable release would lock the tag.

## Check the release

`gh api repos/danfry1/jev-triage/commits/v0 --jq .sha` prints the same commit as
the `vX.Y.Z` tag.
