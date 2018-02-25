# How to setup extra mouse buttons to perform custom actions

## Prerequisites

```
sudo apt install xbindkeys xdotool x11-utils
```

## Detect your keys

Run

```xev```

Each button you click will be displayed in the console.

For example:

```
ButtonPress event, serial 38, synthetic NO, window 0x2c00001,
    root 0xf6, subw 0x0, time 2419185, (148,14), root:(733,313),
    state 0x10, button 1, same_screen YES
```

## Mouse configuration

Add the following content in the end of ```~/.xbindkeysrc```. If the file does not exists, run ```xbindkeys -d > $HOME/.xbindkeysrc``` to generate a default configuration file.

```
"/opt/custom-mouse.sh copy"
   b:9 + Release
 
"/opt/custom-mouse.sh paste"
   b:8 + Release
```
The syntax is:

```
"/opt/custom-mouse.sh paste" -----> command
   b:9 + Release             -----> button number
```

After every chance you make in this file you have to restart xbindkeys running:

```killall xbindkeys && xbindkeys```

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

## References

https://thecodecentral.com/2013/03/04/use-mouse-buttons-to-perform-copy-paste-in-linux-updated

https://thecodecentral.com/2012/07/27/use-mouse-buttons-to-perform-copy-paste-in-ubuntu#header-1