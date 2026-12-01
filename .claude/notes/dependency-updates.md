# Dependency updates

Renovate (the Mend Renovate App) opens the update pull requests; CI tests
them. Set up 8 October 2026; moved from Bazel to mise on 1 December 2026.

## Pieces

- `.github/renovate.json5`: what Renovate tracks, the groups, the schedule,
  the 2-day quarantine (`dependency-quarantine.md`).
- `.github/workflows/ci.yml`: `mise run gate` on five platforms (Linux and
  Windows on amd64 and arm64, macOS on arm64; the owner dropped Intel macOS
  on 1 December 2026) and the minimum Rust version, on every
  pull request and on main; `release.yml` calls it for a `v*` tag.
- `.github/workflows/relock.yml`: on a `renovate/` branch that touches
  `mise.toml`, runs `mise lock` and pushes `mise.lock` and `.mise/locks`
  with the secret `REPIN_TOKEN` (fine-grained token, Contents read and
  write on this repository). Renovate's mise manager locks the tools it
  knows (it needs mise 2026.7.12 or newer for that); the regex manager of
  the buffa plugins does not.
- Dependabot alerts are on; Renovate opens security updates from them
  outside the schedule.

## What is tracked

| What | Files | Source |
| - | - | - |
| one PR per crate | `Cargo.lock` within the `Cargo.toml` range; `Cargo.toml` only for a version out of it | crates.io |
| `buffa` (grouped) | the buffa crates; the two `protoc-gen-buffa*` in `mise.toml` (regex manager) | crates.io, `anthropics/buffa` releases |
| the other tools, one PR each | `mise.toml`: buf, protoc, cargo-deny, node, markdownlint-cli2 (mise manager) | GitHub releases, Node, npm |
| `Rust toolchain` | `rust-toolchain.toml` | Rust release channel (`rust-version`) |
| `GitHub Actions` | `.github/workflows/*.yml`, pinned by digest | GitHub |

Not tracked, moved by hand:

- the `runs-on` labels of the workflows (`ubuntu-26.04`, `macos-26`,
  `windows-2025`, ...), when GitHub ships a new image (list:
  `actions/runner-images` README);
- `MISE_VERSION` and its checksums: five `mise_sha256` in `ci.yml`, and
  `MISE_VERSION` and `MISE_SHA256` in `relock.yml`, from the release's
  `SHASUMS256.txt`; `min_version` in `mise.toml` when the lock needs it;
- `rust-version` in `Cargo.toml` (the MSRV is a promise to consumers);
- transitive crates (no lock-file maintenance; cargo-deny in the gate and
  the alerts cover vulnerabilities).

`mise audit` (in the gate) checks the pinned tool versions against
OSV.dev. A finding turns every run red until the tool moves to a fixed
version that is old enough.

A `buffa` update changes the generated fixtures: its pull request is red on
`check:generate` until `mise run generate` runs on the branch.

## To verify after the move to mise (1 December 2026)

None of this can run locally.

- CI on all five platforms, Windows ARM64 first: buf, the x64 builds of
  protoc, the buffa plugins, and cargo-deny under emulation.
- The dry run of the release: `gh workflow run Release --ref main`.
- The Dependency Dashboard lists the mise tools and both buffa plugins.
- `mise.lock` is format 5 and `min_version` is 2026.11.15. Whether the
  hosted app's mise is that new; if it is older, it cannot update the
  lock, and `relock.yml` has to.
- The first tool pull request: whether the hosted app updates `mise.lock`
  itself, and whether `relock.yml` pushes when it does not.
- The first security pull request: what Cargo's quarantine does inside
  Renovate when the fix is younger than 2 days.

## Changelog

Renovate's pull requests do not touch `CHANGELOG.md`. The dependency
moves consumers see are written at release, from the diff since the last
tag (`versioning` skill, "Dependency moves"); decided 8 October 2026, so
merges stay one click and the PRs never conflict over `## [Unreleased]`.

## Schedule

Trial: every day before 06:00 UTC (`schedule` in `renovate.json5`), so the
flow can be watched. **How to apply:** once the owner trusts it, change it
to weekly, e.g. `['* 0-5 * * 1']`.

## To watch during the trial

- The Dependency Dashboard issue: an update shown as pending forever means
  its datasource gives no release date and the quarantine never lets it
  through. Then decide per group.
- A red PR: a stale `mise.lock` (`relock.yml`), stale generated fixtures (a
  `buffa` update), a breaking major, or a new duplicate crate for
  `deny.toml`.
