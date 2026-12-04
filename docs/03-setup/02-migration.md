# Migration

Migrate from an existing [Omakub](https://omarchy.org/omakub) installation to Omabuntu

## Before You Start

> [!warning]
> The migration process is **not designed to be reversible**. While automatic backups are created during the process, you should not expect to easily roll back to Omakub if something goes wrong. Always make sure you have your own backups of important data before proceeding.

If you already have Omakub installed on your system and want to switch to Omabuntu, the migration script makes this transition smoother by preserving your existing configurations where possible while applying Omabuntu's enhancements.

During the process, your current Omakub setup is backed up, repository references are updated, and Omabuntu-specific customizations are applied. Your personal data is preserved, and any additional Omabuntu components are installed automatically.

A few things Omakub installed are removed on the way: Google Chrome, tldr and Ulauncher, Omakub's own launchers in `~/.local/share/applications` (About, Activity, Basecamp, Docker, HEY, Neovim, Omakub, WhatsApp) with their icons, and `~/.inputrc`. Omabuntu replaces them with its own.

## Prerequisites

Before starting, make sure you have:

- An existing Omakub installation
- A stable internet connection
- Administrative privileges (sudo access)
- Enough free disk space for a copy of `~/.local/share/omakub`, the backup the script makes, plus the new packages

> [!note]
> Migration works best from recent Omakub versions. If your Omakub installation is significantly outdated, consider a fresh Omabuntu install instead.

## Migrate

To migrate from Omakub to Omabuntu, run the following command in your terminal:

```bash
wget -qO- https://omabuntu.omakasui.org/migrate | bash
```

A **reboot is required** at the end to ensure all changes take effect properly.

If you encounter errors, you can consult the [dedicated section](/manual/setup/troubleshooting#migration) in **troubleshooting**.
