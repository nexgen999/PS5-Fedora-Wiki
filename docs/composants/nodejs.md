---
title: "Node.js"
order: 74
---

Node.js fait tourner du JavaScript hors du navigateur, et `npm` installe les bibliothèques qui vont avec. Beaucoup d'outils modernes (Decky Loader, serveurs de développement, CLI) en dépendent.

## Installer Node.js et npm

```bash
sudo dnf install nodejs npm
```

`npm` est fourni séparément : installez les deux.

## Vérifier les versions

```bash
node --version
npm --version
npx --version

which node
npm config get prefix
```

## Démarrer un projet

```bash
mkdir ~/projets/mon-app && cd ~/projets/mon-app
npm init -y                # crée package.json
npm install express        # dépendance du projet
npm install --save-dev nodemon  # dépendance de développement
npm run dev                # lance un script défini dans package.json
```

## Commandes npm à connaître

```bash
npm list                   # dépendances du projet
npm list -g --depth=0      # paquets globaux installés
npm install <paquet>       # ajouter une dépendance
npm install -g <paquet>    # installer un outil global
npm update                 # mettre à jour les dépendances
npm outdated               # versions disponibles plus récentes
npm uninstall <paquet>     # retirer une dépendance
npm run <script>           # exécuter un script de package.json
npx <outil>                # lancer un outil sans l'installer globalement
npm cache clean --force    # vider le cache si une installation échoue
```

## Mettre à jour

```bash
# Node.js et npm fournis par Fedora
sudo dnf upgrade --refresh nodejs npm

# Bibliothèques d'un projet
cd ~/projets/mon-app
npm update
```

## Désinstaller

```bash
sudo dnf remove nodejs npm

# Nettoyer les restes (cache et paquets globaux)
rm -rf ~/.npm ~/.node_modules/lib/node_modules
```

Vérifier ensuite : `node --version` ne doit plus rien renvoyer.

## En cas de problème

| Message | Cause | Solution |
| --- | --- | --- |
| `EACCES: permission denied` | installation globale sans droits | éviter `sudo npm` : `npm install -g` avec un préfixe utilisateur, ou `npx` |
| `command not found: node` | paquet absent | `sudo dnf install nodejs npm` |
| Une version trop ancienne pour un outil | Fedora fournit une version stable | mettre à jour avec `sudo dnf upgrade nodejs`, ou utiliser le gestionnaire de versions demandé par l'outil |
