---
title: "Installation"
order: 11
---

Chaque commande est à coller telle quelle dans un terminal, avec un bouton pour la copier.

## Mettre à jour le système

```bash
sudo dnf upgrade --refresh
```

## Installer Ollama

Le script officiel installe le binaire, les bibliothèques et le service `ollama.service`, puis démarre le service.

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

## Vérifier que tout fonctionne

```bash
# Version installée
ollama --version

# Le service tourne-t-il ?
systemctl status ollama

# Le service répond-il sur son adresse ?
curl http://localhost:11434
```

`curl` doit répondre `Ollama is running`. Appuyez sur `q` pour quitter `systemctl status`.

## Gérer le service

```bash
# Démarrer, arrêter, redémarrer
sudo systemctl start ollama
sudo systemctl stop ollama
sudo systemctl restart ollama

# Activer ou désactiver le démarrage automatique
sudo systemctl enable ollama
sudo systemctl disable ollama

# Suivre les journaux en direct (Ctrl + C pour sortir)
journalctl -u ollama -f
```

## Premier essai

```bash
# Télécharge un petit modèle (2 Go) et ouvre la discussion
ollama run llama3.2:3b
```

Tapez votre question, puis `/bye` pour quitter. Le modèle reste en mémoire quelques minutes, puis se libère tout seul.

## Mettre à jour Ollama

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

La mise à jour remplace le binaire et redémarre le service ; les modèles déjà téléchargés sont conservés.

## Autoriser l'accès depuis une autre machine (optionnel)

Par défaut, Ollama n'écoute que sur la PS5. Pour y accéder depuis un autre appareil du réseau :

```bash
sudo systemctl edit ollama
```

Ajoutez ces deux lignes dans l'éditeur, puis enregistrez :

```ini
[Service]
Environment="OLLAMA_HOST=0.0.0.0:11434"
```

```bash
sudo systemctl daemon-reload
sudo systemctl restart ollama
```

Ouvrir Ollama sur le réseau expose vos modèles à tout appareil du réseau local : à ne faire que sur un réseau de confiance.
