---
title: "Installation"
order: 2
---

Paste each command as-is into a terminal; every block has a copy button.

Flathub must be set up once: see [Flatpak](../../../depots/flatpak.md).

## With the Brave repository (RPM)

The first command adds the Brave repository, the second installs the browser.

```bash
sudo dnf config-manager addrepo \
  --from-repofile=https://brave-browser-rpm-release.s3.brave.com/brave-browser.repo
```

Then:

```bash
sudo dnf install brave-browser
```

## With Flatpak (Flathub)

```bash
flatpak install flathub com.brave.Browser
```
