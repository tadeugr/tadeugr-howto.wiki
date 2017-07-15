# Execute basic installation
[http://www.hostingadvice.com/how-to/install-varnish-apache-ubuntu/](http://www.hostingadvice.com/how-to/install-varnish-apache-ubuntu/)

# Fix debian systemd
```
mkdir -p /etc/systemd/system/varnish.service.d
```

```
cp /lib/systemd/system/varnish.service /etc/systemd/system/varnish.service.d/customexec.conf
```

**OR create file with following content**

```
[Service]
ExecStart=
ExecStart=/usr/sbin/varnishd -j unix,user=vcache -F -a :80 -T localhost:6082 -f /etc/varnish/default.vcl -S /etc/varnish/secret -s malloc,1G
```

# Restart services
```
systemctl daemon-reload
systemctl restart varnish.service
```