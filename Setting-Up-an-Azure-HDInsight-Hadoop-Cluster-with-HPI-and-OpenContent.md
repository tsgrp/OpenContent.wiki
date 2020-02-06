## Set up storage account
Inside the Azure console, navigate to Storage accounts and click **Add** to create a new storage account. Name your account and modify the default settings as necessary.  Click **Review + create** to create storage account.
## Set up cluster in Azure console
Inside the Azure console, navigate to HDInsight Clusters and click **Add** to create a new cluster. Name your cluster, **select HBase as the cluster type**, and create login password. In the storage section of the setup, select the storage  account created above.  Make any other necessary changes to the cluster, and click **Review + create**. 
## Obtain relevant setup information about your cluster from Ambari
Once your cluster is made and deployed, you can access its dashboard under **Home>HDInsight clusters> *your cluster name***.  From here, you can click on the link beneath URL to open up the Ambari dashboard for the cluster. Once in the Ambari cluster, it is important to note the three ZooKeeper URLs which can be found under the ZooKeeper tab. These will be used to connect your Open Content and Solr instances. **Note: in some TSG documentation, these ZooKeeper URLs are sometimes refereed to as zk1,zk2,zk3**.
## Install and setup Solr
See the documentation for [Installing Solr](https://github.com/tsgrp/OpenContent/wiki/Solr-Installation) here.
## Configure OpenContent
The following is an example of OpenContent Configuration for HDInsight.
### hbase-site.xml
This file should be in ***project home*/classes**. It is important to specify the HBase root directory, the distributed status, the Zoo Keeper addresses, the Zoo Keeper data directory, and the Zoo Keeper parent along with other properties relevant to your project's HBase configuration.  As an example:
```
<configuration>
  <property>
    <name>hbase.rootdir</name>
    <!--mustbetheIPaddressoftheHadoopserver-->
    <value>/hbase</value>
  </property>
  <property>
    <name>hbase.cluster.distributed</name>
    <value>true</value>
  </property>

  <property>
    <name>hbase.zookeeper.quorum</name>
    <!--must be the dns of ALL of the Zookeeper servers in the cluster (comma separated) -->
    <value>zk1, zk2, zk3</value>
  </property>
  <property>
    <name>hbase.zookeeper.property.dataDir</name>
    <value>/hadoop/zookeeper</value>
  </property>
  <property>
    <name>zookeeper.znode.parent</name>
    <value>/hbase-unsecure</value>
  </property>
</configuration>
```

### override-placeholders.properties
Also found in your project's classes folder. Here specify the Solr Zoo Keeper hosts (same Zoo Keeper hosts as above) and their ports, the name of the Solr collection, the location of the hpi configs, the Solr url, and any other project properties needed. Here is an example:
```
solr.zkHosts=zk1:2181, zk2:2181, zk3:2181

#name of the solr collection created above to use for your index
solr.collection=hadoop

#location of the HPI configurations noted in the above HPI section
core.localConfigBase=/home/msu_cap/configs/
restConfigService.rootpath=/home/msu_cap/configs/

solr.solrUrl=http://localhost:8983/solr/hadoop
```
### project-bean-config.xml
### project-placeholders.properties

  