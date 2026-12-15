# taomarchy-keybindings

Alternative keybindings for Omarchy, layered on top of the defaults.

## What it is made for

A laptop keyboard used by touch: a modifier and its key go on opposite hands.
The bindings name the built-in keyboard as Hyprland sees it on most laptops
(`at-translated-set-2-keyboard`); take the name of yours from
`hyprctl devices`.

## Install

Clone the repository, then add the line below to `~/.config/hypr/bindings.lua`:

```bash
git clone https://github.com/praxis-dev/taomarchy-keybindings ~/.local/share/taomarchy-keybindings
```

```lua
dofile(os.getenv("HOME") .. "/.local/share/taomarchy-keybindings/bindings.lua")
```

Then apply and check:

```bash
hyprctl reload && hyprctl configerrors
```

## Uninstall

Remove the line and run `hyprctl reload`.
