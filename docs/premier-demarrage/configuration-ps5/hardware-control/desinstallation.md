---
title: "Désinstallation"
order: 19
---

Les commandes ci-dessous retirent l'application. Vos jeux et vos fichiers personnels ne sont pas touchés, sauf mention contraire.

## Avec le script officiel

Le script de désinstallation retire l'application, son raccourci et, si vous l'aviez activé, son démarrage automatique à l'ouverture de session.

```bash
curl -fsSL https://raw.githubusercontent.com/NotHavocc/ps5-hwcon-gui/main/install.sh | bash -s -- --uninstall
```

## Retirer la règle sans mot de passe (si vous l'avez ajoutée)

Supprime la règle sudo créée par l'installation `--passwordless`.

```bash
curl -fsSL https://raw.githubusercontent.com/NotHavocc/ps5-hwcon-gui/main/install.sh | bash -s -- --no-passwordless
```

## Supprimer aussi les données

Ces dossiers contiennent vos réglages et vos courbes de ventilation.

```bash
sudo rm -rf /var/lib/ps5-hwcon ~/.config/ps5-hwcon
```
