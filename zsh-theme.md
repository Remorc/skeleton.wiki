## Make sure you are using zsh
```
chsh -s $(which zsh)
```

## Install OH My Zsh
```
sh -c "$(curl -fsSL https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"
```

## Clone my zsh-git-prompt
```
git clone git@github.com:Remorc/zsh-git-prompt.git
```
-OR-
```
git clone https://github.com/Remorc/zsh-git-prompt.git
```


## Create my theme
```
cat << EOF > ~/.oh-my-zsh/themes/cromer.zsh-theme
PROMPT="%{$fg[cyan]%}%*%{$fg[reset_color]%}"
PROMPT+=' %{$fg[yellow]%}%c%{$reset_color%} $(git_super_status)'
PROMPT+=" %(?:%{$fg_bold[green]%}➜ :%{$fg_bold[red]%}➜ ) %{$reset_color%}"
EOF
```
 
## Add these to `~/.zshrc`
ZSH_THEME="cromer"

source ~/zsh-git-prompt/zshrc.sh