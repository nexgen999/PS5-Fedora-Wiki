---
title: "Uninstallation"
order: 3
---

These commands remove the application. Personal files (profiles, games, extensions) are not deleted unless stated otherwise.

## With the Brave repository (RPM)

The first command adds the Brave repository, the second installs the browser.

```bash
sudo dnf remove brave-browser
```

Then:

```bash
sudo rm /etc/yum.repos.d/brave-browser.repo
```

## With Flatpak (Flathub)

```bash
flatpak uninstall com.brave.Browser
```
