---
title: Personnalisation
order: 6
---

## Palette Fedora

Les couleurs du thème sont définies par les variables CSS de shadcn, redéfinies
dans [`docs/css/fedora.css`](css/fedora.css) à partir des couleurs officielles de
la marque Fedora :

| Couleur            | Code      | Usage                                  |
| ------------------ | --------- | -------------------------------------- |
| Fedora Dark Blue   | `#294172` | Titres de la barre latérale            |
| Fedora Blue        | `#3C6EB4` | Liens, boutons (5.1:1 sur blanc)       |
| New Fedora Blue    | `#51A2DA` | Anneaux de focus, mode sombre          |
| Fedora Blue 5      | `#E8EFF8` | Fonds de survol, séparateurs           |
| Friends Magenta    | `#DB3279` | Accent secondaire                      |

Le texte courant utilise `#1C2740` sur blanc (≈ 14:1) et `#E8EFF8` sur
`#101827` en mode sombre (≈ 13:1), pour rester confortable à la lecture.

Pour changer une couleur, modifier la variable correspondante dans
`docs/css/fedora.css` :

```css
:root {
  --primary: #3c6eb4; /* liens et boutons */
}
```

## Catégories et sous-catégories

La navigation latérale du thème est construite à partir de la section `nav` de
`mkdocs.yml`. Pour regrouper des pages, on imbrique simplement des listes :

```yaml
nav:
  - Accueil: index.md
  - Système:
      - Installation:
          - Guide d'installation: guides/ps5-setup-guide.md
          - Commandes: commandes.md
      - Personnalisation: personnalisation.md
  - Wiki:
      - Installation du wiki: installation.md
      - Écrire une page: redaction.md
```

Un nom suivi de `:` sans fichier crée une catégorie ; un nom suivi d'un fichier
`.md` crée un lien. Le thème affiche alors :

- une catégorie de premier niveau (`Système`) en titre de section, non
  cliquable ;
- une sous-catégorie (`Installation`) en bloc dépliable, ouvert quand une de ses
  pages est active ;
- les pages du niveau atteint en dessous.

!!! note "Profondeur des menus"
    Le thème d'origine n'affiche que deux niveaux de catégories : au-delà, les
    pages du quatrième niveau sont ignorées dans la barre latérale. La wiki
    embarque donc une surcharge de gabarit,
    [`overrides/templates/sidebar_section.html`](https://github.com/nexgen999/PS5-Fedora-Wiki/blob/main/overrides/templates/sidebar_section.html),
    activée par `theme.custom_dir: overrides` dans `mkdocs.yml` : les
    sous-catégories y sont rendues de façon récursive et un chemin comme
    « Installation des applications › Gaming › Steam › Addon Millennium ›
    Présentation » s'affiche en entier.

### Index de section

Le nom d'une catégorie n'est pas cliquable dans le thème. Pour qu'une catégorie
reste atteignable, chaque catégorie qui contient elle-même des sous-catégories
commence par une page `index.md` (titre « Index ») qui liste ses pages et ses
sous-catégories : c'est le cas de « Premier démarrage », « Installation des
applications », « Gaming » ou « Steam ». Une catégorie dont les enfants sont
uniquement des pages n'a pas besoin d'index : la barre latérale les affiche
directement.

### Catégories repliables

Les catégories de premier niveau sont repliables : seule celle de la page en
cours est ouverte au chargement, et son titre reste collé en haut de la barre
latérale pendant le défilement. Cette variante vient de
`overrides/templates/sidebar.html` ; les sous-catégories, elles, s'ouvrent au
clic et s'ouvrent automatiquement quand elles contiennent la page affichée.

Deux points à connaître :

- l'ordre des pages est celui du front matter (`order: 3`), l'ordre des
  catégories est celui de `nav` ;
- chaque nom de catégorie doit être ajouté à `nav_translations` du plugin i18n,
  sinon la version anglaise garde le titre français. Les titres qui contiennent
  `:` doivent être entre guillemets dans `nav` et `nav_translations`.

Pour des catégories directement dans la barre du haut, le thème propose
l'option `topbar_sections: true` : la barre latérale n'affiche plus que les pages
de la catégorie active.

## Disposition

La navigation est une colonne de 256 px à gauche ; le sommaire « Sur cette page »
du thème est masqué pour laisser toute la largeur restante à la documentation
(voir `docs/css/fedora.css`).

Le thème fige la hauteur des entrées de la barre latérale (30 px) : un libellé
qui passe sur deux lignes débordait sur l'entrée suivante. `docs/css/fedora.css`
rend ces hauteurs extensibles, ajoute un peu d'air entre les entrées et resserre
l'indentation des sous-niveaux, pour que les menus profonds restent lisibles.

## Langues

Le site est bilingue, grâce à `mkdocs-static-i18n` :

- le français est la langue par défaut et est servi à la racine `/` ;
- chaque page peut être traduite avec le suffixe `.en.md` et se retrouve alors
  sous `/en/…` ;
- avec `fallback_to_default: true`, une page non traduite affiche simplement la
  version par défaut : inutile de dupliquer tout le wiki ;
- le sélecteur FR / EN de l'en-tête vient de `docs/js/lang-switch.js`, car le
  thème shadcn n'a pas de sélecteur de langue natif.

## Extensions et plugins

- `mkdocs-static-i18n` — versions française et anglaise de chaque page.
- `mkdocs-glightbox` — les images s'ouvrent en grand, avec le texte alternatif
  comme légende.
- `mkdocs-video` — `![type:video](…)` intègre un lecteur YouTube ou Vimeo.
- `mkdocs-minify-plugin` — minifie le HTML, le CSS et le JS produits.

Voir [Écrire une page](redaction.md) pour la syntaxe des images, des vidéos et
des boutons de téléchargement.

## Options du thème

Les options utilisées dans `mkdocs.yml` :

- `show_title` : affiche le nom du site dans la barre supérieure ;
- `show_stargazers` : affiche le nombre d'étoiles du dépôt ;
- `hide_source_files` : ne publie pas les fichiers Markdown sources ;
- `pygments_style` : coloration syntaxique claire et sombre ;
- `katex_options` : requis dès que `pymdownx.arithmatex` est activé.

!!! note "katex_options"
    Laisser `katex_options` vide (`{}`) suffit. Avec `null`, la version 0.13.0 du
    thème lève une erreur `AttributeError` dès que `pymdownx.arithmatex` est
    activé.
