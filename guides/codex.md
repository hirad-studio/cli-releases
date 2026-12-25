# Codex

```sh
hirad setup codex --model <model> --model subagent=<model> --effort high
```

- **Changes:** A `hirad` model provider, the main model, the sub-agent model and a `hirad` profile (`codex --profile hirad`).
- **Files:** `~/.codex/config.toml`, `~/.codex/hirad.models.json` (each model's context window from Hirad)
- **Undo:** `hirad revert codex` removes only what Hirad added.

Run `hirad models` to see the models your key allows. `--effort` accepts only the levels the chosen model lists.
