---
title: "RPM and universe repositories"
order: 24
---

By default Fedora only installs software that is fully free and approved by the
project: these are the official `fedora` and `updates` repositories. Everything
else — some video codecs, NVIDIA drivers, Steam, Discord, VirtualBox — is not
there, for licensing or patent reasons.

On Ubuntu those packages come from the "universe" and "multiverse" repositories.
Fedora has no repository with that name: **the equivalent is called RPM Fusion**.
So when a tutorial says "enable universe", read "enable RPM Fusion".

## The two parts of RPM Fusion

| Repository             | What it contains                                       | Examples                                 |
| ---------------------- | ------------------------------------------------------ | ---------------------------------------- |
| **RPM Fusion free**    | free software Fedora cannot ship                       | full FFmpeg, GStreamer codecs, VLC       |
| **RPM Fusion nonfree** | non-free software that can still be redistributed      | NVIDIA drivers, Steam, Discord           |

RPM Fusion nonfree depends on free: install both, or free only.

## Installing RPM Fusion

A single command installs both repositories. `$(rpm -E %fedora)` is replaced by
your Fedora release number automatically, so the command keeps working after a
release upgrade.

```bash
sudo dnf install \
  https://mirrors.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm \
  https://mirrors.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm -E %fedora).noarch.rpm
```

If you only want free software, install the free part alone:

```bash
sudo dnf install \
  https://mirrors.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm
```

On the first download DNF asks you to confirm the repository signing key: answer
`y` and press Enter.

## Checking the repositories are active

```bash
dnf repolist | grep rpmfusion
```

You should see `rpmfusion-free`, `rpmfusion-free-updates`, `rpmfusion-nonfree`
and `rpmfusion-nonfree-updates`.

## Video codecs (recommended)

Fedora cannot ship the H.264 / H.265 codecs nor some audio formats: without them
many videos stay silent or refuse to play. Once RPM Fusion is enabled, FFmpeg is
swapped for the full build:

```bash
sudo dnf swap ffmpeg-free ffmpeg --allowerasing
```

Then refresh the base packages so the new codecs are picked up:

```bash
sudo dnf update @core
```

## Removing RPM Fusion

```bash
sudo dnf remove rpmfusion-free-release rpmfusion-nonfree-release
```

!!! warning "Packages already installed stay"
    This command only removes the repositories. Packages that came from RPM
    Fusion (FFmpeg, drivers, Steam…) remain installed, but they no longer get
    updates: remove them too, or keep the repositories enabled.
