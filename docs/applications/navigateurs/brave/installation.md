---
title: "Installation"
order: 2
---

Chaque commande est à coller telle quelle dans un terminal, avec un bouton pour la copier.

Flathub doit être configuré une fois : voir [Flatpak](../../../depots/flatpak.md).

## Avec le dépôt Brave (RPM)

La première commande ajoute le dépôt Brave, la seconde installe le navigateur.

```bash
sudo dnf config-manager addrepo \
  --from-repofile=https://brave-browser-rpm-release.s3.brave.com/brave-browser.repo
```

Puis :

```bash
sudo dnf install brave-browser
```

## Avec Flatpak (Flathub)

```bash
flatpak install flathub com.brave.Browser
```
