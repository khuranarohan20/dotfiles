# Dotfiles

My personal developer productivity configuration.

## What's Included

### Modern CLI Tools (mapped to familiar commands)
- **ls → eza**: Colors, git status icons, tree view
- **cat → bat**: Syntax highlighting, line numbers
- **grep → ripgrep**: 100x faster, respects .gitignore
- **find → fd**: Faster, simpler patterns
- **cd → zoxide**: Smart directory jumping (learns your habits)

### Additional Tools
- **fzf**: Fuzzy finder for files, commands, history
  - `Ctrl+R`: Fuzzy command history search
  - `Ctrl+T`: Fuzzy file finder
  - `Alt+C`: Fuzzy directory finder
- **lazygit**: Terminal UI for git
- **delta**: Beautiful git diffs with syntax highlighting
- **jq**: JSON processor
- **httpie**: Better API testing

### Zsh Plugins
- `zsh-autosuggestions`: Gray auto-suggestions from history
- `zsh-syntax-highlighting`: Valid commands green, invalid red
- `git`: Git aliases and completions

## Installation

### 1. Install Homebrew
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

### 2. Install Oh My Zsh
```bash
sh -c "$(curl -fsSL https://raw.github.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

### 3. Install CLI Tools
```bash
brew install fzf ripgrep bat eza zoxide fd jq lazygit delta httpie
```

### 4. Install Zsh Plugins
```bash
git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions
git clone https://github.com/zsh-users/zsh-syntax-highlighting.git ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting
```

### 5. Install FZF Shell Integration
```bash
$(brew --prefix)/opt/fzf/install --all --no-bash --no-fish
```

### 6. Symlink Dotfiles
```bash
ln -s ~/Desktop/Developer/dotfiles/.zshrc ~/.zshrc
ln -s ~/Desktop/Developer/dotfiles/.p10k.zsh ~/.p10k.zsh
```

### 7. Reload Shell
```bash
source ~/.zshrc
```

## Usage Tips

- Type commands normally, aliases handle the upgrades automatically
- Use `cd project-name` to jump to any directory you visit frequently
- Press `Ctrl+R` to search command history with fzf
- Press `Ctrl+T` to fuzzy-find files
- Run `lazygit` for a visual git interface
- Your git diffs will now be beautiful with delta

## Customization

Edit `.zshrc` to:
- Add/modify aliases
- Enable/disable zoxide cd override
- Change fzf preview settings
- Adjust git delta options
