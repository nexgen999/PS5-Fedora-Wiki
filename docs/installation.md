---
title: Installation du wiki
order: 5
---

La documentation est construite avec [MkDocs](https://www.mkdocs.org/) et le
thème [mkdocs-shadcn](https://github.com/asiffer/mkdocs-shadcn).

## Prérequis

- Python 3.10 ou plus récent
- `pip`

## Environnement local

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
mkdocs serve
```

Le site est alors servi sur <http://127.0.0.1:8000> et se recharge à chaque
modification de `docs/` ou de `mkdocs.yml`.

## Générer le site statique

```bash
mkdocs build --strict
```

Le résultat est écrit dans `site/` (`--strict` transforme les avertissements en
erreurs, ce qui évite de publier un site cassé).

## Ajouter une page

1. Créer un fichier Markdown dans `docs/`.
2. L'ajouter à la section `nav` de `mkdocs.yml`.
3. Renseigner un `order` dans l'entête de la page pour contrôler sa position
   dans la barre latérale :

```yaml
---
title: Ma page
order: 4
---
```

Pour une page traduite, utiliser le suffixe de langue : `ma-page.md` (français)
et `ma-page.en.md` (anglais).
