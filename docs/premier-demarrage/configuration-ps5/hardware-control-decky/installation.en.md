---
title: "Installation"
order: 19
---


Each command can be pasted straight into a terminal, with a button to copy it.

## With the official script

The script checks Decky and the PS5 kernel interfaces, builds the plugin (inside a podman or docker container when Node.js is missing), installs it and restarts Decky. Running it again updates the plugin and keeps your settings.

```bash
curl -fsSL https://raw.githubusercontent.com/NotHavocc/ps5-hwcon-plugin/main/install.sh | bash
```

## From a ZIP, without building

In Decky: Settings (gear) → **Developer mode**, then **Developer** → **Install Plugin from URL**, and paste the address below. It always points at the newest release, so entering it again updates the plugin.

```bash
https://github.com/NotHavocc/ps5-hwcon-plugin/releases/latest/download/ps5-hwcon-plugin.zip
```
