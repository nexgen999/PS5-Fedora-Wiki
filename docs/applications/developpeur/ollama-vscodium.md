---
title: "Relier Ollama à VSCodium"
order: 33
---

VSCodium peut utiliser les modèles d'[Ollama](../ia/ollama/presentation.md) pour discuter avec le code, l'expliquer ou le compléter. Le pont se fait avec l'extension **Continue**, disponible sur Open VSX, le catalogue d'extensions de VSCodium.

## 1. Vérifier qu'Ollama tourne

```bash
systemctl status ollama
curl http://localhost:11434
```

`curl` doit répondre `Ollama is running`. Sinon : `sudo systemctl start ollama`.

## 2. Télécharger les modèles à utiliser

Un petit modèle rapide pour la complétion, un plus gros pour la discussion :

```bash
ollama pull qwen2.5-coder:1.5b
ollama pull qwen2.5-coder:7b

# Vérifier la liste et les tags exacts
ollama list
```

Les tags comptent : un modèle absent de `ollama list` provoquera une erreur `model not found`.

## 3. Installer l'extension Continue

```bash
codium --install-extension continue.continue
```

Ou dans VSCodium : panneau **Extensions** (`Ctrl + Maj + X`), rechercher **Continue**, puis **Install**.

## 4. Écrire la configuration

Dans VSCodium, ouvrez la palette de commandes (`Ctrl + Maj + P`) et lancez **Continue: Open Config**. Le fichier `~/.continue/config.yaml` s'ouvre ; remplacez son contenu par :

```yaml
name: Ollama local
version: 0.0.1
schema: v1

models:
  - name: Qwen2.5 Coder 7B
    provider: ollama
    model: qwen2.5-coder:7b
    apiBase: http://localhost:11434
    roles:
      - chat
      - edit
      - apply

  - name: Qwen2.5 Coder 1.5B (complétion)
    provider: ollama
    model: qwen2.5-coder:1.5b
    apiBase: http://localhost:11434
    roles:
      - autocomplete
```

Enregistrez (`Ctrl + S`) : Continue relit le fichier immédiatement. Si le modèle n'apparaît pas, rechargez la fenêtre avec **Developer: Reload Window**.

## 5. Utiliser l'assistant

- ouvrez le panneau **Continue** dans la barre latérale ;
- choisissez le modèle dans la liste déroulante en bas du panneau ;
- `Ctrl + L` ajoute le fichier courant au contexte, `Ctrl + I` ouvre l'édition en ligne, la complétion s'affiche pendant la frappe.

Tout passe par `localhost:11434` : aucune requête ne sort de la PS5.

## Vérifier et dépanner

```bash
# Le service et les modèles vus par Ollama
systemctl status ollama
ollama list
ollama ps

# Tester l'API directement
curl http://localhost:11434/api/tags
```

| Symptôme | Cause probable | Solution |
| --- | --- | --- |
| `model not found` | le tag du fichier YAML ne correspond à aucun modèle téléchargé | `ollama pull` avec le tag exact affiché par `ollama list` |
| `Unable to connect to local Ollama instance` | service arrêté | `sudo systemctl start ollama`, puis revérifier `curl http://localhost:11434` |
| Réponses très lentes | modèle trop gros pour la mémoire disponible | passer à `qwen2.5-coder:1.5b` ou à un modèle 3B |

!!! note "L'extension Ollama officielle"
    Ollama publie aussi une extension pour l'éditeur, mais elle est distribuée sur le magasin Microsoft, absent de VSCodium. Continue est la voie normale sur VSCodium.
