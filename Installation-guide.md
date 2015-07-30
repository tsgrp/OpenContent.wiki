## Supported Versions
### Document Repository
The open source download of OpenContent (v2.1) is supported on the following ECM platforms:

ECM Platform | Minimum Version
--- | ---
EMC Documentum | 6.5 and above
Alfresco | 4.2.0

However, TSG can build OpenContent for our clients running:

Platform | Minimum Version
--- | ---
EMC Documentum | 5.3 SP6.5 and above
Alfresco | 4.1.1.3 and above
Apache Solr | 4.0 and above
File System / Database | N/A

### Java
OpenContent requires Java 1.6 or above. Consult your repository of choice for more detailed requirements.  For example, Alfresco 4.0 and 4.1 require Java 1.6.  Alfresco 4.2 requires Java 1.7.

## Download
If you are installing a TSG product that utilizes OpenContent (for example, HPI), you already have the installation files for OpenContent.  However, OpenContent can also be downloaded from our downloads page here: http://www.tsgrp.com/misc/SourceCode.jsp

## Understand Configuration Files
Before installing, it's important that you understand how OC is configured.  Please see the [OpenContent Configuration Guide](https://github.com/tsgrp/OpenContent/wiki/OC-Configuration-Files) for more information.

## Memory Requirements
JVM tuning can be a balancing act and ultimately depends on the expected server load and the number of running applications.  One thing to keep in mind when tuning OpenContent's JVM is that OC typically needs a higher PermGen space in the JVM due to the number of loaded classes.  We typically recommend that 256 MB are set aside for PermGen space and at least 1GB of total heap space.  2GB is required based on server load or if OpenContent is deployed along with other applications on the same server such as HPI and/or Apache Solr.  Some example settings from Tomcat:

**1 GB max heap with 256 MB of PermGen**

Windows:
```console
set CATALINA_OPTS=-Xms256m -Xmx1024m -XX:MaxPermSize=256m
```

Linux:
```console
export CATALINA_OPTS="$CATALINA_OPTS -Xms256m -Xmx1024m -XX:MaxPermSize=256m"
```

**2 GB max heap with 256 MB of PermGen**

Windows:
```console
set CATALINA_OPTS=-Xms512m -Xmx2048m -XX:MaxPermSize=256m
```

Linux:
```console
export CATALINA_OPTS="$CATALINA_OPTS -Xms512m -Xmx2048m -XX:MaxPermSize=256m"
```

Note that in the second option above, we did not up the MaxPermSize.  This is because the PermGen space only needs to be large enough to hold the loaded classes.

Note that for Alfresco on Windows, you cannot edit the `CATALINA_OPTS` directly.  You must modify the service properties by following these steps:

1. Open a command prompt as an administrator
1. cd to `${alfresco.home}\tomcat\bin`
1. Execute the following command, replacing the token as appropriate: `tomcat7w.exe //ES//{alfresco-service-name}`
1. In the Java tab, modify the `-Xms`, `-Xmx` and `-XX:MaxPermSize` values as appropriate
1. Click OK 

## Documentum Install
Before installing OpenContent, you must update configurations based on your environment.  Open the OpenContent.war file using a Zip viewer such as 7-zip and edit the following files.  Alternatively, you can explode the war file, edit the configuration files, and then re-create the war file.  Here are the files you must update:

- WEB-INF/classes/dfc.properties
  - Update the docbroker and global registry information
- WEB-INF/classes/project-placeholders.properties
  - Inspect the dctm-defaults.properties file.  Override any values that are not consistent with your environment in the project-placeholders.properties.  You must override the following properties:
    - Email server information: smtpServer, emailUser, emailPassword
    - dctm.dictionary.*

[Click here](https://github.com/tsgrp/OpenContent/wiki/Encrypting-a-Password) for instructions on how to encrypt passwords.

Inspect other properties files.  Ensure that defaults not overridden in your project-placeholders.properties file are valid.  If any are not valid, override the property.

To install OpenContent for Documentum, simply deploy the OpenContent.war file to your Java application server of choice.  Using Apache Tomcat as an example:

1. Stop Tomcat
1. Place the OpenContent.war file in the ${tomcat.home}/webapps folder
1. Start Tomcat

### Documentum Formats
OpenContent relies on mime types rather than content types to ensure HPI and other applications can work with file formats in a cross-repository manner.  Therefore, you must ensure that the `dm_format` objects are setup properly.  See the table below:

Format Name | Mime Type | Notes
--- | --- | ---
json | application/json | Ensure the json format exists.  It should be installed with the hpi.dar.  In HPI 2.2 and below, a format with the name of `application/json` and mime type `application/json` is required as well.  This is only needed if you are using the Active Wizard.
msg | application/vnd.ms-outlook | This format should exist, but we have seen instances where a mime type is not set
?? | ?? | Inspect the file formats in the `WEB-INF/classes/oc-config-dctm.xml` file.  Ensure that any formats your users will work with are present and match values in your repository's `dm_format` table.

To manage formats in the repository, login to DA as a repository administrator (typically dmadmin). Navigate to Administration / Formats.  Search for the desired format, right click it and choose 'Properties' to manage the format's values.

## Alfresco Install
OpenContent is installed into Alfresco as an embedded sub-system:

1. Copy tsgrp-opencontent.amp from the Open Source download to ${alfresco.home}/amps folder.
1. Shutdown Alfresco server.
1. Delete the ${alfresco.home}/tomcat/webapps/alfresco directory, or archive it to another location outside the webapps folder.
1. Navigate to the ${alfresco.home} directory. Open a command prompt at this location.
1. Run the command: 
  - `java -jar bin/alfresco-mmt.jar install amps/tsgrp-opencontent.amp tomcat/webapps/alfresco.war -force -verbose`
1. Verify the original alfresco.war in the ${alfresco.home}/tomcat/webapps directory was backed up to a file named alfresco.war-1234567890123.bak and a file called alfresco.war exists with a date modified of today.
  - Note, if you are comfortable editing XML files inside a WAR file, you can avoid the start/stop cycle below.  Just edit the web.xml directly inside the alfresco.war.
1. Start the server.
1. Stop the server.
1. Add servlet mappings to OC's REST API:
    * Open ${alfresco.home}/tomcat/webapps/alfresco/WEB-INF/web.xml.
    * After the other `<servlet>`, add the following:

        ```html
        <!-- TSG OpenContent -->
        <servlet>
            <servlet-name>OpenContent</servlet-name>
            <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
                <init-param>
                    <param-name>contextConfigLocation</param-name>
                    <param-value>/WEB-INF/classes/oc-rest-spring.xml</param-value>
                </init-param>
            <load-on-startup>1</load-on-startup>
        </servlet>
    
        <servlet-mapping>
            <servlet-name>OpenContent</servlet-name>
            <url-pattern>/OpenContent/*</url-pattern>
        </servlet-mapping>
        <!-- End TSG OpenContent -->
        ```
1. Navigate to the ${alfresco.home}/tomcat/webapps/alfresco/WEB-INF/classes folder
    - project-placeholders.properties. You must override the following properties:
        - Email server information: smtpServer, emailUser, emailPassword
    - If the AMP does not include a project-placeholders.properties.  Create one, or use the override-placeholders.properties file instead
1. If you're only installing OpenContent, start the Alfresco server.  If you're installing HPI and/or OpenAnnotate to the Alfresco server, continue on with the HPI/OA installation. 
  - The next step for the HPI/OA install would be to stop the server, so there's no point in starting it up, just to immediately stop it.