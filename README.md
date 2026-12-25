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

When a model supports reasoning effort, setup offers only that model's levels. `default` leaves the choice to the tool; any other level overrides the tool's own effort setting.

| Command | What it does |
| --- | --- |
| `hirad key set` | Save and check your API key |
| `hirad models [--long\|--json]` | List the models your key allows, with what each one can do |
| `hirad setup <tool>` | Configure one tool; `--effort [role=]level` sets how hard a model thinks |
| `hirad install <tool>` | Install a tool, optionally through a temporary npm mirror |
| `hirad revert <tool>` | Remove Hirad settings from a tool |
| `hirad endpoint probe` | Find the fastest endpoint |
| `hirad endpoint default <id>` | Choose `core` or `relay` (reachable from Iran) |
| `hirad status [--json]` | Every service, endpoints and configured tools |
| `hirad usage [--json]` | How much of your quota is used and when it resets |
| `hirad guide <tool>` | Open the official install guide of a tool |
| `hirad doctor [tool] [--fix]` | Check configured tools and fix problems; sends one tiny request per model in use |
| `hirad backups`, `hirad restore` | List and restore config backups |
| `hirad update`, `hirad uninstall` | Update or remove Hirad CLI |

In the menu, ↑/↓ move, → or Enter opens, and ← goes back. Actions that change files need Enter. The first screen shows service status and your usage limits; press `r` to refresh them (the server is asked at most once every 30 seconds).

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
