# How to setup extra mouse buttons to perform custom actions

## Prerequisites

```
sudo apt install xbindkeys xdotool x11-utils
```

## Mouse configuration

Add the following content to ```~/.xbindkeysrc```. If the file does not exists, run ```xbindkeys -d > $HOME/.xbindkeysrc``` to generate a default configuration file.

```
"/opt/custom-mouse.sh copy"
   b:6
 
"/opt/custom-mouse.sh paste"
   b:7
```
### Script

Create the file ```/opt/custom-mouse.sh```

```
#!/bin/bash

# Get keys
# xev

# Restart
# killall xbindkeys && xbindkeys
 
wid=$(xdotool getactivewindow)
wClass=$(xprop -id $wid WM_CLASS | cut -d\" -f2)
action=$1

# @TODO enter key
#if [ "$action" == "enter" ]
#then
#  /usr/bin/xdotool key Return
#  exit 0
#fi
 
if [ "$wClass" == "gnome-terminal-server" ]
then

  if [ "$action" == "copy" ]
  then
    /usr/bin/xdotool key ctrl+shift+c
    exit 0
  fi
  
  if [ "$action" == "paste" ]
  then
    /usr/bin/xdotool key ctrl+shift+v
    exit 0
  fi
  
else  

  if [ "$action" == "copy" ]
  then
    /usr/bin/xdotool key ctrl+c
    exit 0
  fi
  
  if [ "$action" == "paste" ]
  then
    /usr/bin/xdotool key ctrl+v
    exit 0
  fi
  
fi
```

Give execution permission

```chmod +rx /opt/custom-mouse.sh```