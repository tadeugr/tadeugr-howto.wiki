#Linux AWS - How to create swap

```
sudo /bin/dd if=/dev/zero of=/var/swap.0 bs=1M count=4096
sudo /sbin/mkswap /var/swap.0
sudo /sbin/swapon /var/swap.0
echo "/var/swap.0 swap swap defaults 0 0" >> /etc/fstab
```
