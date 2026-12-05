---
title: "Installation"
order: 11
---

Each command can be pasted straight into a terminal, with a button to copy it.

## Update the system

```bash
sudo dnf upgrade --refresh
```

## Install Ollama

The official script installs the binary, the libraries and the `ollama.service` service, then starts it.

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

## Check that everything works

```bash
# Installed version
ollama --version

# Is the service running?
systemctl status ollama

# Does the service answer on its address?
curl http://localhost:11434
```

`curl` should answer `Ollama is running`. Press `q` to leave `systemctl status`.

## Managing the service

```bash
# Start, stop, restart
sudo systemctl start ollama
sudo systemctl stop ollama
sudo systemctl restart ollama

# Enable or disable it at boot
sudo systemctl enable ollama
sudo systemctl disable ollama

# Follow the logs live (Ctrl + C to exit)
journalctl -u ollama -f
```

## First try

```bash
# Download a small model (2 GB) and open the chat
ollama run llama3.2:3b
```

Type your question, then `/bye` to quit. The model stays in memory for a few minutes, then frees itself.

## Updating Ollama

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

The update replaces the binary and restarts the service; models you already downloaded are kept.

## Allow access from another machine (optional)

By default Ollama only listens on the PS5. To reach it from another device on the network:

```bash
sudo systemctl edit ollama
```

Add these two lines in the editor, then save:

```ini
[Service]
Environment="OLLAMA_HOST=0.0.0.0:11434"
```

```bash
sudo systemctl daemon-reload
sudo systemctl restart ollama
```

Opening Ollama on the network exposes your models to every device on the local network: only do it on a network you trust.
