# Fonts

Omabuntu uses _Cascadia Mono Nerd Font_ for the terminal and code editor. The system interface keeps Ubuntu's default fonts.

Pick a Nerd Font variant if you switch: the prompt, the Omabuntu Menu, and most TUIs use its glyphs for icons, and a font without them shows boxes.

## Changing the Font

_Style > Font_ in the Omabuntu Menu switches the terminal font, and _Style > Font > Size_ adjusts the size. The change applies to Alacritty, Ghostty, and kitty at once, and Neovim and the TUIs follow since they run inside the terminal. Ghostty needs a restart to pick it up. Other applications, such as VSCode, keep their own font setting.

```bash
omakub font list                            # every monospace font on the system
omakub font current
omakub font set "CaskaydiaMono Nerd Font"
omakub font size current
omakub font size set 10
```

## Installing More

_Install > Style > Font_ offers a few well-known families:

| Name             | Font                                             |
| ---------------- | ------------------------------------------------ |
| `jetbrains-mono` | JetBrains Mono                                   |
| `iafonts`        | iA Writer Mono                                   |
| `cascadia-mono`  | Cascadia Mono Nerd Font (the default)            |
| `mscore`         | Microsoft core fonts, for document compatibility |

```bash
omakub install font jetbrains-mono
omakub remove font jetbrains-mono
```

If the font doesn't switch on its own after installing, pick it from _Style > Font_. Remove them again from _Remove > Style > Font_.

Any font you drop into `~/.local/share/fonts` shows up in `omakub font list` after `fc-cache -f`.

To run something whenever the font changes, install a `font-set` [hook](/manual/configuration/hooks).
