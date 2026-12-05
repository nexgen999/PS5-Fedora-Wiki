---
title: "Overview"
order: 14
---

**PS5 Fan Boost** is a pair of small command-line tools, shipped by [ps5-linux-tools](https://github.com/ps5-linux/ps5-linux-tools), that drive the PS5 hardware directly under Linux:

- **the fan** (`ps5_control --fan on`): the fan is forced on, without waiting for the CPU to heat up;
- **boost mode** (`ps5_control --boost on`): the CPU is allowed to clock higher.

Both rely on the `/dev/icc` and `/dev/mp1` files created by the [ps5-linux-patches](https://github.com/ps5-linux/ps5-linux-patches) kernel: without that kernel there is nothing to drive.

The repository also ships two systemd services, `ps5fan.service` and `ps5boost.service`, that apply these settings at every boot — that is what makes the fan boost automatic, with no commands to type.

!!! info "Official website"
    [Project GitHub repository](https://github.com/ps5-linux/ps5-linux-tools)

## Available formats

- **Built from source** — `git`, `make` and `gcc` (Fedora packages), binary installed in `/usr/local/sbin`
- **systemd services** — `ps5fan.service` and `ps5boost.service`, enabled by the installer

!!! note "No graphical interface"
    These tools have no window and no screenshot: everything happens on the command line, and the current state is read with `ps5_control --status`.

For a fan curve and finer settings, see [PS5 Hardware Control](../hardware-control/presentation.en.md).

The commands are on the [Installation](installation.en.md) and [Uninstallation](desinstallation.en.md) pages.
