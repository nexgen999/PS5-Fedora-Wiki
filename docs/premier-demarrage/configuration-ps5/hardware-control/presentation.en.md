---
title: "Overview"
order: 17
---


![The PS5 Hardware Control window, About tab](../../../assets/img/apps/ps5-hardware-control.png)

*Capture : github.com/NotHavocc/ps5-hwcon-gui*

PS5 Hardware Control is a desktop window that tunes the PS5 hardware under Linux: fan curve or target temperature, live temperatures, CPU and GPU governors and clocks, CPU boost, GPU thermal limit, GPU memory, zram, zswap and a swap file, the front LED and a warm reboot.

It is the desktop version of the same author's Decky Loader plugin: same settings, but in a regular application, with a tray icon that keeps watching temperatures once the window is closed.

The app only talks to the interfaces exposed by the [ps5-linux-patches](https://github.com/ps5-linux/ps5-linux-patches) kernel, so it does nothing without it. Every setting writes to the system, so it needs administrator rights and asks for your password each time it opens.

!!! info "Official website"
    [Project GitHub repository](https://github.com/NotHavocc/ps5-hwcon-gui)

## Available formats

- **Script (SH)** — installs the Python application and its launcher

The commands are on the [Installation](installation.en.md) and [Uninstallation](desinstallation.en.md) pages.
