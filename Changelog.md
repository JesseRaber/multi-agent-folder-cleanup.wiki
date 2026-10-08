# Changelog

Current release: **[v1.6.2](https://github.com/JesseRaber/multi-agent-folder-cleanup/releases/tag/v1.6.2)** (2026-10-08). The full history is [CHANGELOG.md](https://github.com/JesseRaber/multi-agent-folder-cleanup/blob/main/CHANGELOG.md). This page does not replace it.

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
