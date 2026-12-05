---
title: "Présentation"
order: 17
---


![Fenêtre de PS5 Hardware Control, onglet À propos](../../../assets/img/apps/ps5-hardware-control.png)

*Capture : github.com/NotHavocc/ps5-hwcon-gui*

PS5 Hardware Control est une fenêtre de bureau pour régler le matériel de la PS5 sous Linux : courbe de ventilation ou température cible, températures en direct, fréquences et gouvernor du processeur et du GPU, boost du processeur, limite thermique du GPU, mémoire GPU, zram, zswap et fichier d'échange, LED avant et redémarrage à chaud.

C'est la version bureau du plugin Decky Loader du même auteur : mêmes réglages, mais dans une application classique, avec une icône dans la zone de notification qui continue de surveiller la température quand la fenêtre est fermée.

L'application ne parle qu'aux interfaces exposées par le noyau [ps5-linux-patches](https://github.com/ps5-linux/ps5-linux-patches) : elle n'a aucun effet sans ce noyau. Comme chaque réglage écrit dans le système, elle a besoin des droits d'administration et demande votre mot de passe à chaque ouverture.

!!! info "Site officiel"
    [Dépôt GitHub du projet](https://github.com/NotHavocc/ps5-hwcon-gui)

## Formats disponibles

- **Script SH** — installe l'application Python et son raccourci

Les commandes sont sur les pages [Installation](installation.md) et [Désinstallation](desinstallation.md).
