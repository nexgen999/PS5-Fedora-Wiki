---
title: "Power management"
order: 23
---

On a PS5 running Fedora, two independent settings decide whether the machine goes to sleep:

- the **system** (systemd): suspend, hibernate, automatic shutdown;
- the **screen** and the **GNOME session**: blank screen after a delay, session lock.

This page follows the [Fedora Power Management](https://github.com/nexgen999/PS5-Fedora-Guides/blob/main/Fedora_Power_Management.md) guide and adds the commands to **check**, **test** and **revert** every change.

!!! note "Why it matters on PS5"
    A PS5 that falls asleep during a build, a download or a game is annoying to wake up
    (no keyboard or mouse, the controller sometimes unresponsive). Many users therefore
    **disable sleep entirely**. Others keep it to save power: both are fine, pick your side.

## The two sleep levels

| Level | Who decides | Setting |
| --- | --- | --- |
| System (suspend, hibernate) | `systemd` | `systemctl mask` / `unmask` |
| Screen (blank screen + lock) | GNOME | `gsettings` |

On the system side, four targets are involved: `sleep.target`, `suspend.target`,
`hibernate.target` and `hybrid-sleep.target`.

Turning the **screen** off does not suspend the machine: a download keeps running.
Disabling **system sleep** stops the machine from sleeping, but the screen can still
turn off.

## 1. Check the current state

Before changing anything, look at what is currently configured.

### Screen and session

```bash
# Delay before the screen blanks, in seconds (0 = never)
gsettings get org.gnome.desktop.session idle-delay

# Dim the screen when the session is idle (true/false)
gsettings get org.gnome.desktop.session idle-dim

# What GNOME does on AC power when the session is idle
# ('suspend', 'hibernate', 'shutdown', 'nothing', 'interactive', 'logout')
gsettings get org.gnome.settings-daemon.plugins.power sleep-inactive-ac-type

# Same setting on battery (irrelevant on PS5, but the key exists)
gsettings get org.gnome.settings-daemon.plugins.power sleep-inactive-battery-type

# Lock the session on resume (true/false)
gsettings get org.gnome.desktop.screensaver lock-enabled

# Power button action ('nothing', 'suspend', 'hibernate', 'interactive')
gsettings get org.gnome.settings-daemon.plugins.power power-button-action
```

A delay of `0` means "never":

```text
(uint32 300,)   →  screen blanks after 5 minutes
(uint32 0,)     →  screen always on
```

### System sleep

```bash
# State of each sleep target: 'static' (normal) or 'masked' (sleep blocked)
systemctl is-enabled sleep.target suspend.target hibernate.target hybrid-sleep.target

# Details for the targets (quit with 'q')
systemctl status sleep.target suspend.target hibernate.target hybrid-sleep.target

# The service that receives sleep requests (quit with 'q')
systemctl status systemd-logind

# List every sleep target known to the system
systemctl list-units --type=target --all | grep sleep
```

A `masked` target is **permanently disabled**: even a manual `systemctl suspend`
will do nothing.

### Power profile (optional)

```bash
# Active profile: performance, balanced or power-saver
powerprofilesctl get

# Available profiles and their drivers
powerprofilesctl list

# Status of the service behind those profiles (quit with 'q')
systemctl status power-profiles-daemon
```

## 2. Disable system sleep (systemd)

These four targets cover every case: plain suspend (`suspend`), hibernate,
hybrid sleep (`hybrid-sleep`) and the `sleep` alias.

```bash
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

Check it:

```bash
systemctl is-enabled sleep.target suspend.target hibernate.target hybrid-sleep.target
```

All four lines must print `masked`.

### Re-enable system sleep

```bash
sudo systemctl unmask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

```bash
# Check: 'static' (or 'disabled') instead of 'masked'
systemctl is-enabled sleep.target suspend.target hibernate.target hybrid-sleep.target
```

!!! tip "`mask` or `disable`?"
    `disable` only prevents automatic start: a manual `systemctl suspend` still works.
    `mask` makes the target impossible to load, so **no** sleep request can succeed,
    not even from GNOME. To block sleep, `mask` is the right tool.

!!! warning "Hibernate"
    Hibernate writes memory to disk: it needs a `swap` partition at least as large as
    RAM. Without enough swap, `systemctl hibernate` fails. If you do not use it, leave
    `hibernate.target` masked.

## 3. Disable screen blanking (GNOME)

```bash
# 0 = the screen never turns off
gsettings set org.gnome.desktop.session idle-delay 0

# No automatic dimming
gsettings set org.gnome.desktop.session idle-dim false
```

To skip the lock screen on resume as well:

```bash
gsettings set org.gnome.desktop.screensaver lock-enabled false
```

### Restore a normal delay (e.g. 5 minutes)

```bash
gsettings set org.gnome.desktop.session idle-delay 300
gsettings set org.gnome.desktop.session idle-dim true
gsettings set org.gnome.desktop.screensaver lock-enabled true
```

`300` is a number of seconds: 60 = 1 minute, 600 = 10 minutes, 1800 = 30 minutes.

!!! note "These settings are per user"
    `gsettings` writes to the GNOME session configuration of the current user
    (`dconf`). If you create another account, run the command again from that account.

## 4. Disable everything at once (system + screen)

The combined command from the guide, on a single line:

```bash
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target && gsettings set org.gnome.desktop.session idle-delay 0 && gsettings set org.gnome.settings-daemon.plugins.power sleep-inactive-ac-type 'nothing'
```

### Re-enable everything (system sleep + screen after 5 minutes)

```bash
sudo systemctl unmask sleep.target suspend.target hibernate.target hybrid-sleep.target && gsettings set org.gnome.desktop.session idle-delay 300 && gsettings set org.gnome.settings-daemon.plugins.power sleep-inactive-ac-type 'suspend'
```

## 5. Test without rebooting

`gsettings` changes apply immediately, and so do `mask`/`unmask`: no reboot needed.

```bash
# Does nothing if sleep is masked, suspends the machine otherwise
systemctl suspend
```

To wake up after a successful suspend: press a key on the keyboard or the PS5 power
button.

```bash
# Hibernate (needs swap, see the warning above)
systemctl hibernate
```

## 6. Doing it from the GNOME interface

Without a terminal: **Settings** > **Power**.

- **Screen blank** — set it to *Never* to keep the screen on;
- **Automatic suspend** — *Off* to never sleep the machine;
- **Power button behaviour** — choose *Nothing* if you do not want a stray press to
  sleep the console.

Those switches drive exactly the `gsettings` keys seen above: whatever you do with
the mouse shows up in `gsettings get`.

## 7. Performance profile

Fedora exposes three profiles through `power-profiles-daemon`. On PS5, `performance`
keeps the CPU at full clock, at the cost of power draw and heat (see
[PS5 Fan Boost](fan-boost/presentation.md) for cooling).

```bash
# Switch to performance
powerprofilesctl set performance

# Back to balanced
powerprofilesctl set balanced

# Power saving
powerprofilesctl set power-saver

# Check the active profile
powerprofilesctl get
```

## 8. Troubleshooting: what happened?

```bash
# Latest sleep requests recorded by systemd-logind
journalctl -b -u systemd-logind --no-pager | tail -20

# Every line of the current boot mentioning sleep
journalctl -b | grep -i -E "suspend|hibernate|sleep"

# Scheduled wake-ups (timers that can wake the machine)
systemctl list-timers
```

## 9. Back to the defaults

```bash
# Restore GNOME default values (delay, dimming, locking)
gsettings reset org.gnome.desktop.session idle-delay
gsettings reset org.gnome.desktop.session idle-dim
gsettings reset org.gnome.desktop.screensaver lock-enabled
gsettings reset org.gnome.settings-daemon.plugins.power sleep-inactive-ac-type

# Allow system sleep again
sudo systemctl unmask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

## Summary

| What you want | Command |
| --- | --- |
| Never sleep the machine | `sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target` |
| Allow system sleep again | `sudo systemctl unmask sleep.target suspend.target hibernate.target hybrid-sleep.target` |
| Screen always on | `gsettings set org.gnome.desktop.session idle-delay 0` |
| Blank screen after 5 min | `gsettings set org.gnome.desktop.session idle-delay 300` |
| Disable everything (system + screen) | see section 4 |
| Read the current state | `gsettings get org.gnome.desktop.session idle-delay` and `systemctl is-enabled sleep.target` |

See also the [full configuration guide](../../guides/ps5-setup-guide.md) and the
[PS5 Fan Boost](fan-boost/presentation.md) page for cooling.
