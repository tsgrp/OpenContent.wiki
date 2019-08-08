### Ambari 

Ambari is the tool provided by the Hadoop community to ease the installation/configuration of a hadoop cluster. It greatly simplifies the installation of Hadoop. Ambari must be installed on ONE machine in your cluster FIRST. It serves as the "management" tool for setting up and configuring the rest of your cluster.

Run the following commands to download Ambari and install it onto your machine:


#### Ubuntu
```shell
cd /etc/apt/sources.list.d
sudo wget http://public-repo-1.hortonworks.com/ambari/ubuntu14/2.x/updates/2.2.2.0/ambari.list
sudo apt-key adv --recv-keys --keyserver keyserver.ubuntu.com B9733A7A07513CAD
sudo apt-get update
sudo apt-get install ambari-server
sudo ambari-server setup
sudo ambari-server start
```
#### Redhat

```
#install java (if it isn't already installed)
yum -y install java-1.8.0-openjdk-devel.x86_64

#redhat needs some extra repos exposed for the dependencies to be installed (libtirpc-devel)
subscription-manager repos --enable=rhel-7-server-optional-rpms
subscription-manager repos --enable=rhel-7-server-eus-optional-rpms

#pull down the ambari repository (can be a local repo if necessary)
wget -nv http://public-repo-1.hortonworks.com/ambari/centos7/2.x/updates/2.7.3.0/ambari.repo -O /etc/yum.repos.d/ambari.repo

#install the ambari server (only needs to be done on the master server)
yum -y install ambari-server

#install the ambari-agent (on all servers)
yum -y install ambari-agent

#setup the ambari server pointing to our java
ambari-server setup -s -j /usr/lib/jvm/java-1.8.0-openjdk-1.8.0.212.b04-0.el7_6.x86_64

#start the ambari server
ambari-server start

#stop and disable the firewall if the software firewall is in use
systemctl stop firewalld
systemctl disable firewalld
```

This will complete the installation of Ambari onto your Ambari server. The remainder of this install guide uses the Ambari GUI to install the individual Hadoop/HDFS/HBase components onto the individual servers in your cluster.

#### Setting up your Hadoop/HBase Cluster
Visit the Ambari Web GUI at http://ambariserverip:8080

Walk through the guide for setting up your Cluster. Once the install is complete, ensure that you are seeing a healthy Ambari dashboard status for your HDFS and HBase services.

Once the Cluster has been initialized, we must update the following setting in the Ambari HBase Configs:

![](https://github.com/tsgrp/OpenContent/blob/master/wiki-images/hbase-max-filesize.png?raw=true)

Maximum Record Size = max filesize in bytes that you need to support in the repository.


Some Helpful Tips:

1. TSG's OpenContent/HPI solution requires ONLY the following services to be installed:
    - HDFS
    - HBase
    - Zookeeper

1. TSG recommends that the NameNode and HBase Master be co-located on the same server. 
1. TSG recommends that the DataNode and Region Servers be co-located (but not shared with the NameNode/Master) and deployed with at least two sets so that data is always backed up on more than one machine.


### Installing Solr
Run directions for the [Solr Install](https://github.com/tsgrp/OpenContent/wiki/Solr-Installation) to ensure that you have a functioning Solr instance before moving on.

### Installing HPI and OpenContent onto your Hadoop Cluster
OpenContent and HPI run on a Tomcat server. TSG recommends this Tomcat server be installed on a separate server than your Hadoop services. Once this server is up and running (and configured per the below instructions), we will be deploying hpi.war and OpenContent.war to this tomcat instance.

##### HPI Configurations
HPI configurations live on the filesystem of the application server that is running HPI. These configurations drive the HPI admin interface and control items such as the object types that are configured, as well as how search and the stage are configured amongst other things. Once you have installed your tomcat server, we need to copy over the HPI sample configurations to jumpstart your HPI configurations. Copy the `hpi-sample-configs` directory to a location on the filesystem of your application server. 

##### OpenContent Configuration
Update the following files in the OpenContent.war file before the war file is deployed (or changed in the exploded OpenContent instance and restarted).

##### OpenContent/WEB-INF/classes/project-bean-config.xml:

Inject the correct User Implementation for your setup:

LDAPHBaseUserImpl - Uses LDAP for authentication and users, but stores groups and group membership in HBase
HBaseUserImpl - Uses HBase tables to store users/passwords and groups/group membership

```xml
    <!-- ONLY use the User bean below that you would like to use (either LDAPHBaseUserImpl or HBaseUserImpl) -->
    <bean id="User" class="com.tsgrp.opencontent.hbase.user.LDAPHBaseUserImpl">
        <property name="ldapConfig" ref="ldapConfig" />
    </bean>
   
   <bean id="User" class="com.tsgrp.opencontent.hbase.user.HBaseUserImpl">
   </bean>
```

##### OpenContent/WEB-INF/classes/override-placeholders.properties (NOTE: If you are using HBaseUserImpl/HBaseAuthenticationImpl you don't need to update the LDAP properties):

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

##### hbase-site.xml

You will also need to edit the `hbase-site.xml` file to allow HBase to talk to the Zookeeper ensemble (which communicates with HBase to get/put data). Ensure that the following two properties are set correctly:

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
  <property>
    <name>hbase.client.keyvalue.maxsize</name>
    <value>50000000</value>
  </property>
```

### Initialize HBase Tables/ACLs
The metadata and content stored in Hadoop needs to be stored in tables in HBase. There are three tables that are used to store this information that need to be created.

### To initialize your OpenContent instance, run the following command to initialize the repository:

```shell
curl -X POST "http://tomcatServer:8080/OpenContent/rest/hbase/initHBaseEnvironment?username=admin&password=admin&createGroups=true&createUsers=true"
```

where:
```
username/password = (valid user if using LDAP for authentication OR admin/admin if using the HBase internal user authentication.)
createGroups=true  (if you are using a user/group impl that uses this table)
createUsers=true  (if you are using a user impl that uses this table)
```
Assuming a success message is returned, you are now ready to log into your HPI instance by going to the following URL:
http://tomcatServer:8080/hpi

**Table Structure**

 * 'documents'
This table has the column families 'P', 'C', and 'A' which store properties, content, and the audit trail respectively.
 * 'acls'
This table has only the property table family, 'P'. It stores Access Control List objects, then defines list membership in through properties. For example:

ACL ID | aclName | group_all | group_wizard_administrators 
--- | --- | --- | --- | --- | ---
de7f | formInReviewACL | 3 | 6 | 5 | ...
3f50 | formDraftACL | 3 | 7 | 5 | ...

 * 'users' (optional)
If the HBaseUserImpl/HBaseAuthenticationImpl is used, this allows HBase to store users and perform authentication against a hashed/salted password.
 * 'groups' (optional)
If the HBaseUserImpl/LDAPHBaseUserImpl is used, allows storage of groups and user membership of those groups.




**Folder Structure**

Upon running the environment setup script, the following folders will be created in Hadoop:

```
/                           # Root folder, everything stored here
├── Documents               # Controlled Docs 
├── Annotations             # Annotations stored here
├── Wizard                  # Wizard root (ActiveWizard folder structure created by default)
├──── production            #            
├──── admin                 # 
├──── query                 #
├──── wizard                #
├──── workflow              #
├── hpi                     # HPI root folder
├──── user                  # HPI User preferences

```

**HBase Administrator  REST Tools**

Note that all of the following endpoints require a valid ticket from a session linked to an HBase Administrator and a UTC timestamp key generated within 15 minutes of the current time.

- Reset Environment
    * Overview: Resets (via a table drop/solr index drop) all default and configured objects in HBase and. Sets up ACL table, groups table (conditionally), users table (conditionally), default folders.
   * URL: /hbase/setupHBaseEnvironment 


- Reindex Solr
    * Overview: Reindexes solr. Useful if solr table becomes out of sync with hbase, as this will read all objects in hbase and recreate them in solr. Optionally drops solr table first, otherwise overwrites as the process goes along. Drop is better if there is spare data that won't be touched if simply overriding, but will make solr unavailable for the duration of the reindex.
    * URL: /hbase/reindexSolr
    * Additional Parameters:
        - dropSolrTable: boolean that determines whether to clear out solr first, or simply overwrite each object as it is encountered in HBase.