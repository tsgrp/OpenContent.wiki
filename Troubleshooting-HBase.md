### Overview
The goal of this wiki entry is to provide an "if this, try that" style reference guide for developers working with HBase and Hadoop. There has so far been no Ultimate Troubleshooting Guide, and these suggestions have been rounded up from the depths forums, articles, and Stackoverflow. It is compiled from experience in hopes of saving time in the future. Please continue to expand as issues are encountered and resolved!

### General
- Java/Tomcat incompatibilities?

### Server Reboots
This section covers issues encountered after server reboots. Generally, one should experience far fewer difficulties after a safe, deliberate reboot than after a "power outage" type scenario. The most severe issues happen after the entire cluster is taken down. 

**Zombie Zookeeper Tables**

Symptoms: 
- You have just reformatted your hadoop namenode (aka you ran ./HADOOP_HOME/bin/hdfs namenode -format) and wiped away any tables you had for a clean slate.
- Attempting to recreate the table gives an error that the table exists. 
- Attempting to delete the table gives an error that the table does not exist.
- Running the OC setup environment script hangs forever.

Diagnosis:
 - Run Zookeeper client to confirm that Zookeeper is holding on the the tables that were deleted in HBase.
```
./hbase zkCli
> ls /hbase/table
```
 - Should show your non-existent tables in the list.

Cure:
Remove the zombie tables by calling "rmr" while still in the Zookeeper client.
```
> rmr /hbase/table/TABLE_NAME
```
Don't worry about removing the meta tables - they will resolve themselves. For more information [click here](http://arnon.me/2013/01/killing-hbase-zombie-table/).



**Messed up Namenode**

Symptoms:

- Running "jps" after Hadoop startup shows the NameNode hasn't started up
```
> jps
5961 Jps
5014 DataNode
5288 SecondaryNameNode
```

Confirmation:

- The hadoop-{user}-namenode-{SEVER}1.log shows the following stacktrace:
```
org.apache.hadoop.hdfs.server.common.InconsistentFSStateException: Directory /tmp/hadoop-hduser/dfs/name is in an inconsistent state: storage directory does not exist or is not accessible.
        at org.apache.hadoop.hdfs.server.namenode.FSImage.recoverStorageDirs(FSImage.java:314)
        at org.apache.hadoop.hdfs.server.namenode.FSImage.recoverTransitionRead(FSImage.java:202)
        at org.apache.hadoop.hdfs.server.namenode.FSNamesystem.loadFSImage(FSNamesystem.java:1022)
        at org.apache.hadoop.hdfs.server.namenode.FSNamesystem.loadFromDisk(FSNamesystem.java:741)
        at org.apache.hadoop.hdfs.server.namenode.NameNode.loadNamesystem(NameNode.java:538)
        at org.apache.hadoop.hdfs.server.namenode.NameNode.initialize(NameNode.java:597)
        at org.apache.hadoop.hdfs.server.namenode.NameNode.<init>(NameNode.java:764)
        at org.apache.hadoop.hdfs.server.namenode.NameNode.<init>(NameNode.java:748)
        at org.apache.hadoop.hdfs.server.namenode.NameNode.createNameNode(NameNode.java:1441)
        at org.apache.hadoop.hdfs.server.namenode.NameNode.main(NameNode.java:1507)
2015-12-21 12:49:48,340 INFO org.mortbay.log: Stopped HttpServer2$SelectChannelConnectorWithSafeStartup@0.0.0.0:50070
2015-12-21 12:49:48,341 INFO org.apache.hadoop.metrics2.impl.MetricsSystemImpl: Stopping NameNode metrics system...
2015-12-21 12:49:48,341 INFO org.apache.hadoop.metrics2.impl.MetricsSystemImpl: NameNode metrics system stopped.
2015-12-21 12:49:48,341 INFO org.apache.hadoop.metrics2.impl.MetricsSystemImpl: NameNode metrics system shutdown complete.
2015-12-21 12:49:48,341 FATAL org.apache.hadoop.hdfs.server.namenode.NameNode: Failed to start namenode.
org.apache.hadoop.hdfs.server.common.InconsistentFSStateException: Directory /tmp/hadoop-hduser/dfs/name is in an inconsistent state: storage directory does not exist or is not accessible.
        at org.apache.hadoop.hdfs.server.namenode.FSImage.recoverStorageDirs(FSImage.java:314)
        at org.apache.hadoop.hdfs.server.namenode.FSImage.recoverTransitionRead(FSImage.java:202)
        at org.apache.hadoop.hdfs.server.namenode.FSNamesystem.loadFSImage(FSNamesystem.java:1022)
        at org.apache.hadoop.hdfs.server.namenode.FSNamesystem.loadFromDisk(FSNamesystem.java:741)
        at org.apache.hadoop.hdfs.server.namenode.NameNode.loadNamesystem(NameNode.java:538)
        at org.apache.hadoop.hdfs.server.namenode.NameNode.initialize(NameNode.java:597)
        at org.apache.hadoop.hdfs.server.namenode.NameNode.<init>(NameNode.java:764)
        at org.apache.hadoop.hdfs.server.namenode.NameNode.<init>(NameNode.java:748)
        at org.apache.hadoop.hdfs.server.namenode.NameNode.createNameNode(NameNode.java:1441)
        at org.apache.hadoop.hdfs.server.namenode.NameNode.main(NameNode.java:1507)
2015-12-21 12:49:48,343 INFO org.apache.hadoop.util.ExitUtil: Exiting with status 1
2015-12-21 12:49:48,344 INFO org.apache.hadoop.hdfs.server.namenode.NameNode: SHUTDOWN_MSG:
/************************************************************
SHUTDOWN_MSG: Shutting down NameNode at TSGDEMOHBASE1/216.80.51.12
************************************************************/
(END)
```

Cure:



**Hadoop Safemode Enabled**

Symptoms: 
- OC Hangs somewhere in the Spring Bean init
- Hadoop and HBase all start according to output of "jsp"
```
> jps
8601 HRegionServer
13624 Jps
6130 DataNode
8441 HQuorumPeer
5876 NameNode
8504 HMaster
6414 SecondaryNameNode
9569 Bootstrap
```
- Can hit the Hadoop admin page
- HBase shell commands hang forever (for example, scanning or describing a table you know exists)

Diagnosis: 

Tail the hbase logs. Either your regionserver or hmaster logs should be throwing a SafeModeException.

Cure: 

- ** If you have data you care about: **
- ** If you DO NOT have data you care about: **

```
> ./hdfs dfsadmin -safemode leave
```
For more information, [click here](http://stackoverflow.com/questions/15803266/name-node-is-in-safe-mode-not-able-to-leave).

Restart HBase. You should be able to examine tables in the shell.


** HBase Out of Memory **

** Multi-Node Hadoop **
Symptoms: 

curl hadoop-master:8020 : Connection Refused

Diagnosis: 

For the HDFS filesystem to be exposed to other Hadoop nodes, the /etc/hosts file must look something like this:

```
72.17.0.2       zookeeper
172.17.0.9      slave
172.17.0.7      master
```

*NOTE:* even when on the master Hadoop machine, master must point to the fully qualified machine, NOT localhost. 

Now when running ./sbin/start-dfs.sh the dashboard should look like this:

TODO: add datanodes snapshot