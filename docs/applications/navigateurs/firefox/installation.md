---
title: "Installation"
order: 2
---

Chaque commande est à coller telle quelle dans un terminal, avec un bouton pour la copier.

Flathub doit être configuré une fois : voir [Flatpak](../../../depots/flatpak.md).

## Avec le paquet Fedora (RPM)

Firefox est souvent déjà installé : cette commande ne fait alors que le mettre à jour.

```bash
sudo dnf install firefox
```

## Avec Flatpak (Flathub)

Les deux versions peuvent cohabiter, mais elles ne partagent ni les profils ni les extensions.

```bash
flatpak install flathub org.mozilla.firefox
```
