#### localize

```sh
curl -sS https://starship.rs/install.sh | sh
apt install -y zsh zsh-autosuggestions
chsh -s /usr/bin/zsh root

cat > ~/.zshrc <<'EOZSH'
CASE_SENSITIVE="true"
COMPLETION_WAITING_DOTS="true"
DISABLE_UNTRACKED_FILES_DIRTY="true"

plugins=(
  colored-man-pages
  gh
  git
  git-auto-fetch
  node
  ssh
  ssh-agent
  zsh-autosuggestions
)

export EDITOR='vi'
bindkey -e

setopt HIST_EXPIRE_DUPS_FIRST
setopt HIST_IGNORE_DUPS
setopt HIST_IGNORE_ALL_DUPS
setopt HIST_IGNORE_SPACE
setopt HIST_FIND_NO_DUPS
setopt HIST_SAVE_NO_DUPS

HISTFILE=~/.bash_history
HISTSIZE=1000
SAVEHIST=1000
setopt appendhistory

bindkey ^R history-incremental-search-backward 
bindkey ^S history-incremental-search-forward

source /usr/share/zsh-autosuggestions/zsh-autosuggestions.zsh

alias ll='ls -lh'
alias ls='ls -G'
alias vim='vi'

eval "$(starship init zsh)"
EOZSH

mkdir ~/.config
cat > ~/.config/starship.toml <<'EOSS'
"$schema" = 'https://starship.rs/config-schema.json'

# Inserts a blank line between shell prompts
add_newline = false

# left prompt
format = """$os$username\
$hostname\
$directory\
$character"""

# move the rest of the prompt to the right
right_format = """$all"""

# Replace the '❯' symbol in the prompt with '➜'
[character] # The name of the module we are configuring is 'character'
success_symbol = '[➜](bold green)' # The 'success_symbol' segment is being set to '➜' with the color 'bold green'

[cmd_duration]
disabled = true

[os]
disabled = false

[hostname]
format = '[$hostname]($style):'
style = 'bold yellow'

# Disable the package module, hiding it from the prompt completely
[package]
disabled = false

[username]
format = '[$user]($style)@'
style_root = 'bold green'
style_user = 'bold yellow'
EOSS
```
