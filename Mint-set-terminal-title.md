Add this to your .bashrc file:
```
function set-terminal-title() {
  if [[ -z "$ORIG" ]]; then
    ORIG=$PS1
  fi
  TITLE="\[\e]2;$*\a\]"
  PS1=${ORIG}${TITLE}
}

```

Then, open a new terminal and run:
```
set-terminal-title "MY TITLE"
```