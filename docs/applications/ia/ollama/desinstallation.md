---
title: "Désinstallation"
order: 13
---

Ces commandes retirent Ollama du système. Les modèles téléchargés sont supprimés avec (`/usr/share/ollama`) : relisez la dernière étape avant de la lancer.

## Arrêter et supprimer le service

```bash
sudo systemctl stop ollama
sudo systemctl disable ollama
sudo rm /etc/systemd/system/ollama.service
sudo systemctl daemon-reload
```

## Supprimer le binaire et les bibliothèques

```bash
# Bibliothèques (le chemin dépend de l'installation : /usr/lib, /usr/local/lib…)
sudo rm -r $(which ollama | tr 'bin' 'lib')

# Binaire
sudo rm $(which ollama)
```

## Supprimer les modèles et le compte du service

```bash
sudo userdel ollama
sudo groupdel ollama
sudo rm -r /usr/share/ollama
```

`/usr/share/ollama` contient tous les modèles téléchargés (plusieurs Go). Si vous voulez les garder pour une réinstallation, sauvegardez ce dossier avant.

## Vérifier que tout est parti

```bash
# Ne doit plus rien renvoyer
which ollama
systemctl status ollama
```

Pour réinstaller ensuite, reprenez la page [Installation](installation.md) : le script recrée le service et le compte.

!!! note "Garder les modèles"
    Avant de supprimer `/usr/share/ollama`, copiez le dossier `.ollama/models` sur un disque externe. Après réinstallation, remettez-le en place et `ollama list` les retrouvera.
