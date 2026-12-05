---
title: "Autres composants"
order: 75
---

Les outils qui servent tous les jours sur PS5 Fedora : compilation, archives, réseau, capteurs. Et les commandes pour vérifier l'état du système et des services.

## Outils de base

```bash
sudo dnf install git make gcc gcc-c++ curl wget unzip jq htop lm_sensors pciutils usbutils
```

| Outil | À quoi il sert |
| --- | --- |
| `git` | récupérer du code et suivre ses modifications |
| `make`, `gcc`, `gcc-c++` | compiler les projets fournis en sources |
| `curl`, `wget` | télécharger un fichier ou tester une adresse |
| `unzip` | décompresser une archive `.zip` |
| `jq` | lire du JSON dans le terminal |
| `htop` | voir les processus et la mémoire en direct |
| `lm_sensors` | lire les températures et les tensions |
| `pciutils`, `usbutils` | lister le matériel PCI et USB |

Vérifier les versions :

```bash
git --version
make --version
gcc --version
curl --version | head -1
```

## Vérifier un service : actif ou pas

```bash
# État détaillé (q pour quitter)
systemctl status ollama

# Version courte : active, inactive, failed
systemctl is-active ollama
systemctl is-enabled ollama

# Tous les services en erreur
systemctl --failed

# Services actuellement en cours d'exécution
systemctl list-units --type=service --state=running
```

## Éteindre, rallumer, relancer

```bash
sudo systemctl stop ollama       # arrêter maintenant
sudo systemctl start ollama      # démarrer maintenant
sudo systemctl restart ollama    # redémarrer
sudo systemctl enable ollama     # démarrer à chaque boot
sudo systemctl disable ollama    # ne plus démarrer au boot
```

`stop` et `disable` sont indépendants : un service peut être désactivé au boot tout en tournant jusqu'au prochain redémarrage.

## Lire les journaux

```bash
journalctl -u ollama -e          # dernières lignes d'un service
journalctl -u ollama -f          # suivre en direct (Ctrl + C)
journalctl -b -p err             # erreurs depuis le dernier démarrage
journalctl --since "10 min ago"
```

## Surveiller la machine

```bash
df -h            # espace disque par partition
free -h          # mémoire utilisée et disponible
uptime           # charge moyenne et temps depuis le boot
sensors          # températures (après lm_sensors)
htop             # processus en direct
ip a             # adresses réseau
ping -c 3 1.1.1.1  # tester la connexion
ss -lptn         # ports en écoute
```

## Entretenir Fedora

```bash
sudo dnf check-update            # mises à jour disponibles
sudo dnf upgrade --refresh       # mettre à jour le système
sudo dnf autoremove              # retirer les dépendances inutiles
sudo dnf clean all               # vider le cache des paquets
dnf history                      # historique des installations
sudo dnf history undo <id>       # annuler une transaction
sudo dnf repoquery --installed   # lister les paquets installés (paquet dnf-plugins-core)
rpm -qa | wc -l                  # nombre de paquets installés
```

## Vérifier les versions d'un coup

```bash
for c in git make gcc curl wget jq htop sensors python3 node npm ollama codium; do
  printf '%-10s ' "$c"
  command -v "$c" >/dev/null && "$c" --version 2>/dev/null | head -1 || echo "absent"
done
```
