---
title: "Désinstallation"
order: 24
---

Ces commandes retirent Open WebUI. Attention : supprimer le volume efface aussi les comptes et toutes les conversations.

## Avec Podman

```bash
# Arrêter et supprimer le conteneur
podman stop open-webui
podman rm open-webui

# Supprimer l'image (plusieurs Go)
podman rmi ghcr.io/open-webui/open-webui:main

# Supprimer les données (comptes, conversations, documents)
podman volume rm open-webui
```

Vérifier qu'il ne reste rien :

```bash
podman ps -a
podman volume ls
```

Si `podman volume rm` refuse parce que le volume est utilisé, arrêtez d'abord le conteneur, puis relancez la commande.

## Avec Python (pip)

```bash
# Supprimer l'environnement et les données d'un coup
rm -rf ~/.local/share/open-webui
```

Si vous aviez lancé l'interface depuis un autre dossier, supprimez aussi le fichier `.webui_secret_key` qui s'y trouve : il contient la clé de signature des sessions.

## Garder les conversations

Avant de supprimer le volume, exportez ce qui vous intéresse depuis l'interface (**Réglages → Base de données → Exporter**, ou l'export par conversation). Le volume Podman n'est pas lisible directement à la main.
