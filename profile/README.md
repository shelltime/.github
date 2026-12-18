<div align="center">

<a href="https://shelltime.xyz">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://shelltime.xyz/icon-dark.svg">
    <img src="https://shelltime.xyz/icon.svg" alt="ShellTime" width="88" height="88">
  </picture>
</a>

# ShellTime

**The developer platform for the agentic era.**

Your AI coding agents, shell commands and editor time in one place,<br>
with the cost of every session, project and pull request.

[Website](https://shelltime.xyz) · [Install](https://shelltime.xyz/install) · [Blog](https://shelltime.xyz/blogs) · [Changelog](https://shelltime.xyz/changelog) · [Global board](https://shelltime.xyz/ranking/global)

[![ShellTime commands](https://api.shelltime.xyz/badge/AnnatarHe/count)](https://shelltime.xyz/users/AnnatarHe?ref=badge)
[![ShellTime AI tokens](https://api.shelltime.xyz/badge/AnnatarHe/ai-tokens)](https://shelltime.xyz/users/AnnatarHe?ref=badge)
[![ShellTime AI coding time](https://api.shelltime.xyz/badge/AnnatarHe/ai-coding-duration)](https://shelltime.xyz/users/AnnatarHe?ref=badge)
[![ShellTime editor time](https://api.shelltime.xyz/badge/AnnatarHe/coding-activity)](https://shelltime.xyz/users/AnnatarHe?ref=badge)

</div>

## What it tracks

| Pillar | What you get |
| --- | --- |
| **AI coding agents** | Claude Code and Codex over OpenTelemetry, Cursor and Google Antigravity through their hooks. Cost, tokens, models, tools, rate limits and a timeline of every session, with the cost posted on the pull requests it opened. |
| **Shell commands** | zsh, bash and fish. History synced across machines, searchable, with run time, exit codes and the programs you use most. |
| **Editor time** | VS Code, JetBrains IDEs and Neovim. Active time by project, language and machine. |

On top of that: weekly and monthly reports, your year as a Wrapped story, leaderboards, teams, an [MCP server](https://shelltime.xyz/mcp) so your assistant can read your numbers, and a vault that hands secrets to your CLI and agents by name.

## Get started

```bash
curl -sSL https://shelltime.xyz/i | bash   # or: brew install shelltime/tap/shelltime
shelltime init
```

`shelltime init` signs you in, installs the shell hooks and the daemon, and connects Claude Code and Codex. Then open [shelltime.xyz](https://shelltime.xyz), or the apps for [iPhone and iPad](https://shelltime.xyz/download/ios), [Mac](https://shelltime.xyz/download/mac) and [Android](https://shelltime.xyz/download/android).

## Built with ShellTime

ShellTime is built with ShellTime. This is its maintainer's README card, drawn live by the API:

<a href="https://shelltime.xyz/users/AnnatarHe?ref=card">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.shelltime.xyz/card/AnnatarHe.svg?theme=dark">
    <img alt="AnnatarHe on ShellTime" src="https://api.shelltime.xyz/card/AnnatarHe.svg?theme=light">
  </picture>
</a>

Get your own card and badges in **Settings → Badges** on [shelltime.xyz](https://shelltime.xyz).

## Open source

| Repository | What it is |
| --- | --- |
| [cli](https://github.com/shelltime/cli) | The `shelltime` CLI and daemon: shell hooks, sync, OpenTelemetry for coding agents, the vault (MIT) |
| [installation](https://github.com/shelltime/installation) | The install script behind `shelltime.xyz/i`, and the one-line setup for cloud agents (Claude Code on the web, Cursor, Antigravity) |
| [homebrew-tap](https://github.com/shelltime/homebrew-tap) | `brew install shelltime/tap/shelltime` |
| [claude-code-mods](https://github.com/shelltime/claude-code-mods) | The ShellTime statusline for Claude Code: cost, quota, agent time and context above the prompt |
| [coding-extension-jetbrains](https://github.com/shelltime/coding-extension-jetbrains) | Editor time for JetBrains IDEs ([Marketplace](https://plugins.jetbrains.com/plugin/29657-shelltime)) |
| [coding-extension-vim](https://github.com/shelltime/coding-extension-vim) | Editor time for Neovim |

VS Code: [ShellTime on the Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=AnnatarHe.shelltime).

## Privacy

- The CLI and daemon are open source: read exactly what they collect and send.
- JSON Web Tokens are masked before upload, and exclude patterns keep any command you choose off ShellTime.
- Turn on encryption and the daemon encrypts commands before they leave your machine.
- Export or delete your data from settings at any time.

## Contact

Questions and feedback: [annatar.he+shelltime.xyz@gmail.com](mailto:annatar.he+shelltime.xyz@gmail.com). Security reports: see the [security policy](https://github.com/shelltime/.github/blob/main/SECURITY.md).
