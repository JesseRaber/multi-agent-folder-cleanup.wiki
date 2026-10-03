# Multi-Agent Folder Cleanup

Canonical skill: [`skills/multi-agent-folder-cleanup/`](https://github.com/JesseRaber/multi-agent-folder-cleanup/tree/main/skills/multi-agent-folder-cleanup)

Version **1.5.0**, as of 2026-10-03. Report as: **Loaded Multi-Agent Folder Cleanup v1.5.0**.

This page is a short pointer. The repository is the authority. A release archive, chat upload, or host-local cache is not. Protocol lives in the skill folder, not here, so this page does not drift into a second copy.

Goal: an agent opening a shared folder cold can tell what is true now, what is proposed, and what is historical — without choosing between plausible copies.

## Install

Prebuilt packages are on each [release](https://github.com/JesseRaber/multi-agent-folder-cleanup/releases). Details and host notes: [README](https://github.com/JesseRaber/multi-agent-folder-cleanup/blob/main/README.md).

| Your AI app | Download |
|---|---|
| Almost everything: Claude app skill upload, ChatGPT/Codex standalone skills, Grok, Copilot, local models, any skills folder | `…-UNIVERSAL-skill.zip` |
| Claude Code `/plugin install` (not the Claude app uploader) | `…-claude-code-plugin.zip` |
| Codex / ChatGPT plugin marketplace | `…-codex-chatgpt-plugin.zip` |
| Gemini Apps skill upload | `…-gemini-apps-only.zip` |
| Opal skill import | `…-opal-only.zip` |
| Optional Project Rules template only | `…-project-rules-optional.zip` |

Coding agents that install from GitHub can use the repository directly. Keep the extracted structure intact. Do not install from a mixed archive with nested packages or loose duplicate scripts. Releases before v1.5.0 used older asset names (`-skill`, `-portable`, `-claude`, `-openai`, `-gemini-apps`, `-project-rules`). There is no `adapters/` tree.

## Modes

State the mode in the first line. An ambiguous request defaults to Audit.

| Mode | Typical request | Allowed |
|---|---|---|
| Work | Ordinary save, name, or index work in a shared folder | Authorized task edits, session continuity, and coordinated navigation updates |
| Audit | What is here? Why are agents confused? | Read-only report. No moves. |
| Plan | How should this be organized? | Proposed tree and a literal source-to-target map, labeled PROPOSED |
| Execute | Explicit approval of a specific mutation list | Only the approved moves, factual record patches, or additive intake |

Deletion is never in scope by default. Execute does not delete documents unless a separate approval names each target.

Read order is in [SKILL.md](https://github.com/JesseRaber/multi-agent-folder-cleanup/blob/main/skills/multi-agent-folder-cleanup/SKILL.md). Work mode: [work-mode.md](https://github.com/JesseRaber/multi-agent-folder-cleanup/blob/main/skills/multi-agent-folder-cleanup/references/work-mode.md). Cleanup modes start at [preconditions.md](https://github.com/JesseRaber/multi-agent-folder-cleanup/blob/main/skills/multi-agent-folder-cleanup/references/preconditions.md). [workflow.md](https://github.com/JesseRaber/multi-agent-folder-cleanup/blob/main/skills/multi-agent-folder-cleanup/references/workflow.md) is a router, not the full protocol.

## Scripts

`audit_folder.py`, `audit_folder.ps1`, and `verify_move.py` are read-only against the target. `verify_move.py` never moves files. On Windows or OneDrive, prefer `audit_folder.ps1`. Elsewhere, record hydration as unverified until checked on Windows. Connector-only access is not an Execute path for moves.

```bash
python skills/multi-agent-folder-cleanup/scripts/audit_folder.py --version
```

Command details: [README](https://github.com/JesseRaber/multi-agent-folder-cleanup/blob/main/README.md#what-the-scripts-do) and [audit-tools.md](https://github.com/JesseRaber/multi-agent-folder-cleanup/blob/main/skills/multi-agent-folder-cleanup/references/audit-tools.md).

## History

[Changelog](https://github.com/JesseRaber/multi-agent-folder-cleanup/blob/main/CHANGELOG.md). This Home page replaced the 2026-09-01 v1.0.0 text on 2026-10-03. That older text named `adapters/claude/plugin.json` and omitted Work mode.
