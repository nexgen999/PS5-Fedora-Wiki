---
title: "Installation"
order: 71
---


Each command can be pasted straight into a terminal, with a button to copy it.

## With Decky Loader (ZIP)

You need [Decky Loader](../steam/addon-decky-loader/presentation.en.md) installed first.

1. On the [Releases](https://github.com/eugeniosegala/MAKO/releases/latest) page, download the `MAKO-Decky-*.zip` file under **Assets**.
2. In Decky, open Settings (gear) and turn on **Developer mode**.
3. Under **Developer**, choose **Install Plugin from ZIP File** and pick the zip.
4. Open MAKO and select **Install MAKO Renderer**: the zip alone does not install the Vulkan layer.

## Launch a game through MAKO

Paste it in **Game properties → Launch options**. If Steam cannot find the file, replace `~` with the full path, for example `/home/your-user/.local/bin/mako-run`.

```bash
~/.local/bin/mako-run %command%
```
