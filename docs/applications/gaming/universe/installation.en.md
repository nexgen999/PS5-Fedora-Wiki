---
title: "Installation"
order: 68
---


Each command can be pasted straight into a terminal, with a button to copy it.

## With the COPR repository (Fedora 44 and newer)

The `universe` package installs the app; `universe-desktop` adds the **Universe Big Screen** entry to your applications menu.

```bash
sudo dnf copr enable ilyasturki/universe
sudo dnf install universe universe-desktop
```

## With the script (other distributions)

The script installs the latest version in your home folder and needs Python 3.11 to 3.15. On GNOME, run `universe setup` once, then open **Universe Big Screen**.

```bash
curl -fsSL https://github.com/ilyasturki/universe/releases/latest/download/install.sh | sh
```
