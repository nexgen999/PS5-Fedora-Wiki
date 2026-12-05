---
title: "Uninstallation"
order: 3
---

These commands remove the application. Personal files (profiles, games, extensions) are not deleted unless stated otherwise.

## With RPM Fusion (RPM)

Steam lives in RPM Fusion nonfree: if `dnf` cannot find it, add the repositories first (see the RPM Fusion page).

```bash
sudo dnf remove steam
```

## With Flatpak (Flathub)

The Flatpak build does not allow Millennium or Decky Loader to be installed.

```bash
flatpak uninstall com.valvesoftware.Steam
```
