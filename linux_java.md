# Update alternatives

Download Java Oracle

```
wget --no-cookies --no-check-certificate --header "Cookie: gpw_e24=http%3A%2F%2Fwww.oracle.com%2F; oraclelicense=accept-securebackup-cookie" "http://download.oracle.com/otn-pub/java/jdk/8u161-b12/2f38c3b165be4555a1fa6e98c45e0808/jdk-8u161-linux-x64.tar.gz"
```

Extract and move

```
tar -xzvf jdk-8u161-linux-x64.tar.gz
mv jdk1.8.0_161/ /opt/
```


```bash
update-alternatives --install /usr/bin/java java /opt/jdk1.8.0_161/bin/java 100
update-alternatives --install /usr/bin/javac javac /opt/jdk1.8.0_161/bin/javac 100
update-alternatives --config java
update-alternatives --config javac
```