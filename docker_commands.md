# Connect to a container bash
```php
docker exec -it 7898bb45167a /bin/bash
```

# Solve WARNING: Your kernel does not support cgroup swap limit.

Edit /etc/default/grub:
```bash
GRUB_CMDLINE_LINUX_DEFAULT="console=tty1 console=ttyS0 cgroup_enable=memory swapaccount=1"
GRUB_CMDLINE_LINUX="cgroup_enable=memory swapaccount=1"
```

Run
```bash
update-grub
reboot
```