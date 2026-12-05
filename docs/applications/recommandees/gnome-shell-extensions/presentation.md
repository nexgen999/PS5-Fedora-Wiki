---
title: "Présentation"
order: 1
---

!!! info "Site officiel"
    [extensions.gnome.org](https://extensions.gnome.org/)

Les **extensions GNOME Shell** ajoutent des fonctions au bureau : dock, indicateurs
système, animations, réglages fins. Elles s'installent depuis
[extensions.gnome.org](https://extensions.gnome.org/) ou, plus simplement, avec
**Extension Manager**, une application qui liste, installe, met à jour et désactive
les extensions sans passer par le navigateur.

Cette page installe Extension Manager ; la [liste des modules recommandés](liste-modules.md)
donne ensuite quelques extensions utiles sur une PS5.

![Extension Manager](../../../assets/img/apps/extension-manager.png)

*Capture : Flathub*

## Installer Extension Manager

```bash
flatpak install flathub com.mattjakeman.ExtensionManager
```

## Autoriser une extension non compatible

GNOME désactive les extensions dont la version ne correspond pas à celle du bureau.
Quand une extension n'est plus maintenue (son script ne suit plus les mises à jour),
on peut désactiver cette vérification :

```bash
gsettings set org.gnome.shell disable-extension-version-validation true
```

Reconnectez-vous pour que GNOME relise le réglage, puis activez l'extension depuis
Extension Manager. Une extension incompatible peut provoquer des bugs du bureau :
si cela arrive, désactivez-la depuis Extension Manager.

Pour rétablir la vérification :

```bash
gsettings set org.gnome.shell disable-extension-version-validation false
```

## Désinstaller Extension Manager

```bash
flatpak uninstall com.mattjakeman.ExtensionManager
```

Les extensions déjà installées continuent de fonctionner : Extension Manager n'est
qu'un gestionnaire.
