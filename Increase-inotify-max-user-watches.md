Edit /etc/sysctl.conf and add:
```
fs.inotify.max_user_watches=524288
```
```
# reboot
```