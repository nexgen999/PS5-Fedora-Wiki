# PS5-Fedora-Wiki

Bienvenue sur le wiki **PS5-Fedora-Wiki**.

Ce site regroupe la documentation du projet, construite avec
[MkDocs](https://www.mkdocs.org/) et le thème
[mkdocs-shadcn](https://github.com/asiffer/mkdocs-shadcn).

## Construire la documentation en local

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
mkdocs serve
```

Le site est alors disponible sur <http://127.0.0.1:8000>.

## Générer le site statique

```bash
mkdocs build
```

Le résultat est écrit dans le dossier `site/`.

!!! note "Contribuer"
    Les pages se trouvent dans `docs/` et sont écrites en Markdown.
    Ajoutez une nouvelle page puis déclarez-la dans la section `nav` de `mkdocs.yml`.
