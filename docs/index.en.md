---
title: Welcome
order: 1
---

This wiki gathers the documentation of the **PS5 Fedora** project: Fedora images
for the PlayStation 5, the **PS5 Fedora Manager**, the addons and the guides. It
is built with [MkDocs](https://www.mkdocs.org/) and the
[mkdocs-shadcn](https://github.com/asiffer/mkdocs-shadcn) theme, in
[Fedora](https://fedoraproject.org/) colours.

The goal is simple: one clear place to install, understand and maintain PS5
Fedora, instead of hunting for information across several repositories.

## The project

PS5 Fedora provides Fedora images for the PlayStation 5, built on the work of the
[ps5-linux](https://github.com/ps5-linux) organisation (kernel development,
hardware reverse engineering and base system images).

All images share the same technical base:

- **x86_64** architecture;
- **DNF** package manager;
- **GNOME** desktop environment;
- **Wayland** session with **GDM** as the display manager.

The project repositories live under
[nexgen999/PS5-Fedora](https://github.com/nexgen999/PS5-Fedora).

## The builds

Three builds are documented, each with its own `image.yaml` file:

| Build                          | Repository                                                                             | Fedora base | Purpose                                        |
| ------------------------------ | -------------------------------------------------------------------------------------- | :---------: | ---------------------------------------------- |
| **PS5-Linux** (original build) | [`ps5-linux-image`](https://github.com/ps5-linux)                                       | Fedora 44   | Reference image of the ps5-linux project       |
| **PS5 Fedora Desktop Edition** | [`PS5-Fedora_Desktop-Edition`](https://github.com/nexgen999/PS5-Fedora_Desktop-Edition) | Fedora 45   | Desktop-oriented edition, the most complete    |
| **PS5 Fedora Test Build**      | [`PS5-Fedora_Test_Build`](https://github.com/nexgen999/PS5-Fedora_Test_Build)           | Fedora 45   | Test build, ahead of the Desktop edition       |

The package details — shared, build-specific, and added by the install scripts —
are documented in the main repository:

- [Build_Difference_fr.md](https://github.com/nexgen999/PS5-Fedora/blob/main/Build_Difference_fr.md) (French)
- [Build_Difference_en.md](https://github.com/nexgen999/PS5-Fedora/blob/main/Build_Difference_en.md) (English)

!!! note "Gaming Edition"
    The project README also lists a **Gaming Edition**, with no public repository
    so far. This page will be updated once it is released.

## PS5 Fedora Manager

The [PS5 Fedora Manager](https://github.com/nexgen999/ps5-fedora-manager) is the
management tool shipped with the project. It consists of a `ps5-manager.sh`
script and a `ps5-manager.desktop` launcher, so it can be started like an
application from the GNOME desktop.

## Going further

- **Addons and scripts** — [PS5-Fedora_Addons-Scripts](https://github.com/nexgen999/PS5-Fedora_Addons-Scripts)
- **Guides** — [PS5-Fedora-Guides](https://github.com/nexgen999/PS5-Fedora-Guides)
- **Video tutorials** — [video guide](https://nexgen999.github.io/PS5-Fedora-Guides/)
- **Fedora** — [fedoraproject.org](https://fedoraproject.org/) · [fedora-fr.org](https://www.fedora-fr.org/)
- **Packages and extensions** — [Flathub](https://flathub.org/) · [extensions.gnome.org](https://extensions.gnome.org/)

## This wiki

The wiki is still being filled in: the structure and the theme are in place, the
content pages arrive over time.

- [Wiki setup](installation.md) — install the tooling and run the wiki locally.
- [Customization](personnalisation.md) — Fedora palette, typography and layout.
- [Writing a page](redaction.md) — images, videos, download buttons.

!!! tip "Contributing"
    Pages are Markdown files in `docs/`. To add one, create the file, declare it
    in the `nav` section of `mkdocs.yml` and set an `order` in its front matter.
