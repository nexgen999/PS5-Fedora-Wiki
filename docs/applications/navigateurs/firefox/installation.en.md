---
title: "Installation"
order: 2
---

Paste each command as-is into a terminal; every block has a copy button.

Flathub must be set up once: see [Flatpak](../../../depots/flatpak.md).

## With the Fedora package (RPM)

Firefox is usually already installed: this command then only updates it.

```bash
sudo dnf install firefox
```

## With Flatpak (Flathub)

Both builds can coexist, but they share neither profiles nor extensions.

```bash
flatpak install flathub org.mozilla.firefox
```
