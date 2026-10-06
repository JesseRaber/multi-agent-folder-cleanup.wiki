# FAQ

Answers below match repository `main` and release **v1.6.1** (2026-10-06). The [repository](https://github.com/JesseRaber/multi-agent-folder-cleanup) wins if this page and a downloaded copy disagree.

## What is Multi-Agent Folder Cleanup?

An MIT-licensed agent skill for a shared project folder used by more than one AI model. It covers ordinary saving and indexing (Work mode) and read-only audit, proposed reorganization, and approved execution for folder cleanup.

## Which file do I install?

Use the ZIP that matches the host. The usual download is `multi-agent-folder-cleanup-1.6.1-UNIVERSAL-skill.zip`. Claude Code, Codex/ChatGPT plugins, Microsoft Copilot, Gemini Apps, and Opal each have a narrower package. See [Install](Install).

## Does it move or delete files by itself?

No. Audit is read-only. Plan only proposes a map. Execute follows an approved mutation list. Deletion is never included unless a separate approval names each target. The scripts do not move files.

## What changed in v1.6.1?

It adds read-only `scripts/verify_records.py` for hash, encoding, line-ending, link, and Markdown-table checks. Work mode asks agents to cite that output before calling a shared-record edit verified. See [Changelog](Changelog).

## What is Work mode?

The mode for ordinary work in a folder other agents also use: where to save, how to name, one roadmap, a session log, and a handoff. It is not a cleanup. See [Modes](Modes).

## Will it fix OneDrive or SharePoint placeholders?

Only the Windows PowerShell audit helper can inspect placeholder attributes. A Linux or macOS run must record hydration as unverified. Connector listings are not an Execute path for moves.

## Does installing the skill adopt the Project Rules?

No. `references/project-rules/` is an optional template (3.2.0 in v1.6.0 and later). Adoption is a separate owner decision.

## Where is workflow.md?

Removed in v1.5.2. [SKILL.md](https://github.com/JesseRaber/multi-agent-folder-cleanup/blob/main/skills/multi-agent-folder-cleanup/SKILL.md) is the router. There is no `adapters/` tree.
