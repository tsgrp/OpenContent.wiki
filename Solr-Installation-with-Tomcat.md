# Steps to Install SOLR with Tomcat on Windows

####NOTE: This type of deployment is deprecated as of Solr 5. Starting with Solr 5, Solr is only supported when running on an internal Jetty. Whilst it is still possible to run Solr on a standalone tomcat in Solr 5+, this type of deployment is not the preferred technique for a production environment. See  [[Solr-5-Installation]] for official Solr 5 install steps ####


For troubleshooting or additional information, visit https://wiki.apache.org/solr/SolrTomcat#Single_Solr_app

1. Have a fresh installation of Apache Tomcat. 
2. Download solr zip from one of the mirrors provided in the following link (https://www.apache.org/dyn/closer.cgi/lucene/solr/)
1. Copy the contents of the {solr-zip}/example/solr directory to a location in the file system selected to be the solr home folder {solr-home}. 
1. Copy solr*.war from {solr-zip}/dist to the Tomcat webapps directory {tomcat-home}/webapps
1. Rename war file to solr.war
1. To enable SLF4J and log4j, copy the jars from {solr-zip}/example/lib/ext into your tomcat's lib directory {tomcat-home}/lib.
To enable extra plugins, copy the jars from the {solr-zip}/contrib/extraction/lib (each folder in the contrib directory enables a different plugin) to the {solr-home}/collection1/lib folder.
1. Copy the logging config from {solr-zip}/example/resources/log4j.properties to {solr-home}/collection1/lib. Edit the configuration file for your preferred log destination.
1. Start and stop the Tomcat by running, allowing for a full deploy of the solr.war.
1. In {tomcat-home}/webapps/solr/WEB-INF/web.xml, uncomment the <env-entry> and update the <env-entry-value> reflect the location of your {solr-home}.
1. Save the web.xml and restart the tomcat.
1. Navigate to {hostname}:{port}/solr/ to verify that the solr instance is working.

## Additional SOLR Configurations

If you would prefer your string types to be case-insensitive searched, you will have to update your schema.xml.
Open {solr-home}/collection1/conf/schema.xml and navigate to the section defining the String field types. It should look something like this:

    <fieldType name="String" class="solr.StrField" sortMissingLast="true"/>

Below, insert the following block, which will define a new "case-insensitive" string type.
    
    <fieldType name="ci_string" class="solr.TextField" sortMissingLast="true" omitNorms="true">
        <analyzer>
            <tokenizer class="solr.KeywordTokenizerFactory"/>
            <filter class="solr.LowerCaseFilterFactory" />
        </analyzer>
    </fieldType>

Next, you tell SOLR to use your custom case-insensitive string instead of the default string. Navigate to the section defining dynamic fields. Locate to string (*_s) and repeating string (*_ss) definitions. They should look like this:

    <dynamicField name="*_s"  type="string"  indexed="true"  stored="true" />
    <dynamicField name="*_ss" type="string"  indexed="true"  stored="true" multiValued="true"/>

Alter the "type" field from "string" to "ci_string" which is the name of the field type you defined above. The result should be the following:

    <dynamicField name="*_s"  type="ci_string"  indexed="true"  stored="true" />
    <dynamicField name="*_ss" type="ci_string"  indexed="true"  stored="true" multiValued="true"/>

# When Using OM to Migrate Docs to SOLR

<a href="https://github.com/tsgrp/OpenMigrate/wiki/Building-OpenMigrate">Build the OM code</a> by running 'ant clean distDctm distPuma distSolr' in the OM code directory after creating & running a setenv-COMPUTER-NAME.

**In the OM project:**

1. In ctx-placeholders-overlay.properties update the source connection info, SQL Database Attributes to the correct values, queuePopulatorQueryString to return the correct docs to migrate, and solrURL to http://localhost:8080/solr
1. Make sure the dfc.properties file is correct
1. Update your OM_HOME in the om.bat to where the OM code was built in the first step (most likely the OM/code/DIST folder).

**In the tomcat:**

1. Add the solr-cell-4.9.0.jar to your {solr home}/collection1/lib folder
1. Add solr-dataimporthandler-4.4.0.jar and solr-dataimporthandler-extras-4.4.0.jar to the lib folder
1. Make sure your app-ctx.xml TargetSolrListener bean has the correct document type attributes listed
1. Make sure your schema.xml in solr home/collection1/conf has the same attributes you added to the app-ctx.xml
1. Restart the tomcat and run setenv-COMPUTER_NAME and om.bat from the OM project folder