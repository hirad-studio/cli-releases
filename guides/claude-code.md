# Claude Code

```sh
hirad setup claude-code --model <model> --effort opus=high
```

- **Changes:** Base URL, key, main/Opus/Sonnet/Haiku/Fable models, `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`.
- **Files:** `~/.claude/settings.json`, `~/.claude.json`
- **Undo:** `hirad revert claude-code` removes only what Hirad added.

Run `hirad models` to see the models your key allows. `--effort` accepts only the levels the chosen model lists.
