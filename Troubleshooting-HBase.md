## Overview
The goal of this wiki entry is to provide an "if this, try that" style reference guide for developers working with HBase and Hadoop. There has so far been no Ultimate Troubleshooting Guide, and these suggestions have been rounded up from the depths forums, articles, and Stackoverflow. It is compiled from experience in hopes of saving time in the future. Please continue to expand as issues are encountered and resolved!

## General

## Server Reboots
This section covers issues encountered after server reboots. Generally, one should experience far fewer difficulties after a safe, deliberate reboot than after a "power outage" type scenario. 

### Zombie Zookeeper Tables

Symptoms: 
- You have just reformatted your hadoop namenode (aka you ran ./HADOOP_HOME/bin/hdfs namenode -format) and wiped away any tables you had for a clean slate.
- Attempting to recreate the table gives an error that the table exists. 
- Attempting to delete the table gives an error that the table does not exist.
- Running the OC setup environment script hangs forever.

Diagnosis:
 - Run Zookeeper client to confirm that Zookeeper is holding on the the tables that were deleted in HBase.
```
./hbase zkCli
ls /hbase table
```
 - Should show your non-existent tables in the list.

Cure:
Remove the zombie tables by callin
* Hadoop Safemode Enabled

Symptoms:
Diagnosis:
Cure:

* HBase Out of Memory