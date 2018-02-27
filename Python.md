# Install python 2.7 in Ubuntu 16

```
apt install python2.7 python2.7-dev
ll /usr/bin/python*
sudo update-alternatives --install /usr/bin/python python /usr/bin/python2.7 1
sudo update-alternatives --install /usr/bin/python python /usr/bin/python3.5 2
sudo update-alternatives --config python
```

