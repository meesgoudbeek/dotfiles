# Dotfiles

I keep my Bash, Starship, tmux and Vim settings here so I can use the same terminal setup across Linux machines. The setup script creates symbolic links, so editing `~/.vimrc` also changes `vimrc` in this repository.

## What's included

| Source | Linked from | Highlights |
| --- | --- | --- |
| [bashrc](bashrc) | `~/.bashrc` | History settings, completion when available, and the `ll`, `la` and `l` aliases |
| [starship.toml](starship.toml) | `~/.config/starship.toml` | Green ➜ after a successful command, blank line between prompts, package module hidden |
| [tmux.conf](tmux.conf) | `~/.tmux.conf` | Windows and panes start at 1, mouse support, 10,000 lines of scrollback |
| [vimrc](vimrc) | `~/.vimrc` | Restores the cursor position, enables filetype indentation and ignores case in searches |

## Install

Install Git, Bash, [Starship](https://starship.rs/), tmux and Vim first. The Bash configuration runs `starship init bash` on startup. The [setup script](setup) expects the repository at `~/dotfiles`.

```bash
git clone https://github.com/meesgoudbeek/dotfiles.git "$HOME/dotfiles"
```

Run the installer as your own user.

```bash
bash ~/dotfiles/setup
```

The installer checks all four paths first. It skips correct symlinks and moves existing files and other links into a new private directory named `~/dotfiles-backup.XXXXXXXX` before replacing them. It prints the actual backup path. If a destination is a directory or a source file is missing, it stops before changing any links.

## Verify the links

```bash
ls -l ~/.bashrc ~/.vimrc ~/.tmux.conf ~/.config/starship.toml
```

Each arrow should point to the matching file under `~/dotfiles`. Open a new Bash session to load the prompt. Inside an existing tmux session, run `tmux source-file ~/.tmux.conf` to reload its settings.

## Everyday use

- Edit a linked file and review your changes with `git -C ~/dotfiles diff`.
- Put machine-specific aliases in `~/.bash_aliases`. Bash loads this file when present and it lives outside the repository.
- Run `bash ~/dotfiles/info` for the current user, repository path, number of files tracked by Git and date.
