# A release tag carries the release notes

A version tag starts `.github/workflows/release.yml`, and its message
becomes the GitHub Release: the subject is the title, the body the notes.
The workflow refuses a tag that is not annotated, does not point at a
commit on `main`, or has no body. The procedure around it is in
`.claude/skills/versioning/SKILL.md`.

## When

Only when the owner asked to release, after the version commit is on
`main` and pushed. Never tag another branch, never move or recreate a tag
that is pushed, never a lightweight tag. The one exception: a tag whose
workflow failed has no Release and may be deleted and set again on the
fixed commit, before any crates.io publish of that version.

## The message

- **Subject:** `vX.Y.Z: <what this release gives, in one line>`.
- **Body:** the release notes, for someone deciding whether to upgrade.
  Markdown, English. The `CHANGELOG.md` section of the version, in the
  same `### Added` / `### Changed` / `### Fixed` / `### Removed` groups,
  plus, for a breaking change, what a consumer changes (renamed items,
  new signatures, features). No file lists, no commit hashes.

Write it to a file and tag with `--cleanup=verbatim`. Without it git
strips every line that starts with `#`, so every Markdown heading of the
notes is lost. Never let git open an editor.

```bash
notes="$(mktemp)"
cat > "$notes" <<'NOTES'
v0.6.0: what this release gives, in one line

### Added

- One entry per change, as in `CHANGELOG.md`.
NOTES
git tag -a v0.6.0 -F "$notes" --cleanup=verbatim
git tag -l --format='%(contents:subject)%0a%0a%(contents:body)' v0.6.0
git push origin v0.6.0
rm -f "$notes"
```

Read the tag back (the `git tag -l` line) before pushing it: the pushed
message is the published release.

```text
# BAD — the headings are gone, and the notes say nothing
git tag -a v0.6.0 -m "v0.6.0" -m "### Added ..."
# GOOD — file, --cleanup=verbatim, read back, then push
```
