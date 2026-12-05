---
title: "Installation"
order: 2
---

Paste each command as-is into a terminal; every block has a copy button.

## Download the installer

Go to [decky.xyz](https://decky.xyz) and download `decky_installer.desktop`. The file lands in your `Downloads` folder.

## Run the installer

A `.desktop` file runs on a double-click, or from a terminal with `gio`:

```bash
gio launch ~/Téléchargements/decky_installer.desktop
```

If you downloaded the file somewhere else, use your own path.

## Allow Decky inside Steam

```bash
# 1. Create the file that lets Steam display Decky
touch ~/.steam/steam/.cef-enable-remote-debugging

# 2. Restart the plugin loader service
sudo systemctl restart plugin_loader.service

# 3. Check whether the service runs or reports an error (quit with 'q')
systemctl status plugin_loader.service
```

`plugin_loader.service` is the service the installer set up: it loads the plugins when Steam starts.

## If Decky does not show up

Depending on whether Steam is installed as an RPM or a Flatpak, its configuration folder is not in the same place: the `.cef-enable-remote-debugging` file has to exist in each of them. This command creates it everywhere, then restarts the service:

```bash
mkdir -p ~/.steam/steam ~/.local/share/Steam ~/.var/app/com.valvesoftware.Steam/.steam/steam ~/.var/app/com.valvesoftware.Steam/.local/share/Steam && touch ~/.steam/steam/.cef-enable-remote-debugging ~/.local/share/Steam/.cef-enable-remote-debugging ~/.var/app/com.valvesoftware.Steam/.steam/steam/.cef-enable-remote-debugging ~/.var/app/com.valvesoftware.Steam/.local/share/Steam/.cef-enable-remote-debugging && sudo systemctl restart plugin_loader.service
```

Then restart Steam and open Game Mode again: the Decky menu appears in the side bar.

## With the official script (sh)

The script asks for the administrator password. It also runs on a desktop PC, but the target interface remains the Steam Deck one.

```bash
curl -L https://github.com/SteamDeckHomebrew/decky-installer/releases/latest/download/install_release.sh | sh
```
