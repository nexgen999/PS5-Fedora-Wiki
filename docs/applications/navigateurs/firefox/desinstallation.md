---
title: "Désinstallation"
order: 3
---

Ces commandes retirent l'application. Les fichiers personnels (profils, jeux, extensions) ne sont pas supprimés, sauf mention contraire.

## Avec le paquet Fedora (RPM)

Firefox est souvent déjà installé : cette commande ne fait alors que le mettre à jour.

```bash
sudo dnf remove firefox
```

## Avec Flatpak (Flathub)

Les deux versions peuvent cohabiter, mais elles ne partagent ni les profils ni les extensions.

```bash
flatpak uninstall org.mozilla.firefox
```
