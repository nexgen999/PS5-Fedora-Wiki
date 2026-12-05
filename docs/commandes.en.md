---
title: Useful commands
order: 4
---

This page lists the commands used most often on a PlayStation 5 running Fedora.
Every code block is highlighted and has a one-click copy button.

## Update the system

```bash
# Update every package
sudo dnf upgrade --refresh

# Check the installed Fedora version
cat /etc/fedora-release

# Show the kernel currently in use
uname -r
```

## Manage packages

```bash
# Install a package
sudo dnf install htop

# Search for a package
dnf search blender

# Remove a package you no longer need
sudo dnf remove htop

# Clean the cache and orphaned dependencies
sudo dnf autoremove
```

## PS5 kernel

The PS5-specific kernel is provided by the
[ps5-linux](https://github.com/ps5-linux/ps5-linux-patches/releases) project.

```bash
# List installed kernels
rpm -qa | grep -i kernel

# Install a downloaded PS5 kernel
sudo dnf install ~/Downloads/linux-ps5-7.3.1-1.x86_64.rpm

# Regenerate GRUB after a manual install
sudo grub2-mkconfig -o /boot/efi/EFI/fedora/grub.cfg
```

## Services and logs

```bash
# Status of a service
systemctl status gdm

# Restart the display manager
sudo systemctl restart gdm

# Follow the logs live
journalctl -f

# Logs since the last boot
journalctl -b
```

## GDM automatic login

```ini
# /etc/gdm/custom.conf
[daemon]
AutomaticLoginEnable=True
AutomaticLogin=ps5

[security]

[xdmcp]

[chooser]

[debug]
```

```bash
# Apply the configuration
sudo systemctl restart gdm
```

## Desktop applications

```bash
# Enable Flathub
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo

# Install an application
flatpak install flathub org.blender.Blender

# Update every Flatpak application
flatpak update
```

## Wiki maintenance

```bash
# Run the documentation locally
mkdocs serve

# Build the static site
mkdocs build --strict
```

!!! tip "Tip"
    Press `Ctrl+C` to stop a server running in the terminal.
