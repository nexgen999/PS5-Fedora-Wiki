---
title: "Présentation"
order: 20
---

**Open WebUI** est une interface de discussion dans le navigateur pour les modèles locaux : une page de chat façon ChatGPT, mais branchée sur votre [Ollama](../../ia/ollama/presentation.md). Tout reste sur la PS5 : comptes, conversations et documents ne sortent pas de la machine.

Ce qu'elle apporte par rapport au terminal :

- **discussion** avec historique, plusieurs conversations, renommage et suppression ;
- **choix du modèle** dans une liste déroulante, alimentée par `ollama list` ;
- **documents** : envoyer un PDF ou un texte et poser des questions dessus ;
- **comptes** : plusieurs personnes sur la même PS5, chacune avec ses conversations ;
- **modèles d'invite** et réglages par conversation (température, longueur des réponses).

Open WebUI ne fait pas tourner les modèles : c'est un affichage. Le calcul reste dans Ollama, qui doit être installé et démarré.

!!! info "Site officiel"
    [openwebui.com](https://openwebui.com)

## Formats disponibles

- **Conteneur Podman / Docker** — méthode recommandée, tout est déjà dedans
- **Python (pip)** — installation dans un environnement virtuel, Python 3.11 ou 3.12 requis

Les commandes sont sur les pages [Installation](installation.md) et [Désinstallation](desinstallation.md).
