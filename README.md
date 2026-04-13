# tmux config

This directory stores my tmux config.

## Files

- `tmux.conf`: main tmux configuration
- `README.md`: quick usage notes and custom bindings

## Config location

The tmux config lives at:

```bash
~/.config/tmux/tmux.conf
```

My shell is configured so plain `tmux` uses this file automatically.

The alias in `~/.zshrc` is:

```bash
alias tmux="tmux -f ~/.config/tmux/tmux.conf"
```

## Start tmux

```bash
tmux
```

## Prefix

The tmux prefix is still the default:

```text
Ctrl-b
```

That means most tmux commands are:

1. Press `Ctrl-b`
2. Let go
3. Press the next key

## Basic tmux usage

- `Ctrl-b` then `%`: split vertically
- `Ctrl-b` then `"`: split horizontally
- `Ctrl-b` then `x`: close the current pane
- `Ctrl-b` then `d`: detach from the tmux session

## Pane navigation

These work across tmux panes and Neovim splits because of `vim-tmux-navigator`:

- `Ctrl-h`: move left
- `Ctrl-j`: move down
- `Ctrl-k`: move up
- `Ctrl-l`: move right

## Pane resizing

These use the tmux prefix and are repeatable.

- `Ctrl-b` then `h`: resize left
- `Ctrl-b` then `j`: resize down
- `Ctrl-b` then `k`: resize up
- `Ctrl-b` then `l`: resize right

Resize step sizes:

- left/right: `2`
- up/down: `2`

Repeat behavior:

- `Ctrl-b`, then tap `h/j/k/l`
- keep tapping for about half a second without needing the prefix again

## Neovim integration

The Neovim side is configured in:

```bash
~/.config/nvim/lua/plugins/tmux.lua
```

That plugin is:

- `christoomey/vim-tmux-navigator`

## Current custom behavior

- tmux config lives in `~/.config/tmux/tmux.conf`
- shell alias makes plain `tmux` use that config path
- `Ctrl-h/j/k/l` moves between tmux panes and Neovim splits
- `Ctrl-b` then `h/j/k/l` resizes tmux panes
- repeatable resize bindings are enabled with `set -g repeat-time 500`
- the `Ctrl-\\` previous-pane binding is intentionally not configured

## Good starter workflow

1. Run `tmux`
2. Split into two panes with `Ctrl-b` then `%`
3. Run `nvim` in one pane
4. Use the other pane for shell commands
5. Move with `Ctrl-h` and `Ctrl-l`
6. Resize with `Ctrl-b` then `h/j/k/l`
