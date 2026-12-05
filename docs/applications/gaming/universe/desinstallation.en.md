---
title: "Uninstallation"
order: 69
---

The commands below remove the application. Your games and personal files are left alone unless stated otherwise.

## With the COPR repository (Fedora 44 and newer)

Removes both packages and the **Universe Big Screen** entry from the menu.

```bash
sudo dnf remove universe universe-desktop
```

## With the script (other distributions)

The uninstall script removes the files installed in your home folder.

```bash
curl -fsSL https://github.com/ilyasturki/universe/releases/latest/download/install.sh | sh -s -- --uninstall
```

## Remove the data too

Your settings, saves and recordings live in these folders: deleting them erases everything for good.

```bash
rm -rf ~/.config/universe ~/.local/share/universe ~/.local/state/universe ~/.cache/universe
```
