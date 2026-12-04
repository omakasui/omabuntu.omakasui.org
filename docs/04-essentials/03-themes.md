# Themes

Omabuntu comes with a curated set of themes. You can select between them via _Style > Theme_ in the Omabuntu menu (`Super + Alt + Space`), or jump directly to the theme selector using `Super + Ctrl + Shift + Space`. The theme picker shows a preview image for each theme.

Each theme styles the desktop (GNOME accent color, GTK theme and shell extensions), the terminals (Alacritty, Ghostty, kitty), Neovim, the system monitors (btop and TopHat), Walker, VSCode, Obsidian, opencode, Zellij, and the `gum` prompts used by the Omabuntu Menu. Tmux follows the terminal's palette.

Most themes also include a set of background images that you can cycle through using `Super + Ctrl + Space`.

## Boot and Login Screen (experimental)

The boot splash (Plymouth) and the login screen (GDM) can follow the active theme. Pick one from _Style > Plymouth_ in the Omabuntu Menu: the selector lists every theme that ships an unlock screen and shows a preview of each.

From the terminal:

```bash
omakub plymouth set-by-theme tokyo-night     # boot splash
omakub gdm set-by-theme tokyo-night          # login screen
omakub plymouth reset                        # back to the Omabuntu default
omakub gdm reset
```

> [!note]
> These commands take the theme's folder name, such as `tokyo-night`, not its display name.
>
> The installer leaves the default boot splash on systems with LVM or disk encryption, but these commands apply the change anyway. See [Troubleshooting](/manual/setup/troubleshooting).

![Catppuccin-Latte](/images/themes/catppuccin-latte.png)

<p class="text-center">
  <i>Catppuccin Latte</i>
</p>

![Catppuccin](/images/themes/catppuccin.png)

<p class="text-center">
  <i>Catppuccin</i>
</p>

![Ethereal](/images/themes/ethereal.png)

<p class="text-center">
  <i>Ethereal</i>
</p>

![Everforest](/images/themes/everforest.png)

<p class="text-center">
  <i>Everforest</i>
</p>

![Flexoki Light](/images/themes/flexoki-light.png)

<p class="text-center">
  <i>Flexoki Light</i>
</p>

![Gruvbox](/images/themes/gruvbox.png)

<p class="text-center">
  <i>Gruvbox</i>
</p>

![Hackerman](/images/themes/hackerman.png)

<p class="text-center">
  <i>Hackerman</i>
</p>

![Kanagawa](/images/themes/kanagawa.png)

<p class="text-center">
  <i>Kanagawa</i>
</p>

![Lumon](/images/themes/lumon.png)

<p class="text-center">
  <i>Lumon</i>
</p>

![Matte Black](/images/themes/matte-black.png)

<p class="text-center">
  <i>Matte Black</i>
</p>

![Miasma](/images/themes/miasma.png)

<p class="text-center">
  <i>Miasma</i>
</p>

![Nord](/images/themes/nord.png)

<p class="text-center">
  <i>Nord</i>
</p>

![Osaka Jade](/images/themes/osaka-jade.png)

<p class="text-center">
  <i>Osaka Jade</i>
</p>

![Retro'82](/images/themes/retro-82.png)

<p class="text-center">
  <i>Retro'82</i>
</p>

![Ristretto](/images/themes/ristretto.png)

<p class="text-center">
  <i>Ristretto</i>
</p>

![Rose Pine](/images/themes/rose-pine.png)

<p class="text-center">
  <i>Rose Pine</i>
</p>

![Tokyo Night](/images/themes/tokyo-night.png)

<p class="text-center">
  <i>Tokyo Night</i>
</p>

![Vantablack](/images/themes/vantablack.png)

<p class="text-center">
  <i>Vantablack</i>
</p>

![White](/images/themes/white.png)

<p class="text-center">
  <i>White</i>
</p>
