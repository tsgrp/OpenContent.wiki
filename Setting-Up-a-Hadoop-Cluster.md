### Prerequisites

* A server running some flavor of Linux (this was tested on Ubuntu 14 LTS)

 
### Ambari 

Ambari is the tool provided by the Hadoop community to ease the installation/configuration of a hadoop cluster. It greatly simplifies the installation of Hadoop. Ambari must be installed on ONE machine in your cluster FIRST. It serves as the "management" tool for setting up and configuring the rest of your cluster.

Run the following commands to download Ambari and install it onto your machine:

1. cd /etc/apt/sources.list.d
1. sudo wget http://public-repo-1.hortonworks.com/ambari/ubuntu14/2.x/updates/2.2.2.0/ambari.list
1. sudo apt-key adv --recv-keys --keyserver keyserver.ubuntu.com B9733A7A07513CAD
1. sudo apt-get update
1. sudo apt-get install ambari-server
1. sudo ambari-server setup
1. sudo ambari-server start

This will complete the installation of Ambari onto your AMBARI server. The remainder of this install guide uses the Ambari GUI to install the individual Hadoop/HDFS/HBase components onto the individual servers in your cluster.

#### Setting up your Hadoop/HBase Cluster
Visit the Ambari Web GUI at http://<ambariserver>:8080

Walk through the guide for setting up your Cluster. Some Helpful Tips:

1. TSG's OpenContent/HPI solution requires ONLY the following services to be installed:
    - HDFS
    - HBase
    - Zookeeper

1. TSG recommends that the NameNode and HBase Master be co-located on the same server. 
1. TSG recommends that the DataNode and Region Servers be co-located (but not shared with the NameNode/Master) and deployed with at least two sets so that data is always backed up on more than one machine.

### Installing HPI and OpenContent onto your Hadoop Cluster
1. Once you have validated that your Hadoop cluster is up and running, collect the following information from your cluster:
    - IP address(es) (must be static) of each of the zookeeper servers in your cluster (usually deployed in odd numbers)
    - LDAP Server Information that you are connecting to:
        - ldap.providerUrl=ldap://localhost:389
ldap.userDn=cn=admin,dc=ec2,dc=internal
ldap.password=tsg123

ldap.userPrincipalNameFormat=%s
ldap.attr.userPrincipalName=cn
ldap.attr.distinguishedName=sn
ldap.attr.displayName=cn
ldap.attr.authorityId=cn
ldap.attr.emailAddress=cn

ldap.groupSearchBase=DC=ec2,DC=internal
ldap.groupSearchFilter=(&(objectClass=posixGroup)(CN={0}))
ldap.groupWithUserSearchFilter=(member=CN={0},OU=groups,DC=ec2,DC=internal)

ldap.userSearchBase=DC=ec2,DC=internal
ldap.userSearchFilter=(&(objectClass=person)(cn={0}))
ldap.usersInGroupSearchFilter=(&(objectClass=person)(memberof=CN={0}OU=users,DC=ec2,DC=internal))