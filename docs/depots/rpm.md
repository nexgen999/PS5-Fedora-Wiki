---
title: "Dépôts RPM et universe"
order: 24
---

Fedora n'installe par défaut que des logiciels entièrement libres, validés par le
projet : ce sont les dépôts officiels `fedora` et `updates`. Tout le reste —
certains codecs vidéo, les pilotes NVIDIA, Steam, Discord, VirtualBox — n'y est
pas, pour des raisons de licence ou de brevets.

Sous Ubuntu, ces logiciels viennent des dépôts « universe » et « multiverse ».
Fedora ne possède pas de dépôt portant ce nom : **l'équivalent s'appelle RPM
Fusion**. Quand un tutoriel dit « active universe », il faut donc comprendre
« active RPM Fusion ».

## Les deux parties de RPM Fusion

| Dépôt                | Ce qu'il contient                                             | Exemples                                  |
| -------------------- | ------------------------------------------------------------- | ----------------------------------------- |
| **RPM Fusion free**  | logiciels libres que Fedora ne peut pas distribuer            | FFmpeg complet, codecs GStreamer, VLC     |
| **RPM Fusion nonfree** | logiciels non libres, mais redistribuables                  | pilotes NVIDIA, Steam, Discord            |

RPM Fusion nonfree dépend de free : installe les deux, ou seulement free.

## Installer RPM Fusion

Une seule commande installe les deux dépôts. Le `$(rpm -E %fedora)` est remplacé
automatiquement par le numéro de version de ta Fedora : la commande reste valable
après une montée de version.

```bash
sudo dnf install \
  https://mirrors.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm \
  https://mirrors.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm -E %fedora).noarch.rpm
```

Si tu ne veux que les logiciels libres, installe seulement la partie free :

```bash
sudo dnf install \
  https://mirrors.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm
```

Au premier téléchargement, DNF demande de confirmer la clé de signature des
dépôts : réponds `o` puis Entrée.

## Vérifier que les dépôts sont actifs

```bash
dnf repolist | grep rpmfusion
```

Tu dois voir apparaître `rpmfusion-free`, `rpmfusion-free-updates`,
`rpmfusion-nonfree` et `rpmfusion-nonfree-updates`.

## Codecs vidéo (recommandé)

Fedora ne peut pas livrer les codecs H.264 / H.265 ni certains formats audio :
sans eux, beaucoup de vidéos restent muettes ou ne se lisent pas. Une fois RPM
Fusion activé, on remplace FFmpeg par la version complète :

```bash
sudo dnf swap ffmpeg-free ffmpeg --allowerasing
```

Puis on met à jour les paquets de base pour que les nouveaux codecs soient pris
en compte :

```bash
sudo dnf update @core
```

## Désinstaller RPM Fusion

```bash
sudo dnf remove rpmfusion-free-release rpmfusion-nonfree-release
```

!!! warning "Les logiciels déjà installés restent"
    Cette commande retire uniquement les dépôts. Les paquets venus de RPM
    Fusion (FFmpeg, pilotes, Steam…) restent installés, mais ils ne recevront
    plus de mises à jour : désinstalle-les aussi, ou garde les dépôts actifs.
