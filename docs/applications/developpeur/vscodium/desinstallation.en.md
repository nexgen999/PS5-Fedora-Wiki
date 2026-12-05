---
title: "Uninstallation"
order: 32
---

These commands remove VSCodium. Your projects and files stay in place; the editor's settings and extensions are removed with the package.

## With the RPM package

```bash
# Remove the editor
sudo dnf remove codium

# Remove the repository (optional, so it stops showing up in updates)
sudo rm /etc/yum.repos.d/vscodium.repo
```

## With Flatpak

```bash
flatpak uninstall com.vscodium.codium
```

## Removing settings and extensions (optional)

```bash
rm -rf ~/.config/VSCodium ~/.vscode-oss
```

These two folders hold the configuration, extensions and history. Deleting them gives you a clean editor if you reinstall.

## Checking

```bash
which codium
dnf list installed codium
flatpak list | grep -i codium
```

If `which codium` returns nothing and `dnf list installed` is empty, the editor is gone.
