This guide overviews how to set up a standalone HBase instance running against a local Ubuntu filesystem. Note that this is not an appropriate configuration for a production instance. It covers setup, configuration, and using the HBase shell. For additional information, see http://hbase.apache.org/book.html.


### Downloads
Download HBase tar from http://apache.spinellicreations.com/hbase/stable/hbase-0.98.10-hadoop2-bin.tar.gz
If that url is broken, try a mirror from http://www.apache.org/dyn/closer.cgi/hbase/

If you are connecting to a remote machine, Use WinSCP or FileZilla to move the downloaded file from your system to _/home/{username}_. 
Extract the tar.gz, navigate to the directory containing hbase-{version}-hadoop2-bin.tar.gz and run the following command:

    tar -zxvf hbase-{version}-hadoop2-bin.tar.gz

### Required Resources
Java 6 or higher is required to run HBase. **Note that if you are going to be using HBase with OpenContent, java 7 or higher is required because of Solr indexing**. Ensure you have a supported version of Java installed by running:

    java -version

### Configuration
For HBase 0.98.5 and later, you are required to set the JAVA_HOME environment variable before starting HBase. Prior to 0.98.5, HBase attempted to detect the location of Java if the variables was not set. Open _hbase-{version}-hadoop2/conf/hbase-env.sh_ and uncomment the line starting with `export JAVA_HOME`.

Edit _conf/hbase-site.xml_, which is the main HBase configuration file. At this time, you only need to specify the directory on the local filesystem where HBase and Zookeeper write data. The following configuration will store HBase’s data in the hbase directory, in the home directory of the user called testuser. Paste the <property> tags beneath the <configuration> tags, which should be empty in a new HBase install.
```xml
<configuration>
  <property>
    <name>hbase.rootdir</name>
    <value>file:///home/{username}/hbase-{version}</value>
  </property>
  <property>
    <name>hbase.master</name>
    <value>{hostname}:60000</value>
  </property>
  <property>
    <name>hbase.master.port</name>
    <value>60000</value>
  </property>
  <property>
    <name>hbase.zookeeper.property.dataDir</name>
    <value>/home/{username}/hbase-{version}/zookeeper</value>
  </property>
  <property>
    <name>hbase.zookeeper.property.clientPort</name>
    <value>{port}</value>
  </property>
  <property>
    <name>hbase.zookeeper.quorum</name>
    <value>{hostname},{hostname}:{port}</value>
  </property>
</configuration>
```

Additionally, you may need to modify your local network settings. Use sudo to open /etc/hosts in your editor of choice. You should see a setup like this:
```
127.0.0.1 localhost
127.0.0.1 {hostname}


# The following lines are desirable for IPv6 capable hosts
::1     ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
```

Update {hostname} to be at a different IP than localhost as follows:
```
127.0.0.1 localhost
127.0.1.1 {hostname}
```

### Running HBase
Run the startup script. Sudo is necessary because of the creation/deletion of temporary folders.
    sudo {hbase-home}/bin/start-hbase.sh
If the startup was successful, a message is logged to standard output showing that HBase started successfully. To confirm, run:
    ps -af | grep hbase
or check the status at http://{install-machine}:60010 (60010 is the default port for the Master web UI). If an error occurred during startup, check the logs in _{hbase-home}/logs_ for more information.

To shutdown HBase, run 
   sudo {hbase-home}/bin/stop-hbase.sh
If you update any configurations, you must stop and restart HBase for the changes to take effect.


### Running HBase on VirtualBox
After following the above procedure in your virtual environment, configure the network settings to allow communication to and from HBase. 
