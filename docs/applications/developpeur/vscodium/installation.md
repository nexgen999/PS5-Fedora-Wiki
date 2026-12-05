---
title: "Installation"
order: 31
---

Chaque commande est à coller telle quelle dans un terminal, avec un bouton pour la copier.

## Mettre à jour le système

```bash
sudo dnf upgrade --refresh
```

## Avec le dépôt RPM officiel

```bash
# Ajouter le dépôt VSCodium
sudo curl --output-dir /etc/yum.repos.d -LO https://repo.vscodium.dev/vscodium.repo

# Installer l'éditeur
sudo dnf install codium
```

Lancer ensuite `codium`, ou ouvrir **VSCodium** depuis le menu des applications.

## Avec Flatpak

```bash
flatpak install flathub com.vscodium.codium
flatpak run com.vscodium.codium
```

La version Flatpak est isolée : elle voit moins de fichiers du système, ce qui peut gêner certains projets.

## Vérifier l'installation

```bash
# Version installée
codium --version

# Le paquet est-il bien présent ? (RPM)
dnf list installed codium

# Informations sur le paquet disponible (RPM)
dnf info codium

# Version Flatpak
flatpak info com.vscodium.codium
```

## Mettre à jour

```bash
# RPM : avec le reste du système
sudo dnf upgrade --refresh codium

# Flatpak
flatpak update com.vscodium.codium
```

## Ajouter une extension en ligne de commande

```bash
# Chercher et installer depuis Open VSX
codium --install-extension continue.continue

# Liste des extensions installées
codium --list-extensions
```

Les extensions s'installent aussi depuis l'éditeur : panneau **Extensions** (`Ctrl + Maj + X`), puis recherche par nom.
