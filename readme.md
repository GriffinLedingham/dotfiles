# Dotfiles

My dotfiles. Run `./install.sh` to link them into place.

- macOS: yabai, skhd, sketchybar, kitty, Cursor, zsh, neovim, git
- Linux: i3 (keys match skhd and yabai), kitty, Cursor, zsh, neovim, git

On a server, skip `install.sh` and link only the bash profile: `ln -sfn ~/dotfiles/bash/bash_profile ~/.bash_profile`.

Secrets and machine-only aliases go in `~/.secrets.zsh`, which is not tracked.
