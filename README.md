# dotfiles

Yet another dotfiles repository.
Configuration files you can carry anywhere.

## Features

- Manage dotfiles with [chezmoi](https://www.chezmoi.io/)
- Keep OS-specific files explicit (`karabiner` is only for macOS)
- Keep setup scripts (`install/*.sh`) as optional package/bootstrap helpers

## Supported OS

- macOS (only [Apple Silicon](https://support.apple.com/en-us/HT211814))
- Ubuntu (only x64)
- WSL (Ubuntu x64)
- Android (only [Termux](https://github.com/termux))

## Quick Start

Bootstrap a fresh machine with the official chezmoi entrypoint.
It installs chezmoi into `~/.local/bin`, clones this repository into `~/.local/share/chezmoi`, and applies every dotfile in one command:

```shell
sh -c "$(curl -fsLS https://get.chezmoi.io)" -- -b "$HOME/.local/bin" init --apply ru-461
```

Run the zsh setup step if zsh is missing or you want to make it your login shell.

```shell
bash ~/.local/share/chezmoi/install/run.sh --only zsh
```

The login shell change takes effect the next time you log in.
To use the new configuration immediately, start zsh in your current terminal.
This loads `.zshrc`, which adds `~/.local/bin` to `PATH` so you can run `chezmoi` by name.

```shell
exec zsh
```

Optionally, run the full installer to install packages and apply the settings for your OS.

- **macOS** installs the Command Line Tools and Rosetta 2 if needed, accepting the Rosetta license during installation. It also sets dark mode, enables automatic software updates, changes Finder and screenshot preferences, and restarts the Dock, Finder, and SystemUIServer.
- **Ubuntu and WSL** set zsh as your login shell and set the system time zone to `Asia/Tokyo` by default when the system supports the change. To choose another zone, set `DOTFILES_TIMEZONE` as shown in [Package Setup Scripts](#package-setup-scripts).
- **WSL with apt** also installs Japanese language packages and sets the default locale to `ja_JP.UTF-8` for subsequent logins.
- **Termux** requests shared-storage access if `~/storage` is missing, installs packages with `pkg`, and sets zsh as your login shell.

```shell
bash "$(chezmoi source-path)/install/run.sh" --target auto
```

Set your Git identity in `~/.gitconfig.local`.
It is included at the end of `~/.gitconfig` and is not managed by this repository:

```ini
[user]
  name = Your Name
  email = you@example.com
```

That's it. See [Daily Operations](#daily-operations) for editing and updating your dotfiles afterward.

## Daily Operations

```shell
chezmoi diff    # Preview what would change
chezmoi apply   # Update the files in your home directory
chezmoi update  # Pull the latest changes and apply them
```

Edit the source files, not the deployed copies: `chezmoi apply` overwrites the deployed files.
For example, to change `.zshrc` (rendered from the template `dot_zshrc.tmpl`):

```shell
czsh                    # Open the source of ~/.zshrc in VS Code
chezmoi diff ~/.zshrc
chezmoi apply ~/.zshrc
szsh                    # Reload ~/.zshrc
```

Karabiner-Elements rewrites `~/.config/karabiner/karabiner.json` when you change settings in its UI.
Copy those changes back into the source:

```shell
chezmoi re-add ~/.config/karabiner/karabiner.json
```

## age Encryption Setup

This repository currently tracks no encrypted files. If you want to encrypt a file, follow the [chezmoi age setup guide](https://www.chezmoi.io/user-guide/encryption/age/).

## Package Setup Scripts

Dotfile deployment is handled by chezmoi.
Package and OS provisioning scripts remain under `install/*.sh` and `functions/*.sh`.
Use `install/run.sh` as the stable entrypoint.

To see which OS the installer detects, run it in check mode. It loads the helpers and checks that the target script exists. It skips installation and does not validate package availability or the step names passed to `--only`.

```shell
bash "$(chezmoi source-path)/install/run.sh" --mode check
```

With `--only`, the installer skips the OS-specific script and runs the selected helpers in the order listed. For example, the following command installs zsh if needed and makes it your login shell.

```shell
bash "$(chezmoi source-path)/install/run.sh" --only zsh
```

The `brew` and `bundle` helpers are intended for macOS, Ubuntu, and WSL. The full Termux installer uses `pkg`.

Environment variables:

- `NONINTERACTIVE=1` runs the Homebrew installer without prompts (Homebrew's unattended installation).
- `DOTFILES_TIMEZONE` sets the time zone on Linux and WSL (default: `Asia/Tokyo`).

```shell
NONINTERACTIVE=1 DOTFILES_TIMEZONE=UTC bash "$(chezmoi source-path)/install/run.sh" --target auto
```

## Upgrading from Older Versions

- The global gitignore moved from `~/.gitignore` to `~/.config/git/ignore`.
  chezmoi does not delete files it no longer manages, so check `~/.gitignore` and remove it manually.

## Notes on OS-specific Files

- `.config/karabiner/**` is deployed only on macOS.
- On Linux/WSL/Termux, karabiner files are excluded by `.chezmoiignore.tmpl`.

## Try Docker

Try dotfiles in a reproducible Ubuntu container.
Build the image from a locally cloned dotfiles repository.

```shell
docker build -t dotfiles --force-rm .
```

The optional installer commands below install Linuxbrew and the `Brewfile` packages, so they may take a while.
Both options remove the container on exit (`--rm`), so the installed packages are discarded.

### Option 1: Reproduce the current local repository (Recommended)

```shell
docker run -it --rm -v "$PWD":/workspace/dotfiles dotfiles
```

After entering the container, run:

```shell
chezmoi init --apply --source=/workspace/dotfiles
```

To install packages and then load the installed tools in zsh, run this inside the container:

```shell
bash /workspace/dotfiles/install/run.sh --target linux && exec zsh
```

### Option 2: Reproduce from the remote `ru-461` repository

```shell
docker run -it --rm dotfiles /usr/bin/bash -lc "chezmoi init --apply ru-461 && exec /usr/bin/bash"
```

To install packages and then load the installed tools in zsh, run this inside the container:

```shell
bash ~/.local/share/chezmoi/install/run.sh --target linux && exec zsh
```

Happy Hacking.
