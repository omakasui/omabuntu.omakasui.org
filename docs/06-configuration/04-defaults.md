# Defaults

## Browser, Editor, and Terminal

Three commands set the applications the rest of the system hands work off to. Run any of them with no arguments to print the current value.

```bash
omakub default browser firefox
omakub default editor code
omakub default terminal ghostty
```

| Command                   | Accepts                                                 | Affects                                                            |
| ------------------------- | ------------------------------------------------------- | ------------------------------------------------------------------ |
| `omakub default browser`  | `chromium`, `chrome`, `brave`, `edge`, `firefox`, `zen` | `xdg-settings`, plus the `http`, `https`, and `text/html` handlers |
| `omakub default editor`   | `code`, `cursor`, `zed`, `vim`, `emacs`, `nvim`         | `EDITOR` in `~/.bashrc`; `SUDO_EDITOR` follows it                  |
| `omakub default terminal` | `alacritty`, `ghostty`, `kitty`                         | `xdg-terminal-exec`, which is what `Super + Return` calls          |

The same options are under _Setup > Defaults_ in the Omabuntu Menu, which lists only the applications actually installed and marks the current one.

Changing the editor or terminal takes effect in new shells. Restart the terminal to pick it up.

To install one first, use `omakub install browser <name>`, `omakub install terminal <name>`, or the _Install_ menu. `omakub remove browser <name>` uninstalls a browser and resets the default if it was the one selected.

## DNS

```bash
omakub setup dns              # choose interactively
omakub setup dns Cloudflare
```

Options are `Cloudflare` (1.1.1.1) and `Google` (8.8.8.8), both with DNS over TLS when the server offers it and Quad9 as the fallback, `DHCP` to hand resolution back to your network, and `Custom` to enter your own servers. Also at _Setup > DNS_ in the Omabuntu Menu.

The choice is written to `systemd-resolved`. Connections managed by NetworkManager, the Ubuntu Desktop default, can still add the DNS servers your network hands out; set _IPv4 > DNS > Automatic_ to off for a connection in _Settings_ to stop that.

## Other Setup

_Setup_ in the Omabuntu Menu also has:

- _System Sleep_: turn suspend on or off, which also hides it from the system menu
- _Folders_: add or remove app grid folders
- _Keybindings_: add or remove [custom hotkeys](/manual/configuration/extra-hotkeys)
- _Config_: edit the Walker configuration or your `~/.XCompose`, and reload them

To replace the About screen, the boot splash, or the login screen, see [Branding](/manual/configuration/branding).
