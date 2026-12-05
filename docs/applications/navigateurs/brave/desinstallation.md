---
title: "Désinstallation"
order: 3
---

Ces commandes retirent l'application. Les fichiers personnels (profils, jeux, extensions) ne sont pas supprimés, sauf mention contraire.

## Avec le dépôt Brave (RPM)

La première commande ajoute le dépôt Brave, la seconde installe le navigateur.

```bash
sudo dnf remove brave-browser
```

Puis :

```bash
sudo rm /etc/yum.repos.d/brave-browser.repo
```

## Avec Flatpak (Flathub)

```bash
flatpak uninstall com.brave.Browser
```
