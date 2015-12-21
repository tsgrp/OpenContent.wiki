### Overview
The goal of this wiki entry is to provide an "if this, try that" style reference guide for developers working with HBase and Hadoop. There has so far been no Ultimate Troubleshooting Guide, and these suggestions have been rounded up from the depths forums, articles, and Stackoverflow. It is compiled from experience in hopes of saving time in the future. Please continue to expand as issues are encountered and resolved!

### General
- Java/Tomcat incompatibilities?

### Server Reboots
This section covers issues encountered after server reboots. Generally, one should experience far fewer difficulties after a safe, deliberate reboot than after a "power outage" type scenario. 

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
> ls /hbase table
```
 - Should show your non-existent tables in the list.

Cure:
Remove the zombie tables by calling "rmr" while still in the Zookeeper client.
```
> rmr /hbase/table/TABLE_NAME
```
Don't worry about removing the meta tables - they will resolve themselves. For more information [click here](http://arnon.me/2013/01/killing-hbase-zombie-table/).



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
Navigate to HADOOP_HOME/bin and run:

```
> ./hdfs dfsadmin -safemode leave
```
For more information, [click here](http://stackoverflow.com/questions/15803266/name-node-is-in-safe-mode-not-able-to-leave).

Restart HBase. You should be able to examine tables in the shell.


** HBase Out of Memory **