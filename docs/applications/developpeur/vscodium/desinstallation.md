---
title: "Désinstallation"
order: 32
---

Ces commandes retirent VSCodium. Vos projets et vos fichiers restent en place ; les réglages de l'éditeur et les extensions sont supprimés avec le paquet.

## Avec le paquet RPM

```bash
# Retirer l'éditeur
sudo dnf remove codium

# Retirer le dépôt (facultatif, pour ne plus le voir dans les mises à jour)
sudo rm /etc/yum.repos.d/vscodium.repo
```

## Avec Flatpak

```bash
flatpak uninstall com.vscodium.codium
```

## Supprimer les réglages et extensions (facultatif)

```bash
rm -rf ~/.config/VSCodium ~/.vscode-oss
```

Ces deux dossiers contiennent la configuration, les extensions et l'historique de l'éditeur. Les supprimer remet l'éditeur à neuf en cas de réinstallation.

## Vérifier

```bash
which codium
dnf list installed codium
flatpak list | grep -i codium
```

Si `which codium` ne renvoie rien et que `dnf list installed` est vide, l'éditeur est bien désinstallé.
