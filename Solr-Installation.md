##Installing Solr

Solr is the fulltext index used by HPI/OpenContent to allow for fast attribute and fulltext searching of all of the content in your Hadoop or standalone Solr repository. 

In an HBase environment, it is recommended that this server be separate from your HBase servers in a production environment, but can safely be co-located with your application server (OpenContent/HPI Tomcat) in small environments. 

In a standalone Solr environment, it is recommended to install Solr on a separate server from your OpenContent server.

It is also possible to deploy Solr on more than one server to replicate and/or shard your index. This guide will install a single node and single shard of Solr.

##Installing Solr

There are various ways to install/run solr, so pick one of the options that apply to your OS:

###(Linux Option 1) Install a single Solr instance (no SolrCloud) as a Service on Linux:

```
wget http://archive.apache.org/dist/lucene/solr/5.5.3/solr-5.5.3.tgz
tar xzf solr-5.5.3.tgz solr-5.5.3/bin/install_solr_service.sh --strip-components=2
sudo bash ./install_solr_service.sh solr-5.5.3.tgz
```

This will start a install Solr as a service and start it with no collections. 

###(Linux Option 2) Install Solr on Linux and run 'on-demand' as a Standalone SolrCloud cluster with an Embedded Zookeeper
This will simply explode Solr somewhere and start it in "SolrCloud" mode with an embedded Zookeeper instance for testing purposes (not recommended for production).

1. Download http://archive.apache.org/dist/lucene/solr/5.5.3/solr-5.5.3.tgz
1. Extract somewhere on your filesystem (Ex: /opt/solr-5.5.3)
1. Navigate to the bin directory (Ex: /opt/solr-5.5.3/bin)
1. Run the command: `solr -e cloud`
1. When prompted select: number of nodes, port (default 8983), shards, replicas/shard, configs (default basic_configs) 

**NOTE**: You will be forced to make a collection during this process, you may delete this collection after the installation is complete.


###(Windows Option 1) Install Solr on Windows and run 'on-demand'

1. Download http://archive.apache.org/dist/lucene/solr/5.5.3/solr-5.5.3.zip
1. Extract somewhere on your filesystem (Ex: C:\Apache\solr-5.5.3)
1. Open a command prompt to \solr-5.5.3\bin, and run: `solr start` to start a solr server running on port 8983

##Installing our 'collection' to Solr
Once the Solr instance is up and running (regardless of if it is standalone, SolrCloud Embedded, SolrCloud External Zookeeper), run the following command to create a collection (using TSG's tuned schema for performance and full-text search configurations). Note, it is best practice to spin up all of the members of a SolrCloud instance prior to installing the collection as it will balance the replicas/shards in the most efficient manner if all instances are up when the collection is installed. TSG's solr-core-sample configurations should be copied somewhere on the Solr server that is accessible for the script to copy from and the path updated in the below command. NOTE: **On Linux, be sure you run this command as the 'solr' user** that is created by the startup script as other users will not have permissions.

###Linux
Navigate to the solr install directory (Linux default: /opt/solr/bin)

```sudo su - solr``` _to 'switch users' and become the solr user_ (Skip this step if you installed Solr as run on-demand)

```solr create -c hadoop -d /home/ubuntu/solr-core-sample``` 

Note: if you are running a SolrCloud instance, and want to use replication/sharding, you will run the following, which will force a replicationFactor of 2 in your SolrCloud instance: ```solr create -c hadoop -d /home/ubuntu/solr-core-sample -rf 2``` 

```logout``` _to return to your existing user_

###Windows
```solr create -c hadoop -d C:\dev\HPI\hpiTrunk\demo-setup\solr\solr-core\solr-core-sample```

This will copy the schema into Solr and create a collection named hadoop on the Solr server that is ready to be used to index your data created through OpenContent.


##Advanced Solr Installation Settings

###Install an external Zookeeper Cluster
Use this in a production environment that you would like to have three external zookeepers that run your SolrCloud cluster:

1. Download Zookeeper from https://zookeeper.apache.org/releases.html
1. Extract somewhere on your filesystem (Ex: /opt/zookeeper-3.4.9)
1. Navigate to the configdirectory (Ex: /opt/zookeeper-3.4.9/conf)
1. Create a text file named zoo.cfg in this folder with the following:
    ```dataDir=/var/lib/zookeeperdata/1
    clientPort=2181
    initLimit=5
    syncLimit=2
    server.1=serverIp1:2888:3888
    server.2=serverIp2:2888:3888
    server.3=serverIp3:2888:3888
```
Where server.x is the IP address of each server in your zookeeper quorum.

1. Navigate to the bin directory (Ex: /opt/zookeeper-3.4.9/bin)
1. Start the Zookeeper Instances by running the command:
`./zkServer.sh start`
1. Rinse and repeat for each server in the quorum


###Starting a Solr cloud member
This will start a SolrCloud member server as a member of a SolrCloud formation (rather than running a standalone instance of Solr with its own collections) with an external Zookeeper:
(make sure to substitute in the hostnames/ips of all of the zookeeper instances in your external Zookeeper cluster):
```shell
./bin/solr start -c -z zookeeperl:2181,zookeeper2:2181,zookeeperN:2181
```
Once you have started all SolrCloud members, run the "Installing our 'collection' to Solr" script steps to create your Solr collection.
