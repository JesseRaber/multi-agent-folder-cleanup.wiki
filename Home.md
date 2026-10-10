# Multi-Agent Folder Cleanup

Agent skill for a shared project folder used by more than one AI model. It is for Claude, ChatGPT, Codex, Microsoft Copilot, Gemini, Grok, Opal, and local models that keep saving into the same OneDrive, SharePoint, NAS, or handoff workspace.

Canonical skill: [`skills/multi-agent-folder-cleanup/`](https://github.com/JesseRaber/multi-agent-folder-cleanup/tree/main/skills/multi-agent-folder-cleanup)

Version **1.7.1**, released 2026-10-09. Report as: **Loaded Multi-Agent Folder Cleanup v1.7.1 (SKILL.md at <path>; helpers <version>)**. Current release: [v1.7.1](https://github.com/JesseRaber/multi-agent-folder-cleanup/releases/tag/v1.7.1).

This page is a short pointer. The repository is the authority. A release archive, chat upload, or host-local cache is not. Protocol lives in the skill folder, not here, so this page does not drift into a second copy.

Goal: an agent opening a shared folder cold can tell what is true now, what is proposed, what is incoming, and what is historical — without choosing between plausible copies.

## Documentation

- [Install](Install) — which ZIP for Claude, ChatGPT, Codex, Copilot, Gemini, Opal, and Grok
- [Modes](Modes) — Work, Audit, Plan, and Execute
- [Scripts](Scripts) — read-only audit, move, and record checks
- [FAQ](FAQ) — common install and safety questions
- [Changelog](Changelog) — what changed through v1.7.1
- [README](https://github.com/JesseRaber/multi-agent-folder-cleanup/blob/main/README.md) — repository landing page

## Install

Prebuilt packages are on each [release](https://github.com/JesseRaber/multi-agent-folder-cleanup/releases). Host notes: [Install](Install) and the [README](https://github.com/JesseRaber/multi-agent-folder-cleanup/blob/main/README.md).

| Your AI app | Download |
|---|---|
| Almost everything: Claude app skill upload, ChatGPT/Codex standalone skills, local models, any skills folder | `…-UNIVERSAL-skill.zip` |
| Claude Code `/plugin install` (not the Claude app uploader) | `…-claude-code-plugin.zip` |
| Codex / ChatGPT plugin marketplace | `…-codex-chatgpt-plugin.zip` |
| Microsoft Copilot agent skill upload, **Grok** | `…-microsoft-copilot-agent-only.zip` |
| Gemini Apps skill upload | `…-gemini-apps-only.zip` |
| Opal skill import | `…-opal-only.zip` |
| Optional Project Rules template only | `…-project-rules-optional.zip` |

Coding agents that install from GitHub can use the repository directly. Keep the extracted structure intact. Do not install from a mixed archive with nested packages or loose duplicate scripts. Releases before v1.5.0 used older asset names (`-skill`, `-portable`, `-claude`, `-openai`, `-gemini-apps`, `-project-rules`). There is no `adapters/` tree.

Host packages leave out what that host rejects. The Copilot package has no `.ps1`; Grok needs it too, because Grok rejects the Universal ZIP's `.ps1`. The Gemini Apps package omits the audit scripts, `agents/openai.yaml`, and project rules. Opal imports Markdown only. If a host package has no `references/project-rules/` folder, use the optional ZIP or the repository; do not reconstruct the template.

## Modes

State the mode in the first line. A question about the folder itself defaults to Audit unless execution is explicitly authorized. Ordinary save, name, and index work is Work mode.

| Mode | Typical request | Allowed |
|---|---|---|
| Work | Ordinary save, name, or index work in a shared folder | Authorized task edits, session continuity, and coordinated navigation updates |
| Audit | What is here? Why are agents confused? | Read-only report. No moves. |
| Plan | How should this be organized? | Proposed tree and a literal source-to-target map, labeled PROPOSED |
| Execute | Explicit approval of a specific mutation list | Only the approved moves, factual record patches, or additive intake |

Deletion is never in scope by default. Execute does not delete documents unless a separate approval names each target.

Read order is in [SKILL.md](https://github.com/JesseRaber/multi-agent-folder-cleanup/blob/main/skills/multi-agent-folder-cleanup/SKILL.md). Work mode: [work-mode.md](https://github.com/JesseRaber/multi-agent-folder-cleanup/blob/main/skills/multi-agent-folder-cleanup/references/work-mode.md). Cleanup modes start at [preconditions.md](https://github.com/JesseRaber/multi-agent-folder-cleanup/blob/main/skills/multi-agent-folder-cleanup/references/preconditions.md). SKILL.md is the router. `references/workflow.md` was removed in v1.5.2 and is not on `main`.

## Scripts

`audit_folder.py`, `audit_folder.ps1`, `verify_move.py`, and `verify_records.py` are read-only against the target. `verify_move.py` never moves files. `verify_records.py` checks shared records and does not modify them. On Windows or OneDrive, prefer `audit_folder.ps1`. Elsewhere, record hydration as unverified until checked on Windows. Connector-only access is not an Execute path for moves.

```bash
python skills/multi-agent-folder-cleanup/scripts/audit_folder.py --version
python skills/multi-agent-folder-cleanup/scripts/verify_records.py --version
```

Documented move-verification recipes pass `--root`. Calls without it still run, and emit a confinement warning. Command details: [Scripts](Scripts), [README](https://github.com/JesseRaber/multi-agent-folder-cleanup/blob/main/README.md#what-the-scripts-do), and [audit-tools.md](https://github.com/JesseRaber/multi-agent-folder-cleanup/blob/main/skills/multi-agent-folder-cleanup/references/audit-tools.md).

## Since the 2026-10-03 pointer

- v1.5.1: shared-root disambiguation, one canonical roadmap/task tracker, and the Copilot package.
- v1.5.2: `verify_move.py --root` confines sources and targets; the legacy workflow router is removed.
- v1.5.3: documented recipes pass `--root`; Python and PowerShell agree on ZIP-member safety, hash classes, and session-header parsing.
- v1.6.0: shared-record edits keep recoverable non-credential copies; reruns are idempotent; session logs keep their owner and open work; secret redaction stays narrow. Optional Project Rules are 3.2.0 and are not adopted by installing the skill.
- v1.6.1: read-only `verify_records.py` for SHA-256, encoding, line endings, mojibake, relative links, and Markdown tables. Work mode asks agents to cite that output before calling a shared-record edit verified.
- v1.6.2: release safety. Grok uses the Copilot package; releases are drafted, verified and never overwritten; Windows and Linux builds match. The skill behaves the same as v1.6.1.
- v1.6.3: portfolio audit corrections (filename times, brief matrix, helper path/version, non-loading backups).
- v1.7.0: add-only agents with `_PROVENANCE.md`, sequential writers opt-in, leftover pending files, sync conflict copies, cloud connector guidance, expanded audit sections and helpers (`--pending`, enhanced `--orient`/`--portfolio`). Optional Project Rules 3.3.0.
- v1.7.1: aligns with Project Rules 4.0.0 (section 0 + invariant 1–12 + per-project section 13). Work-mode refinements (read-only limits session log only when prohibited, one slug per runtime, one pre-edit copy before full replacement, apply PENDING from provenance, PowerShell 5.1 write rules). Helpers: closed sessions never listed as active, activity by file times, provenance PENDING count, UTF-16/NUL flags in `verify_records.py`.

Details stay in the [changelog](Changelog) and the [v1.7.1 release](https://github.com/JesseRaber/multi-agent-folder-cleanup/releases/tag/v1.7.1).

## History

This Home page replaced the 2026-09-01 v1.0.0 text on 2026-10-03, pointed at v1.5.3 and then v1.6.0 on 2026-10-06, was updated to v1.6.1 the same day, to v1.6.2 on 2026-10-08, and to v1.7.1 on 2026-10-09. The 2026-10-03 text named version 1.5.0 and linked `references/workflow.md`. That older v1.0.0 text named `adapters/claude/plugin.json` and omitted Work mode.
