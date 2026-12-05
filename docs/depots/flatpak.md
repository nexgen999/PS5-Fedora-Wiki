---
title: "Flatpak"
order: 25
---

Flatpak installe des applications dans un « bac à sable » (sandbox) : chacune
embarque ses propres bibliothèques et ne dépend pas des paquets du système. Cela
permet d'avoir la même version d'une application sur n'importe quelle Fedora, de
la mettre à jour indépendamment du système, et d'installer des logiciels récents
qui ne sont pas dans les dépôts Fedora (Discord, Spotify, OBS, Bottles…).

À retenir : `dnf` installe des paquets RPM dans le système, Flatpak installe des
applications isolées. Les deux cohabitent sans problème. Le magasin principal de
Flatpak s'appelle **Flathub**.

## Installer Flatpak

Sur certaines images, Flatpak est déjà présent. Vérifie-le :

```bash
flatpak --version
```

S'il n'est pas installé, ajoute-le au système :

```bash
sudo dnf install flatpak
```

## Ajouter le magasin Flathub

```bash
sudo flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
```

`--if-not-exists` évite une erreur si Flathub est déjà configuré. Pour un dépôt
valable seulement pour l'utilisateur courant, remplace `sudo` par `--user` placé
juste après `flatpak`.

## Vérifier les magasins configurés

```bash
flatpak remotes
```

La ligne `flathub` doit apparaître.

## Utiliser Flatpak

Chercher une application :

```bash
flatpak search gimp
```

Installer une application (l'identifiant exact est donné par la recherche ou par
la page Flathub) :

```bash
flatpak install flathub org.gimp.GIMP
```

Lister ce qui est installé :

```bash
flatpak list
```

Mettre à jour toutes les applications Flatpak :

```bash
flatpak update
```

Désinstaller une application :

```bash
flatpak uninstall org.gimp.GIMP
```

Supprimer les bibliothèques devenues inutiles :

```bash
flatpak uninstall --unused
```

Ces mêmes applications sont visibles dans GNOME Software, et se lancent depuis le
menu des applications comme les autres.

## Désinstaller Flathub

Supprimer le dépôt n'efface pas les applications déjà installées depuis Flathub.
Pour tout retirer, commence par désinstaller ces applications :

```bash
flatpak uninstall --all
```

Puis supprime le dépôt :

```bash
sudo flatpak remote-delete flathub
```

## Désinstaller Flatpak

```bash
sudo dnf remove flatpak
```
