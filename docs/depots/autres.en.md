---
title: "Other repositories"
order: 26
---

Fedora's official repositories and [RPM Fusion](rpm.en.md) cover most needs. Some
software also ships its own repository, run by its vendor (Brave, Google,
Microsoft, Docker) or by the community (Terra, COPR).

Each section gives the command that installs the repository and the command that
removes it. As a rule: remove the software first, then the repository file,
otherwise `dnf` keeps looking for packages in a repository that no longer
exists.

## Preparing DNF

Since Fedora 41 the command that adds a repository is `dnf config-manager
addrepo`, provided by the `dnf5-plugins` package. On a minimal install it may be
missing:

```bash
sudo dnf install dnf5-plugins
```

On Fedora 40 and older the syntax is `dnf config-manager --add-repo`.

## Terra

Terra is a community repository (Fyra Labs) publishing recent versions of
software that Fedora lacks or ships too old: recent applications, patched Mesa,
and so on. It is a rolling repository: packages follow their own pace, not
Fedora's release cycle.

`--nogpgcheck` is expected here: the command first fetches the repository keys,
and every package installed afterwards is verified normally.

```bash
sudo dnf install --nogpgcheck \
  --repofrompath 'terra,https://repos.fyralabs.com/terra$releasever' \
  terra-release terra-gpg-keys
```

To remove Terra:

```bash
sudo dnf remove terra-release terra-gpg-keys
```

## COPR

COPR ("Cool Other Package Repo") hosts the personal repositories of Fedora
developers, the equivalent of Ubuntu PPAs. Its packages are not approved by
Fedora: only enable the projects you need, and check who maintains them.

Replace `user/project` with the name shown on the project page:

```bash
sudo dnf copr enable user/project
```

To disable and remove that repository:

```bash
sudo dnf copr remove user/project
```

## Brave

Brave ships its own RPM repository, so updates arrive through `dnf` like any
other package.

```bash
sudo dnf config-manager addrepo \
  --from-repofile=https://brave-browser-rpm-release.s3.brave.com/brave-browser.repo
```

```bash
sudo dnf install brave-browser
```

To remove Brave and its repository:

```bash
sudo dnf remove brave-browser
```

```bash
sudo rm /etc/yum.repos.d/brave-browser.repo
```

## Google Chrome

Google's RPM installs the browser and adds its repository on its own, which is
what enables automatic updates.

```bash
sudo dnf install \
  https://dl.google.com/linux/direct/google-chrome-stable_current_x86_64.rpm
```

To remove Chrome and its repository:

```bash
sudo dnf remove google-chrome-stable
```

```bash
sudo rm -f /etc/yum.repos.d/google-chrome.repo
```

## Visual Studio Code

Microsoft does not provide a ready-made `.repo` file: you import the signing key,
then create the repository file.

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

To remove VS Code and its repository:

```bash
sudo dnf remove code
```

```bash
sudo rm -f /etc/yum.repos.d/vscode.repo
```

## Docker CE

Docker publishes its own build of Docker Engine, newer than the one in Fedora. It
adds an official repository and a few companion packages.

```bash
sudo dnf config-manager addrepo \
  --from-repofile=https://download.docker.com/linux/fedora/docker-ce.repo
```

```bash
sudo dnf install \
  docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

The service does not start by itself, enable it once:

```bash
sudo systemctl enable --now docker
```

To remove Docker and its repository:

```bash
sudo dnf remove \
  docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

```bash
sudo rm -f /etc/yum.repos.d/docker-ce.repo
```

## Checking what is enabled

```bash
dnf repolist
```

This lists each repository's identifier, name and available package count. To
find the file of a given repository:

```bash
grep -E "^\[.*\]" /etc/yum.repos.d/*.repo
```
