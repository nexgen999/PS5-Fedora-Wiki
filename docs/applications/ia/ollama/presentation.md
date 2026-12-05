---
title: "Présentation"
order: 10
---

**Ollama** fait tourner des modèles d'intelligence artificielle directement sur votre machine : pas de compte, pas de clé API, pas de connexion obligatoire, et vos conversations ne quittent pas la PS5. Il sert à discuter avec un modèle, à résumer ou traduire du texte, à générer du code, ou à fournir une IA locale à d'autres logiciels (Open WebUI, VSCodium, scripts maison).

Ollama fonctionne en deux parties :

- une **commande** (`ollama`) pour télécharger et lancer un modèle dans le terminal ;
- un **service** (`ollama.service`) qui écoute en arrière-plan sur `http://localhost:11434` et répond aux autres applications.

Les modèles viennent de la bibliothèque publique [ollama.com/library](https://ollama.com/library) : des modèles ouverts (Llama, Gemma, Qwen, DeepSeek, Mistral…) que l'on télécharge en une commande.

!!! info "Site officiel"
    [ollama.com](https://ollama.com)

## Formats disponibles

- **Script d'installation officiel** — `curl -fsSL https://ollama.com/install.sh | sh`, avec le service systemd
- **Modèles** — téléchargés depuis `ollama.com/library`, stockés localement

## Ce que la PS5 peut faire tourner

Le processeur et le GPU de la PS5 partagent la même mémoire. Selon la prise en charge de votre installation, Ollama utilise le GPU AMD (ROCm) ou, à défaut, le processeur ; dans les deux cas, la mémoire disponible est la limite principale :

| Mémoire libre | Modèles raisonnables | Exemple |
| --- | --- | --- |
| 4 Go | 1B à 3B | `llama3.2:3b` (2,0 Go) |
| 8 Go | 7B à 8B | `deepseek-r1:8b` (5,2 Go) |
| 16 Go | 8B à 14B | `deepseek-r1:14b` (9,0 Go) |
| 32 Go et plus | 27B à 32B | `deepseek-r1:32b` (20 Go) |

Au-delà, le modèle se charge mais les réponses deviennent très lentes : ce n'est pas une question de puissance brute, mais de mémoire.

Ollama n'a **pas d'interface graphique** : tout se fait en commandes. Pour discuter dans une page web, installez [Open WebUI](../../developpeur/open-webui/presentation.md).

Les commandes sont sur les pages [Installation](installation.md), [Gérer les modèles](modeles.md) et [Désinstallation](desinstallation.md).
