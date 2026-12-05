---
title: "Installation"
order: 31
---

Each command can be pasted straight into a terminal, with a button to copy it.

## Update the system

```bash
sudo dnf upgrade --refresh
```

## With the official RPM repository

```bash
# Add the VSCodium repository
sudo curl --output-dir /etc/yum.repos.d -LO https://repo.vscodium.dev/vscodium.repo

# Install the editor
sudo dnf install codium
```

Then run `codium`, or open **VSCodium** from the applications menu.

## With Flatpak

```bash
flatpak install flathub com.vscodium.codium
flatpak run com.vscodium.codium
```

The Flatpak build is sandboxed: it sees fewer system files, which can get in the way of some projects.

## Checking the install

```bash
# Installed version
codium --version

# Is the package there? (RPM)
dnf list installed codium

# Package information (RPM)
dnf info codium

# Flatpak version
flatpak info com.vscodium.codium
```

## Updating

```bash
# RPM: with the rest of the system
sudo dnf upgrade --refresh codium

# Flatpak
flatpak update com.vscodium.codium
```

## Adding an extension from the command line

```bash
# Search and install from Open VSX
codium --install-extension continue.continue

# List installed extensions
codium --list-extensions
```

Extensions also install from inside the editor: **Extensions** panel (`Ctrl + Shift + X`), then search by name.
