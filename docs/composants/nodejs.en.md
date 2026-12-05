---
title: "Node.js"
order: 74
---

Node.js runs JavaScript outside the browser, and `npm` installs the libraries that go with it. Many modern tools (Decky Loader, dev servers, CLIs) rely on it.

## Installing Node.js and npm

```bash
sudo dnf install nodejs npm
```

`npm` is packaged separately: install both.

## Checking versions

```bash
node --version
npm --version
npx --version

which node
npm config get prefix
```

## Starting a project

```bash
mkdir ~/projects/my-app && cd ~/projects/my-app
npm init -y                # creates package.json
npm install express        # project dependency
npm install --save-dev nodemon  # development dependency
npm run dev                # runs a script defined in package.json
```

## npm commands to know

```bash
npm list                   # project dependencies
npm list -g --depth=0      # installed global packages
npm install <package>      # add a dependency
npm install -g <package>   # install a global tool
npm update                 # update dependencies
npm outdated               # newer versions available
npm uninstall <package>    # remove a dependency
npm run <script>           # run a script from package.json
npx <tool>                 # run a tool without installing it globally
npm cache clean --force    # clear the cache when an install fails
```

## Updating

```bash
# Node.js and npm from Fedora
sudo dnf upgrade --refresh nodejs npm

# A project's libraries
cd ~/projects/my-app
npm update
```

## Uninstalling

```bash
sudo dnf remove nodejs npm

# Clean the leftovers (cache and global packages)
rm -rf ~/.npm ~/.node_modules/lib/node_modules
```

Then check: `node --version` should return nothing.

## When something goes wrong

| Message | Cause | Fix |
| --- | --- | --- |
| `EACCES: permission denied` | global install without rights | avoid `sudo npm`: set a user prefix for `npm install -g`, or use `npx` |
| `command not found: node` | package missing | `sudo dnf install nodejs npm` |
| A version too old for a tool | Fedora ships a stable release | update with `sudo dnf upgrade nodejs`, or use the version manager the tool asks for |
