# Swap

```bash
mkdir /var/swap
sudo /bin/dd if=/dev/zero of=/var/swap/swap.1 bs=1M count=4096
sudo /sbin/mkswap /var/swap/swap.1
sudo /sbin/swapon /var/swap/swap.1
echo "/var/swap/swap.1 swap swap defaults 0 0" >> /etc/fstab
```