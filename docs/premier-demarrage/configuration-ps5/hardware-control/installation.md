---
title: "Installation"
order: 18
---


Chaque commande est à coller telle quelle dans un terminal, avec un bouton pour la copier.

## Avec le script officiel

Lancez la commande avec votre compte normal, pas en root. Relancer la même commande met à jour l'application en gardant vos réglages.

```bash
curl -fsSL https://raw.githubusercontent.com/NotHavocc/ps5-hwcon-gui/main/install.sh | bash
```

## Sans mot de passe à chaque ouverture (optionnel)

Ajoute une règle sudo limitée à cette application. Contrepartie : n'importe quel programme lancé avec votre compte peut alors l'ouvrir en root sans mot de passe. `--no-passwordless` retire la règle.

```bash
curl -fsSL https://raw.githubusercontent.com/NotHavocc/ps5-hwcon-gui/main/install.sh | bash -s -- --passwordless
```
