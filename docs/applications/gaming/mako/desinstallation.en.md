---
title: "Uninstallation"
order: 72
---

The commands below remove the application. Your games and personal files are left alone unless stated otherwise.

## Remove the MAKO Renderer Vulkan layer

Removes the Vulkan layer, its launchers and the Remote Play override. Your profiles and the Flatpak extensions are kept. In Decky the same button is called **Remove MAKO Renderer**.

```bash
~/.local/bin/mako-installer --uninstall
```

MAKO itself is removed from Decky Loader (plugin menu, **Uninstall**): the Vulkan layer stays installed, which is why the command above exists.
