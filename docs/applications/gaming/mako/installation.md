---
title: "Installation"
order: 71
---


Chaque commande est à coller telle quelle dans un terminal, avec un bouton pour la copier.

## Avec Decky Loader (ZIP)

Il faut [Decky Loader](../steam/addon-decky-loader/presentation.md) installé au préalable.

1. Sur la page [Releases](https://github.com/eugeniosegala/MAKO/releases/latest), téléchargez le fichier `MAKO-Decky-*.zip` dans **Assets**.
2. Dans Decky, ouvrez les réglages (engrenage) et activez **Developer mode**.
3. Dans la section **Developer**, choisissez **Install Plugin from ZIP File** et sélectionnez le zip.
4. Ouvrez MAKO et appuyez sur **Install MAKO Renderer** : le zip seul n'installe pas la couche Vulkan.

## Lancer un jeu avec MAKO

À coller dans **Propriétés du jeu → Options de lancement**. Si Steam ne trouve pas le fichier, remplacez `~` par le chemin complet, par exemple `/home/votre-utilisateur/.local/bin/mako-run`.

```bash
~/.local/bin/mako-run %command%
```
