---
title: "Overview"
order: 1
---

!!! info "Official website"
    [extensions.gnome.org](https://extensions.gnome.org/)

**GNOME Shell extensions** add features to the desktop: dock, system indicators,
animations, fine-grained settings. They install from
[extensions.gnome.org](https://extensions.gnome.org/) or, more simply, with
**Extension Manager**, an application that lists, installs, updates and disables
extensions without a browser.

This page installs Extension Manager; the [list of recommended extensions](liste-modules.en.md)
then gives a few useful ones on a PS5.

![Extension Manager](../../../assets/img/apps/extension-manager.png)

*Capture : Flathub*

## Installing Extension Manager

```bash
flatpak install flathub com.mattjakeman.ExtensionManager
```

## Allowing an incompatible extension

GNOME disables extensions whose version does not match the desktop. When an extension
is no longer maintained (its script stopped following updates), that check can be
turned off:

```bash
gsettings set org.gnome.shell disable-extension-version-validation true
```

Log out and back in so GNOME reads the setting again, then enable the extension from
Extension Manager. An incompatible extension can make the desktop misbehave: if that
happens, turn it off from Extension Manager.

To restore the check:

```bash
gsettings set org.gnome.shell disable-extension-version-validation false
```

## Removing Extension Manager

```bash
flatpak uninstall com.mattjakeman.ExtensionManager
```

Extensions already installed keep working: Extension Manager is only a manager.
