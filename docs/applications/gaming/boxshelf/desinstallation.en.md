---
title: "Uninstallation"
order: 74
---

The commands below remove the application. Your games and personal files are left alone unless stated otherwise.

## With the AppImage

An AppImage is not installed: deleting the file is all it takes to uninstall the app.

```bash
rm Boxshelf-*linux.AppImage
```

## Remove the data too

This folder holds the settings and the downloaded box art. Your games and emulators are left alone.

```bash
rm -rf ~/Boxshelf
```
