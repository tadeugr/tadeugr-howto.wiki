Add this to your .bashrc file:
```
set-title(){
  ORIG=$PS1
  TITLE="\e]2;$@\a"
  PS1=${ORIG}${TITLE}
}
```

Then, open a new terminal and run:
```
set-title "MY TITLE"
```