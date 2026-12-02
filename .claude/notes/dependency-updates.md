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
| the other tools, one PR each | `mise.toml`: buf, protoc, zizmor, cargo-deny, node, markdownlint-cli2 (mise manager) | GitHub releases, Node, npm |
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

## Seen after the move to mise (1 December 2026)

- CI and `release.yml` passed on all five platforms; `v0.6.0` was
  released through the workflow.
- The hosted app read the new configuration within a minute of the push:
  the Dependency Dashboard lists the crates, the five tools of the mise
  manager, both buffa plugins (regex), the toolchain, and the actions (the
  `ubuntu` runner label among them), and held a one-day-old Node back.
- Crate updates move `Cargo.lock` alone: with `update-lockfile`, from
  16 October 2026 on, the crate pull requests (#14, #16, #17, #19) changed
  no `Cargo.toml`. A version outside the range does edit `Cargo.toml`;
  `in-range-only` would never propose it.
- The old `repin.yml` fought Renovate: on #17 Renovate force-pushed its
  own commit again and again (61 times, the last seven with one identical
  tree), which dropped the repin commit, and the job added it back.
  `relock.yml` pushes the same way: watch for the same loop.
- GitHub gave no `macos-arm64` runner four times that day ("The job was
  not acquired by Runner of type hosted"). **How to apply:** rerun the
  failed jobs (`gh run rerun <id> --failed`).
- "Install the tools" failed four times with a checksum mismatch: protoc
  twice and cargo-deny once on `windows-arm64`, zizmor once on
  `linux-amd64`. The lock, GitHub's digests, and fresh downloads agreed on
  the three assets, and the digests the runners got matched no asset of
  the zizmor and cargo-deny releases. Cause, from the release notes of
  mise 2026.12.0: GitHub's release CDN sometimes answers `618 jwt:expired`,
  and older mise saved that body as the download. The logs show no status,
  so this is a match, not a proof. mise 2026.12.0 (published
  1 December 2026, 07:13 UTC) retries it. **How to apply:** move
  `min_version` and `MISE_VERSION` to it once the quarantine lets it
  through (3 December 2026); until then rerun the failed jobs. The check
  did its work: never loosen it.

Decided by the owner (1 December 2026): delete `relock.yml`, with
`REPIN_TOKEN` and `gitIgnoredAuthors` of `renovate.json5`, once a tool
pull request shows that Renovate commits `mise.lock` itself (Node 26.14.0
is expected to be the first). A buffa update then takes `mise lock` and
`mise run generate` by hand on its branch.

Still not seen:

- A tool pull request: whether the hosted app updates `mise.lock` (format
  5) itself. Its source runs `mise lock <tools>` for the mise manager's
  tools, not for the regex manager's. If it does, `relock.yml` is needed
  for the buffa plugins alone, and a buffa update needs a hand on the
  branch anyway (`mise run generate`).
- A security pull request: Renovate ignores `minimumReleaseAge` for it,
  and what Cargo's quarantine does then is unknown.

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
