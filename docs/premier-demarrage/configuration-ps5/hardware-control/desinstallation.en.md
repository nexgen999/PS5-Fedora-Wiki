---
title: "Uninstallation"
order: 19
---

The commands below remove the application. Your games and personal files are left alone unless stated otherwise.

## With the official script

The uninstall script removes the app, its launcher and, if you had turned it on, its start-at-login entry.

```bash
curl -fsSL https://raw.githubusercontent.com/NotHavocc/ps5-hwcon-gui/main/install.sh | bash -s -- --uninstall
```

## Remove the passwordless rule (if you added it)

Deletes the sudoers rule created by the `--passwordless` install.

```bash
curl -fsSL https://raw.githubusercontent.com/NotHavocc/ps5-hwcon-gui/main/install.sh | bash -s -- --no-passwordless
```

## Remove the data too

These folders hold your settings and fan curves.

```bash
sudo rm -rf /var/lib/ps5-hwcon ~/.config/ps5-hwcon
```
