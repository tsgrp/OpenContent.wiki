External renditioning can be enabled for OpenContent that is using either Alfresco or HBase, the other ECMs are not implemented yet. Configuration has to be done to OpenContent and OpenMigrate. For the most part, whether using Alfresco or HBase, the configuration should be very similar besides a couple of things.

# Configuring OpenMigrate

Go into the `config` folder.First, open up the `app-ctx.xml` file and locate the `broker` bean. It is possible the hostnames _may_ need to change here.

The next file to configure will be the `ctx-placeholders.xml`. Below is a short description of each property and what the value should be.

* `solrUrl` -- points to the Hadoop SOLR which is needed to update the SOLR search results.

* `jms.broker.url` – this is the broker URL that handles all the messaging. The common value should be `failover:(tcp://[localhost]:61616)`. The only part that may need replacing is the hostname (localhost).

* `ghostscript.path` – The path to GhostScript which is used for thumbnailing (at the time of this writing thumbnailing is not supported).

* `imagemagick.path` – The path to where the ImageMagick convert binary is. NOTE: it is different between Windows and Linux, be sure to go to the folder where the convert is.

* `ffmpeg.path` – Used to transform audio/video. This must point to the “ffmpeg.exe” or ffmpeg.bin”, however the path should NOT include the file externsion. E.g. C:/FFMPEG_ROOT_FOLDER/bin/ffmpeg

* `adlib.output.directory` – The temporary folder that Adlib should use when converting files. Anywhere should do.

* `adlib.download.key` – This key must match what is in the OC configs. Used to verify the same OC and OM are “talking” to each other.

* `oc.url` – The OC REST URL, typically should be `http://[HOSTNAME]:8080/OpenContent/rest` for HBase or `http://[HOSTNAME]:8080/alfresco/OpenContent`.

### The following property is just for HBase:

* `hbase.tableName` – Table name of where the documents live.

### The following properties are just for Alfresco:

* `store.location` – Location to where the Alfresco store is located (where files are stored).

* `target.alfresco.username` – Alfresco username, must have elevated permissions in order to change document properties.

* `target.alfresco.password` – Alfresco password that corresponds to the username.

* `target.alfresco.endpoint` – Endpoint for the Alfresco, should be the same as the oc.url without the …/OpenContent.

* `target.alfresco.cmis.url` – The Alfresco CMIS API URL.

# Configuring OpenContent

There is not as much to configure for OpenContent, this portion will be significantly shorter. 

Best practice would be to put the following in the project’s override-placeholders.properties (not the project-placeholder.properties):

* `queue.task.url` – The same as the JMS Broker URL that was put in the OpenMigrate configs.

* `internal.transformation` – Set the value to false so internal transformations do not kick off.