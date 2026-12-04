# Shell Functions

Omabuntu ships a set of shell functions that cover common tasks like compression, media transcoding, SSH tunneling, and Git worktrees. They are defined in files under `~/.local/share/omakub/default/bash/fns/` and sourced automatically into your shell.

## Compression

```bash
compress dir_name/        # creates dir_name.tar.gz
decompress archive.tar.gz # alias for tar -xzf
```

## Drives

### iso2sd

Write an ISO image to an SD card:

```bash
iso2sd ~/Downloads/ubuntu-25.04-desktop-amd64.iso /dev/sda
```

Run `iso2sd` with no arguments to list available SD card devices.

## SSH Port Forwarding

### fip — forward port

```bash
fip myserver 3000         # forward localhost:3000 to myserver:3000
fip myserver 3000 5432    # forward multiple ports in one command
```

### dip — drop port forwarding

```bash
dip 3000          # stop forwarding port 3000
dip 3000 5432     # stop multiple at once
```

### lip — list active forwarded ports

```bash
lip               # print all active SSH port forwarding tunnels
```

## Tmux Layouts

These functions automate common multi-pane Tmux window layouts.

### tdl — dev layout

Opens your editor (`$EDITOR`, Neovim by default), an AI tool, and a terminal in a single window:

```bash
tdl claude        # editor on left, claude on right (30%), terminal at bottom (15%)
tdl claude codex  # same, with a second AI tool below the first
```

### tdlm — multi-project dev layout

Opens a `tdl` layout per subdirectory of the current folder:

```bash
tdlm claude       # one window per child dir, each with editor + claude pane
```

### tsl — swarm layout

Splits the window into N panes all running the same command:

```bash
tsl 4 claude      # four panes in a tiled grid, each running `claude`
```

## Transcoding

These are thin wrappers around `omakub transcode`. See [Desktop Tools](/manual/applications/desktop-tools) for the full command, including the interactive picker and the Nautilus right-click action.

### Video

```bash
transcode-video-1080p input.mov      # 1080p mp4
transcode-video-4K input.mov         # 4K mp4
transcode-video-gif input.mov        # animated gif, 1080p
```

### Images

```bash
img2jpg photo.png                    # JPG, high resolution
img2jpg-large photo.png              # same as img2jpg
img2jpg-medium photo.tiff            # JPG, medium resolution
img2jpg-small photo.tiff             # JPG, low resolution
img2png photo.jpg                    # PNG, high resolution
```

Output is written next to the input as `name-<resolution>.<format>`, for example `input-1080p.mp4`.

## Git Worktrees

These functions make it easy to work across multiple branches simultaneously using Git worktrees.

### ga — add worktree

Run inside a git project directory to create a new worktree and branch beside it:

```bash
ga feature-login    # creates ../myproject--feature-login/ on a new branch
```

The new worktree is placed adjacent to the current directory, runs `mise trust` for runtime version management, and changes to it automatically.

### gd — delete worktree

Run inside a worktree directory to remove it along with its branch:

```bash
gd    # prompts for confirmation, then removes the worktree and deletes the branch
```
