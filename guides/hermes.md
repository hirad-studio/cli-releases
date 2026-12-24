# Hermes

```sh
hirad setup hermes --model <model>
```

- **Changes:** A custom OpenAI-compatible model and the key. Applies to the default profile and every existing profile.
- **Files:** `~/.hermes/config.yaml`, `~/.hermes/.env`
- **Undo:** `hirad revert hermes` removes only what Hirad added.

Run `hirad models` to see the models your key allows.
