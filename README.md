# Hirad CLI

Set up your coding tools to use [Hirad](https://hirad.app) from one colorful menu.

## Install

Linux and macOS:

```sh
curl -fsSL https://github.com/hirad-studio/cli-releases/releases/latest/download/install.sh | sh
```

Windows (PowerShell):

```powershell
irm https://github.com/hirad-studio/cli-releases/releases/latest/download/install.ps1 | iex
```

## Use

1. Create an API key in the Hirad console.
2. Run `hirad`, or use the commands below.

| Command | What it does |
| --- | --- |
| `hirad key set` | Save and check your API key |
| `hirad models` | List the models your key allows |
| `hirad setup <tool>` | Configure one tool |
| `hirad install <tool>` | Install a tool, optionally through a temporary npm mirror |
| `hirad revert <tool>` | Remove Hirad settings from a tool |
| `hirad endpoint probe` | Find the fastest endpoint |
| `hirad endpoint default <id>` | Choose `core`, `relay` (reachable from Iran) or `tunnel` |
| `hirad status [--json]` | Uptime, endpoints and configured tools |
| `hirad backups`, `hirad restore` | List and restore config backups |
| `hirad update`, `hirad uninstall` | Update or remove Hirad CLI |

Each tool is configured on its own; nothing is synced between them.

## Guides

- [Claude Code](guides/claude-code.md)
- [Codex](guides/codex.md)
- [Claude Desktop](guides/claude-desktop.md)
- [OpenCode](guides/opencode.md)
- [GitHub Copilot](guides/copilot.md)
- [DeepSeek TUI](guides/deepseek-tui.md)
- [OpenClaw](guides/openclaw.md)
- [Hermes](guides/hermes.md)
- [Kilo Code](guides/kilo-code.md)

## Your files are safe

Hirad changes only its own settings, backs up every file first, and keeps its data in `~/.hirad`.
