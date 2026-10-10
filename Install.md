# Install Multi-Agent Folder Cleanup

Install the current release, **v1.7.1** (2026-10-09), from [GitHub releases](https://github.com/JesseRaber/multi-agent-folder-cleanup/releases/tag/v1.7.1). The repository is the authority if a downloaded copy disagrees with it.

This page names the package. Host steps stay in the install guides shipped inside each ZIP and in the [README](https://github.com/JesseRaber/multi-agent-folder-cleanup/blob/main/README.md).

## Which ZIP

| Your AI app | Download | Why this package |
|---|---|---|
| Claude app skill upload, ChatGPT or Codex standalone skills, local models, any skills folder | `multi-agent-folder-cleanup-1.7.1-UNIVERSAL-skill.zip` | Full skill folder, including Work mode and the Python helpers |
| Claude Code `/plugin install` | `…-claude-code-plugin.zip` | Plugin layout. The Claude app uploader rejects this ZIP |
| Codex / ChatGPT plugin marketplace | `…-codex-chatgpt-plugin.zip` | OpenAI plugin package. Directory publication is a separate OpenAI review and is not claimed here |
| Microsoft Copilot agent skill upload, **Grok** | `…-microsoft-copilot-agent-only.zip` | No `.ps1`. Copilot's skill upload rejects PowerShell scripts; Grok rejected the Universal ZIP for `.ps1` and accepted this one (owner upload test, 2026-10-05) |
| Gemini Apps skill upload | `…-gemini-apps-only.zip` | Omits audit scripts, `agents/openai.yaml`, and project rules. Gemini's upload scan rejects the audit script |
| Opal skill import | `…-opal-only.zip` | Markdown only: `SKILL.md` plus `references/*.md` |
| Optional Project Rules template only | `…-project-rules-optional.zip` | Copyable template (now 4.0.0). Installing the skill does not adopt it |

Coding agents that install from GitHub (Antigravity, Claude Code, Codex CLI) can use [the repository](https://github.com/JesseRaber/multi-agent-folder-cleanup) directly.

Keep the extracted structure intact. Do not install from a mixed archive with nested packages or loose duplicate scripts. Releases before v1.5.0 used older asset names (`-skill`, `-portable`, `-claude`, `-openai`, `-gemini-apps`, `-project-rules`). There is no `adapters/` tree.

## Check the download

Compare the ZIP to `SHA256SUMS.txt` on the same release before extracting.

```bash
sha256sum -c SHA256SUMS.txt
```

```powershell
Get-FileHash .\multi-agent-folder-cleanup-*.zip -Algorithm SHA256
```

## Loaded check

A loaded skill reports **Loaded Multi-Agent Folder Cleanup v1.7.1 (SKILL.md at <path>; helpers <version>)**. A folder question starts with **Mode: Audit** and stays read-only until a specific mutation list is approved.

See [Modes](Modes), [Scripts](Scripts), and [FAQ](FAQ).
