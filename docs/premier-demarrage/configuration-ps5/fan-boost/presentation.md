---
title: "Présentation"
order: 14
---

**PS5 Fan Boost** regroupe deux petits outils en ligne de commande, fournis par [ps5-linux-tools](https://github.com/ps5-linux/ps5-linux-tools), qui pilotent directement le matériel de la PS5 sous Linux :

- **la ventilation** (`ps5_control --fan on`) : le ventilateur est forcé en marche, sans attendre que le processeur chauffe ;
- **le mode boost** (`ps5_control --boost on`) : le processeur est autorisé à monter plus haut en fréquence.

Les deux s'appuient sur les fichiers `/dev/icc` et `/dev/mp1`, créés par le noyau [ps5-linux-patches](https://github.com/ps5-linux/ps5-linux-patches) : sans ce noyau, l'outil n'a rien à piloter.

Le dépôt fournit aussi deux services systemd, `ps5fan.service` et `ps5boost.service`, qui appliquent ces réglages à chaque démarrage : c'est ce qui rend le « fan boost » automatique, sans avoir à retaper les commandes.

!!! info "Site officiel"
    [Dépôt GitHub du projet](https://github.com/ps5-linux/ps5-linux-tools)

## Formats disponibles

- **Compilation depuis les sources** — `git`, `make` et `gcc` (paquets Fedora), binaire installé dans `/usr/local/sbin`
- **Services systemd** — `ps5fan.service` et `ps5boost.service`, activés par l'installation

!!! note "Pas d'interface graphique"
    Ces outils n'ont ni fenêtre ni capture d'écran : tout se fait en ligne de commande, et l'état courant se lit avec `ps5_control --status`.

Pour une courbe de ventilation et des réglages plus fins, voir [PS5 Hardware Control](../hardware-control/presentation.md).

Les commandes sont sur les pages [Installation](installation.md) et [Désinstallation](desinstallation.md).
