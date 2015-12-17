This scenario illustrates repairing the system keyspace and local table. Use as reference and adapt to your reality.

** Watchout ** 

Every command here may take a while depending on the database size, so take care to not loose the SSH connection (you can use tmux or screen);

== Diagnostics
Cassandra CQLSH stop working with "timeout" error for any command.

== Find the problem
Check /var/log/cassandra/system.log looking for similar information as follows:

ERROR [main] 2015-09-03 08:23:49,827 CassandraDaemon.java:550 - Exception encountered during startup
org.apache.cassandra.io.sstable.CorruptSSTableException: org.apache.cassandra.io.compress.CorruptBlockException: (/var/lib/cassandra/data/system/local-7ad54392bcdd35a684174e047860b377/system-local-ka-403-Data.db): corruption detected, chunk at 0 of length 141.

It means that occurred a CorruptSSTableException with CorruptBlockException in system keyspace on local table. 

== Fix the problem

= First attempt: nodetool scrub
If Cassandra process is running you can try execute the following command:

# nodetool scrub

Try use Cassandra normally.

= Second attempt: sstablescrub

Stop Cassandra process:

# service cassandra stop

** Watchout ** 

Do this ONLY if you have sufficient redundancy measures in place in your cluster (see important context above). It’s also a good idea to check the status of your apps (connection pools, reconnection handlers, etc.) and other nodes in the Cassandra cluster (load, logs, etc.) to make sure they’re able to handle this node going offline.

Run the offline version of nodetool scrub:

# sstablescrub system local

** Watchout** 

system local are keyspace and table name respectively that were found in /var/log/cassandra/system.log. Change according to your needs;

The sstablescrub system local command outputs the following information:

Pre-scrub sstables snapshotted into snapshot pre-scrub-1441280698058
Scrubbing SSTableReader(path='/var/lib/cassandra/data/system/local-7ad54392bcdd35a684174e047860b377/system-local-ka-403-Data.db') (156 bytes)
WARNING: Error reading row (stacktrace follows):
Retrying from row index; data is 149 bytes starting at 7
WARNING: Error reading row (stacktrace follows):
WARNING: Row starting at position 16 is unreadable; skipping to next
WARNING: Error reading row (stacktrace follows):
WARNING: Row starting at position 18 is unreadable; skipping to next
WARNING: Error reading row (stacktrace follows):
WARNING: Row starting at position 20 is unreadable; skipping to next
WARNING: Error reading row (stacktrace follows):
WARNING: Row starting at position 156 is unreadable; skipping to next
Scrub of SSTableReader(path='/var/lib/cassandra/data/system/local-7ad54392bcdd35a684174e047860b377/system-local-ka-403-Data.db') complete: 1 rows in new sstable and 0 empty (tombstoned) rows dropped
WARNING: Unable to recover 4 rows that were skipped.  You can attempt manual recovery from the pre-scrub snapshot.  You can also run nodetool repair to transfer the data from a healthy replica, if any
Scrubbing SSTableReader(path='/var/lib/cassandra/data/system/local-7ad54392bcdd35a684174e047860b377/system-local-ka-402-Data.db') (12532 bytes)
Scrub of SSTableReader(path='/var/lib/cassandra/data/system/local-7ad54392bcdd35a684174e047860b377/system-local-ka-402-Data.db') complete: 1 rows in new sstable and 0 empty (tombstoned) rows dropped

Also, the sstablescrub command change the SSTables files owner, so you need to restore the owner to Cassandra user:

# chown -R cassandra:cassandra /var/lib/cassandra/data/system/local-7ad54392bcdd35a684174e047860b377

** Watchout** 

Change the path according your needs.

Try to start Cassandra:

# service start cassandra

Run nodetool repair command:

# nodetool repair system local

** Watchout** 

Change the the keyspace and table name according to your needs.

Check the logs and if everything is OK.
Third attempt: delete corrupted files manually

Make sure you already got through Second attempt: sstablescrub.

Create a backup folder to store the corrupted files temporarily.

# mkdir /root/BKP

Move the corrupted files to backup folder:

# mv /var/lib/cassandra/data/system/local-7ad54392bcdd35a684174e047860b377/system-local-ka-40* /root/BKP/

** Watchout ** 

Change paths according to your needs;
The files you must move are all files that are in same level of snapshot folder, for example:

[root@localhost ~]# ll /var/lib/cassandra/data/system/local-7ad54392bcdd35a684174e047860b377/
total 76
drwxr-xr-x 3 cassandra cassandra   36 Sep  3 08:44 snapshots
-rw-r--r-- 1 cassandra cassandra   43 Sep  3 08:44 system-local-ka-404-CompressionInfo.db
-rw-r--r-- 1 cassandra cassandra   26 Sep  3 08:44 system-local-ka-404-Data.db
-rw-r--r-- 1 cassandra cassandra   10 Sep  3 08:44 system-local-ka-404-Digest.sha1
-rw-r--r-- 1 cassandra cassandra  176 Sep  3 08:44 system-local-ka-404-Filter.db
-rw-r--r-- 1 cassandra cassandra   19 Sep  3 08:44 system-local-ka-404-Index.db
-rw-r--r-- 1 cassandra cassandra 4438 Sep  3 08:44 system-local-ka-404-Statistics.db
-rw-r--r-- 1 cassandra cassandra   83 Sep  3 08:44 system-local-ka-404-Summary.db
-rw-r--r-- 1 cassandra cassandra   91 Sep  3 08:44 system-local-ka-404-TOC.txt
-rw-r--r-- 1 cassandra cassandra   43 Sep  3 08:44 system-local-ka-405-CompressionInfo.db
-rw-r--r-- 1 cassandra cassandra 5793 Sep  3 08:44 system-local-ka-405-Data.db
-rw-r--r-- 1 cassandra cassandra   10 Sep  3 08:44 system-local-ka-405-Digest.sha1
-rw-r--r-- 1 cassandra cassandra  176 Sep  3 08:44 system-local-ka-405-Filter.db
-rw-r--r-- 1 cassandra cassandra   19 Sep  3 08:44 system-local-ka-405-Index.db
-rw-r--r-- 1 cassandra cassandra 4454 Sep  3 08:44 system-local-ka-405-Statistics.db
-rw-r--r-- 1 cassandra cassandra   83 Sep  3 08:44 system-local-ka-405-Summary.db
-rw-r--r-- 1 cassandra cassandra   91 Sep  3 08:44 system-local-ka-405-TOC.txt

Try to start Cassandra:

# service start cassandra

Run nodetool repair command:

# nodetool repair system local

== References
https://engineering.gosquared.com/dealing-corrupt-sstable-cassandra

http://docs.datastax.com/en/cassandra/1.2/cassandra/tools/toolsSSTableScrub_t.html

http://docs.datastax.com/en/cassandra/1.2/cassandra/tools/toolsNodetool_r.html

https://issues.apache.org/jira/browse/CASSANDRA-8330
