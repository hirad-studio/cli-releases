# Kilo Code

```sh
hirad setup kilo-code --model <model>
```

- **Changes:** An OpenAI-compatible provider and the default model.
- **Files:** `~/.local/share/kilo/auth.json`, and VS Code `User/settings.json` when it exists
- **Undo:** `hirad revert kilo-code` removes only what Hirad added.

Run `hirad models` to see the models your key allows.
