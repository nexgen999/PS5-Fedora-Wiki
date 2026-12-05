---
title: "Overview"
order: 20
---

**Open WebUI** is a chat interface in the browser for local models: a ChatGPT-style page, but wired to your [Ollama](../../ia/ollama/presentation.en.md). Everything stays on the PS5: accounts, conversations and documents never leave the machine.

What it adds over the terminal:

- **chat** with history, several conversations, renaming and deleting;
- **model picker** fed by `ollama list`;
- **documents**: send a PDF or a text and ask questions about it;
- **accounts**: several people on the same PS5, each with their own conversations;
- **prompt templates** and per-conversation settings (temperature, answer length).

Open WebUI does not run the models: it is a front end. The computation stays in Ollama, which must be installed and running.

!!! info "Official website"
    [openwebui.com](https://openwebui.com)

## Available formats

- **Podman / Docker container** — recommended, everything is inside
- **Python (pip)** — installed in a virtual environment, Python 3.11 or 3.12 required

The commands are on the [Installation](installation.en.md) and [Uninstallation](desinstallation.en.md) pages.
