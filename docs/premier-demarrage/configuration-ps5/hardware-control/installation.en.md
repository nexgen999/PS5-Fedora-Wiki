---
title: "Installation"
order: 18
---


Each command can be pasted straight into a terminal, with a button to copy it.

## With the official script

Run the command as your normal user, not as root. Running it again updates the app and keeps your settings.

```bash
curl -fsSL https://raw.githubusercontent.com/NotHavocc/ps5-hwcon-gui/main/install.sh | bash
```

## Without a password at every launch (optional)

Adds a sudoers rule limited to this app. The trade-off: anything running as your user can then open it as root without a password. `--no-passwordless` removes the rule.

```bash
curl -fsSL https://raw.githubusercontent.com/NotHavocc/ps5-hwcon-gui/main/install.sh | bash -s -- --passwordless
```
