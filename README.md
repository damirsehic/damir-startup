# damir-startup

A Hyprland session layout script for [omarchy](https://omarchy.com). One shortcut to open your full workspace layout.

## Layout

| Workspace | Monitor | Content |
|-----------|---------|---------|
| 1 | Primary | Brave |
| 2 | Primary | Terminal (1/4) + VSCode (3/4) |
| 3 | Primary | Slack |
| 4 | Primary | Empty |
| 9 | Secondary | Terminal |

## Prerequisites

- [omarchy](https://omarchy.com) (Hyprland-based desktop)
- `brave`, `slack`, `code`, `jq`
- Two monitors (edit monitor names in the script to match your setup)

## Setup

1. Clone this repo:

```sh
git clone git@github.com:damirsehic/damir-startup.git ~/Projects/damir-startup
```

2. Symlink the script into your PATH:

```sh
ln -s ~/Projects/damir-startup/omarchy-session-layout ~/.local/bin/omarchy-session-layout
```

3. Add the keybinding to `~/.config/hypr/bindings.conf`:

```
bindd = SUPER SHIFT, L, Session layout, exec, omarchy-session-layout
```

4. Press **SUPER SHIFT L** to launch.

## Customization

Edit `omarchy-session-layout` to change:

- **Monitor names** — replace `DP-2` / `DP-3` with your monitor ports (run `hyprctl monitors` to check)
- **Apps** — swap `brave`, `slack`, `code` for your preferred apps
- **Split ratio** — adjust the `splitratio` value on the `layoutmsg` line (default: `-0.25` for 1/4 terminal)
- **Workspace numbers** — change the workspace assignments in the move commands
