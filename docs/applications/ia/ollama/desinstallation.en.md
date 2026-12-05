---
title: "Uninstallation"
order: 13
---

These commands remove Ollama from the system. Downloaded models are deleted with it (`/usr/share/ollama`): read the last step before running it.

## Stop and remove the service

```bash
sudo systemctl stop ollama
sudo systemctl disable ollama
sudo rm /etc/systemd/system/ollama.service
sudo systemctl daemon-reload
```

## Remove the binary and the libraries

```bash
# Libraries (the path depends on the install: /usr/lib, /usr/local/lib…)
sudo rm -r $(which ollama | tr 'bin' 'lib')

# Binary
sudo rm $(which ollama)
```

## Remove the models and the service account

```bash
sudo userdel ollama
sudo groupdel ollama
sudo rm -r /usr/share/ollama
```

`/usr/share/ollama` holds every downloaded model (several GB). If you want to keep them for a reinstall, back that folder up first.

## Check that everything is gone

```bash
# Should return nothing
which ollama
systemctl status ollama
```

To reinstall later, follow the [Installation](installation.en.md) page again: the script recreates the service and the account.

!!! note "Keeping the models"
    Before deleting `/usr/share/ollama`, copy the `.ollama/models` folder to an external drive. After reinstalling, put it back and `ollama list` will find them again.
