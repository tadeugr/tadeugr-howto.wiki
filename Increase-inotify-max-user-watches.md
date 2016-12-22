Edit /etc/sysctl.conf and add:
```
fs.inotify.max_user_watches=524288
```
```
# reboot
```

To set it temporarily:
```
sudo sysctl fs.inotify.max_user_watches=524288
``` 