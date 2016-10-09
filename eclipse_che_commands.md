# Install
```bash
curl -sL https://raw.githubusercontent.com/eclipse/che/master/che.sh > /usr/local/bin/che
chmod +x /usr/local/bin/che
```

# Bitnami Amazon EC2 Instanaces

https://bitnami.com/cloud/bitnami-applications-in-the-cloud

# Simple startup script
```bash
#!/bin/sh
set -e

export PATH=/sbin:/bin:/usr/sbin:/usr/bin:/usr/local/sbin:/usr/local/bin
CHE_HOST_IP=$2
if [ -z $CHE_HOST_IP ]
then
    CHE_HOST_IP=$(dig +short myip.opendns.com @resolver1.opendns.com)
fi
export CHE_HOST_IP

start(){
    che start
}

stop(){
    che stop
}

case "$1" in
    start)
        start
        ;;

    stop)
        stop
        ;;

    restart)
        stop
        sleep 3
        start
        ;;

    *)
        echo "Usage: service che {start|stop}"
        exit 1
        ;;
esac
```