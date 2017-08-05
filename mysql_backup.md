```
#!/bin/bash
 
USER="USER"
PASSWORD="PWD123"
OUTPUT="/home/backup"
EXT="tar.bz2"
DELETE_OLD_DAYS=10
NOW=$(date +%Y-%m-%d__%H-%M)
PREFIX="${NOW}-mysql-"

echo ""
echo "START"
echo ""

databases=`mysql --user=$USER --password=$PASSWORD -e "SHOW DATABASES;" | tr -d "| " | grep -v Database`
 
for db in $databases; do
    if [[ "$db" != "information_schema" ]] && [[ "$db" != "performance_schema" ]] && [[ "$db" != _* ]] ; then
		echo ""
		echo "Dumping database: $db"
		echo ""
        
        dump=$OUTPUT/${PREFIX}-${db}.sql
        mysqldump --force --opt --user=$USER --password=$PASSWORD --databases $db > $dump
        tar -cjf ${dump}.${EXT} $dump
        rm $dump
    fi
done

echo ""
echo "END DUMP"
echo ""

find ${OUTPUT} -iname "${PREFIX}*${EXT}" -mtime +${DELETE_OLD_DAYS} -exec rm {} \;

echo ""
echo "END"
echo ""

```