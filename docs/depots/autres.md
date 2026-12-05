---
title: "Autres dépôts"
order: 26
---

Les dépôts officiels de Fedora et [RPM Fusion](rpm.md) couvrent la majorité des
besoins. Certains logiciels ont en plus leur propre dépôt, tenu par leur éditeur
(Brave, Google, Microsoft, Docker) ou par la communauté (Terra, COPR).

Chaque section donne la commande d'installation et la commande de suppression du
dépôt. Règle générale : on supprime d'abord les logiciels, puis le fichier de
dépôt, sinon `dnf` continuera à chercher des paquets dans un dépôt qui n'existe
plus.

## Préparer DNF

Depuis Fedora 41, la commande qui ajoute un dépôt s'appelle `dnf config-manager
addrepo` et vient du paquet `dnf5-plugins`. Sur une installation minimale, il
peut manquer :

```bash
sudo dnf install dnf5-plugins
```

Sur Fedora 40 et antérieures, la syntaxe est `dnf config-manager --add-repo`.

## Terra

Terra est un dépôt communautaire (Fyra Labs) qui publie des versions récentes de
logiciels absents ou trop anciens dans Fedora : applications récentes, Mesa
patché, etc. C'est un dépôt « roulant » : les paquets y suivent leur propre
rythme, pas celui de Fedora.

Le `--nogpgcheck` est normal ici : la commande récupère d'abord les clés du dépôt,
et tous les paquets suivants sont vérifiés normalement.

```bash
sudo dnf install --nogpgcheck \
  --repofrompath 'terra,https://repos.fyralabs.com/terra$releasever' \
  terra-release terra-gpg-keys
```

Pour retirer Terra :

```bash
sudo dnf remove terra-release terra-gpg-keys
```

## COPR

COPR (« Cool Other Package Repo ») héberge les dépôts personnels des
développeurs Fedora, l'équivalent des PPA d'Ubuntu. Les paquets n'y sont pas
validés par Fedora : n'active que les projets dont tu as besoin, et vérifie qui
les maintient.

Remplace `utilisateur/projet` par le nom indiqué sur la page du projet :

```bash
sudo dnf copr enable utilisateur/projet
```

Pour désactiver puis supprimer ce dépôt :

```bash
sudo dnf copr remove utilisateur/projet
```

## Brave

Brave fournit son propre dépôt RPM, ce qui permet de recevoir les mises à jour
avec `dnf` comme pour les autres logiciels.

```bash
sudo dnf config-manager addrepo \
  --from-repofile=https://brave-browser-rpm-release.s3.brave.com/brave-browser.repo
```

```bash
sudo dnf install brave-browser
```

Pour désinstaller Brave et son dépôt :

```bash
sudo dnf remove brave-browser
```

```bash
sudo rm /etc/yum.repos.d/brave-browser.repo
```

## Google Chrome

Le paquet RPM de Google installe le navigateur et ajoute son dépôt tout seul, ce
qui permet les mises à jour automatiques.

```bash
sudo dnf install \
  https://dl.google.com/linux/direct/google-chrome-stable_current_x86_64.rpm
```

Pour désinstaller Chrome et son dépôt :

```bash
sudo dnf remove google-chrome-stable
```

```bash
sudo rm -f /etc/yum.repos.d/google-chrome.repo
```

## Visual Studio Code

Microsoft ne fournit pas de fichier `.repo` prêt à l'emploi : on importe la clé
de signature, puis on crée le fichier de dépôt.

```bash
sudo rpm --import https://packages.microsoft.com/keys/microsoft.asc
```

```bash
sudo tee /etc/yum.repos.d/vscode.repo >/dev/null <<'EOF'
[vscode]
name=Visual Studio Code
baseurl=https://packages.microsoft.com/yumrepos/vscode
enabled=1
autorefresh=1
type=rpm-md
gpgcheck=1
gpgkey=https://packages.microsoft.com/keys/microsoft.asc
EOF
```

```bash
sudo dnf install code
```

Pour désinstaller VS Code et son dépôt :

```bash
sudo dnf remove code
```

```bash
sudo rm -f /etc/yum.repos.d/vscode.repo
```

## Docker CE

Docker publie sa propre version de Docker Engine, plus récente que celle de
Fedora. Elle ajoute un dépôt officiel et quelques paquets complémentaires.

```bash
sudo dnf config-manager addrepo \
  --from-repofile=https://download.docker.com/linux/fedora/docker-ce.repo
```

```bash
sudo dnf install \
  docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Le service ne démarre pas tout seul, il faut l'activer une fois :

```bash
sudo systemctl enable --now docker
```

Pour désinstaller Docker et son dépôt :

```bash
sudo dnf remove \
  docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

```bash
sudo rm -f /etc/yum.repos.d/docker-ce.repo
```

## Vérifier ce qui est activé

```bash
dnf repolist
```

La liste affiche l'identifiant de chaque dépôt, son nom et le nombre de paquets
disponibles. Pour retrouver le fichier d'un dépôt précis :

```bash
grep -E "^\[.*\]" /etc/yum.repos.d/*.repo
```
