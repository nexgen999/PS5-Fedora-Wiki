---
title: "Désinstallation"
order: 3
---

Ces commandes retirent l'application. Les fichiers personnels (profils, jeux, extensions) ne sont pas supprimés, sauf mention contraire.

## Avec le script officiel (sh)

Le script vérifie et installe la dernière version publiée. Ferme Steam avant de le lancer, et rouvre-le ensuite.

```bash
sudo rm -rf \
/usr/lib/millennium \
/usr/share/millennium \
"${XDG_CONFIG_HOME:-$HOME/.config}/millennium" \
"${XDG_DATA_HOME:-$HOME/.local/share}/millennium"
```
