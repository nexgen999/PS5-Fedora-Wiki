---
title: "Connecting Ollama to VSCodium"
order: 33
---

VSCodium can use [Ollama](../ia/ollama/presentation.en.md) models to chat about code, explain it or complete it. The bridge is the **Continue** extension, available on Open VSX, VSCodium's extension catalogue.

## 1. Check that Ollama runs

```bash
systemctl status ollama
curl http://localhost:11434
```

`curl` should answer `Ollama is running`. Otherwise: `sudo systemctl start ollama`.

## 2. Download the models to use

A small fast model for completion, a bigger one for chat:

```bash
ollama pull qwen2.5-coder:1.5b
ollama pull qwen2.5-coder:7b

# Check the list and the exact tags
ollama list
```

Tags matter: a model missing from `ollama list` will produce a `model not found` error.

## 3. Install the Continue extension

```bash
codium --install-extension continue.continue
```

Or inside VSCodium: **Extensions** panel (`Ctrl + Shift + X`), search **Continue**, then **Install**.

## 4. Write the configuration

In VSCodium, open the command palette (`Ctrl + Shift + P`) and run **Continue: Open Config**. The `~/.continue/config.yaml` file opens; replace its content with:

```yaml
name: Ollama local
version: 0.0.1
schema: v1

models:
  - name: Qwen2.5 Coder 7B
    provider: ollama
    model: qwen2.5-coder:7b
    apiBase: http://localhost:11434
    roles:
      - chat
      - edit
      - apply

  - name: Qwen2.5 Coder 1.5B (completion)
    provider: ollama
    model: qwen2.5-coder:1.5b
    apiBase: http://localhost:11434
    roles:
      - autocomplete
```

Save (`Ctrl + S`): Continue re-reads the file immediately. If the model does not appear, reload the window with **Developer: Reload Window**.

## 5. Using the assistant

- open the **Continue** panel in the sidebar;
- pick the model from the drop-down at the bottom of the panel;
- `Ctrl + L` adds the current file to the context, `Ctrl + I` opens inline edit, completion shows up as you type.

Everything goes through `localhost:11434`: no request leaves the PS5.

## Checking and troubleshooting

```bash
# The service and the models Ollama sees
systemctl status ollama
ollama list
ollama ps

# Test the API directly
curl http://localhost:11434/api/tags
```

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `model not found` | the tag in the YAML file matches no downloaded model | `ollama pull` with the exact tag shown by `ollama list` |
| `Unable to connect to local Ollama instance` | service stopped | `sudo systemctl start ollama`, then check `curl http://localhost:11434` again |
| Very slow answers | model too big for available memory | switch to `qwen2.5-coder:1.5b` or a 3B model |

!!! note "The official Ollama extension"
    Ollama also publishes an editor extension, but it ships on the Microsoft marketplace, which VSCodium does not use. Continue is the normal route on VSCodium.
