# Changelog

Current release: **[v1.7.1](https://github.com/JesseRaber/multi-agent-folder-cleanup/releases/tag/v1.7.1)** (2026-10-09). The full history is [CHANGELOG.md](https://github.com/JesseRaber/multi-agent-folder-cleanup/blob/main/CHANGELOG.md). This page does not replace it.

## v1.7.1 — align with Project Rules 4.0.0

- Bundled optional rules are now Project Rules 4.0.0: section 0 (minimum rules), invariant sections 1–12, and a per-project section 13 template. `SECTION_0_PASTE_IN.txt` for hosts that never read the folder.
- Work mode: read-only limits task files (not the session log unless all writes are prohibited); one tool slug per runtime; one pre-edit copy per shared file per session only before a full-file replacement; apply leftover PENDING rows from `Incoming/*/_PROVENANCE.md`; Windows PowerShell 5.1 write rules (no `>>` or unencoded `Set-Content`/`Out-File` on shared records).
- Helpers: `--orient` treats closed sessions as closed (never possibly active), uses file times for activity, prints the window used, counts provenance PENDING, lists slug/runtime collisions, and warns under PowerShell 5.1. `--session-index` treats declared slugs as standard. `--pending` lists provenance PENDING lines. `--portfolio` gains core-match and Section 13 complete columns. `verify_records.py` flags NUL bytes and UTF-16 damage.
- Independent review fixes included. Optional rules section 13 ships with a placeholder so an unfilled copy never opts in sequential writers.
- Release notes: [v1.7.1](https://github.com/JesseRaber/multi-agent-folder-cleanup/releases/tag/v1.7.1).

## v1.7.0 — add-only agents, sequential writers, sync-copy and pending-file checks

- Add-only agents upload into a dated `Incoming/` folder with `_PROVENANCE.md` (never a new top-level folder).
- Opt-in sequential writers: owner adds a `Sequential writers:` line; active agent edits shared records directly with read-back when no other writer looks active.
- Leftover pending files (`PENDING_<TARGET>.md`) are applied by the next qualifying writer when the base still matches.
- Sync conflict copies and same-name files are reported, never merged or deleted by the skill.
- Cloud connector guidance: work by file id, state view and time, stage replacements.
- Expanded audit sections and helpers (`--pending`, enhanced `--orient` and `--portfolio`). Optional Project Rules 3.3.0.
- Release notes: [v1.7.0](https://github.com/JesseRaber/multi-agent-folder-cleanup/releases/tag/v1.7.0).

## v1.6.3 — portfolio audit corrections

- Filename-derived session times, nonstandard session filenames, brief portfolio matrix shows every child, running helper path/version, non-loading instruction backup names, pending-edit retention, device helper access route.
- Release notes: [v1.6.3](https://github.com/JesseRaber/multi-agent-folder-cleanup/releases/tag/v1.6.3).

## v1.6.2 — release safety

- Grok routed to the `-microsoft-copilot-agent-only` package (Grok rejects the Universal ZIP's `.ps1`; owner upload test 2026-10-05).
- Draft-first release workflow: refuses an existing release, requires the notes file, never replaces published assets.
- `packaging/check_versions.py`, `packaging/verify_release.py` and `HOST_INSTALL_LOG.md` added; Windows and Linux builds give identical archives.
- No change to the skill's modes or rules.
- Release notes: [packaging/RELEASE_NOTES_v1.6.2.md](https://github.com/JesseRaber/multi-agent-folder-cleanup/blob/main/packaging/RELEASE_NOTES_v1.6.2.md).

## v1.6.1 — record verification

- Added read-only `scripts/verify_records.py`: SHA-256, UTF-8, BOM, line endings, mojibake markers, unresolved Markdown relative links, table damage, `--compare`, and `--expect-sha256`.
- Work mode asks agents to cite that output before calling a shared-record edit verified.
- Release notes: [packaging/RELEASE_NOTES_v1.6.1.md](https://github.com/JesseRaber/multi-agent-folder-cleanup/blob/main/packaging/RELEASE_NOTES_v1.6.1.md).

## v1.6.0 — shared-record, rerun, and privacy safeguards

- Recoverable non-credential copies, before/after hashes, and exact diffs before a shared-record edit is called verified.
- Idempotent reruns, session-log ownership, and a narrower secret definition.
- Optional Project Rules template 3.2.0. Installing the skill does not adopt it.
- Release: [v1.6.0](https://github.com/JesseRaber/multi-agent-folder-cleanup/releases/tag/v1.6.0).

## Earlier releases still on the current line

- [v1.5.3](https://github.com/JesseRaber/multi-agent-folder-cleanup/releases/tag/v1.5.3) — audit parity and documentation corrections.
- [v1.5.2](https://github.com/JesseRaber/multi-agent-folder-cleanup/releases/tag/v1.5.2) — `verify_move.py --root`; `workflow.md` removed.
- [v1.5.1](https://github.com/JesseRaber/multi-agent-folder-cleanup/releases/tag/v1.5.1) — root identity, one canonical tracker, Copilot package.
- [v1.5.0](https://github.com/JesseRaber/multi-agent-folder-cleanup/releases/tag/v1.5.0) — Work mode.

Older notes remain in `packaging/RELEASE_NOTES_v*.md` and the changelog. Do not treat a release ZIP as newer than `main`.
