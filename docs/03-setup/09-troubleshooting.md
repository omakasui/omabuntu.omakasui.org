# Troubleshooting

If you encounter any errors, this section is a good place to start troubleshooting. For questions that aren't about something being broken, see the [FAQ](/manual/setup/faq).

## I broke my system with an update

`omakub reinstall` restores the default packages and configs. Your own files are untouched, but customized Omabuntu configs are overwritten. To reset a single config instead, use _Update > Config_ in the Omabuntu Menu.

The backup made when [migrating from Omakub](/manual/setup/migration) is kept in `~/.local/share/omakub-backup-{timestamp}/`.

## Diagnostics

`omakub debug` collects system state into `/tmp/omakub-debug.log`: the Omabuntu branch, the Ubuntu release and kernel, CPU, memory, disks and PCI devices, kernel messages, the warnings and errors of the current boot, and the packages you installed. Attach it when reporting an issue.

```bash
omakub debug              # write the log, then upload, view or save it
omakub debug --print      # write it and print it
omakub debug --no-sudo    # skip the dmesg section, no sudo needed
```

Without `--print`, it asks what to do with the log: upload it to [0x0.st](https://0x0.st) for a link that expires after 24 hours, view it, or save a copy in the current directory.

The output of the last `omakub update` is kept in `/tmp/omakub-update.log`, until the next reboot.

## Installation

### Installation Failed

If installation fails, retry with:

```bash
source ~/.local/share/omakub/install.sh
```

### Permission Issues

Ensure you have sudo privileges:

```bash
sudo -v
```

### LVM and Disk Encryption

If the root filesystem is on LVM or an encrypted volume, the installer will not apply the Plymouth customization.

This is intentional. Encrypted setups require an early password prompt during boot, and overriding the default Plymouth behavior can interfere with that flow. To avoid breaking the unlock process, the installer skips the Plymouth customization whenever `/etc/fstab` mounts a device-mapper volume, encrypted or not.

The system will boot normally using the default configuration required for encrypted volumes.

## Migration

If something goes wrong during migration:

### Check the migration log

The script creates a detailed log at `/var/log/omabuntu-install.log`. Review it to identify issues:

```bash
cat /var/log/omabuntu-install.log
```

### Restore from backup

Before migrating, the script copies your Omakub checkout to `~/.local/share/omakub-backup-{timestamp}/omakub` and your `~/.bashrc` to `bashrc.bak` in the same folder. To put the Omakub checkout back:

```bash
rm -rf ~/.local/share/omakub
cp -r ~/.local/share/omakub-backup-{timestamp}/omakub ~/.local/share/omakub
```

## Release Upgrade

### The repair at the first login stopped

The repair that runs after [upgrading Ubuntu](/manual/configuration/updates#upgrade-ubuntu) is safe to run again. If a download fails or the terminal gets closed, it stays pending and `omakub update` picks it up where it stopped:

```bash
omakub update
```

### A language runtime fails after the upgrade

Runtimes that mise built against system libraries, such as Ruby, may need a rebuild on the new release:

```bash
mise install --force
```

## Known Issue

### `X11` and `Walker`

`Walker` works correctly on both _Wayland_ and _X11_ sessions.

Under _X11_ Walker runs as a regular window, which doesn't resize itself to its content: Omabuntu sizes the menus and pickers up front so every entry is visible. Some visual styles may still not be applied exactly as intended, which can make it look slightly less polished than under Wayland, but functionality is not affected.

If you are using _Wayland_, you will get the intended visual experience. On _X11_, expect small cosmetic differences only.

## Non-LTS Ubuntu

Omabuntu is designed and tested against Ubuntu LTS releases. If you are running a non-LTS version of Ubuntu, you may encounter issues that are outside the scope of official support.

### Package Not Found or Wrong Version

Non-LTS releases may use different package versions or have packages unavailable in the standard repositories. The Omakasui APT repository targets LTS codenames, so installing Omabuntu packages on a non-LTS release may fail or install an incompatible version.

If this happens, check whether the non-LTS codename is listed in the repository sources at `/etc/apt/sources.list.d/omakasui.sources` and `/etc/apt/sources.list.d/omakasui-core.sources`. You may need to manually point it to the closest LTS codename, understanding that this is unsupported and may cause instability.

### APT Mirror Inconsistencies

Non-LTS Ubuntu releases cycle through their mirror availability as they approach and pass end-of-life. If APT reports missing packages or fails to fetch updates, you may be hitting stale or removed mirrors. In that case, update your `/etc/apt/sources.list` to use the Ubuntu archive mirrors (e.g. `old-releases.ubuntu.com`) appropriate for your release.

### General Advice

If you choose to run Omabuntu on a non-LTS release, be prepared to manually resolve compatibility issues. The recommended path is to reinstall a supported LTS (Ubuntu 24.04 or 26.04) and run a fresh Omabuntu installation.
