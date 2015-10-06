How to create swap in an AWS Linux server
-----------

If you want more than 1024MB, edit count variable.

```
# sudo /bin/dd if=/dev/zero of=/var/swap.1 bs=1M count=1024
# sudo /sbin/mkswap /var/swap.1
# sudo /sbin/swapon /var/swap.1
```

Add this line to /etc/fstab:

```
/var/swap.1 swap swap defaults 0 0
```