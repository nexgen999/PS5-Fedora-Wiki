---
title: "Installation"
order: 19
---


Chaque commande est à coller telle quelle dans un terminal, avec un bouton pour la copier.

## Avec le script officiel

Le script vérifie Decky et les interfaces du noyau PS5, compile le plugin (dans un conteneur podman ou docker si Node.js manque), l'installe puis redémarre Decky. Relancer la commande met à jour le plugin en gardant vos réglages.

```bash
curl -fsSL https://raw.githubusercontent.com/NotHavocc/ps5-hwcon-plugin/main/install.sh | bash
```

## Depuis un ZIP, sans compiler

Dans Decky : réglages (engrenage) → **Developer mode**, puis **Developer** → **Install Plugin from URL**, et collez l'adresse ci-dessous. Elle pointe toujours vers la dernière version, donc la remettre met à jour le plugin.

```bash
https://github.com/NotHavocc/ps5-hwcon-plugin/releases/latest/download/ps5-hwcon-plugin.zip
```
