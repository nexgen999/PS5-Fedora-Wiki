---
title: "Installation"
order: 2
---

Chaque commande est à coller telle quelle dans un terminal, avec un bouton pour la copier.

## Télécharger l'installateur

Rendez-vous sur [decky.xyz](https://decky.xyz) et téléchargez `decky_installer.desktop`. Le fichier arrive dans votre dossier `Téléchargements`.

## Lancer l'installateur

Un fichier `.desktop` se lance d'un double-clic, ou depuis le terminal avec `gio` :

```bash
gio launch ~/Téléchargements/decky_installer.desktop
```

Si le fichier a été téléchargé ailleurs, remplacez le chemin par le vôtre.

## Autoriser Decky dans l'interface Steam

```bash
# 1. Créer le fichier requis pour que Steam autorise l'affichage de Decky
touch ~/.steam/steam/.cef-enable-remote-debugging

# 2. Redémarrer le service du chargeur de plugins
sudo systemctl restart plugin_loader.service

# 3. Vérifier si le service tourne ou affiche une erreur (quitter avec 'q')
systemctl status plugin_loader.service
```

Le service `plugin_loader.service` est celui que l'installateur a posé : c'est lui qui charge les plugins au démarrage de Steam.

## Si Decky n'apparaît pas

Selon que Steam est installé en RPM ou en Flatpak, le dossier de configuration n'est pas au même endroit : le fichier `.cef-enable-remote-debugging` doit être créé dans chacun d'eux. Cette commande le fait partout, puis redémarre le service :

```bash
mkdir -p ~/.steam/steam ~/.local/share/Steam ~/.var/app/com.valvesoftware.Steam/.steam/steam ~/.var/app/com.valvesoftware.Steam/.local/share/Steam && touch ~/.steam/steam/.cef-enable-remote-debugging ~/.local/share/Steam/.cef-enable-remote-debugging ~/.var/app/com.valvesoftware.Steam/.steam/steam/.cef-enable-remote-debugging ~/.var/app/com.valvesoftware.Steam/.local/share/Steam/.cef-enable-remote-debugging && sudo systemctl restart plugin_loader.service
```

Redémarrez ensuite Steam, puis rouvrez le mode jeu : le menu Decky apparaît dans la barre latérale.

## Avec le script officiel (sh)

Le script demande le mot de passe administrateur. Il fonctionne aussi sur un PC de bureau, mais l'interface visée reste celle de la Steam Deck.

```bash
curl -L https://github.com/SteamDeckHomebrew/decky-installer/releases/latest/download/install_release.sh | sh
```
