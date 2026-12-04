# Updates

## Update your system

It is recommended that you use the custom script in _Update > Omabuntu_ (`Super + Alt + Space`) to update your system and Omabuntu.

This pulls the latest Omabuntu code and configs, runs any pending migrations to get your system in sync with the latest, updates all system packages from Ubuntu, the GNOME extensions and all apps installed via Flatpak.

From the terminal, `omakub update` does the same thing. `omakub update available` checks whether a newer version exists without installing anything.

The update keeps the computer awake while it repairs packages after a release upgrade, and its output is saved to `/tmp/omakub-update.log`.

> [!warning]
> Avoid running `sudo apt upgrade` on its own. It updates packages but skips the migrations and config updates that keep your system in sync with the Omabuntu release, so you can end up on new packages with old configuration.

If an update leaves the system in a bad state, see [Troubleshooting](/manual/setup/troubleshooting).

## Upgrade Ubuntu

`omakub update release` upgrades Ubuntu to the next LTS, currently from 24.04 to 26.04, and brings Omabuntu along.

```bash
omakub update release
```

It updates the system first, then runs Ubuntu's own upgrader. Ubuntu's upgrader disables the third-party repositories and leaves some apps and GNOME extensions behind, so after the reboot a terminal opens at the first login and finishes the Omabuntu side: repositories, packages, GNOME extensions, boot splash and login screen. Let it run to the end, then reboot once more.

> [!warning]
> A release upgrade cannot be undone. Back up your data first, and keep the computer on power until the repair at the first login is done.

Ubuntu no longer offers release upgrades on its own, since they leave Omabuntu half-broken. If you already ran `do-release-upgrade` yourself, run `omakub update`: it notices the new release and runs the same repair.

## Channels

Omabuntu installs on the _stable_ channel, which tracks the `main` branch and is released only after a testing period.

The _rc_ channel tracks the `rc` branch, the release candidate of the next version, with the packages of the dev channel. It's the place to test a release before it ships.

The _dev_ channel tracks new features as they land. It's meant for developers, but it's also the right place if you want to try things early and report back.

Switch via _Update > Channel_ in the Omabuntu menu, or with `omakub channel set <stable|rc|dev>`. The APT sources follow the channel automatically, and an update runs right away.

## Restore Default Configs

If you've customized a configuration and want to go back to the Omabuntu defaults, you can restore individual configs via _Update > Config_ in the Omabuntu menu. Available options include GNOME settings, GDM, keybindings, Plymouth, Starship, Tmux and Walker.

## Other Updates

The _Update_ menu also has:

- _Themes_: pull the latest version of the themes you installed from git (`omakub theme update`)
- _Process_: restart Walker, if the launcher stops responding
- _Hardware_: restart the audio system (PipeWire)
- _Firmware_: update the firmware with fwupd (`omakub update firmware`)
- _Password_: change your user password
