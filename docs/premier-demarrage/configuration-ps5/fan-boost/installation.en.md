---
title: "Installation"
order: 15
---

Each command can be pasted straight into a terminal, with a button to copy it. This procedure follows part 3 of the [full configuration guide](../../../guides/ps5-setup-guide.en.md).

## Initial system update

```bash
sudo dnf upgrade
sudo dnf check-update
```

## Building and installing the `ps5-linux-tools` tools

```bash
# Required dependencies
sudo dnf install git make gcc zlib-devel

# Fetch and build
git clone https://github.com/ps5-linux/ps5-linux-tools
cd ps5-linux-tools
make
sudo ./install.sh
```

`install.sh` puts the binary at `/usr/local/sbin/ps5_control` and enables the `ps5fan.service` and `ps5boost.service` services at boot.

## Checking the status and running the commands by hand

```bash
# Check the service state (quit with 'q')
sudo systemctl status ps5fan.service

# Manual control
sudo ps5_control --status
sudo ps5_control --fan on
sudo ps5_control --boost on
```

## Extra automatic service (optional)

!!! warning "Already covered by the installer"
    `install.sh` already enables `ps5fan.service` and `ps5boost.service`. The service below, taken from the full guide, does the same thing in a single unit: it is only useful if you prefer to group both settings into one service.

Create the service file:

```bash
sudo nano /etc/systemd/system/ps5-performance.service
```

Add the following content:

```ini
[Unit]
Description=PS5 Fan Control and Boost Mode
After=multi-user.target

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/ps5_control --fan on
ExecStartPost=/usr/local/sbin/ps5_control --boost on
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

Save with `Ctrl + O`, press `Enter`, then quit with `Ctrl + X`.

Enable and start the service:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now ps5-performance.service
sudo systemctl status ps5-performance.service
```
