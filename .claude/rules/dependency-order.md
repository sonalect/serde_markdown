# Dependency list order

When adding, removing, or bumping a dependency, put it in its sorted place.
Do not append at the bottom.

## Cargo.toml

- Every dependency, external or path, is declared once, in the root
  `[workspace.dependencies]`, with its version and default features. A
  crate takes it with `{ workspace = true }`, adding only `features`,
  `optional`, or (edition 2024) `default-features`. No version in a member
  manifest. A crate only an example uses gets a comment there saying so.
- An unused dependency fails the build: `[workspace.lints.cargo]`
  `unused_dependencies = "deny"` (Cargo 1.100). Remove it, do not allow
  it. A crate a feature brings for its effect alone, with no call in the
  code, is named by `use <crate> as _;` with a comment saying why.
- `[workspace.members]`: alphabetical by path.
- `[workspace.dependencies]`, `[dependencies]`, `[dev-dependencies]`,
  `[build-dependencies]`, per-target tables: two zones, decided by the
  owner (7 October 2026):
  1. this repository's path crates (`serde_markdown`,
     `serde_markdown-proto`, `serde_markdown_derive`), alphabetical;
  2. third-party crates, alphabetical by package name.

  Optional crates stay in the same sort, not in a block at the end.

```toml
# BAD — the path crate among the third-party ones, buffa dumped at the bottom
pulldown-cmark = { workspace = true }
serde = { workspace = true }
serde_markdown_derive = { workspace = true, optional = true }
yaml_serde = { workspace = true, optional = true }
buffa = { workspace = true, optional = true }

# GOOD
serde_markdown_derive = { workspace = true, optional = true }
buffa = { workspace = true, optional = true }
pulldown-cmark = { workspace = true }
serde = { workspace = true }
yaml_serde = { workspace = true, optional = true }
```

## mise.toml

`[tools]` and `[tool_alias]`: grouped by purpose under a comment (Protocol
Buffers, GitHub Actions, Rust, Markdown), the entries of a group alphabetical, a plugin
right after the tool it plugs into.

Does not replace `dependency-quarantine.md`, which applies to every tool
`mise.toml` pins.
