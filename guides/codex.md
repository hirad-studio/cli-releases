# Codex

```sh
hirad setup codex --model <model> --model subagent=<model>
```

- **Changes:** A `hirad` model provider, the main model, the sub-agent model and a `hirad` profile (`codex --profile hirad`).
- **Files:** `~/.codex/config.toml`
- **Undo:** `hirad revert codex` removes only what Hirad added.

Run `hirad models` to see the models your key allows.
