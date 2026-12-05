---
title: "Gestion de l'énergie"
order: 23
---

Sur une PS5 sous Fedora, deux réglages indépendants décident si la machine s'endort :

- le **système** (systemd) : mise en veille, veille prolongée, arrêt automatique ;
- l'**écran** et la **session GNOME** : écran noir après un délai, verrouillage de session.

Cette page reprend le guide [Fedora Power Management](https://github.com/nexgen999/PS5-Fedora-Guides/blob/main/Fedora_Power_Management.md) et ajoute les commandes pour **vérifier**, **tester** et **revenir en arrière**.

!!! note "À quoi ça sert sur PS5"
    Une PS5 qui s'endort pendant une compilation, un téléchargement ou une partie est
    pénible à réveiller (pas de clavier/souris, manette parfois inactive). Beaucoup
    d'utilisateurs préfèrent donc **tout couper**. D'autres préfèrent garder la veille
    pour économiser l'électricité : les deux sont possibles, choisissez votre camp.

## Les deux niveaux de veille

| Niveau | Qui décide | Réglage |
| --- | --- | --- |
| Système (veille, hibernation) | `systemd` | `systemctl mask` / `unmask` |
| Écran (écran noir + verrouillage) | GNOME | `gsettings` |

Côté système, quatre cibles sont concernées : `sleep.target`, `suspend.target`,
`hibernate.target` et `hybrid-sleep.target`.

Couper **l'écran** n'endort pas la machine : un téléchargement continue. Couper la
**veille système** empêche l'endormissement, mais l'écran peut quand même s'éteindre.

## 1. Vérifier l'état actuel

Avant de changer quoi que ce soit, regardez la configuration en place.

### Écran et session

```bash
# Délai avant écran noir, en secondes (0 = jamais)
gsettings get org.gnome.desktop.session idle-delay

# Atténuation de l'écran quand la session est inactive (true/false)
gsettings get org.gnome.desktop.session idle-dim

# Que fait GNOME sur secteur quand la session est inactive
# ('suspend', 'hibernate', 'shutdown', 'nothing', 'interactive', 'logout')
gsettings get org.gnome.settings-daemon.plugins.power sleep-inactive-ac-type

# Même réglage sur batterie (sans objet sur PS5, mais la clé existe)
gsettings get org.gnome.settings-daemon.plugins.power sleep-inactive-battery-type

# Verrouillage de session à la reprise (true/false)
gsettings get org.gnome.desktop.screensaver lock-enabled

# Action du bouton marche/arrêt ('nothing', 'suspend', 'hibernate', 'interactive')
gsettings get org.gnome.settings-daemon.plugins.power power-button-action
```

Un délai de `0` signifie « jamais » :

```text
(uint32 300,)   →  écran noir après 5 minutes
(uint32 0,)     →  écran toujours allumé
```

### Veille système

```bash
# État de chaque cible de veille : 'static' (normal) ou 'masked' (veille bloquée)
systemctl is-enabled sleep.target suspend.target hibernate.target hybrid-sleep.target

# Détail des cibles (quitter avec 'q')
systemctl status sleep.target suspend.target hibernate.target hybrid-sleep.target

# Le service qui reçoit les demandes de veille (quitter avec 'q')
systemctl status systemd-logind

# Voir toutes les cibles de veille connues du système
systemctl list-units --type=target --all | grep sleep
```

Une cible `masked` est **désactivée pour de bon** : même une commande manuelle
`systemctl suspend` ne fera plus rien.

### Profil d'énergie (optionnel)

```bash
# Profil actif : performance, balanced ou power-saver
powerprofilesctl get

# Liste des profils et de leurs pilotes
powerprofilesctl list

# État du service qui gère ces profils (quitter avec 'q')
systemctl status power-profiles-daemon
```

## 2. Couper la veille système (systemd)

Ces quatre cibles couvrent tous les cas : veille simple (`suspend`), veille
prolongée (`hibernate`), veille hybride (`hybrid-sleep`) et l'alias `sleep`.

```bash
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

Vérification :

```bash
systemctl is-enabled sleep.target suspend.target hibernate.target hybrid-sleep.target
```

Les quatre lignes doivent afficher `masked`.

### Réactiver la veille système

```bash
sudo systemctl unmask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

```bash
# Contrôle : 'static' (ou 'disabled') au lieu de 'masked'
systemctl is-enabled sleep.target suspend.target hibernate.target hybrid-sleep.target
```

!!! tip "`mask` ou `disable` ?"
    `disable` empêche seulement le démarrage automatique : une commande manuelle
    (`systemctl suspend`) fonctionne encore. `mask` rend la cible introuvable, donc
    **aucune** demande de veille n'aboutit, même depuis GNOME. Pour bloquer la veille,
    c'est bien `mask` qu'il faut utiliser.

!!! warning "Veille prolongée (hibernate)"
    La veille prolongée écrit la mémoire sur le disque : elle exige une partition
    d'échange (`swap`) au moins aussi grande que la RAM. Sans `swap` suffisant,
    `systemctl hibernate` échoue. Si vous n'utilisez pas l'hibernation, laissez
    `hibernate.target` masqué.

## 3. Couper la veille de l'écran (GNOME)

```bash
# 0 = l'écran ne s'éteint jamais
gsettings set org.gnome.desktop.session idle-delay 0

# Pas d'atténuation automatique
gsettings set org.gnome.desktop.session idle-dim false
```

Pour éviter aussi l'écran de verrouillage à la reprise :

```bash
gsettings set org.gnome.desktop.screensaver lock-enabled false
```

### Remettre un délai normal (ex. 5 minutes)

```bash
gsettings set org.gnome.desktop.session idle-delay 300
gsettings set org.gnome.desktop.session idle-dim true
gsettings set org.gnome.desktop.screensaver lock-enabled true
```

`300` est un nombre de secondes : 60 = 1 minute, 600 = 10 minutes, 1800 = 30 minutes.

!!! note "Ces réglages sont par utilisateur"
    `gsettings` écrit dans la configuration de la session GNOME de l'utilisateur
    courant (`dconf`). Si vous créez un autre compte, il faudra refaire la commande
    depuis ce compte.

## 4. Tout couper d'un seul coup (système + écran)

La commande combinée du guide, en une seule ligne :

```bash
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target && gsettings set org.gnome.desktop.session idle-delay 0 && gsettings set org.gnome.settings-daemon.plugins.power sleep-inactive-ac-type 'nothing'
```

### Tout réactiver (veille système + écran après 5 minutes)

```bash
sudo systemctl unmask sleep.target suspend.target hibernate.target hybrid-sleep.target && gsettings set org.gnome.desktop.session idle-delay 300 && gsettings set org.gnome.settings-daemon.plugins.power sleep-inactive-ac-type 'suspend'
```

## 5. Tester sans redémarrer

Les réglages `gsettings` s'appliquent immédiatement. Les `mask`/`unmask` aussi :
inutile de redémarrer.

```bash
# Doit ne rien faire si la veille est masquée, endormir la machine sinon
systemctl suspend
```

Pour sortir d'une veille réussie : appuyez sur une touche du clavier ou le bouton
marche/arrêt de la PS5.

```bash
# Veille prolongée (nécessite du swap, voir l'avertissement plus haut)
systemctl hibernate
```

## 6. Le faire depuis l'interface GNOME

Sans terminal : **Paramètres** > **Énergie**.

- **Extinction de l'écran** : réglez sur *Jamais* pour garder l'écran allumé ;
- **Veille automatique** : *Désactivée* pour ne jamais endormir la machine ;
- **Bouton d'alimentation** : choisissez *Rien faire* si vous ne voulez pas qu'une
  pression endorme la console par erreur.

Ces cases pilotent exactement les clés `gsettings` vues plus haut : ce que vous
faites à la souris se retrouve dans `gsettings get`.

## 7. Profil de performance

Fedora expose trois profils via `power-profiles-daemon`. Sur PS5, le profil
`performance` garde le processeur à pleine fréquence, au prix de la consommation et
de la chaleur (voir [PS5 Fan Boost](fan-boost/presentation.md) pour la ventilation).

```bash
# Passer en performance
powerprofilesctl set performance

# Revenir en équilibré
powerprofilesctl set balanced

# Économie d'énergie
powerprofilesctl set power-saver

# Vérifier le profil actif
powerprofilesctl get
```

## 8. Diagnostic : que s'est-il passé ?

```bash
# Dernières demandes de veille enregistrées par systemd-logind
journalctl -b -u systemd-logind --no-pager | tail -20

# Toutes les lignes du démarrage courant qui parlent de veille
journalctl -b | grep -i -E "suspend|hibernate|sleep"

# Réveils programmés (timers qui peuvent sortir la machine de veille)
systemctl list-timers
```

## 9. Revenir aux réglages d'origine

```bash
# Remettre les valeurs par défaut de GNOME (délai, atténuation, verrouillage)
gsettings reset org.gnome.desktop.session idle-delay
gsettings reset org.gnome.desktop.session idle-dim
gsettings reset org.gnome.desktop.screensaver lock-enabled
gsettings reset org.gnome.settings-daemon.plugins.power sleep-inactive-ac-type

# Réautoriser la veille système
sudo systemctl unmask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

## Récapitulatif

| Ce que vous voulez | Commande |
| --- | --- |
| Ne plus jamais endormir la machine | `sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target` |
| Réautoriser la veille système | `sudo systemctl unmask sleep.target suspend.target hibernate.target hybrid-sleep.target` |
| Écran toujours allumé | `gsettings set org.gnome.desktop.session idle-delay 0` |
| Écran noir après 5 min | `gsettings set org.gnome.desktop.session idle-delay 300` |
| Tout couper (système + écran) | voir la section 4 |
| Voir l'état actuel | `gsettings get org.gnome.desktop.session idle-delay` et `systemctl is-enabled sleep.target` |

Voir aussi le [guide complet de configuration](../../guides/ps5-setup-guide.md) et la
page [PS5 Fan Boost](fan-boost/presentation.md) pour la ventilation.
