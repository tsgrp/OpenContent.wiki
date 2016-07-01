### Prerequisites

* A server running some flavor of Linux (this was tested on Ubuntu 14 LTS)

 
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
```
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