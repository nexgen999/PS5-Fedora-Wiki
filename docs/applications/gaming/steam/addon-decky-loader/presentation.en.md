---
title: "Overview"
order: 1
---

Decky Loader is a plugin loader for the Steam interface (the one used by the Steam Deck and Game Mode). It adds a side menu to install plugins: system settings, screen saturation, sounds, CSS… It is designed for SteamOS; on a PS5 running Fedora the install works, but how it renders depends on the Steam build you use.

Two things are needed for the menu to show up: the Decky installer, which sets up `plugin_loader.service` and the plugins folder, then the `.cef-enable-remote-debugging` file in Steam's folder, which allows Steam to display Decky's interface.

!!! info "Official website"
    [decky.xyz](https://decky.xyz)

## Available formats

- **`.desktop` installer** — `decky_installer.desktop`, downloaded from the official website
- **Script (sh)** — one-command install, Steam must run in Game Mode

Commands live on the [Installation](installation.en.md) and [Uninstallation](desinstallation.en.md) pages.
