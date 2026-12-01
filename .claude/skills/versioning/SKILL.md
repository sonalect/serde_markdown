---
name: versioning
description: >-
  Bump the crates of this repository in lockstep (Rust-style 0.x or SemVer
  after 1.0.0), update CHANGELOG.md, and create the matching GitHub tag, whose
  CI workflow tests five platforms and publishes the GitHub Release. Use when
  releasing, tagging, publishing a GitHub release, bumping version, editing
  the workspace package version, or adding a CHANGELOG section.
---

# Versioning

One release version for the whole repository: the crates (`serde_markdown`
and every workspace member). Document
versions in `DESIGN.md` / `ROADMAP.md` (`Version 0.1`) are **not** this
number.

## Scheme

Versions are `MAJOR.MINOR.PATCH`. Cargo `version = "0.1.0"` has **no**
`v`. The git tag **does**: `v0.1.0`.

If **major is 0** (Rust approach, also stated in `CHANGELOG.md`):

- Breaking change → bump **minor** (`0.1.0` → `0.2.0`)
- Bugfix or compatible feature → bump **patch** (`0.1.0` → `0.1.1`)

If **major > 0** (standard SemVer):

- Breaking → **major**
- Compatible features → **minor**
- Bugfixes → **patch**

Do not skip numbers. Do not jump to `1.0.0` unless the user explicitly wants a
stable public API.

**Breaking** means consumer-visible (`.claude/rules/consumers.md`): a
renamed or removed public item (function, type, trait, feature), a changed
error kind, a changed `(markdown.body)` option (file, place, import path,
field number), or a document an earlier release wrote that this one cannot
read. Toolchain and CI pins (the tools of `mise.toml`, rustc) are a patch
(0.x) or minor (≥1.0) unless they force a breaking change.

The versions `mise.toml` pins are **not** this number.

## Dependency moves

Renovate's merges leave `CHANGELOG.md` alone
(`.claude/rules/changelog-before-commit.md`). Before moving
`## [Unreleased]` into the release section, add what they changed for
consumers:

```bash
git diff "vPREVIOUS" HEAD -- Cargo.toml rust/markdown/Cargo.toml rust/markdown_derive/Cargo.toml
```

The dependencies are caret ranges, and a consumer resolves its own
versions, so what moved for it is a raised lower bound: every range whose
floor moved, for a crate `serde_markdown` or `serde_markdown_derive` lists
under `[dependencies]` (an optional one included), goes into one
`### Changed` line: `` Dependencies: at least `serde` 1.0.230, `toml`
1.1.7. `` A move of `Cargo.lock` alone changes nothing for a consumer and
stays out. Crates only the examples, tests, or
`serde_markdown-proto` use, and tooling (the tools of `mise.toml`, the
Rust toolchain, GitHub Actions), stay out. A major
move of a crate whose types the public API exposes (`buffa`, `serde`) is
breaking: bump as for a breaking change.

## Lockstep files

Set the same `MAJOR.MINOR.PATCH` everywhere:

- Root `Cargo.toml`: `[workspace.package] version` (members use
  `version.workspace = true`)
- `CHANGELOG.md`: move `## [Unreleased]` notes into `## [MAJOR.MINOR.PATCH] -
  YYYY-MM-DD`; add the version to `## Links` and the reference definitions
  (`[Unreleased]` compare from the new tag, `[MAJOR.MINOR.PATCH]` release URL)

- Root `Cargo.toml`: the exact version of `serde_markdown_derive` in
  `[workspace.dependencies]` (`version = "=MAJOR.MINOR.PATCH"`): the
  published library requires its own derive.
- `README.md`: the `serde_markdown = "…"` examples name the compatible
  range, `MAJOR.MINOR` while major is 0 (`"0.5"`), `MAJOR` after; change
  them only when a release leaves that range.

Refresh `Cargo.lock` (`cargo update --workspace` moves only this
repository's own crates); read its diff.

## Release

Only when the owner asked to release, and only from `main`:

1. Commit the version bump and `CHANGELOG.md` on `main` (after
   `mise run gate`) and push it.
2. Run the workflow by hand on `main` and wait for it: all of CI and the
   publish dry run, no Release.

   ```bash
   gh workflow run Release --ref main
   gh run watch "$(gh run list --workflow Release --branch main --limit 1 --json databaseId -q '.[0].databaseId')"
   ```

3. Create the annotated tag with the release notes as its message and push
   it, exactly as `.claude/rules/release-tag.md` says (a file,
   `--cleanup=verbatim`, read back before the push). Do not backfill older
   tags.

The tag starts `.github/workflows/release.yml`; nothing else does. It:

1. fails at once unless the tag is annotated, points at a commit on
   `main`, has a message body, and is `v` plus the version in `Cargo.toml`
   with `## [MAJOR.MINOR.PATCH]` in `CHANGELOG.md`;
2. runs all of CI (`ci.yml`): `mise run gate` on five platforms, and the
   published crates with the minimum Rust version; and a dry run of the
   publish of both crates;
3. when all of that passes, publishes the GitHub Release for the tag: the
   tag message's subject is the title, its body the notes. Not a draft, not
   a prerelease.

Do not run `gh release create` by hand. A tag whose workflow failed has no
Release: fix the cause on `main`, delete the tag locally and on `origin`,
and tag the fixed commit.

Watch the run with `gh run watch` and return the Release URL when it
succeeds. Run `git` / `gh` from the clone root with unrestricted
permissions.

## Publish on crates.io

When the GitHub Release is published, the owner publishes both crates from
the tag in one call. Cargo orders them (the derive first, the library
requires it) and, in the dry run, checks the library against the local
derive, which a separate dry run of the library could not find on
crates.io:

```bash
git checkout vMAJOR.MINOR.PATCH
cargo publish --locked --dry-run -p serde_markdown_derive -p serde_markdown
cargo publish --locked -p serde_markdown_derive -p serde_markdown
git checkout main
```

It needs the owner's crates.io token (`cargo login`); do not run the
publish itself. A published version can only be yanked, never replaced,
so a release with a problem gets a new patch version. State and next
steps: `.claude/notes/crates-io-publish.md`.

Examples: `v0.1.0`, `v0.1.1`, `v0.2.0`.
