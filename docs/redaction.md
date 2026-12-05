---
title: Écrire une page
order: 4
---

Cette page montre comment insérer une image, une vidéo et un bouton de
téléchargement. Elle sert aussi de test pour les extensions du wiki.

## Images

Une image classique s'écrit comme partout en Markdown. Toutes les images sont
agrandissables au clic, et le texte alternatif sert de légende.

```markdown
![Capture du wiki](assets/img/exemple-capture.png)
```

![Capture du wiki](assets/img/exemple-capture.png)

!!! tip "Chemins des images"
    Les images vont dans `docs/assets/img/` et se référencent **toujours depuis
    la racine de `docs/`** : `assets/img/mon-image.png`. MkDocs réécrit le
    chemin selon la profondeur de la page, y compris pour les versions
    traduites.

## Vidéos

Une vidéo YouTube ou Vimeo s'intègre avec le marqueur `type:video` :

```markdown
![type:video](https://www.youtube.com/embed/aqz-KE-bpKQ)
```

![type:video](https://www.youtube.com/embed/aqz-KE-bpKQ)

Pour une vidéo hébergée dans une release GitHub (fichier `.mp4`), une balise
HTML suffit :

```html
<video controls src="https://github.com/utilisateur/depot/releases/download/v1.0/demo.mp4"></video>
```

## Bouton de téléchargement

```html
<a class="fedora-button" href="https://github.com/nexgen999/PS5-Fedora_Desktop-Edition/releases/latest">
  Télécharger la dernière version
</a>
```

<a class="fedora-button" href="https://github.com/nexgen999/PS5-Fedora_Desktop-Edition/releases/latest">Télécharger la dernière version</a>

## Liens et encadrés

Un lien classique : [le dépôt du projet](https://github.com/nexgen999/PS5-Fedora).

!!! note "Note"
    Les encadrés `note`, `tip`, `warning` et `danger` fonctionnent.

!!! warning "Attention"
    Toujours vérifier les commandes avant de les publier.

## Tableaux

| Élément  | Commande        |
| -------- | --------------- |
| Mise à jour | `dnf upgrade` |
| Nettoyage | `dnf autoremove` |
