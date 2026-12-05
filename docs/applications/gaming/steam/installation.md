---
title: "Installation"
order: 2
---

Chaque commande est à coller telle quelle dans un terminal, avec un bouton pour la copier.

Flathub doit être configuré une fois : voir [Flatpak](../../../depots/flatpak.md).

Steam vient de RPM Fusion nonfree : voir [RPM Fusion](../../../depots/rpm.md).

## Avec RPM Fusion (RPM)

Steam est dans RPM Fusion nonfree : si `dnf` ne le trouve pas, ajoute d'abord les dépôts (voir la page RPM Fusion).

```bash
sudo dnf install steam
```

## Avec Flatpak (Flathub)

La version Flatpak ne permet pas d'installer Millennium ni Decky Loader.

```bash
flatpak install flathub com.valvesoftware.Steam
```
