---
title: Personnalisation
order: 3
---

# Personnalisation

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

## Disposition

Le thème place nativement le sommaire « On This Page » à droite. Il est ramené
à gauche, juste après la navigation, par une règle sur la rangée
`[data-slot="docs"]` (voir la fin de `docs/css/fedora.css`).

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
