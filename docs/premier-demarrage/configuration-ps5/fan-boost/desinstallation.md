---
title: "Désinstallation"
order: 16
---

Le projet ne fournit pas de script de désinstallation (`install.sh` n'accepte aucune option) : les commandes ci-dessous retirent donc les services et le binaire à la main.

## Désactiver les services

```bash
sudo systemctl disable --now ps5fan.service
sudo systemctl disable --now ps5boost.service
```

La ventilation et le boost ne seront simplement plus appliqués au prochain démarrage ; vous pouvez continuer à les activer à la main avec `sudo ps5_control --fan on` et `sudo ps5_control --boost on`.

## Retirer le service optionnel (si vous l'avez créé)

```bash
sudo systemctl disable --now ps5-performance.service
sudo rm /etc/systemd/system/ps5-performance.service
sudo systemctl daemon-reload
```

## Supprimer le binaire et les sources

```bash
sudo rm /usr/local/sbin/ps5_control
rm -rf ~/ps5-linux-tools
```

`rm -rf` ne se rattrape pas : vérifiez le chemin affiché par `pwd` avant de lancer la commande.
