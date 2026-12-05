---
title: "Présentation"
order: 1
---

Decky Loader est un chargeur de plugins pour l'interface Steam (celle de la Steam Deck et du mode jeu). Il ajoute un menu latéral qui permet d'installer des plugins : réglages système, saturation de l'écran, sons, CSS… Il est conçu pour SteamOS ; sur une PS5 sous Fedora, l'installation fonctionne mais le rendu dépend de la version de Steam utilisée.

Deux points sont nécessaires pour que le menu apparaisse : l'installateur Decky, qui pose le service `plugin_loader.service` et le dossier des plugins, puis le fichier `.cef-enable-remote-debugging` dans le dossier de Steam, qui autorise Steam à afficher l'interface de Decky.

!!! info "Site officiel"
    [decky.xyz](https://decky.xyz)

## Formats disponibles

- **Installateur `.desktop`** — `decky_installer.desktop`, à télécharger sur le site officiel
- **Script (sh)** — installation en une commande, Steam doit être lancé en mode jeu

Les commandes sont sur les pages [Installation](installation.md) et [Désinstallation](desinstallation.md).
