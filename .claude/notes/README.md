# Project notes

Project state, deferred work, measurements, and references that must
outlive one machine (see `.claude/rules/project-notes.md`). Read this index
before planning; open a note when its topic comes up.

| Note | What it holds |
| - | - |
| `crates-io-publish.md` | crates.io: both crates published (0.6.0 the latest); Knowqore and Trusted Publishing still to do |
| `dependency-updates.md` | Renovate, CI, and the relock workflow: what is tracked, the trial schedule, what to verify after the move to mise |

## References

- Design and decisions: `DESIGN.md` (§12 resolved decisions); work order:
  `ROADMAP.md`.
- Anchor consumer: Knowqore, `github.com/sonalect/knowqore`, usually
  cloned as `../knowqore` (`.claude/rules/consumers.md`). On 1 December
  2026 it takes the crate by Cargo git tag `v0.5.1`, with no Bazel module
  of this library, and `git grep` finds no use of `options.proto` there.
- The build setup is taken from `../protocontract-buffa.rs` (`mise.toml`,
  the quarantine, `release.yml`).
