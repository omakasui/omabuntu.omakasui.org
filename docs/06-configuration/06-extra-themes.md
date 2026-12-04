# Extra Themes

## Install from Omakasui

This [page](https://omakasui.org/themes) lists some officially supported themes for Omabuntu. You can install any of these themes by copying the git URL and selecting _Install > Style > Theme_ via the Omabuntu menu (`Super + Alt + Space`). If you want to remove it again, just use _Remove > Style > Theme_ and select it there.

## Making your own theme

You can add your own themes to `~/.config/omakub/themes`. The easiest way to start is to copy one of the existing themes from `~/.local/share/omakub/themes` and use it as a base.

As long as your theme lives in that folder, it will automatically appear in the theme selection menu.

The main file you’ll want to tweak is colors.toml. This file defines the color palette used to generate configurations for the terminal, system monitor (btop and tophat), desktop, application launcher.

### Light mode

If you’re creating a light theme, just add an empty file called `light.mode` in the root of your theme folder. This will automatically associate the theme with light mode across supported applications.

### GTK Theme

Omabuntu uses a file called `gtk.theme` to define the GTK theme and, by default, the associated icon variant.

The value inside `gtk.theme` determines the overall visual style. Available variants include:

- Yaru
- Yaru-bark
- Yaru-blue
- Yaru-dark
- Yaru-magenta
- Yaru-olive
- Yaru-prussiangreen
- Yaru-purple
- Yaru-red
- Yaru-sage
- Yaru-wartybrown
- Yaru-yellow

Without a `gtk.theme`, Omabuntu uses `Yaru-blue`. If no other overrides are present, the icon theme follows the GTK theme automatically.

To override specific components:

- `icons.theme`: lets you define a different icon set
- `cursor.theme`: lets you define a custom cursor theme

When these files exist, they take precedence over the default behavior defined in `gtk.theme`.

### GNOME accent

GNOME accent color is configured separately through `accent.theme`.

This file must contain only the accent name. It does not affect the GTK theme or the icon set, and it is handled independently from `gtk.theme`. Without an `accent.theme`, the accent is orange.

### Distributing your theme

If you’d like to share your theme with others, you can publish it on a public Git repository (for example, GitHub). Then it can be installed via _Install > Style > Theme_ in the Omabuntu menu by providing the repository URL.

Name the repository `omakub-[themename]-theme`, or `omakasui-[themename]-theme` for themes designed to work across the Omakasui setups: the prefix and the `-theme` suffix are stripped, so the theme appears as `[themename]` in the theme selection menu. Any other prefix stays part of the name.

## Themed Templates

Omabuntu generates the configuration of several applications from the active theme's `colors.toml`, through templates in `~/.local/share/omakub/default/themed/`. A template of your own in `~/.config/omakub/themed/`, such as `alacritty.toml.tpl`, takes priority over the built-in one with the same name, and can also theme an application Omabuntu doesn't cover. `~/.config/omakub/themed/alacritty.toml.tpl.sample` documents the placeholders.

A file with the same name in a theme's own folder wins over both.

## VSCode

VSCode, VSCode Insiders, and VSCodium follow the active theme. To keep your own theme in one of them, create `~/.local/state/omakub/toggles/skip-vscode-theme-changes` (or `skip-vscode-insiders-theme-changes`, `skip-codium-theme-changes`).

## Menu Extensions

`~/.config/omakub/extensions/menu.sh`, if present, is sourced by the Omabuntu Menu after its own functions: redefine one of them there to change or extend a menu.
