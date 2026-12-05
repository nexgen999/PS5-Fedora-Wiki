---
title: "Uninstallation"
order: 3
---

These commands remove the application. Personal files (profiles, games, extensions) are not deleted unless stated otherwise.

## With the official script (sh)

The script checks and installs the latest release. Quit Steam before running it, then start it again.

```bash
sudo rm -rf \
/usr/lib/millennium \
/usr/share/millennium \
"${XDG_CONFIG_HOME:-$HOME/.config}/millennium" \
"${XDG_DATA_HOME:-$HOME/.local/share}/millennium"
```
