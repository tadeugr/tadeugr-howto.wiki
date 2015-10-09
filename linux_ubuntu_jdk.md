Linux - How to install Oracle/Sun JDK
-----------

This is a sample with JDK 7.

First, download the JDK tar.gz package from http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html

Extract the downloaded package
-----------
```
# tar -xzvf jdk-7u79-linux-x64.tar.gz
```

Move the JDK folder to /opt/
-----------
```
# mv jdk1.7.0_79 /opt/
```

Install alternatives
-----------
```
# sudo update-alternatives --install /usr/bin/java java /opt/jdk1.7.0_79/bin/java 100
# sudo update-alternatives --install /usr/bin/javac javac /opt/jdk1.7.0_79/bin/javac 100
# sudo update-alternatives --install /usr/bin/jcontrol jcontrol /opt/jdk1.7.0_79/bin/jcontrol 100
# sudo update-alternatives --install /usr/bin/jexec jexec /opt/jdk1.7.0_79/jre/lib/jexec 100
```

Make it default
-----------
```
# sudo update-alternatives --config java
# sudo update-alternatives --config javac
# sudo update-alternatives --config jcontrol
# sudo update-alternatives --config jexec
```