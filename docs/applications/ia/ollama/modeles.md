---
title: "Gérer les modèles"
order: 12
---

Un modèle se télécharge en une commande, s'utilise avec `ollama run`, et se supprime avec `ollama rm`. Cette page rassemble les commandes et explique les tailles.

## Chercher un modèle

Il n'y a pas de commande de recherche : les modèles se parcourent sur le site, puis se téléchargent en ligne de commande.

- **[ollama.com/library](https://ollama.com/library)** — le catalogue complet, avec les tailles, le contexte et les tags de chaque modèle ;
- **[ollama.com/search](https://ollama.com/search?q=coder)** — la recherche par mot-clé (coder, vision, embedding, français…) ;
- **[huggingface.co](https://huggingface.co/models?library=gguf)** — des milliers de modèles au format GGUF, importables dans Ollama.

En local, ces deux commandes disent ce que vous avez déjà :

```bash
# Liste des modèles téléchargés (nom, taille, date)
ollama list

# Détails d'un modèle : architecture, paramètres, quantification, gabarit de prompt
ollama show llama3.2:3b
```

## Télécharger et lancer un modèle

```bash
# Télécharge sans lancer (recommandé pour préparer une app)
ollama pull llama3.2:3b

# Télécharge si besoin, puis ouvre la discussion dans le terminal
ollama run llama3.2:3b
```

Dans la discussion : `/bye` pour quitter, `/clear` pour effacer le contexte, `/?` pour l'aide.

```bash
# Modèles actuellement chargés en mémoire
ollama ps

# Libérer la mémoire d'un modèle sans arrêter le service
ollama stop llama3.2:3b

# Mettre à jour un modèle vers sa dernière version
ollama pull llama3.2:3b
```

## Supprimer un modèle

```bash
# Supprime le modèle et libère l'espace disque
ollama rm llama3.2:3b

# Vérifier qu'il n'est plus là
ollama list

# Voir l'espace disque utilisé par les modèles
du -sh /usr/share/ollama/.ollama/models
```

Un modèle supprimé se retélécharge avec `ollama pull` : rien n'est perdu côté service.

## Comprendre la taille d'un modèle

Trois chiffres expliquent tout :

- **les paramètres** (`1b`, `3b`, `8b`, `70b`) : le nombre de valeurs internes du modèle. Plus il y en a, plus le modèle « sait » de choses, plus il est lourd et lent ;
- **la quantification** (`Q4_K_M`, `Q8_0`…) : la précision de stockage de ces valeurs. En 4 bits (Q4), un modèle perd un peu de finesse mais prend 4 fois moins de place qu'en 16 bits. Les tags d'ollama.com sont déjà quantifiés ;
- **le contexte** (`128K`) : la quantité de texte que le modèle peut lire d'un coup. Un grand contexte consomme plus de mémoire.

La taille affichée sur ollama.com est celle du téléchargement sur le disque. Pour la mémoire vive, comptez la même valeur plus 1 à 2 Go de marge (contexte, tampons).

| Modèle | Taille | Pour quoi faire |
| --- | --- | --- |
| `gemma3:1b` | 806 Mo | Réponses courtes, machine à faible mémoire |
| `deepseek-r1:1.5b` | 1,1 Go | Raisonnement simple, très rapide |
| `llama3.2:1b` | 1,3 Go | Discussion générale, brouillons |
| `llama3.2:3b` | 2,0 Go | Bon compromis vitesse / qualité |
| `gemma3:4b` | 3,4 Go | Texte et images |
| `deepseek-r1:7b` | 4,7 Go | Raisonnement et code |
| `deepseek-r1:8b` | 5,2 Go | Version par défaut, plus à jour |
| `gemma3:12b` | 8,2 Go | Qualité supérieure, mémoire confortable |
| `deepseek-r1:14b` | 9,0 Go | Raisonnement avancé |
| `gemma3:27b` | 17 Go | Nécessite beaucoup de mémoire |
| `deepseek-r1:32b` | 20 Go | Au-delà des capacités confortables d'une PS5 |
| `deepseek-r1:70b` | 43 Go | Poste de travail musclé uniquement |

## Les modèles sont gratuits : où les prendre

Tous les modèles de la bibliothèque Ollama sont **gratuits et open source** (licences Llama, Gemma, Apache 2.0, MIT…). Ils se téléchargent une fois et fonctionnent ensuite hors ligne :

- **[ollama.com/library](https://ollama.com/library)** — la source la plus simple : `ollama pull` suffit ;
- **[huggingface.co](https://huggingface.co)** — pour les modèles non publiés sur Ollama, en cherchant les fichiers `.gguf` ;
- **[modelscope.cn](https://modelscope.cn)** et les dépôts des éditeurs (Meta, Google, Alibaba, Mistral) — mêmes modèles, autres miroirs.

Aucun de ces modèles ne demande de compte ni de paiement. Les services payants (ChatGPT, Claude, Gemini) sont des produits différents : ici tout tourne sur votre machine.

## Ajouter un modèle Hugging Face (GGUF)

1. Téléchargez le fichier `.gguf` du modèle depuis Hugging Face.
2. Créez un fichier `Modelfile` à côté, contenant une seule ligne :

```bash
echo 'FROM ./mon-modele.gguf' > Modelfile
```

3. Enregistrez-le dans Ollama, puis lancez-le :

```bash
ollama create mon-modele -f Modelfile
ollama run mon-modele
```

Le modèle apparaît ensuite dans `ollama list` et se supprime comme les autres avec `ollama rm mon-modele`.

## Changer de modèle pour une application

Open WebUI et VSCodium lisent la liste d'`ollama list` : un modèle téléchargé est immédiatement proposé dans leur sélecteur, sans redémarrage du service.
