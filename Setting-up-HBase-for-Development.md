This guide overviews how to set up a standalone HBase instance running against a local Ubuntu filesystem. Note that this is not an appropriate configuration for a production instance. It covers setup, configuration, and using the HBase shell. For additional information, see http://hbase.apache.org/book.html.


### Downloads
Download HBase tar from http://apache.spinellicreations.com/hbase/stable/hbase-0.98.10-hadoop2-bin.tar.gz
If that url is broken, try a mirror from http://www.apache.org/dyn/closer.cgi/hbase/

If you are connecting to a remote machine, Use WinSCP or FileZilla to move the downloaded file from your system to _/home/{username}_. 
Extract the tar.gz, navigate to the directory containing hbase-{version}-hadoop2-bin.tar.gz and run the following command:

    tar -zxvf hbase-{version}-hadoop2-bin.tar.gz

### Required Resources
Java 6 or higher is required to run HBase. Ensure you have a supported version of Java installed by running running:

    java -version

### Configuration
For HBase 0.98.5 and later, you are required to set the JAVA_HOME environment variable before starting HBase. Prior to 0.98.5, HBase attempted to detect the location of Java if the variables was not set. Open _hbase-{version}-hadoop2/conf/hbase-env.sh_ and uncomment the line starting with `export JAVA_HOME`.

Edit _conf/hbase-site.xml_, which is the main HBase configuration file. At this time, you only need to specify the directory on the local filesystem where HBase and Zookeeper write data. The following configuration will store HBase’s data in the hbase directory, in the home directory of the user called testuser. Paste the <property> tags beneath the <configuration> tags, which should be empty in a new HBase install.
```xml
<configuration>
  <property>
    <name>hbase.rootdir</name>
    <value>file:///home/testuser/hbase</value>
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
    <value>/home/administrator/hbase-0.98.8-hadoop2/zookeeper</value>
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

### Running HBase
Run the startup script.
    sudo {hbase-home}/bin/start-hbase.sh
If the startup was successful, a message is logged to standard output showing that HBase started successfully. To confirm, run:
    ps -af | grep hbase
or check the status at http://{install-machine}:60010 (60010 is the default port for the Master web UI). If an error occurred during startup, check the logs in _{hbase-home}/logs_ for more information.

To shutdown HBase, run 
   sudo {hbase-home}/bin/stop-hbase.sh
If you update any configurations, you must stop and restart HBase for the changes to take effect.

### Using the HBase Shell
To connect to HBase through the shell, navigate to _{hbase-home}/bin_ and run the following command
    
    ./hbase shell

Type `help` and press enter to display some basic usage information for HBase Shell, as well as several example commands. Additionally, visit http://wiki.apache.org/hadoop/Hbase/Shell for the shell manual.


### Configuring HBase for OpenContent
This section covers setting up the Hadoop environment to support OpenContent/HPI. Once all custom configurations are made, setting up OpenContent simply requires the user to hit an environment setup endpoint. The startup script then takes care of HBase tables, ACLs, groups, and folder structure creation. When initialized, the out-of-the-box environment should have the following components:

**Table Structure**
 * 'documents'
This table has the table families 'P' and 'C', which store properties and content respectively.
 * 'acls'
This table has only the property table family, 'P'. It stores Access Control List objects, then defines list membership in through properties. For example:

ACL ID | aclName | group_all | group_wizard_administrators | user_nwoodbine | ...
--- | --- | --- | --- | --- | ---
a77a0e46-de7f | formInReviewACL | 3 | 6 | 5 | ...
d6c6391b-3f50 | formDraftACL | 3 | 7 | 5 | ...


In this example, any user who is not in group wizard_administrators or specified as user_[username] will have write permission (3) on objects with acl a77a0e46-de7f. Assuming user nwoodbine is not a wizard admin, she will have version permission (5). Group permission trumps group_all and user_[username] permission. In order to configure ACL groups, overwrite hbase-permission.xml.

**Folder Structure**
Upon running the environment setup script, the following folders will be created in Hadoop:

/
-- Documents
-- Annotations
-- Wizard
---- production
---- admin
---- query
---- wizard
---- workflow
-- hpi
---- user

`/                       # Root folder, everything stored here
├── Documents               # Controlled Docs 
├── Annotations             # Annotations stored here
├── Wizard       
├──── production            #            # Wizard root (ActiveWizard folder structure created by default)
├──── admin                 # 
├──── query                 #
├──── wizard                #
├──── workflow              #
├── hpi                     # HPI root folder
├──── user                  # HPI User preferences
└── `
`
.
├── ...
├── docs                    # Documentation files (alternatively `doc`)
│   ├── TOC.md              # Table of contents
│   ├── faq.md              # Frequently asked questions
│   ├── misc.md             # Miscellaneous information
│   ├── usage.md            # Getting started guide
│   └── ...                 # etc.
└── ...`
.
├── build                   # Compiled files (alternatively `dist`)
├── docs                    # Documentation files (alternatively `doc`)
├── src                     # Source files (alternatively `lib` or `app`)
├── test                    # Automated tests (alternatively `spec` or `tests`)
├── tools                   # Tools and utilities
├── LICENSE
└── README.md
## HPI
To configure HBase for OpenContent, you will have to create a table. Execute the following command:
    
    > create 'documents', 'P', 'C'
This creates a table called 'documents' containing table families 'P' and 'C'. Object properties and content will be stored in those families respectively. To ensure the table was created correctly, run

    > scan 'documents'

Additionally, you will need HPI and Solr to be running on the same tomcat as your OC instance. 
* SOLR - follow the instructions at http://wiki.tsgrp.com/index.php/SOLR. Ensure that the contrib and dist paths in your solrconfig.xml are pointing to the correct location.
* HPI - You will be building with hpi-demo-hbase. Create a folder for your HPI configs somewhere on your filesystem. Point the `rootPath` variable in your config.properties to this config file. Build using `tomcatDebug` so your HPI war is built to the same tomcat as your OC instance. 


OC Overlay -
Copy the hbase-site.xml you configured above into your OC project's overlay/classes directory. If you are running into issues connecting to HBase, ensure that the hbase-site.xml in the exploded OpenContent/WEB-INF directory has the correct information. 

In override-placeholders.properties, ensure the following variables are set.

     solr.solrUr={your solr url}
     hbase.host={hbase server ip}
     hbase.port={hbase port}

Note the port should be the same as `hbase.zookeeper.quorum` above.

## Active Wizard for HBase
# Groups