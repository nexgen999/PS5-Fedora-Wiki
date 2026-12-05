---
title: "Installation"
order: 68
---


Chaque commande est à coller telle quelle dans un terminal, avec un bouton pour la copier.

## Avec le dépôt COPR (Fedora 44 et plus)

Le paquet `universe` installe l'application, `universe-desktop` ajoute le raccourci **Universe Big Screen** au menu des applications.

```bash
sudo dnf copr enable ilyasturki/universe
sudo dnf install universe universe-desktop
```

## Avec le script (autres distributions)

Le script installe la dernière version dans votre dossier personnel et demande Python 3.11 à 3.15. Sur GNOME, lancez ensuite `universe setup` une fois, puis ouvrez **Universe Big Screen**.

```bash
curl -fsSL https://github.com/ilyasturki/universe/releases/latest/download/install.sh | sh
```
