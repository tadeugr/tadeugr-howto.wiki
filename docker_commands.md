# Install Ubuntu 16
```bash
apt-get update
apt-get -y install apt-transport-https ca-certificates
apt-key adv --keyserver hkp://p80.pool.sks-keyservers.net:80 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D
echo "deb https://apt.dockerproject.org/repo ubuntu-xenial main" > /etc/apt/sources.list.d/docker.list
apt-get update
apt-cache policy docker-engine
apt-get -y install linux-image-extra-$(uname -r) linux-image-extra-virtual
apt-get update
apt-get -y install docker-engine
```

Tutorial: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-16-04

# Post-install

Run docker without sudo

```
sudo groupadd docker
sudo usermod -aG docker $USER
```

Logout and login.

```bash
reboot
```
# Install LAMP with persistent mysql

```
mkdir my_lamp_docker
cd my_lamp_docker
mkdir app
mkdir mysql
sudo docker run -i -t -p "80:80" -v ${PWD}/app:/app -v ${PWD}/mysql:/var/lib/mysql mattrayner/lamp:latest
```

# Connect to a container bash
```php
docker exec -it 7898bb45167a /bin/bash
```
# List volumes
```bash
docker inspect -f '{{ .Mounts }}'  $(docker ps -a -q)
docker inspect -f '{{ .Mounts }}' CONTAINER_ID
```

# List full commands
```bash
docker inspect  -f "{{.Name}} {{.Config.Cmd}}" $(docker ps -a -q)
docker inspect  -f "{{.Name}} {{.Config.Cmd}}" CONTAINER_ID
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

# List all IPs and names

```bash
docker ps -q | xargs -n 1 docker inspect --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}} {{ .Name }}' | sed 's/ \// /'
```