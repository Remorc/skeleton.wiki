Make sure you are using zsh
```
chsh -s $(which zsh)
```

Install OH My Zsh
```
sh -c "$(curl -fsSL https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"
```

Create my theme
```
cat << EOF > ~/.oh-my-zsh/themes/cromer.zsh-theme
PROMPT="%{$fg[cyan]%}%*%{$fg[reset_color]%}"
PROMPT+=' %{$fg[yellow]%}%c%{$reset_color%} $(git_super_status)'
PROMPT+=" %(?:%{$fg_bold[green]%}➜ :%{$fg_bold[red]%}➜ ) %{$reset_color%}"
EOF
```
ZSH_THEME="cromer"
Update `~/.zshrc`

source ~/zsh-git-prompt/zshrc.sh