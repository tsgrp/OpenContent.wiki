### Ambari 

Ambari is the tool provided by the Hadoop community to ease the installation/configuration of a hadoop cluster. It greatly simplifies the installation of Hadoop. Ambari must be installed on ONE machine in your cluster FIRST. It serves as the "management" tool for setting up and configuring the rest of your cluster.

Run the following commands to download Ambari and install it onto your machine:

```shell
cd /etc/apt/sources.list.d
sudo wget http://public-repo-1.hortonworks.com/ambari/ubuntu14/2.x/updates/2.2.2.0/ambari.list
sudo apt-key adv --recv-keys --keyserver keyserver.ubuntu.com B9733A7A07513CAD
sudo apt-get update
sudo apt-get install ambari-server
sudo ambari-server setup
sudo ambari-server start
```
This will complete the installation of Ambari onto your Ambari server. The remainder of this install guide uses the Ambari GUI to install the individual Hadoop/HDFS/HBase components onto the individual servers in your cluster.

#### Setting up your Hadoop/HBase Cluster
Visit the Ambari Web GUI at http://ambariserverip:8080

Walk through the guide for setting up your Cluster. Once the install is complete, ensure that you are seeing a healthy Ambari dashboard status for your HDFS and HBase services.

Some Helpful Tips:

1. TSG's OpenContent/HPI solution requires ONLY the following services to be installed:
    - HDFS
    - HBase
    - Zookeeper

1. TSG recommends that the NameNode and HBase Master be co-located on the same server. 
1. TSG recommends that the DataNode and Region Servers be co-located (but not shared with the NameNode/Master) and deployed with at least two sets so that data is always backed up on more than one machine.


### Installing Solr
Solr is the fulltext index used by HPI/OpenContent to allow for fast attribute and fulltext searching of all of the content in your Hadoop repository. Solr must be installed on a server in your cluster for HPI/OpenContent to function. It is recommended that this server be separate from your HBase servers in a production environment, but can safely be co-located with your application server in small environments. It is also possible to deploy Solr on more than one server to replicate and/or shard your index. This guide will install a single node and single shard of Solr.

Solr can be downloaded and installed in two simple commands:
```shell
wget http://apache.cs.utah.edu/lucene/solr/5.5.2/solr-5.5.2.tgz
tar zxvf solr-5.5.2.tgz
```

Once extracted to the location you would like Solr installed to, run the following (making sure to substitute in the hostnames/ips of all of the zookeeper instances in your cluster):
```shell
./bin/solr start -c -z zookeeperl:2181,zookeeper2:2181,zookeeperN:2181
```

This will start a Solr with no collections and register it against your zookeeper ensemble. Once the Solr instance is up and running, run the following command to create a collection (using TSG's tuned schema for performance and full-text search configurations). TSG's `solr-core-sample` configurations should be copied somewhere on the Solr server and the path updated in the below command.

```shell
solr create -c hadoop \home\ubuntu\solr-core-sample
```

This will create a collection named `hadoop` on the Solr server that is ready to be used to index your Hadoop data created through OpenContent.

### Installing HPI and OpenContent onto your Hadoop Cluster
OpenContent and HPI run on a Tomcat server. TSG recommends this Tomcat server be installed on a separate server than your Hadoop services. Once this server is up and running (and configured per the below instructions), we will be deploying hpi.war and OpenContent.war to this tomcat instance.

#####HPI Configurations
HPI configurations live on the filesystem of the application server that is running HPI. These configurations drive the HPI admin interface and control items such as the object types that are configured, as well as how search and the stage are configured amongst other things. Once you have installed your tomcat server, we need to copy over the HPI sample configurations to jumpstart your HPI configurations. Copy the `hpi-sample-configs` directory to a location on the filesystem of your application server. 

#####OpenContent Configuration
Update the following files in the OpenContent.war file before the war file is deployed (or changed in the exploded OpenContent instance and restarted).

1. OpenContent/WEB-INF/classes/override-placeholders.properties:

```properties
#IPs or hostnames for each of the zookeeper servers in your cluster, comma separated (usually deployed in odd numbers)
solr.zkHosts=ip-172-31-10-237.ec2.internal:2181

#name of the solr collection created above to use for your index
solr.collection=hadoop

#location of the HPI configurations noted in the above HPI section
core.localConfigBase=/home/ubuntu/hpi-configs/
restConfigService.rootpath=/home/ubuntu/hpi-configs/

#smtp server if any emails are going to be sent from HPI
oc.email.smtp.host=smtp.tsgrp.com

#URL to the LDAP server
ldap.providerUrl=ldap://localhost:389

#username/password of an LDAP user that has query permissions to run searches against your desired base groups
ldap.userDn=cn=readusername,dc=ec2,dc=internal
ldap.password=xxx

#principal name to use for searches (ex: %s@tsg.office becomes ballen@tsg.office, or %s just leaves the username alone when running the search)
ldap.userPrincipalNameFormat=%s@tsg.office

#represent the name of the attributes in LDAP that store the information containing the requested values
ldap.attr.displayName=displayName
ldap.attr.authorityId=samaccountname
ldap.attr.distinguishedName=distinguishedName
ldap.attr.emailAddress=mail
ldap.attr.userPrincipalName=userPrincipalName
ldap.attr.groupName=name
ldap.attr.memberOf=memberOf

#search base to use when searching groups
ldap.groupSearchBase=OU=company,DC=tsg,DC=office
ldap.groupSearchFilter=(&(objectClass=group)(CN={0}))
ldap.groupWithUserSearchFilter=(member=CN={0},OU=company,DC=tsg,DC=office)

#search base to use when searching for users
ldap.userSearchBase=OU=company,DC=tsg,DC=office
ldap.userSearchFilter=(&(objectClass=person)({1}={0}))
ldap.usersInGroupSearchFilter=(&(objectClass=person)(memberof=CN={0},OU=company,DC=tsg,DC=office))
```

2. You will also need to edit the `hbase-site.xml` file to allow HBase to talk to the Zookeeper ensemble (which communicates with HBase to get/put data). Ensure that the following two properties are set correctly:

```xml
  <property>
    <name>hbase.rootdir</name>
    <!--IP/hostname of the Hadoop NameNode-->
    <value>hdfs://ip-172-31-5-193.ec2.internal:8020/hbase</value>
  </property>
  <property>
    <name>hbase.zookeeper.quorum</name>
    <!--IPs/hostnames of the Zookeeper servers -->
    <value>ip-172-31-5-193.ec2.internal:2181,ip-172-31-5-192.ec2.internal:2181,ip-172-31-5-195.ec2.internal:2181</value>
  </property>
```

###Initialize HBase Tables/ACLs
The metadata and content stored in Hadoop needs to be stored in tables in HBase. There are three tables that are used to store this information that need to be created.

To initialize your OpenContent instance, run the following commands:
```shell
curl -X POST -d '<passwordForUser>' "http://<tomcatServer>:8080/OpenContent/rest/authentication/newSession?username=ldapUsername"
```

This will return an OpenContent ticket that can be used to initialize the repository. Once you have a ticket, we can run the following command to initialize the repository, substituting in the ticket parameter and the ms since epoch for the current time. This number can be retrieved from this link: http://currentmillis.com. This extra work is to prevent an admin from accidently re-initializing the repository by running this command again later, which deletes everything in the repository.

```shell
curl -X POST "http://tomcatServer:8080/OpenContent/rest/hbase/setupHBaseEnvironment?ticket=1467397707466_51&key=1467398080763&createGroups=true"
```

Assuming a success message is returned, you are now ready to log into your HPI instance by going to the following URL:
http://tomcatServer:8080/hpi