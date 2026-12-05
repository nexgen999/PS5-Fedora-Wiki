---
title: "Installation"
order: 15
---

Chaque commande est à coller telle quelle dans un terminal, avec un bouton pour la copier. La procédure reprend la partie 3 du [guide complet de configuration](../../../guides/ps5-setup-guide.md).

## Mise à jour initiale du système

```bash
sudo dnf upgrade
sudo dnf check-update
```

## Compilation et installation des outils `ps5-linux-tools`

```bash
# Dépendances requises
sudo dnf install git make gcc zlib-devel

# Récupération et compilation
git clone https://github.com/ps5-linux/ps5-linux-tools
cd ps5-linux-tools
make
sudo ./install.sh
```

`install.sh` place le binaire dans `/usr/local/sbin/ps5_control` et active au démarrage les deux services `ps5fan.service` et `ps5boost.service`.

## Vérification du statut et commandes manuelles

```bash
# Vérifier l'état du service (quitter avec 'q')
sudo systemctl status ps5fan.service

# Contrôle manuel
sudo ps5_control --status
sudo ps5_control --fan on
sudo ps5_control --boost on
```

## Service automatique supplémentaire (optionnel)

!!! warning "Déjà couvert par l'installation"
    `install.sh` active déjà `ps5fan.service` et `ps5boost.service`. Le service ci-dessous, proposé par le guide complet, refait la même chose en une seule unité : il n'est utile que si vous préférez regrouper les deux réglages dans un service unique.

Créez le fichier de service :

```bash
sudo nano /etc/systemd/system/ps5-performance.service
```

Ajoutez le contenu suivant :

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

Sauvegardez avec `Ctrl + O`, appuyez sur `Entrée`, puis quittez avec `Ctrl + X`.

Activez et lancez le service :

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now ps5-performance.service
sudo systemctl status ps5-performance.service
```
