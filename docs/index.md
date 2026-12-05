---
title: Bienvenue
order: 1
---

Ce wiki rassemble la documentation du projet **PS5 Fedora** : les images Fedora
pour PlayStation 5, le **PS5 Fedora Manager**, les addons et les guides. Il est
construit avec [MkDocs](https://www.mkdocs.org/) et le thème
[mkdocs-shadcn](https://github.com/asiffer/mkdocs-shadcn), aux couleurs de
[Fedora](https://fedoraproject.org/).

L'objectif est simple : avoir un seul endroit clair pour installer, comprendre et
maintenir PS5 Fedora, plutôt que de chercher l'information dans plusieurs dépôts.

## Le projet

PS5 Fedora fournit des images Fedora pour la PlayStation 5, bâties sur le travail
de l'organisation [ps5-linux](https://github.com/ps5-linux) (développement du
noyau, rétro-ingénierie du matériel et images système de base).

Toutes les images partagent la même base technique :

- architecture **x86_64** ;
- gestionnaire de paquets **DNF** ;
- environnement de bureau **GNOME** ;
- session **Wayland** avec **GDM** comme gestionnaire de connexion.

Les dépôts du projet sont regroupés dans
[nexgen999/PS5-Fedora](https://github.com/nexgen999/PS5-Fedora).

## Les builds

Trois builds sont documentés, chacun avec son fichier `image.yaml` :

| Build                              | Dépôt                                                                                | Base Fedora | Rôle                                            |
| ---------------------------------- | ------------------------------------------------------------------------------------ | :---------: | ----------------------------------------------- |
| **PS5-Linux** (build original)     | [`ps5-linux-image`](https://github.com/ps5-linux)                                     | Fedora 44   | Image de référence du projet ps5-linux          |
| **PS5 Fedora Desktop Edition**     | [`PS5-Fedora_Desktop-Edition`](https://github.com/nexgen999/PS5-Fedora_Desktop-Edition) | Fedora 45   | Édition orientée bureau, la plus complète       |
| **PS5 Fedora Test Build**          | [`PS5-Fedora_Test_Build`](https://github.com/nexgen999/PS5-Fedora_Test_Build)         | Fedora 45   | Build de test, en avance sur l'édition Desktop  |

Le détail des paquets — communs, spécifiques à chaque build, et ajoutés par les
scripts d'installation — est documenté dans le dépôt principal :

- [Build_Difference_fr.md](https://github.com/nexgen999/PS5-Fedora/blob/main/Build_Difference_fr.md) (français)
- [Build_Difference_en.md](https://github.com/nexgen999/PS5-Fedora/blob/main/Build_Difference_en.md) (anglais)

!!! note "Gaming Edition"
    Le README du projet liste aussi une **Gaming Edition**, sans dépôt public à
    ce jour. Cette page sera mise à jour quand elle sera publiée.

## PS5 Fedora Manager

Le [PS5 Fedora Manager](https://github.com/nexgen999/ps5-fedora-manager) est
l'outil de gestion livré avec le projet. Il se compose d'un script
`ps5-manager.sh` et d'un lanceur `ps5-manager.desktop`, ce qui permet de le
démarrer comme une application depuis le bureau GNOME.

## Aller plus loin

- **Addons et scripts** — [PS5-Fedora_Addons-Scripts](https://github.com/nexgen999/PS5-Fedora_Addons-Scripts)
- **Guides** — [PS5-Fedora-Guides](https://github.com/nexgen999/PS5-Fedora-Guides)
- **Tutoriels vidéo** — [guide vidéo](https://nexgen999.github.io/PS5-Fedora-Guides/)
- **Fedora** — [fedoraproject.org](https://fedoraproject.org/) · [fedora-fr.org](https://www.fedora-fr.org/)
- **Paquets et extensions** — [Flathub](https://flathub.org/) · [extensions.gnome.org](https://extensions.gnome.org/)

## Ce wiki

Le wiki est encore en cours de remplissage : la structure et le thème sont en
place, les pages de contenu arrivent au fur et à mesure.

- [Installation](installation.md) — installer l'outillage et lancer le wiki en local.
- [Personnalisation](personnalisation.md) — palette Fedora, typographie et disposition.
- [Écrire une page](redaction.md) — images, vidéos, boutons de téléchargement.

!!! tip "Contribuer"
    Les pages sont des fichiers Markdown dans `docs/`. Pour ajouter une page,
    créez le fichier, déclarez-la dans la section `nav` de `mkdocs.yml` et
    renseignez un `order` dans son entête.
