# Bitnami Amazon EC2 Instanaces

https://bitnami.com/cloud/bitnami-applications-in-the-cloud

# Simple startup script
```bash

#!/bin/sh
set -e

export PATH=/sbin:/bin:/usr/sbin:/usr/bin:/usr/local/sbin:/usr/local/bin
export CHE_HOST_IP=$2

start(){
	if [ -z $CHE_HOST_IP ]
	then
		echo "\nERROR: CHE_HOST_IP not set\n"
		exit 1
	fi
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