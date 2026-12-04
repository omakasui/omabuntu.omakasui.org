# Branding

The boot splash, the login screen, the product name, and the icons can all be replaced. Branding files live in `~/.config/omakub/branding/`.

The simplest route is to follow a theme: _Style > Plymouth_ in the Omabuntu Menu, or `omakub plymouth set-by-theme tokyo-night`. See [Themes](/manual/essentials/themes). The rest of this page is for picking colors and logos by hand.

## Boot Splash

Arguments are a background color, a text color, and a PNG logo. Preview writes an image instead of applying:

```bash
omakub plymouth preview '#1d2021' '#ebdbb2' logo.png preview.png
omakub plymouth set '#1d2021' '#ebdbb2' logo.png
omakub plymouth reset
```

Setting the boot splash also syncs the login screen to the same colors and logo.

> [!note]
> Plymouth changes rebuild the initramfs and need `sudo`. The installer leaves the default boot splash on systems with LVM or disk encryption, to keep the unlock prompt safe, but these commands apply the change anyway: test with `omakub plymouth preview` first.

## Login Screen

The GDM login screen can be set on its own. The background takes a hex color or an image path:

```bash
omakub gdm set '#1e1e2e' logo.png
omakub gdm set ~/Pictures/wallpaper.png logo.png
omakub gdm reset
```

## Product Name

`~/.config/omakub/branding/brand` holds the name shown in the Omabuntu Menu and in notifications. Change the text in that file to rename them.

## About Screen

The About window (_About_ in the Omabuntu Menu) shows system information with [Fastfetch](/manual/applications/tuis#fastfetch), beside the Ubuntu logo.

> [!note]
> _Style > About_ and `omakub branding about` write a custom logo to `~/.config/omakub/branding/about.txt`, but the About window doesn't read that file yet, and _Restore Default_ fails. Use them once a release fixes this.

`omakub transcode ascii` turns a PNG or SVG into text art on its own:

```bash
omakub transcode ascii ~/logo.svg ~/logo.txt --width 54 --height 26
```

Options: `--width`, `--height`, `--mode braille|block`, `--threshold 0-100`, `--invert`. Braille packs in more detail, block reads better at small sizes.

## Icons

Two images in the same folder can be swapped out: `notify.png` for desktop notifications, and `icon-launcher.png` for the Omabuntu entry in the GNOME top bar.
