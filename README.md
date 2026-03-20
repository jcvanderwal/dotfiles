# dotfiles

My development environment configuration, managed with a [bare Git repo](https://www.atlassian.com/git/tutorials/dotfiles).

## What's included

| File | Purpose |
|------|---------|
| `.bashrc` | Shell config — aliases, PATH, tool integrations |
| `.gitconfig` | Git defaults and global settings |
| `.gitignore_global` | Global gitignore patterns |
| `.tmux.conf` | tmux with vi-mode, clipboard integration |
| `.ssh/config` | SSH host configuration (sanitized) |

## Tools

- [zoxide](https://github.com/ajeetdsouza/zoxide) — smarter `cd`
- [direnv](https://direnv.net/) — per-directory env vars
- [lazygit](https://github.com/jesseduffield/lazygit) — terminal UI for Git
- [sdkman](https://sdkman.io/) — JVM toolchain manager
- [nvm](https://github.com/nvm-sh/nvm) — Node version manager
- [tmux](https://github.com/tmux/tmux) — terminal multiplexer

## Setup on a new machine

```bash
git clone --bare git@github.com:<user>/dotfiles.git $HOME/.dotfiles
alias dotfiles='git --git-dir=$HOME/.dotfiles/ --work-tree=$HOME'
dotfiles checkout
dotfiles config --local status.showUntrackedFiles no
```

## Usage

```bash
dotfiles status
dotfiles add ~/.bashrc
dotfiles commit -m "update bashrc"
dotfiles push
```
