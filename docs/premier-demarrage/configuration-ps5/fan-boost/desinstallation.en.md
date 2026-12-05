---
title: "Uninstallation"
order: 16
---

The project ships no uninstall script (`install.sh` accepts no options), so the commands below remove the services and the binary by hand.

## Disable the services

```bash
sudo systemctl disable --now ps5fan.service
sudo systemctl disable --now ps5boost.service
```

The fan and boost simply stop being applied at the next boot; you can still turn them on by hand with `sudo ps5_control --fan on` and `sudo ps5_control --boost on`.

## Remove the optional service (if you created it)

```bash
sudo systemctl disable --now ps5-performance.service
sudo rm /etc/systemd/system/ps5-performance.service
sudo systemctl daemon-reload
```

## Delete the binary and the sources

```bash
sudo rm /usr/local/sbin/ps5_control
rm -rf ~/ps5-linux-tools
```

`rm -rf` cannot be undone: check the path shown by `pwd` before running the command.
