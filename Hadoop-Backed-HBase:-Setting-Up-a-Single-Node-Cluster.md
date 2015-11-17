

### Prerequisites

* Before getting started, determine which versions of HBase and Hadoop you plan on running using the [Hadoop support matrix](http://hbase.apache.org/book.html#hadoop). Make sure you will be using versions that are compatible! 

* A server running some flavor of Linux

* Ensure you have the required installs by running:
  
  $ sudo apt-get install ssh
  $ sudo apt-get install rsync
 
* A version of Java supported by both your intended Hadoop and HBase installations. 

 
### Hadoop 

It is recommended to use a dedicated Hadoop user account for running Hadoop. While this is not required, it will help separate the Hadoop installation from other software applications and user accounts running on the same machine. If you would like to run Hadoop from a dedicated account:

    $ sudo addgroup hadoop
    $ sudo adduser --ingroup hadoop hduser

To access hduser:

    $ su - hduser 

##### SSH Configuration
Once you are logged on as your desired user, configure SSH access to localhost. Hadoop uses SSH manage nodes, which requires localhost access for Pseudo-Distributed Mode. To generate an ssh key for the current user, run:

    $ ssh-keygen -t rsa -P ""

When asked to enter a file in which to save the key, enter /home/<username>/.ssh/id_rsa. Using the generate key, enable SSH access to the local machine by running:

    $ cat /home/<username>/.ssh/id_rsa.pub >> /home/<username>/.ssh/authorized_keys

Test that your SSH has been configured correctly by running:

    $ ssh localhost

You should see a welcome message and not an authentication error. 

##### Hadoop Configuration
Download Hadoop from an [Apache Hadoop download mirror](http://www.apache.org/dyn/closer.cgi/hadoop/common/). Extract the tar.gz and update the following files:

<hadoop-home>/etc/hadoop/core-site.xml:

    <configuration>
        <property>
            <name>fs.defaultFS</name>
            <value>hdfs://localhost:9000</value>
        </property>
    </configuration>


<hadoop-home>/etc/hadoop/hdfs-site.xml:

    <configuration>
        <property>
            <name>dfs.replication</name>
            <value>1</value>
        </property>
    </configuration>

<hadoop-home>/etc/hadoop/hadoop-env.sh

    export JAVA_HOME=/path/to/java/install

The next step is necessary to avoid permission errors when you try to sync HBase with your Hadoop instance. You need to give the user/group (either administrator or hduser if you created one) permission for <hadoop-home>. Run:

    sudo chown -R user:group <hadoop-home> 


##### Running Hadoop
Before running the startup script, format the filesystem by running:

    $ ./{hadoop-home}/bin/hdfs namenode -format

Note that any time the configs are modified, the namenode will have to be formatted again. Start the NameNode and DataNode by running:

    $ ./{hadoop-home}/sbin/start-dfs.sh

To confirm startup:
* Navigate to http://{servername}:50070/ to ensure the administration page is up
* Navigate to http://tsgdemohbase1:50070/logs/ and check the following logs for errors:

      - *-datanode-{servername}.log
      - *-namenode-{servername).log
      - *-secondarynamenode-{servername}.log


Troubleshooting startup issues:
* Incompatible clusterIDs for the datanode (see [here](http://stackoverflow.com/questions/22316187/datanode-not-starts-correctly))
    
    ./{hadoop-home}/bin/hdfs namenode -format -clusterId {datanode CID-* copied from logs}

* For troubleshooting or additional information, visit the [Apache Hadoop Documentation](http://hadoop.apache.org/docs/) for your version of Hadoop.

### HBase
Once you have Hadoop started and have ensured no errors in the startup log, download a compatible version of [Apache HBase](http://www.apache.org/dyn/closer.lua/hbase/) and extract. Ensure that you are performing this installation and setup as the same user you installed Hadoop with.

For troubleshooting or additional information, visit the [Apache HBase documentation](http://hbase.apache.org/book.html)

##### HBase Configuration

Update the following files:

{hbase-home}/conf/hbase-env.sh

    export JAVA_HOME=/path/to/java/install

{hbase-home}/conf/hbase-site.xml

    <configuration>
        <property>
            <name>hbase.cluster.distributed</name>
            <value>true</value>
        </property>
        <property>
            <name>hbase.rootdir</name>
            <value>hdfs://localhost:9000/hbase</value>
        </property>
        <property>
            <name>hbase.zookeeper.property.dataDir</name>
            <value>/home/{user}/zookeeper</value>
        </property>
    </configuration>
    

* hbase.cluster.distributed tells HBase it is going to be backed by HDFS
* hbase.rootdir points to the filesystem in the standalone instance, but should be identical to fs.defaultFS configured in Hadoop
* Ensure that the dataDir is configured OUTSIDE of <hadoop-home>

##### Running HBase
Once those configurations are set, run:

    ./{hbase-home}/bin/start-hbase.sh


An HBase directory should be created in Hadoop. To confirm HBase has started correctly, run a filesystem check and confirm the following output:

    $ ./{hadoop-home}/bin/hadoop fs -ls /hbase
    Found 7 items
    drwxr-xr-x   - hbase users          0 2014-06-25 18:58 /hbase/.tmp
    drwxr-xr-x   - hbase users          0 2014-06-25 21:49 /hbase/WALs
    drwxr-xr-x   - hbase users          0 2014-06-25 18:48 /hbase/corrupt
    drwxr-xr-x   - hbase users          0 2014-06-25 18:58 /hbase/data
    -rw-r--r--   3 hbase users         42 2014-06-25 18:41 /hbase/hbase.id
    -rw-r--r--   3 hbase users          7 2014-06-25 18:41 /hbase/hbase.version
    drwxr-xr-x   - hbase users          0 2014-06-25 21:49 /hbase/oldWALs
 
Additionally, you can navigate to the Hadoop admin page and select "Utilities-->Browse the file system" from the header links.