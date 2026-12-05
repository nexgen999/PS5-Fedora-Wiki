---
title: "Désinstallation"
order: 69
---

Les commandes ci-dessous retirent l'application. Vos jeux et vos fichiers personnels ne sont pas touchés, sauf mention contraire.

## Avec le dépôt COPR (Fedora 44 et plus)

Retire les deux paquets et le raccourci **Universe Big Screen** du menu.

```bash
sudo dnf remove universe universe-desktop
```

## Avec le script (autres distributions)

Le script de désinstallation retire les fichiers installés dans votre dossier personnel.

```bash
curl -fsSL https://github.com/ilyasturki/universe/releases/latest/download/install.sh | sh -s -- --uninstall
```

## Supprimer aussi les données

Vos réglages, sauvegardes et enregistrements vivent dans ces dossiers : les supprimer les efface définitivement.

```bash
rm -rf ~/.config/universe ~/.local/share/universe ~/.local/state/universe ~/.cache/universe
```
