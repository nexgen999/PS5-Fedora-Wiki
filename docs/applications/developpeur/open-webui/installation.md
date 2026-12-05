---
title: "Installation"
order: 23
---

Chaque commande est à coller telle quelle dans un terminal, avec un bouton pour la copier. Ollama doit être installé et démarré au préalable : voir [Ollama](../../ia/ollama/installation.md).

## Vérifier Ollama

```bash
systemctl status ollama
curl http://localhost:11434
```

Si le service n'est pas actif : `sudo systemctl start ollama`.

## Avec Podman (recommandé)

```bash
# Récupérer l'image officielle
podman pull ghcr.io/open-webui/open-webui:main

# Créer et démarrer le conteneur
podman run -d --name open-webui --network=host -v open-webui:/app/backend/data --restart always ghcr.io/open-webui/open-webui:main
```

`--network=host` permet au conteneur de joindre Ollama sur `127.0.0.1:11434`. Le volume `open-webui` conserve les comptes et les conversations : il survit aux mises à jour du conteneur.

Ouvrez ensuite [http://localhost:8080](http://localhost:8080) : le premier compte créé devient administrateur.

## Avec Python (pip)

Open WebUI demande Python 3.11 ou 3.12. Vérifiez d'abord :

```bash
python3 --version
```

Si la version est 3.13 ou plus récente, pip refusera l'installation : utilisez alors la méthode Podman ci-dessus.

```bash
# Environnement isolé, pour ne pas mélanger avec les paquets du système
python3 -m venv ~/.local/share/open-webui/venv

# Mise à jour de pip, puis installation
~/.local/share/open-webui/venv/bin/pip install --upgrade pip
~/.local/share/open-webui/venv/bin/pip install open-webui

# Lancement (laisser le terminal ouvert)
~/.local/share/open-webui/venv/bin/open-webui serve
```

L'interface est sur [http://localhost:8080](http://localhost:8080). Pour changer le port : `open-webui serve --port 3000`.

## Vérifier que ça tourne

```bash
# Conteneur : état, journaux, test HTTP
podman ps
podman logs -f open-webui
curl -I http://localhost:8080

# Version installée (méthode pip)
~/.local/share/open-webui/venv/bin/pip show open-webui
```

`podman logs -f` attend le message `Application startup complete` (Ctrl + C pour sortir). Le premier démarrage prend une minute.

## Démarrer et arrêter

```bash
# Conteneur
podman stop open-webui
podman start open-webui
podman restart open-webui

# Au démarrage de la machine (conteneur avec --restart always)
systemctl enable podman-restart.service

# En rootless (conteneur lancé par votre compte)
systemctl --user enable podman-restart.service
loginctl enable-linger $USER
```

## Relier Open WebUI à Ollama

En général, rien à faire : l'interface interroge `http://localhost:11434` et propose les modèles d'`ollama list`.

Si la liste est vide : ouvrez **Réglages → Connexions**, vérifiez l'adresse `http://localhost:11434` (ou `http://host.containers.internal:11434` si le conteneur n'est pas en `--network=host`), puis **Actualiser**.

## Mettre à jour

```bash
# Conteneur : récupérer la nouvelle image et recréer le conteneur (les données restent dans le volume)
podman pull ghcr.io/open-webui/open-webui:main
podman rm -f open-webui
podman run -d --name open-webui --network=host -v open-webui:/app/backend/data --restart always ghcr.io/open-webui/open-webui:main

# Méthode pip
~/.local/share/open-webui/venv/bin/pip install --upgrade open-webui
```
