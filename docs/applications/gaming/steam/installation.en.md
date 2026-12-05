---
title: "Installation"
order: 2
---

Paste each command as-is into a terminal; every block has a copy button.

Flathub must be set up once: see [Flatpak](../../../depots/flatpak.md).

Steam comes from RPM Fusion nonfree: see [RPM Fusion](../../../depots/rpm.md).

## With RPM Fusion (RPM)

Steam lives in RPM Fusion nonfree: if `dnf` cannot find it, add the repositories first (see the RPM Fusion page).

```bash
sudo dnf install steam
```

## With Flatpak (Flathub)

The Flatpak build does not allow Millennium or Decky Loader to be installed.

```bash
flatpak install flathub com.valvesoftware.Steam
```
