```bash
#color prompt
green="\e[1;32m";
yellow="\e[1;33m";
red="\e[1;31m";
cyan="\e[1;36m";
white="\e[1;37m";
norm="\e[0m";

export GIT_PS1_SHOWDIRTYSTATE=yes
export GIT_PS1_SHOWSTASHSTATE=yes
export GIT_PS1_SHOWUNTRACKEDFILES=yes
gitBranch='$(__git_ps1 "(%s)")'

export PS1="\[$cyan\]\t \[$green\]\u \[$yellow\]\w \[$white\]$gitBranch\n\[$red\]$\[$norm\] "
```



Alternate:
```
#color prompt
green="\e[1;32m";
yellow="\e[1;33m";
red="\e[1;31m";
cyan="\e[1;36m";
white="\e[1;37m";
norm="\e[0m";
export GIT_PS1_SHOWDIRTYSTATE=yes
export GIT_PS1_SHOWSTASHSTATE=yes
export GIT_PS1_SHOWUNTRACKEDFILES=yes
gitBranch='$(__git_ps1 "(%s)")'
export PS1="\[$cyan\]\t \[$green\]\u \[$yellow\]\w \[$white\]$gitBranch\[$norm\] "
```