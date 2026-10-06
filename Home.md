# Multi-Agent Folder Cleanup

Canonical skill: [`skills/multi-agent-folder-cleanup/`](https://github.com/JesseRaber/multi-agent-folder-cleanup/tree/main/skills/multi-agent-folder-cleanup)

Version **1.6.0**, as of 2026-10-06. Report as: **Loaded Multi-Agent Folder Cleanup v1.6.0**.

This page is a short pointer. The repository is the authority. A release archive, chat upload, or host-local cache is not. Protocol lives in the skill folder, not here, so this page does not drift into a second copy.

Goal: an agent opening a shared folder cold can tell what is true now, what is proposed, what is incoming, and what is historical — without choosing between plausible copies.

## Install

Prebuilt packages are on each [release](https://github.com/JesseRaber/multi-agent-folder-cleanup/releases). Current release: [v1.6.0](https://github.com/JesseRaber/multi-agent-folder-cleanup/releases/tag/v1.6.0). Details and host notes: [README](https://github.com/JesseRaber/multi-agent-folder-cleanup/blob/main/README.md).

| Your AI app | Download |
|---|---|
| Almost everything: Claude app skill upload, ChatGPT/Codex standalone skills, Grok, local models, any skills folder | `…-UNIVERSAL-skill.zip` |
| Claude Code `/plugin install` (not the Claude app uploader) | `…-claude-code-plugin.zip` |
| Codex / ChatGPT plugin marketplace | `…-codex-chatgpt-plugin.zip` |
| Microsoft Copilot agent skill upload | `…-microsoft-copilot-agent-only.zip` |
| Gemini Apps skill upload | `…-gemini-apps-only.zip` |
| Opal skill import | `…-opal-only.zip` |
| Optional Project Rules template only | `…-project-rules-optional.zip` |

Coding agents that install from GitHub can use the repository directly. Keep the extracted structure intact. Do not install from a mixed archive with nested packages or loose duplicate scripts. Releases before v1.5.0 used older asset names (`-skill`, `-portable`, `-claude`, `-openai`, `-gemini-apps`, `-project-rules`). There is no `adapters/` tree.

Host packages leave out what that host rejects. The Copilot package has no `.ps1`. The Gemini Apps package omits the audit scripts, `agents/openai.yaml`, and project rules. Opal imports Markdown only. If a host package has no `references/project-rules/` folder, use the optional ZIP or the repository; do not reconstruct the template.

## Modes

State the mode in the first line. An ambiguous request defaults to Audit.

| Mode | Typical request | Allowed |
|---|---|---|
| Work | Ordinary save, name, or index work in a shared folder | Authorized task edits, session continuity, and coordinated navigation updates |
| Audit | What is here? Why are agents confused? | Read-only report. No moves. |
| Plan | How should this be organized? | Proposed tree and a literal source-to-target map, labeled PROPOSED |
| Execute | Explicit approval of a specific mutation list | Only the approved moves, factual record patches, or additive intake |

Deletion is never in scope by default. Execute does not delete documents unless a separate approval names each target.

Read order is in [SKILL.md](https://github.com/JesseRaber/multi-agent-folder-cleanup/blob/main/skills/multi-agent-folder-cleanup/SKILL.md). Work mode: [work-mode.md](https://github.com/JesseRaber/multi-agent-folder-cleanup/blob/main/skills/multi-agent-folder-cleanup/references/work-mode.md). Cleanup modes start at [preconditions.md](https://github.com/JesseRaber/multi-agent-folder-cleanup/blob/main/skills/multi-agent-folder-cleanup/references/preconditions.md). SKILL.md is the router. `references/workflow.md` was removed in v1.5.2 and is not on `main`.

## Scripts

`audit_folder.py`, `audit_folder.ps1`, and `verify_move.py` are read-only against the target. `verify_move.py` never moves files. On Windows or OneDrive, prefer `audit_folder.ps1`. Elsewhere, record hydration as unverified until checked on Windows. Connector-only access is not an Execute path for moves.

```bash
python skills/multi-agent-folder-cleanup/scripts/audit_folder.py --version
```

Documented move-verification recipes pass `--root`. Calls without it still run, and emit a confinement warning. Command details: [README](https://github.com/JesseRaber/multi-agent-folder-cleanup/blob/main/README.md#what-the-scripts-do) and [audit-tools.md](https://github.com/JesseRaber/multi-agent-folder-cleanup/blob/main/skills/multi-agent-folder-cleanup/references/audit-tools.md).

## Since the 2026-10-03 pointer

- v1.5.1: shared-root disambiguation, one canonical roadmap/task tracker, and the Copilot package.
- v1.5.2: `verify_move.py --root` confines sources and targets; the legacy workflow router is removed.
- v1.5.3: documented recipes pass `--root`; Python and PowerShell agree on ZIP-member safety, hash classes, and session-header parsing.
- v1.6.0: shared-record edits keep recoverable non-credential copies; reruns are idempotent; session logs keep their owner and open work; secret redaction stays narrow. Optional Project Rules are 3.2.0 and are not adopted by installing the skill.

Details stay in the [changelog](https://github.com/JesseRaber/multi-agent-folder-cleanup/blob/main/CHANGELOG.md) and the [v1.6.0 release](https://github.com/JesseRaber/multi-agent-folder-cleanup/releases/tag/v1.6.0).

## History

This Home page replaced the 2026-09-01 v1.0.0 text on 2026-10-03, pointed at v1.5.3 earlier on 2026-10-06, and was updated to v1.6.0 the same day. The 2026-10-03 text named version 1.5.0 and linked `references/workflow.md`. That older v1.0.0 text named `adapters/claude/plugin.json` and omitted Work mode.
