---
title: "Python"
order: 73
---

Python already ships with Fedora, but rarely complete: `pip` and the build tools are often missing. This page installs the whole set, then lists the commands to know for environments, packages and updates.

## Installing Python, pip and pipx

```bash
sudo dnf install python3 python3-pip python3-devel python3-virtualenv pipx
```

- `python3`: the interpreter;
- `python3-pip`: the Python package manager;
- `python3-devel`: headers, needed to compile some libraries;
- `python3-virtualenv`: creating isolated environments;
- `pipx`: installs command-line Python applications, each in its own environment.

## Checking versions

```bash
python3 --version
pip --version
pipx --version

# Where the interpreter in use lives
which python3
python3 -c "import sys; print(sys.executable)"
```

## Virtual environments: the right habit

On Fedora, `pip install` into the system Python is blocked (`externally-managed-environment`) so distribution packages do not break. Work inside a dedicated environment:

```bash
# Create the environment (a folder)
python3 -m venv ~/projects/my-env

# Activate it: the prompt shows (my-env)
source ~/projects/my-env/bin/activate

# Install what the project needs
pip install --upgrade pip
pip install requests

# Leave the environment
deactivate
```

Deleting an environment means deleting its folder:

```bash
rm -rf ~/projects/my-env
```

## pip commands to know

```bash
pip list                      # installed packages
pip show requests             # package details
pip install requests          # install
pip install requests==2.31.0  # install an exact version
pip install --upgrade requests  # upgrade
pip uninstall requests        # remove
pip freeze > requirements.txt   # pin the project versions
pip install -r requirements.txt # reinstall those versions
```

For a command-line application (not a library), `pipx` saves you managing an environment by hand:

```bash
pipx install yt-dlp
pipx list
pipx upgrade yt-dlp
pipx uninstall yt-dlp
```

## Updating

```bash
# Python and its system packages
sudo dnf upgrade --refresh python3\* pipx

# An active virtual environment
source ~/projects/my-env/bin/activate
pip install --upgrade pip
pip list --outdated
```

## Uninstalling

```bash
sudo dnf remove python3-pip pipx
```

Do not remove `python3` itself: many Fedora tools depend on it.

## When something goes wrong

| Message | Cause | Fix |
| --- | --- | --- |
| `externally-managed-environment` | installing into the system Python | create a virtual environment or use `pipx` |
| `command not found: pip` | pip missing | `sudo dnf install python3-pip`, or `python3 -m pip` |
| A library fails to compile | missing headers | `sudo dnf install python3-devel gcc` |
