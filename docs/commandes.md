---
title: Commandes utiles
order: 4
---

Cette page regroupe les commandes les plus utilisées sur une PS5 sous Fedora.
Chaque bloc de code est coloré et dispose d'un bouton pour le copier d'un clic.

## Mettre à jour le système

```bash
# Mettre à jour tous les paquets
sudo dnf upgrade --refresh

# Vérifier la version de Fedora installée
cat /etc/fedora-release

# Voir le noyau en cours d'utilisation
uname -r
```

## Gérer les paquets

```bash
# Installer un paquet
sudo dnf install htop

# Rechercher un paquet
dnf search blender

# Supprimer un paquet devenu inutile
sudo dnf remove htop

# Nettoyer le cache et les dépendances orphelines
sudo dnf autoremove
```

## Noyau PS5

Le noyau spécifique à la PS5 est fourni par le projet
[ps5-linux](https://github.com/ps5-linux/ps5-linux-patches/releases).

```bash
# Vérifier les noyaux installés
rpm -qa | grep -i kernel

# Installer un noyau PS5 téléchargé
sudo dnf install ~/Téléchargements/linux-ps5-7.3.1-1.x86_64.rpm

# Régénérer le GRUB après une installation manuelle
sudo grub2-mkconfig -o /boot/efi/EFI/fedora/grub.cfg
```

## Services et journal

```bash
# État d'un service
systemctl status gdm

# Redémarrer le gestionnaire de connexion
sudo systemctl restart gdm

# Suivre les journaux en temps réel
journalctl -f

# Journal depuis le dernier démarrage
journalctl -b
```

## Connexion automatique GDM

```ini
# /etc/gdm/custom.conf
[daemon]
AutomaticLoginEnable=True
AutomaticLogin=ps5

[security]

[xdmcp]

[chooser]

[debug]
```

```bash
# Appliquer la configuration
sudo systemctl restart gdm
```

## Applications graphiques

```bash
# Activer Flathub
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo

# Installer une application
flatpak install flathub org.blender.Blender

# Mettre à jour toutes les applications Flatpak
flatpak update
```

## Gestion du wiki

```bash
# Lancer la documentation en local
mkdocs serve

# Construire le site statique
mkdocs build --strict
```

!!! tip "Astuce"
    Utilisez `Ctrl+C` pour arrêter un serveur lancé dans le terminal.
