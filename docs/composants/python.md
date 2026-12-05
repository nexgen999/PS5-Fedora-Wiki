---
title: "Python"
order: 73
---

Python est déjà présent sur Fedora, mais rarement complet : il manque souvent `pip` et les outils de compilation. Cette page installe l'ensemble, puis donne les commandes à connaître pour les environnements, les paquets et les mises à jour.

## Installer Python, pip et pipx

```bash
sudo dnf install python3 python3-pip python3-devel python3-virtualenv pipx
```

- `python3` : l'interpréteur ;
- `python3-pip` : le gestionnaire de paquets Python ;
- `python3-devel` : les en-têtes, nécessaires pour compiler certaines bibliothèques ;
- `python3-virtualenv` : la création d'environnements isolés ;
- `pipx` : installe des applications Python en ligne de commande, chacune dans son propre environnement.

## Vérifier les versions

```bash
python3 --version
pip --version
pipx --version

# Où se trouve l'interpréteur utilisé
which python3
python3 -c "import sys; print(sys.executable)"
```

## Environnement virtuel : la bonne habitude

Sous Fedora, `pip install` dans le Python du système est bloqué (message `externally-managed-environment`) pour ne pas casser les paquets de la distribution. On travaille donc dans un environnement dédié :

```bash
# Créer l'environnement (un dossier)
python3 -m venv ~/projets/mon-env

# L'activer : le prompt affiche (mon-env)
source ~/projets/mon-env/bin/activate

# Installer ce dont le projet a besoin
pip install --upgrade pip
pip install requests

# Sortir de l'environnement
deactivate
```

Supprimer un environnement = supprimer son dossier :

```bash
rm -rf ~/projets/mon-env
```

## Commandes pip à connaître

```bash
pip list                      # paquets installés
pip show requests             # détails d'un paquet
pip install requests          # installer
pip install requests==2.31.0  # installer une version précise
pip install --upgrade requests  # mettre à jour
pip uninstall requests        # désinstaller
pip freeze > requirements.txt   # figer les versions du projet
pip install -r requirements.txt # réinstaller ces versions
```

Pour une application en ligne de commande (pas une bibliothèque), `pipx` évite de gérer un environnement à la main :

```bash
pipx install yt-dlp
pipx list
pipx upgrade yt-dlp
pipx uninstall yt-dlp
```

## Mettre à jour

```bash
# Python et ses paquets système
sudo dnf upgrade --refresh python3\* pipx

# Un environnement virtuel actif
source ~/projets/mon-env/bin/activate
pip install --upgrade pip
pip list --outdated
```

## Désinstaller

```bash
sudo dnf remove python3-pip pipx
```

Ne supprimez pas `python3` lui-même : de nombreux outils de Fedora en dépendent.

## En cas de problème

| Message | Cause | Solution |
| --- | --- | --- |
| `externally-managed-environment` | installation dans le Python du système | créer un environnement virtuel ou utiliser `pipx` |
| `command not found: pip` | pip absent | `sudo dnf install python3-pip`, ou `python3 -m pip` |
| Une bibliothèque ne compile pas | en-têtes manquants | `sudo dnf install python3-devel gcc` |
