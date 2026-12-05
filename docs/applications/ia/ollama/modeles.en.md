---
title: "Managing models"
order: 12
---

A model is downloaded with one command, used with `ollama run`, and removed with `ollama rm`. This page gathers the commands and explains the sizes.

## Finding a model

There is no search command: you browse the website, then download from the command line.

- **[ollama.com/library](https://ollama.com/library)** — the full catalogue, with each model's size, context and tags;
- **[ollama.com/search](https://ollama.com/search?q=coder)** — keyword search (coder, vision, embedding, french…);
- **[huggingface.co](https://huggingface.co/models?library=gguf)** — thousands of GGUF models you can import into Ollama.

Locally, these two commands show what you already have:

```bash
# Downloaded models (name, size, date)
ollama list

# Model details: architecture, parameters, quantisation, prompt template
ollama show llama3.2:3b
```

## Downloading and running a model

```bash
# Download without running it (handy to prepare an app)
ollama pull llama3.2:3b

# Download if needed, then open the chat in the terminal
ollama run llama3.2:3b
```

Inside the chat: `/bye` to quit, `/clear` to wipe the context, `/?` for help.

```bash
# Models currently loaded in memory
ollama ps

# Free a model's memory without stopping the service
ollama stop llama3.2:3b

# Update a model to its latest version
ollama pull llama3.2:3b
```

## Removing a model

```bash
# Delete the model and free the disk space
ollama rm llama3.2:3b

# Check it is gone
ollama list

# Disk space used by the models
du -sh /usr/share/ollama/.ollama/models
```

A removed model comes back with `ollama pull`: nothing is lost on the service side.

## Understanding model size

Three numbers explain everything:

- **parameters** (`1b`, `3b`, `8b`, `70b`): how many internal values the model has. The more it has, the more it "knows", and the heavier and slower it gets;
- **quantisation** (`Q4_K_M`, `Q8_0`…): how precisely those values are stored. At 4 bits (Q4) a model loses a little finesse but takes 4 times less room than at 16 bits. Tags on ollama.com are already quantised;
- **context** (`128K`): how much text the model can read at once. A big context uses more memory.

The size shown on ollama.com is the download size on disk. For memory, count the same value plus 1 to 2 GB of headroom (context, buffers).

| Model | Size | What it is for |
| --- | --- | --- |
| `gemma3:1b` | 806 MB | Short answers, low-memory machines |
| `deepseek-r1:1.5b` | 1.1 GB | Simple reasoning, very fast |
| `llama3.2:1b` | 1.3 GB | General chat, drafts |
| `llama3.2:3b` | 2.0 GB | Good speed / quality balance |
| `gemma3:4b` | 3.4 GB | Text and images |
| `deepseek-r1:7b` | 4.7 GB | Reasoning and code |
| `deepseek-r1:8b` | 5.2 GB | Default version, more up to date |
| `gemma3:12b` | 8.2 GB | Higher quality, comfortable memory |
| `deepseek-r1:14b` | 9.0 GB | Advanced reasoning |
| `gemma3:27b` | 17 GB | Needs a lot of memory |
| `deepseek-r1:32b` | 20 GB | Past what a PS5 handles comfortably |
| `deepseek-r1:70b` | 43 GB | Big workstation only |

## Models are free: where to get them

Every model in the Ollama library is **free and open source** (Llama, Gemma, Apache 2.0, MIT licences…). You download them once and they work offline afterwards:

- **[ollama.com/library](https://ollama.com/library)** — the simplest source: `ollama pull` is enough;
- **[huggingface.co](https://huggingface.co)** — for models not published on Ollama, look for `.gguf` files;
- **[modelscope.cn](https://modelscope.cn)** and the publishers' own repositories (Meta, Google, Alibaba, Mistral) — same models, other mirrors.

None of these models needs an account or a payment. Paid services (ChatGPT, Claude, Gemini) are different products: here everything runs on your machine.

## Adding a Hugging Face (GGUF) model

1. Download the model's `.gguf` file from Hugging Face.
2. Create a `Modelfile` next to it, with a single line:

```bash
echo 'FROM ./my-model.gguf' > Modelfile
```

3. Register it in Ollama, then run it:

```bash
ollama create my-model -f Modelfile
ollama run my-model
```

The model then shows up in `ollama list` and is removed like the others with `ollama rm my-model`.

## Changing the model an app uses

Open WebUI and VSCodium read the output of `ollama list`: a downloaded model is offered immediately in their model picker, without restarting the service.
