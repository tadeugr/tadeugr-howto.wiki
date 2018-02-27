Linux AWS - How to create swap
-----------

If you want more than 1024MB, edit count variable.

```
sudo /bin/dd if=/dev/zero of=/var/swap.0 bs=1M count=4096
sudo /sbin/mkswap /var/swap.0
sudo /sbin/swapon /var/swap.0
```

Add this line to /etc/fstab:

```
echo "/var/swap.1 swap swap defaults 0 0" >> /etc/fstab
```