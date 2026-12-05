---
title: "Installation"
order: 23
---

Each command can be pasted straight into a terminal, with a button to copy it. Ollama must be installed and running first: see [Ollama](../../ia/ollama/installation.en.md).

## Check Ollama

```bash
systemctl status ollama
curl http://localhost:11434
```

If the service is not active: `sudo systemctl start ollama`.

## With Podman (recommended)

```bash
# Fetch the official image
podman pull ghcr.io/open-webui/open-webui:main

# Create and start the container
podman run -d --name open-webui --network=host -v open-webui:/app/backend/data --restart always ghcr.io/open-webui/open-webui:main
```

`--network=host` lets the container reach Ollama on `127.0.0.1:11434`. The `open-webui` volume keeps accounts and conversations: it survives container updates.

Then open [http://localhost:8080](http://localhost:8080): the first account created becomes the administrator.

## With Python (pip)

Open WebUI needs Python 3.11 or 3.12. Check first:

```bash
python3 --version
```

If the version is 3.13 or newer, pip will refuse the install: use the Podman method above instead.

```bash
# Isolated environment, so nothing mixes with the system packages
python3 -m venv ~/.local/share/open-webui/venv

# Upgrade pip, then install
~/.local/share/open-webui/venv/bin/pip install --upgrade pip
~/.local/share/open-webui/venv/bin/pip install open-webui

# Start it (leave the terminal open)
~/.local/share/open-webui/venv/bin/open-webui serve
```

The interface is on [http://localhost:8080](http://localhost:8080). To change the port: `open-webui serve --port 3000`.

## Check that it runs

```bash
# Container: state, logs, HTTP test
podman ps
podman logs -f open-webui
curl -I http://localhost:8080

# Installed version (pip method)
~/.local/share/open-webui/venv/bin/pip show open-webui
```

`podman logs -f` waits for `Application startup complete` (Ctrl + C to exit). The first start takes a minute.

## Starting and stopping

```bash
# Container
podman stop open-webui
podman start open-webui
podman restart open-webui

# At machine boot (container with --restart always)
systemctl enable podman-restart.service

# Rootless (container started by your account)
systemctl --user enable podman-restart.service
loginctl enable-linger $USER
```

## Connecting Open WebUI to Ollama

Usually nothing to do: the interface queries `http://localhost:11434` and offers the models from `ollama list`.

If the list is empty: open **Settings → Connections**, check the address `http://localhost:11434` (or `http://host.containers.internal:11434` when the container is not on `--network=host`), then **Refresh**.

## Updating

```bash
# Container: fetch the new image and recreate the container (data stays in the volume)
podman pull ghcr.io/open-webui/open-webui:main
podman rm -f open-webui
podman run -d --name open-webui --network=host -v open-webui:/app/backend/data --restart always ghcr.io/open-webui/open-webui:main

# pip method
~/.local/share/open-webui/venv/bin/pip install --upgrade open-webui
```
