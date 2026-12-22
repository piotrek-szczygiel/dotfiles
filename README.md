# Dotfiles

Terminal, git, SSH, and AI agent config for Linux and macOS, managed with [yadm](https://yadm.io/).

## 1. Packages

**Linux (Arch / CachyOS)**

```sh
sudo pacman -S fish git yadm eza zoxide fd ripgrep neovim ghostty
paru -S maplemono-nf
```

**Linux (Debian)**

```sh
sudo apt install fish git yadm zoxide fd-find ripgrep neovim
```

**macOS**

```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
eval "$(/opt/homebrew/bin/brew shellenv)"

brew install fish git yadm eza zoxide fd ripgrep neovim
brew install --cask ghostty font-maple-mono-nf 1password betterdisplay google-chrome karabiner-elements
```

## 2. Default shell

```sh
command -v fish | sudo tee -a /etc/shells
chsh -s "$(command -v fish)"
```

## 3. SSH & dotfiles

Each machine has its own `~/.ssh/id_ed25519`.

- Add the public key to https://github.com/settings/keys and https://git.szczygiel.dev/user/settings/keys.
- On Linux machines (used by agents / remote T3), `hp-server`, `cachy-os`, `piotr-5600` (`100.64.0.*`, `192.168.100.*`) use `~/.ssh/id_ed25519` directly — add each machine's public key to `~/.ssh/authorized_keys` (and `C:\ProgramData\ssh\administrators_authorized_keys` on Windows) on the other mesh hosts.
- On macOS, servers use the 1Password SSH agent.

```sh
ssh-keygen -t ed25519 -N "" -C "$(hostname)"
cat ~/.ssh/id_ed25519.pub

yadm clone git@github.com:piotrek-szczygiel/dotfiles
```

## 4. AI agents & T3 Code

```sh
curl -fsSL https://claude.ai/install.sh | bash
curl -fsSL https://chatgpt.com/codex/install.sh | sh
curl -fsSL https://t3.codes/install.sh | sh
t3 service install
```

Optional (`opencode` on desktop / work Mac):

```sh
curl -fsSL https://opencode.ai/v2/install | bash
```

Company Claude profile on Linux desktop (`CLAUDE_CONFIG_DIR=~/.claude-grape`):

```sh
ln -sfn '../.claude/settings.json' ~/.claude-grape/settings.json
```

## 5. Per-machine overrides

- Ghostty: `~/.config/ghostty/local`
- SSH: `~/.ssh/config.local`
