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

**Additionally, as of now only Tomcat 8 can successfully deploy HBase-backed OC/HPI. See** [this issue.](https://github.com/tsgrp/OpenContent/issues/74)

### Configuration
For HBase 0.98.5 and later, you are required to set the JAVA_HOME environment variable before starting HBase. Prior to 0.98.5, HBase attempted to detect the location of Java if the variables was not set. Open _hbase-{version}-hadoop2/conf/hbase-env.sh_ and uncomment the line starting with `export JAVA_HOME`.

Edit _conf/hbase-site.xml_, which is the main HBase configuration file. At this time, you only need to specify the directory on the local filesystem where HBase and Zookeeper write data. The following configuration will store HBase’s data in the hbase directory, in the home directory of the user called testuser. Paste the <property> tags beneath the <configuration> tags, which should be empty in a new HBase install.

*hdfs-site.xml*

```
<configuration>
  <property>
    <name>dfs.name.dir</name>
    <value>/hadoopstorage/name/</value>
  </property>

  <property>
    <name>dfs.data.dir</name>
    <value>/hadoopstorage/data/</value>
  </property>
  <property>
    <name>dfs.replication</name>
    <value>2</value>
    <description>
      Default block replication.
      The actual number of replications can be specified when the file is created.
      The default is used if replication is not specified in create time.
    </description>
  </property> 
</configuration>
```

*core-site.xml*

```
<configuration>
    <property>
        <name>fs.defaultFS</name>
        <value>hdfs://master:8020</value>
    </property>
</configuration>
```

**Note:** the HDFS filesystem is exposed at 8020 (not 9000) as of hadoop-hadoop-2.5.2

$HADOOP_HOME/etc/hadoop/masters

    master <-- this is confiured in the /etc/hosts file


$HADOOP_HOME/etc/hadoop/slaves

    master <-- this is confiured in the /etc/hosts file
    slave <-- this is confiured in the /etc/hosts file 

### Running HBase
Run the startup script.
    sudo {hbase-home}/bin/start-hbase.sh
If the startup was successful, a message is logged to standard output showing that HBase started successfully. To confirm, run:
    ps -af | grep hbase
or check the status at http://{install-machine}:60010 (60010 is the default port for the Master web UI). If an error occurred during startup, check the logs in _{hbase-home}/logs_ for more information.

To shutdown HBase, run 
   sudo {hbase-home}/bin/stop-hbase.sh
If you update any configurations, you must stop and restart HBase for the changes to take effect.


### Configuring HBase for OpenContent
This section covers setting up the Hadoop environment to support OpenContent/HPI. Once all custom configurations are made, setting up OpenContent simply requires the user to hit an environment setup endpoint. The startup script then takes care of HBase tables, ACLs, groups, and folder structure creation. Before running the startup script, you must set up the following: When initialized, the out-of-the-box environment should have the following components:

**SOLR**

Additionally, you will need to set up a SOLR instance. The status of the Hadoop file system is reflected in SOLR to allow for fast searching and querying. Follow the instructions at http://wiki.tsgrp.com/index.php/SOLR. Ensure that the contrib and dist paths in your solrconfig.xml are pointing to the correct location. Confirm you have successfully set up SOLR by navigating to http://tsgdevhbase1:8080/solr

**OpenContent**

Pull down a branch of OpenContent. The two TSG default HBase projects are hbase and wizardHBase. Build and deploy one of these, or create a client HBase project. Ensure that the following properties are configured in your override-placeholders.properties file:

     solr.solrUrl={your solr url}
     hbase.host={hbase server ip}
     hbase.port={hbase port}

Note the port should be the same as `hbase.zookeeper.quorum` above.

Additionally, copy the hbase-site.xml you configured above into your OC project's overlay/classes directory. If you are running into issues connecting to HBase, ensure that the hbase-site.xml in the exploded OpenContent/WEB-INF directory has the correct information. 

## Running the Setup Script

Once you have OpenContent, Solr, and HBase successfully running, hit the following endpoint

    {host}:{port}/Opencontent/rest/hbase/setupHBaseEnvironment

This script creates the required tables and folder structure. 

**Table Structure**

 * 'documents'
This table has the table families 'P' and 'C', which store properties and content respectively.
 * 'acls'
This table has only the property table family, 'P'. It stores Access Control List objects, then defines list membership in through properties. For example:


ACL ID | aclName | group_all | group_wizard_administrators | user_nwoodbine | ...
--- | --- | --- | --- | --- | ---
de7f | formInReviewACL | 3 | 6 | 5 | ...
3f50 | formDraftACL | 3 | 7 | 5 | ...



In order to configure custom ACL groups and group permissions, overwrite hbase-permission.xml. Note that at this time you should not change the permission paradigm after folder structure creation.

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

**Verification HBase** - Verify all folders were created correctly in HBase by running the shell. To connect to HBase through the shell, navigate to _{hbase-home}/bin_ and run the following command
    
    ./hbase shell

Type `help` and press enter to display some basic usage information for HBase Shell, as well as several example commands. Additionally, visit http://wiki.apache.org/hadoop/Hbase/Shell for the shell manual. You will want to ensure the acls and documents tables were created and populated as expected. Run

    > scan 'documents'
    > scan 'acls'

and verify the results.

**Verification Solr** - Verify the folder structure was indexed in Solr by navigating to http://tsgdevhbase1:8080/solr/#/collection1/query and executing setting the rows query param to a large number. Running the query should fetch all folders.

## HPI
To use HPI with an HBase project, configure the hpi-demo-hbase project for your environment.

**HPI Configs**
1. Create a folder for your HPI configs somewhere on your filesystem
2. To use edge3's latest configs, checkout http://svn.tsgrp.com/repos/hpi/trunk/demo-setup/hbase/configs into your configs folder
3. Point the `rootPath` variable in your config.properties to this config file

**OC Updates**
To give OC access to your local configs, ensure the following are defined in your override-placeholders.properties file:

     config.dictionaryFile={path to HPI ObjectTypeConfig}
     config.requiredAttrsFile={path to requiredAttrs.json in your OpenContent}
     restConfigService.rootpath={path to HPI configs folder}



**HBase Administrator  REST Tools**

Note that all of the following endpoints require a valid ticket from as session linked to the HBase Administrator Superuser and a UTC timestamp key generated within 15 minutes of the current time.

- Environment Setup
    * Overview: creates all default and configured objects in HBase and indexes them in solr. Sets up ACL table, groups table (conditionally), root folder, wizard folders, basic document folder structure, and all HPI and Insurance trac folders. If these tables already exist, they will first be dropped then recreated. 
   * URL: /hbase/setupHBaseEnvironment 

- Update ACLs
    * Overview: Updates the ACL table based on the configs. Since ACLs are properties on all objects, it then updates the ACL properties on all objects in the Documents table to reflect the new ACL config. 
    * URL: /hbase/updateAcls

- Reindex Solr
    * Overview: Reindexes solr. Useful if solr table becomes out of sync with hbase, as this will read all objects in hbase and recreate them in solr. Optionally drops solr table first, otherwise overwrites as the process goes along. Drop is better if there is spare data that won't be touched if simply overriding, but will make solr unavailable for the duration of the reindex.
    * URL: /hbase/reindexSolr
    * Additional Parameters:
        - dropSolrTable: boolean that determines whether to clear out solr first, or simply overwrite each object as it is encountered in HBase.
     
- Create folder
    * Overview: Helper method to create a folder by name in the path specified.
    * URL: /hbase/createFolder
    * Additional Parameters:
        - name: Name of the folder to be created
        - path: Path to create folder at. If empty or "/", folder will be created in root.

- Create all folders required by Active Wizard 
    * Overview: Sets up Wizard folder structure so that a Page set can be created in Wizard Admin successfully, or be uploaded using the Page Set Archiver. 
    * URL: /hbase/wizard/createWizardFolders

- Generate timestamp key
    * Overview: Helper to get the current UTC time that can be used for the "key" parameter in all the endpoints above. Expires after 15 minutes to prevent accidental re-requests by the administrator.
    * URL: /hbase/generateKey

