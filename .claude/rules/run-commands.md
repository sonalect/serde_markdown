# Run commands from this repository

Every `mise`, `cargo`, and `buf` command **must** run in this clone's
root: the directory with `mise.toml` and the workspace `Cargo.toml`. The
Bash tool's working directory persists between calls and may have drifted
(another repository may be the session's primary directory), so `cd` to
the root by absolute path in the same command when unsure. Never run them
from a sibling project, a scratch or tmp directory, or a subdirectory.

## Generate

The generated Rust of `proto/markdown` is checked in under
`rust/proto/markdown`. After changing a fixture `.proto`, run
`mise run generate` before tests, and read the diff. The generated files
are test fixtures, not public API. `mise run check:generate` fails while
the tree differs from the plugins' output. Never edit a generated file by
hand.

## Fast loop and gate

- `cargo test --workspace --all-features` and
  `cargo clippy --workspace --all-targets --all-features`: the fast loop.
  Without `--all-features` the async form (feature `tokio`) is not tested.
  `example-protobuf` compiles its proto in `build.rs` and needs `protoc`:
  run Cargo with the tools of `mise.toml` on `PATH` (an activated mise, or
  `mise exec -- cargo …`).
- `mise run gate`: the gate before a commit (`commit-after-tests.md`). It
  runs `check:generate` (`rust/proto/markdown` against the plugins'
  output), `lint:proto` (buf lint and buf format), `lint:rust` (clippy),
  `fmt:rust` (`cargo fmt --check`), `deny:rust` (cargo-deny,
  `deny.toml`), `audit:tools` (`mise audit`: the versions `mise.toml`
  pins against OSV.dev), `lint:actions` (zizmor over
  `.github/workflows`), `lint:markdown` (markdownlint over every `*.md`,
  `.claude/` included), and `test`. `mise tasks` lists them; each runs
  alone as `mise run <task>`. `mise run format` fixes Rust and proto
  formatting.
- `lint:rust` and `test` run the whole workspace with every feature, then
  `serde_markdown` alone in each reduced feature set. A new feature, or a
  new `cfg` on one, goes into the list of both tasks.

## Tools

`mise.toml` pins every tool outside Cargo; `mise.lock` holds its URL and
sha256 per platform. After changing a version in `mise.toml`, run
`mise lock` (no `--platform`: it locks every platform the file holds, and
adds none; Intel macOS is not one of them) and
commit `mise.toml`, `mise.lock`, and `.mise/locks/` (the lock of an npm
tool's packages) together.

## No sandbox

Do not run `mise`, `buf`, or `cargo` inside a command sandbox. mise and
Cargo need the network for tools, crates, and the RustSec database, the
caches live under the home directory, and generate writes into the source
tree. If Bash sandboxing is on, run these with
`dangerouslyDisableSandbox: true`.
