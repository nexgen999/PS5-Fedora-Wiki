---
title: "Other components"
order: 75
---

The tools you use every day on PS5 Fedora: building, archives, network, sensors. Plus the commands to check the state of the system and its services.

## Basic tools

```bash
sudo dnf install git make gcc gcc-c++ curl wget unzip jq htop lm_sensors pciutils usbutils
```

| Tool | What it is for |
| --- | --- |
| `git` | fetching code and tracking changes |
| `make`, `gcc`, `gcc-c++` | building projects shipped as source |
| `curl`, `wget` | downloading a file or testing an address |
| `unzip` | unpacking a `.zip` archive |
| `jq` | reading JSON in the terminal |
| `htop` | watching processes and memory live |
| `lm_sensors` | reading temperatures and voltages |
| `pciutils`, `usbutils` | listing PCI and USB hardware |

Checking versions:

```bash
git --version
make --version
gcc --version
curl --version | head -1
```

## Checking a service: running or not

```bash
# Detailed state (q to quit)
systemctl status ollama

# Short answer: active, inactive, failed
systemctl is-active ollama
systemctl is-enabled ollama

# Every failed service
systemctl --failed

# Services currently running
systemctl list-units --type=service --state=running
```

## Stopping, starting, restarting

```bash
sudo systemctl stop ollama       # stop now
sudo systemctl start ollama      # start now
sudo systemctl restart ollama    # restart
sudo systemctl enable ollama     # start at every boot
sudo systemctl disable ollama    # stop starting at boot
```

`stop` and `disable` are independent: a service can be disabled at boot and still run until the next reboot.

## Reading the logs

```bash
journalctl -u ollama -e          # last lines of a service
journalctl -u ollama -f          # follow live (Ctrl + C)
journalctl -b -p err             # errors since the last boot
journalctl --since "10 min ago"
```

## Watching the machine

```bash
df -h            # disk space per partition
free -h          # memory used and available
uptime           # load average and time since boot
sensors          # temperatures (after lm_sensors)
htop             # live processes
ip a             # network addresses
ping -c 3 1.1.1.1  # test the connection
ss -lptn         # listening ports
```

## Maintaining Fedora

```bash
sudo dnf check-update            # available updates
sudo dnf upgrade --refresh       # update the system
sudo dnf autoremove              # drop unneeded dependencies
sudo dnf clean all               # clear the package cache
dnf history                      # install history
sudo dnf history undo <id>       # undo a transaction
sudo dnf repoquery --installed   # list installed packages (dnf-plugins-core)
rpm -qa | wc -l                  # number of installed packages
```

## Checking every version at once

```bash
for c in git make gcc curl wget jq htop sensors python3 node npm ollama codium; do
  printf '%-10s ' "$c"
  command -v "$c" >/dev/null && "$c" --version 2>/dev/null | head -1 || echo "absent"
done
```
