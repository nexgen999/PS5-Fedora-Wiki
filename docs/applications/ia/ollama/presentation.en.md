---
title: "Overview"
order: 10
---

**Ollama** runs artificial intelligence models directly on your machine: no account, no API key, no required connection, and your conversations never leave the PS5. It is used to chat with a model, summarise or translate text, generate code, or give a local AI to other software (Open WebUI, VSCodium, your own scripts).

Ollama works in two parts:

- a **command** (`ollama`) to download and run a model in the terminal;
- a **service** (`ollama.service`) that listens in the background on `http://localhost:11434` and answers other applications.

Models come from the public [ollama.com/library](https://ollama.com/library): open models (Llama, Gemma, Qwen, DeepSeek, Mistral…) you download with one command.

!!! info "Official website"
    [ollama.com](https://ollama.com)

## Available formats

- **Official install script** — `curl -fsSL https://ollama.com/install.sh | sh`, with the systemd service
- **Models** — downloaded from `ollama.com/library`, stored locally

## What the PS5 can run

The PS5 CPU and GPU share the same memory. Depending on what your install supports, Ollama uses the AMD GPU (ROCm) or falls back to the CPU; either way, available memory is the real limit:

| Free memory | Reasonable models | Example |
| --- | --- | --- |
| 4 GB | 1B to 3B | `llama3.2:3b` (2.0 GB) |
| 8 GB | 7B to 8B | `deepseek-r1:8b` (5.2 GB) |
| 16 GB | 8B to 14B | `deepseek-r1:14b` (9.0 GB) |
| 32 GB and more | 27B to 32B | `deepseek-r1:32b` (20 GB) |

Beyond that, the model still loads but answers become very slow: it is a memory question, not raw speed.

Ollama has **no graphical interface**: everything happens on the command line. To chat in a web page, install [Open WebUI](../../developpeur/open-webui/presentation.en.md).

The commands are on the [Installation](installation.en.md), [Managing models](modeles.en.md) and [Uninstallation](desinstallation.en.md) pages.
