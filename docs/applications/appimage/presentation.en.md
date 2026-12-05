---
title: "Overview and configuration"
order: 1
---

!!! info "Official website"
    [appimage.org](https://appimage.org/)

An **AppImage** is a single file holding an application and everything it needs to
run. There is nothing to install: download the file, make it executable and run
it. The application does not touch system packages, which avoids library
conflicts.

Downsides: no automatic updates, and no application-menu entry until a tool takes
care of it.

## Running an AppImage

Make the file executable (once):

```bash
chmod +x MyApplication.AppImage
```

Then run it:

```bash
./MyApplication.AppImage
```

If the application does not start, FUSE is often missing. Install it:

```bash
sudo dnf install fuse fuse-libs
```

## Removing an AppImage

Since an AppImage is not installed, deleting the file is enough:

```bash
rm MyApplication.AppImage
```

If a tool such as [Gear Lever](gear-lever/presentation.en.md) created a menu entry,
remove the application from that tool so the shortcut disappears too.

## Managing several AppImages

Two applications help: [AppImage Pool](appimage-pool/presentation.en.md) to discover
and install them, [Gear Lever](gear-lever/presentation.en.md) to manage the ones you
already downloaded (menu, updates, clean uninstall).
