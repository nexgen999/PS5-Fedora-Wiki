---
title: "Présentation et configuration"
order: 1
---

!!! info "Site officiel"
    [appimage.org](https://appimage.org/)

Un **AppImage** est un fichier unique qui contient une application et tout ce dont
elle a besoin pour tourner. Il n'y a rien à installer : on télécharge le fichier,
on le rend exécutable et on le lance. L'application ne touche pas aux paquets du
système, ce qui évite les conflits de bibliothèques.

Inconvénients : pas de mises à jour automatiques, et pas d'entrée dans le menu des
applications tant qu'un outil ne s'en charge pas.

## Utiliser un AppImage

Rends le fichier exécutable (une seule fois) :

```bash
chmod +x MonApplication.AppImage
```

Puis lance-le :

```bash
./MonApplication.AppImage
```

Si l'application ne démarre pas, c'est souvent l'absence de FUSE. Installe-le :

```bash
sudo dnf install fuse fuse-libs
```

## Supprimer un AppImage

Un AppImage n'étant pas installé, il suffit de supprimer le fichier :

```bash
rm MonApplication.AppImage
```

Si un outil comme [Gear Lever](gear-lever/presentation.md) a créé une entrée de
menu, supprime l'application depuis cet outil pour que le raccourci disparaisse
aussi.

## Gérer plusieurs AppImage

Deux applications facilitent la vie : [AppImage Pool](appimage-pool/presentation.md)
pour en découvrir et en installer, [Gear Lever](gear-lever/presentation.md) pour
gérer celles déjà téléchargées (menu, mises à jour, désinstallation propre).
