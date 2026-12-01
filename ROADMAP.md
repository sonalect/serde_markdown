# Roadmap

Version 0.1, 17 September 2026.

Work order so the crate `serde_markdown` implements [DESIGN.md](DESIGN.md).
The mapping is already locked: optional first fields block (fenced or
bare YAML/JSON/TOML), then body sections split on top-level `---`,
body fields marked explicitly. M0–M16 are done. M15 ships the
runnable example crates, M16 the async form.

This is not a 1.0 release plan. v1 is 0.x. Compatible additions bump
the patch; breaking API changes bump the minor ([CHANGELOG.md](CHANGELOG.md)).

The first implementation is the crate `serde_markdown` (plus
`serde_markdown_derive` and generated buffa types). Other language
bindings are out of the M stages. M15 is the two in-tree example
crates; other consumers are not a stage. DESIGN.md §12 stays closed.
Do not reopen those rows as new stages; M boxes implement them.

---

## 1. How to track progress

**Stop after every stage.** The owner reviews that stage's result before
the next stage starts. Spec stages (M0): the review artefact is the
document diff. Implementation stages (M1–M16): the review artefact is the
code + test diff, and `mise run gate` is green. Do not start the next M
stage from a verbal claim that the previous one is ready.

Tick a box only when the cited *Check:* exists (implementation) or the
owner has accepted the document diff (spec). Do not tick from a verbal
claim.

| Mark  | Meaning |
| ----- | ------- |
| `[ ]` | Not done |
| `[x]` | Spec: owner accepted the diff. Code: the check lives in the crate tests |

Each stage has **Status:** `not started` | `in progress` | `done`. Set
`done` only when every box in that stage is `[x]`. For M1–M16, Clippy is
clean and `mise run gate` has exited 0 on that tree.

The repository moved from Bazel to Cargo and mise on 1 December 2026
(DESIGN.md §12). The checks of stages done before then name the Bazel
commands that proved them at the time.

If DESIGN.md has not yet decided a path, a field option, a fence
language, or an error kind, stop. Amend DESIGN.md; do not invent a
silent default in `src/`. Do not implement M2 against this charter
alone.

Order: M0 → M1 → … → M16. Do not interleave a later M stage with an
earlier one. M4 may add the derive crate during M3 only if ser/de does
not use it yet; wiring is M5.

---

## 2. Dashboard

| Stage | Status | What closes |
| ----- | ------ | ----------- |
| [M0](#m0-charter) | done | This file; DESIGN.md is the spec |
| [M1](#m1-skeleton) | done | Bazel/Buf, `options.proto`, testdata, stub crate |
| [M2](#m2-parse) | done | `parse.rs`; CommonMark split; sniff; prefix |
| [M3](#m3-error-format-markdown-trait) | done | `Error`, `Format`, `FieldsLayout`, `Markdown` |
| [M4](#m4-derive) | done | `#[derive(Markdown)]` / `#[markdown(body)]` |
| [M5](#m5-yaml-fenced) | done | `to_string` / `from_str` YAML fenced, hand-written |
| [M6](#m6-document-shapes) | done | Bare, unlabeled, prefix, body-only, fence-not-first |
| [M7](#m7-json-toml-bare-serialize) | done | JSON/TOML features; `FieldsLayout::Bare` |
| [M8](#m8-option-and-presence) | done | Trailing vs middle `None`; `Some("")` |
| [M9](#m9-nested-structured-names-whitespace) | done | Nested fields, structured body, rename, whitespace |
| [M10](#m10-wkt) | done | WKT in fence and body via `buffa-types` |
| [M11](#m11-buffa-annotate) | done | `annotate_markdown_body`; generated messages |
| [M12](#m12-io-and-features) | done | `to_vec` / `from_slice` / writer; feature matrix |
| [M13](#m13-documents-once) | done | DESIGN, README, CHANGELOG, this dashboard |
| [M14](#m14-acceptance) | done | Golden round-trips; `bazel test //...` |
| [M15](#m15-runnable-examples) | done | `rust/examples` binaries a caller can run |
| [M16](#m16-async-form) | done | `serde_markdown::tokio`: native async twins (feature `tokio`) |

---

## 3. Locked decisions

M2–M16 implement these. They live in DESIGN.md §12. Do not reopen them
in a later M stage without amending DESIGN.md §12 and this section
first.

1. **Body fields are marked, any type.** Rust: `#[markdown(body)]`.
   Protobuf package `markdown`: `(markdown.body) = true` (proto3 and
   editions). WKT via buffa serde. Not inferred from `Vec<u8>`.
2. **YAML crate is `yaml_serde`.** Not `serde_yaml`, not `serde_yml`.
3. **Serialize default is YAML**, fenced ` ```yaml `. JSON/TOML only if
   `to_string_with_format`.
4. **Fields are first only** (after skipping leading whitespace and
   `---`): a fenced yaml/json/toml code block, or **bare** YAML/JSON/TOML
   mapping before the first `---`. Unlabeled fence / bare slice → sniff.
   Not a mapping → body-only. A later fence is body.
5. **Markdown-aware split** via `pulldown-cmark` (not comrak).
6. **`Option` / proto presence in v1**, trailing-absent omitted,
   middle-absent keeps an empty slot (DESIGN.md §4.4).
7. **TOML** fence language in v1.
8. **Split on top-level dash thematic breaks only**; ignore `***` /
   `___` and any `---` inside containers/fences.
9. **Protobuf option number `20260917`.**
10. **`BODY_FIELDS` uses buffa proto3 JSON names** (`published_at` →
    `publishedAt`).
11. **Handwritten `Error` / `ErrorKind`.** No `thiserror`, no `anyhow`,
    no proto error envelope. Callers match `kind()`. `Syntax` has a
    byte offset. Decoder and IO failures are `source()`.

Open questions in DESIGN.md: none.

---

## Examples

Runnable crates are [`rust/examples/page`](rust/examples/page) (hand-written
struct) and [`rust/examples/protobuf`](rust/examples/protobuf) (protobuf
`Page`, compiled in that crate's `build.rs` with `buffa_build` and
`annotate_markdown_body`). Both print the same fenced YAML document. How
to run them is in [README.md](README.md). M15 ships those crates.

---

## 4. Out of M0–M16

These must not block a stage in §2. Writes in M2–M16 must not depend on
them.

- Pandoc / Jekyll `---` YAML `---` front matter as an alternate syntax
  (DESIGN.md §10).
- Splitting body by ATX headings (`## Intro`) instead of `---`.
- Streaming huge files.
- Preserving YAML comments, anchors, or key style.
- `no_std`.
- Generated `Markdown` impl for buffa **views**.
- Forking `buffa-codegen`.
- Treating proto `bytes` body fields as raw UTF-8 (they stay proto JSON
  base64 unless DESIGN.md adds an opt-in later).
- `thiserror` / `anyhow` / a proto error envelope for crate `Error`
  (DESIGN.md §7 / §12).
- `Any` packing with a `TypeRegistry` (DESIGN.md §4.3 / §9: later).
- crates.io publish; crate version number for a 1.0.
- Other language bindings.

---

## M0. Charter

**Status:** done

**Codes:** none yet. This stage does not change `src/`.

Record that DESIGN.md is the spec and point the package at this work
order. Do not implement parse or ser/de.

- [x] `ROADMAP.md` exists and §3 matches DESIGN.md §12.
- [x] README names this file next to DESIGN.md.
- [x] DESIGN.md §11 defers stage order to this file.
- [x] Owner has reviewed this file. Next stage is M2 (M1 is already
      done), not M5.

**Review:** this document. Stop.

---

## M1. Skeleton

**Status:** done

**Codes:** DESIGN.md §5.1, §6.4–6.5, §9 (fixtures on disk).

Close only after M0 exists. The tree already compiled before this file.
Do not reopen the build and Buf shape in a later M stage without amending
DESIGN.md §6.5.

- [x] Workspace crates `serde_markdown` and `serde_markdown-proto`
      build (`cargo test -p serde_markdown`, `cargo test -p serde_markdown-proto`).
- [x] `rust/markdown/proto/markdown/options.proto` is proto3, package `markdown`,
      field `body = 20260917` on `FieldOptions`.
- [x] `bazel run //proto/markdown:generate` writes
      `rust/proto/markdown/`; `bazel test //proto/markdown:generate_test`
      and `//proto/markdown:lint` pass.
- [x] Fixture messages live in `proto/markdown/testdata/` (not the public
      `markdown` API). Golden Markdown lives in
      `rust/markdown/testdata/markdown/`. Hand-written structs and
      constructors live in `rust/markdown/src/testdata/`.
- [x] `bazel test //rust:lint` `//bazel:lint` `//bazel:markdown` pass.
- [x] Public API is still a stub (a `DESIGN` const, removed in 0.5.0). No `from_str` /
      `to_string` yet.

**Review:** skeleton. Stop. Do not start parse in this stage.

---

## M2. Parse

**Status:** done

**Codes:** DESIGN.md §2.5–2.7, §6 (`parse.rs`).

Close only after M1. Implement the CommonMark split only. Do not
deserialize YAML/JSON/TOML in this stage.

Recommended files: `src/parse.rs`. Tests may `include_str!` the goldens
already in `testdata/markdown/`.

- [x] `OffsetIter` over `pulldown-cmark` events. Track block nesting
      (blockquote, list, item, table, footnote).
- [x] Leading Unicode whitespace and top-level dash `---` are discarded
      (`page.leading_prefix.md`). They are not a body section.
- [x] First top-level fenced code block whose info string (trimmed,
      case-insensitive, first token) is `yaml` / `yml` / `json` /
      `toml` or empty is the fields fence. Any other info string is
      not fields (`page.fence_not_first.md`).
- [x] Unlabeled first fence and a bare first slice report a sniff
      hint: `{` / `[` → JSON; TOML-shaped first line → TOML; else YAML
      (DESIGN.md §2.6). Empty fence inner text → YAML. Do not run the
      YAML/JSON/TOML parsers yet.
- [x] If there is no fields fence, the text until the next top-level
      dash `---` (or EOF) is a bare-fields candidate. Mapping vs not is
      M6; this stage only yields the slice.
- [x] Body splits on remaining top-level dash `---` only.
      `page.split.fence.md`: `---` inside a fence does not split.
      `page.split.stars.md`: `***` / `___` do not split.
      `page.split.list.md`: `---` inside a list item does not split.
- [x] Public parse type is crate-private unless rustdoc in M12 needs it.
- [x] `bazel test //...` green. Owner has reviewed the diff.

**Review:** split tests. Stop. Do not call `yaml_serde` in this stage.

---

## M3. Error, Format, Markdown trait

**Status:** done

**Codes:** DESIGN.md §5 (`Format`, `FieldsLayout`, `Markdown`), §7.

Close only after M2.

- [x] Handwritten `Error` / `ErrorKind` in `error.rs` (no `thiserror`,
      no `anyhow`, not a proto message). Implements `std::error::Error`,
      `Display`, `serde::{ser,de}::Error` by hand. Kinds: `Syntax`,
      `FrontMatter`, `Body`, `Type`, `FormatDisabled`, `Io`. Callers
      match `kind()`. `Syntax` has a byte offset. `FrontMatter` and
      `Io` (and structured-body decoder failures under `Body`) set
      `source()`.
- [x] `Format` is `Yaml` (default) / `Json` / `Toml`.
      `FieldsLayout` is `Fenced` (default) / `Bare`.
- [x] `Markdown` trait: `const BODY_FIELDS: &'static [&'static str]`.
      Testdata hand-written types implement it (lists already in
      `src/testdata/types.rs`).
- [x] Root that is not a named struct is `Type` (tests may wait for
      M5 if they need `to_string`).
- [x] Module layout matches DESIGN.md §6.4 for the files this stage
      adds (`error.rs`, `format.rs`, `markdown.rs`). `ser.rs` / `de.rs`
      may exist as stubs.
- [x] `bazel test //...` green. Owner has reviewed the diff.

**Review:** public types without round-trip. Stop.

---

## M4. Derive

**Status:** done

**Codes:** DESIGN.md §3.1.

Close only after M3. Ser/de may still use a manual `Markdown` impl until
M5. Do not parse proto options here (M11).

- [x] Workspace crate `serde_markdown_derive` with
      `#[derive(Markdown)]` and `#[markdown(body)]`.
- [x] Emitted `BODY_FIELDS` uses the **Serde field name** (after
      `rename`). A compile-fail or unit test covers `publishedAt` vs
      `published_at` (`types::JsonNames`).
- [x] Feature `derive` on `serde_markdown` (DESIGN.md §5.1). Default
      features may include it; Bazel still links it.
- [x] `bazel test //...` green. Owner has reviewed the diff.

**Review:** derive crate. Stop.

---

## M5. YAML fenced

**Status:** done

**Codes:** DESIGN.md §2.1, §4.1–4.2, §5 `to_string` / `from_str`, §6.3,
§8.

Close only after M4. Hand-written structs only. Default serialize:
`Format::Yaml` + `FieldsLayout::Fenced`.

- [x] `to_string` / `from_str` exist. `from_str(to_string(x)) == x` for
      `types::Page` without `published` (`page.fenced.yaml.md` as
      deserialize input; serialize need not be byte-identical).
- [x] Fence language on serialize is labeled `yaml`. One newline after
      the closing fence; separator `\n---\n`; no newline added at EOF;
      no leading blank line; no trailing `---` after the last section
      (DESIGN.md §8).
- [x] Body `String` sections are raw (no extra quotes). Front-matter
      keys are Serde names. `yml` as a deserialize tag is accepted
      (`page.fenced.yml.md`).
- [x] Fields-only document omits body (`fields_only.fenced.yaml.md`).
      All-body with a fence is not this stage.
- [x] `bazel test //...` green. Owner has reviewed the diff.

**Review:** YAML fenced round-trip. Stop.

---

## M6. Document shapes

**Status:** done

**Codes:** DESIGN.md §2.4–2.6.

Close only after M5. Deserialize the rest of the Page-shaped goldens.
Serialize may still be fenced YAML.

- [x] Bare YAML/JSON/TOML first slice that is a mapping is fields
      (`page.bare.yaml.md`, `page.bare.json.md`, `page.bare.toml.md`).
- [x] Unlabeled first fence sniffs (`page.unlabeled.yaml.md`,
      `.json.md`, `.toml.md`). Sniffed JSON/TOML parse failure is
      `FrontMatter`, not a fallback to YAML.
- [x] Leading whitespace / `---` prefix is ignored
      (`page.leading_prefix.md`).
- [x] First slice that is not a mapping is body-only
      (`body_only.two_sections.md`). Prose then a later ` ```yaml ` is
      body (`page.fence_not_first.md`): that fence is not fields.
- [x] `page.split.*` round-trip as one first body section plus
      appendix (split behaviour from M2, now through `from_str`).
- [x] `bazel test //...` green. Owner has reviewed the diff.

**Review:** document shapes. Stop.

---

## M7. JSON, TOML, bare serialize

**Status:** done

**Codes:** DESIGN.md §2.2–2.4, §5 `to_string_with_format` /
`to_string_with`, §5.1 feature errors.

Close only after M6.

- [x] `to_string_with_format(..., Format::Json)` writes a labeled
      ` ```json ` fence (pretty, 2 spaces). Same for `Toml` and
      `toml::to_string_pretty`. Goldens `page.fenced.json.md` /
      `page.fenced.toml.md` deserialize.
- [x] `FieldsLayout::Bare` writes DESIGN.md §2.4 (no fence; `---`
      before the first body section). `to_string` still fenced YAML.
- [x] `from_str` of ` ```json ` without the `json` feature is
      `FormatDisabled`. Same for yaml/toml. A test crate or
      `trybuild`/feature-gated test covers at least one disabled
      format.
- [x] `bazel test //...` green. Owner has reviewed the diff.

**Review:** formats and bare serialize. Stop.

---

## M8. Option and presence

**Status:** done

**Codes:** DESIGN.md §4.4.

Close only after M7. Use `types::OptionalBody` and
`optional.*.md`.

- [x] `Some("a"), None, Some("c")` ↔ `optional.middle_none.md`.
- [x] Trailing absent omitted (`optional.trailing_none.md`).
- [x] Leading absent is an empty first section
      (`optional.leading_none.md`).
- [x] `Some("")` is a section whose content is the two characters `""`
      (`optional.empty_string.md`).
- [x] Extra `---` lines belong to the last field (no too-many error).
      Missing section for
      a required body field → `Body`. Empty section for a required
      structured type → `Body` (may wait for M9 if no fixture yet).
- [x] `bazel test //...` green. Owner has reviewed the diff.

**Review:** presence matrix. Stop.

---

## M9. Nested, structured, names, whitespace

**Status:** done

**Codes:** DESIGN.md §4.1–4.2, §8, §9 (nested / rename / whitespace).

Close only after M8.

- [x] Nested front matter (`nested.fenced.yaml.md`,
      `types::NestedFields`).
- [x] Structured body section is fence-format dump of the object
      (`structured.fenced.yaml.md`, `types::Article`).
- [x] `#[serde(rename)]` / proto3 JSON names: Markdown keys are
      `publishedAt` / `bodyNote` (`names.fenced.yaml.md`).
- [x] Do not trim section interiors. Trailing spaces and internal
      blank lines survive (`whitespace.unicode.md`). Unicode in body
      is UTF-8.
- [x] `bazel test //...` green. Owner has reviewed the diff.

**Review:** nested and whitespace. Stop.

---

## M10. WKT

**Status:** done

**Codes:** DESIGN.md §4.3.

Close only after M9. Hand-written structs with `buffa_types` and the
generated `WellKnown` message as a deserialize target if the `Markdown`
impl is still manual. Generated `Markdown` impl is M11.

- [x] `well_known.fenced.yaml.md` round-trips Timestamp, Duration,
      Empty, Struct, FieldMask, Int32Value in the fence; Timestamp and
      Duration as body sections (raw RFC 3339 / `"1.5s"` form).
- [x] Do not hand-roll RFC 3339. Mapping is buffa proto3 JSON serde.
- [x] `page.published.yaml.md` sets `published` on `types::Page` /
      generated `Page`.
- [x] `Any` is not required. Document that callers who need `Any`
      install a registry (DESIGN.md §4.3); no test in this stage.
- [x] `bazel test //...` green. Owner has reviewed the diff.

**Review:** WKT. Stop.

---

## M11. Buffa annotate

**Status:** done

**Codes:** DESIGN.md §3.2 (buffa integration).

Close only after M10. `options.proto` already exists (M1). This stage
is the helper and generated-message round-trips.

- [x] Feature `buffa`: `annotate_markdown_body` walks a
      `FileDescriptorSet`, finds `(markdown.body) = true`, injects
      `#[derive(Markdown)]` / `#[markdown(body)]` via buffa
      `message_attribute` / `field_attribute`. No fork of
      `buffa-codegen`.
- [x] `BODY_FIELDS` on generated types uses proto3 JSON names
      (`occurredAt`, `bodyNote`).
- [x] Generated `Page`, `Proto3Page`, `JsonNames`, `OptionalBody`,
      `Article`, `WellKnown` round-trip the matching goldens
      (`from_str` / `to_string`). proto3 `optional` body works.
- [x] Views (`PageView`) are not `Markdown` (DESIGN.md §10).
- [x] `bazel test //...` green. Owner has reviewed the diff.

**Review:** generated messages. Stop.

---

## M12. IO and features

**Status:** done

**Codes:** DESIGN.md §5 (`to_vec`, `to_writer`, `from_slice`,
`from_reader`), §7 `Io` / `FormatDisabled`, §8 UTF-8.

Close only after M11.

- [x] `to_vec` / `to_writer` / `from_slice` / `from_reader` match
      `to_string` / `from_str`. `from_slice` fails on invalid UTF-8.
- [x] rustdoc on the public surface states the mapping itself;
      examples use `Page` or a 5-line struct.
- [x] Feature matrix: default features include yaml/json/toml as in
      DESIGN.md §5.1 (derive/buffa as decided in M4/M11). Disabled
      format still `FormatDisabled`.
- [x] `bazel test //...` green. Owner has reviewed the diff.

**Review:** IO and features. Stop.

---

## M13. Documents once

**Status:** done

Close only after M12 and green tests. One pass over documents that still
contradict the code. Do not polish twice.

- [x] DESIGN.md, README, this file's dashboard statuses, and module
      rustdoc match shipped behaviour (function names, feature names,
      error kinds, defaults).
- [x] DESIGN.md §11 is a pointer to this file, not a second checklist.
- [x] CHANGELOG `## [Unreleased]` states what M2–M12 shipped when this
      work is committed; this box is the note, not a separate
      changelog-only commit.
- [x] Owner has reviewed the docs diff.

**Review:** document consistency. Stop.

---

## M14. Acceptance

**Status:** done

Close only after M13.

- [x] Every golden in `testdata::goldens::ALL` that is a supported
      round-trip deserializes to the matching `values::*` constructor
      (or an explicit skip list in the test for serialize-only /
      parse-only files, named in rustdoc).
- [x] `from_str(to_string(x)) == x` for the hand-written and generated
      constructors in `src/testdata/values.rs` that are complete values
      (not trailing-`None` serialize shapes already covered in M8).
- [x] `page.split.*` still do not split on inner `---` / `***` / lists.
- [x] `bazel test //...` green (includes `//rust:lint`,
      `//proto/markdown:lint`, `//proto/markdown:generate_test`,
      `//bazel:markdown`). Owner has reviewed the fixture tests.

**Review:** acceptance. After this, start M15 (runnable examples).

---

## M15. Runnable examples

**Status:** done

**Codes:** DESIGN.md §2.1, §3.1–3.2.

Close only after M14. Two workspace binaries a caller can run. Do not
embed those programs in this file. Mapping is unchanged.

- [x] `rust/examples/page`: hand-written `Page` with `#[markdown(body)]`
      on `text1` / `text2`. `cargo run -p example-page` and
      `bazel run //rust/examples/page` print DESIGN.md §2.1 (labeled
      `yaml` fence, two body sections) and round-trip `from_str`.
- [x] `rust/examples/protobuf`: proto3 `package example` message with
      `(markdown.body) = true` on `text1` / `text2`. Consumer path:
      `build.rs` + `buffa_build` + `annotate_markdown_body` (no checked-in
      `generated/`, no manual `Markdown` impl). Bazel:
      `cargo_build_script` + proto toolchain prebuilt (`protoc_prefix`).
      `BODY_FIELDS` is `["text1", "text2"]` from the derive. Same Markdown
      as the struct example. `cargo run -p example-protobuf` (needs
      `PROTOC`) and `bazel run //rust/examples/protobuf`.
- [x] README and DESIGN.md layout name `rust/examples/`. This file's
      dashboard row is this stage. Tests cover both binaries
      (round-trip and the printed document).
- [x] `bazel test //...` green (includes `//rust:lint`). Owner has
      reviewed.

**Review:** runnable examples. Stop.

---

## M16. Async form

**Status:** done

**Codes:** DESIGN.md §5 (Async form), §6.4.

Callers that are async from top to bottom call the library without a
`spawn_blocking`. Mapping is unchanged; the async form writes and reads the
same documents.

- [x] Writing and reading are one algorithm in steps (`WriteDoc`,
      `ReadDoc`, `src/drive.rs`); the sync functions run them with no yield
      point. Proof: the existing round-trip and golden tests, unchanged.
- [x] Feature `tokio` (off by default) adds `serde_markdown::tokio` with an
      async twin of every function, under the same name. Proof:
      `tokio::tests::every_writer_gives_the_sync_document`,
      `every_reader_gives_the_sync_value`,
      `the_async_form_fails_as_the_sync_form_does`, `an_io_failure_is_io`.
- [x] Native: `consume_budget` between steps, no thread, no blocking pool.
      Proof: `drive::tests::with_tokio::a_long_job_lets_another_task_run_on_a_single_thread`,
      `the_async_driver_gives_the_sync_result_and_does_not_yield_outside_a_runtime`,
      `tokio::tests::no_call_needs_a_thread_or_a_runtime` (also checks the
      futures are `Send`).
- [x] `rust/examples/tokio`: a hand-written `Page` through the async form
      on a tokio runtime — `to_string` / `from_str`, a file round-trip with
      `to_writer` / `from_reader` over `tokio::fs`, and pages rendered in
      parallel tasks on a multi-thread runtime. `cargo run -p
      example-tokio` and `bazel run //rust/examples/tokio`. Proof:
      `//rust/examples/tokio:lib_test`.
- [x] `bazel test //...` green (the library targets build with `tokio`).
      Owner has reviewed.

**Review:** async form. Stop.

---

## 5. What this plan does not decide

- Crate version number for a crates.io release (CHANGELOG / 0.x rules
  at publish).
- Exact `Error` `Display` wording (rustdoc on `Error`; this plan does not
  lock strings).

---

## 6. Open questions

None. DESIGN.md §12 is closed. If the owner rejects a locked decision in
§3, amend DESIGN.md §12 and this file before further work.

---

## 7. Consumers

Out of this plan except the two crates in M15. After M14 a consumer
adds `#[derive(Markdown)]` (or imports `options.proto` and runs
`annotate_markdown_body`) and calls `from_str` / `to_string`. See
[`rust/examples/`](rust/examples/). How any one consumer wires that into
their tree beyond those examples is not an M stage.
