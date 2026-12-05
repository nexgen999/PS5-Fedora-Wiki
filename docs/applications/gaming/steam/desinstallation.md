---
title: "Désinstallation"
order: 3
---

Ces commandes retirent l'application. Les fichiers personnels (profils, jeux, extensions) ne sont pas supprimés, sauf mention contraire.

## Avec RPM Fusion (RPM)

Steam est dans RPM Fusion nonfree : si `dnf` ne le trouve pas, ajoute d'abord les dépôts (voir la page RPM Fusion).

```bash
sudo dnf remove steam
```

## Avec Flatpak (Flathub)

La version Flatpak ne permet pas d'installer Millennium ni Decky Loader.

```bash
flatpak uninstall com.valvesoftware.Steam
```
