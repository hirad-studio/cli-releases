# Claude Desktop

```sh
hirad setup claude-desktop --restart
```

- **Changes:** Gateway mode pointing at Hirad, with every model your key allows. Hirad offers to restart the app.
- **Files:** `claude_desktop_config.json` and `Claude-3p/configLibrary/`
- **Undo:** `hirad revert claude-desktop` removes only what Hirad added.

Run `hirad models` to see the models your key allows.
