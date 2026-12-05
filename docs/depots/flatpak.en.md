---
title: "Flatpak"
order: 25
---

Flatpak installs applications in a sandbox: each one bundles its own libraries
and does not depend on the system packages. That means the same version of an
application on any Fedora, updates independent from the system, and recent
software that is not in the Fedora repositories (Discord, Spotify, OBS,
Bottles…).

In short: `dnf` installs RPM packages system-wide, Flatpak installs isolated
applications. Both run side by side. Flatpak's main store is called **Flathub**.

## Installing Flatpak

Some images already ship Flatpak. Check it first:

```bash
flatpak --version
```

If it is missing, add it to the system:

```bash
sudo dnf install flatpak
```

## Adding the Flathub store

```bash
sudo flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
```

`--if-not-exists` avoids an error when Flathub is already configured. For a
remote available to the current user only, replace `sudo` with `--user` placed
right after `flatpak`.

## Checking the configured stores

```bash
flatpak remotes
```

The `flathub` line must appear.

## Using Flatpak

Search for an application:

```bash
flatpak search gimp
```

Install an application (the exact identifier is given by the search or by its
Flathub page):

```bash
flatpak install flathub org.gimp.GIMP
```

List what is installed:

```bash
flatpak list
```

Update every Flatpak application:

```bash
flatpak update
```

Uninstall an application:

```bash
flatpak uninstall org.gimp.GIMP
```

Remove runtimes that are no longer used:

```bash
flatpak uninstall --unused
```

These applications also show up in GNOME Software and launch from the
application menu like any other.

## Removing Flathub

Deleting the remote does not remove the applications already installed from
Flathub. To remove everything, uninstall those applications first:

```bash
flatpak uninstall --all
```

Then remove the remote:

```bash
sudo flatpak remote-delete flathub
```

## Removing Flatpak

```bash
sudo dnf remove flatpak
```
