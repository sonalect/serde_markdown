# Dependency quarantine

Before adding or bumping an **external** dependency in any language
(crates.io, PyPI, npm, Go modules, git tags, or any other registry), look
up the **publish time of the exact version**. Do not use a version
published less than **2 days** ago.

This is a quiet quarantine against freshly published malicious releases.

- Check the registry API or package page for that version. Do not trust
  memory, download mirrors, or lockfile dates. The `scout` agent can do
  the lookup.
- If the wanted version is too new, take the newest version that is at
  least 2 days old, or wait. Do not add the package if no qualifying
  version exists.
- Applies to new packages and to version bumps of existing ones, git-tag
  pins of forks included. Does not apply to this repo's own workspace /
  path dependencies.
- Applies to every tool `mise.toml` pins: mise filters only what it picks
  itself (`minimum_release_age`), the transitive packages of an npm tool
  for one, not an exact version written there.

## Exemption: the `sonalect` organization

The quarantine does not apply to a project that lives in the same GitHub
organization as this repository (`github.com/sonalect/*`). Take its newest
release at once; do not wait two days. The owner decided this on
12 October 2026, because the organization's own releases are not a
third-party supply chain.

- Still read the release notes and the diff since the pinned tag for
  breaking changes, and run the gate (`commit-after-tests.md`).
- The exemption covers the organization's own repositories only. Whatever
  such a project pulls in from outside (crates, npm, other registries) stays
  under the quarantine when this repository adds or bumps it directly.

## Cargo: ranges in `Cargo.toml`, exact versions in `Cargo.lock`

Decided by the owner on 16 October 2026, for publishing on crates.io:
`[workspace.dependencies]` takes caret ranges (`serde = "1.0.229"`), never
`=` pins, because an exact pin in a published library conflicts with a
consumer on any other version. (The one exception is the library's own
derive, `serde_markdown_derive = "=…"`, published in lockstep.) The
quarantine then lives in `Cargo.lock`:

- Cargo enforces the 2 days itself (owner, 1 December 2026):
  `.cargo/config.toml` sets `registry.global-min-publish-age = "2 days"`
  and `resolver.incompatible-publish-age = "deny"`, respected from Cargo
  1.100. The resolver skips a younger version unless `Cargo.lock` already
  holds it, and names what it skipped. Never set `allow`,
  `CARGO_RESOLVER_INCOMPATIBLE_PUBLISH_AGE`, or
  `CARGO_REGISTRY_GLOBAL_MIN_PUBLISH_AGE` to get around it.
- A version the registry gives no publish time for passes that check
  unchecked: crates.io is still backfilling them. So read
  `git diff Cargo.lock` after any Cargo command that may resolve
  (`cargo update`, a new dependency, a changed feature): every version that
  moved must clear the 2 days. Prefer moving one crate at a time
  (`cargo update -p <crate>`), so the diff stays readable.
- The range's lower bound is the version we test with. Raise it when the
  code needs a newer API, not on every lock bump.

## Renovate

- Renovate holds back what it tracks for the same 2 days
  (`minimumReleaseAge` in `.github/renovate.json5`) and updates
  `Cargo.lock` within the ranges (`rangeStrategy: 'update-lockfile'`).
- Whether the hosted app's Cargo also holds back a transitive crate is not
  verified: look at the lock diff of the pull request before merging.
- A security update does not lift the quarantine. When its fix is younger
  than 2 days, wait.
- Renovate has no exemption for `sonalect`, since nothing it tracks lives
  there. A `sonalect` dependency added later gets a `packageRules` entry
  with `minimumReleaseAge: null`.
