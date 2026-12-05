---
title: "Uninstallation"
order: 3
---

These commands remove the application. Personal files (profiles, games, extensions) are not deleted unless stated otherwise.

## With the Fedora package (RPM)

Firefox is usually already installed: this command then only updates it.

```bash
sudo dnf remove firefox
```

## With Flatpak (Flathub)

Both builds can coexist, but they share neither profiles nor extensions.

```bash
flatpak uninstall org.mozilla.firefox
```
