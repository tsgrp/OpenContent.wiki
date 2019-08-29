## Supported Versions
### Document Repository
OpenContent is supported on the following ECM platforms:

ECM Platform | Minimum Version
--- | ---
OpenText Documentum | 6.7 and above
Alfresco | 5.1.2
Solr | 7.x 
Hadoop / HBase | 2.8 / 1.2
Elasticsearch | 6.5
DynamoDB | N/A

However, TSG can build OpenContent for our clients running:

Platform | Minimum Version
--- | ---
OpenText Documentum | 5.3 SP6.5 and above
Alfresco | 4.1.1.3 and above
Apache Solr | 4.0 and above
Hadoop / HBase | 2.6.0 / 1.1

### Java
OpenContent requires Java 1.8 or above. Consult your repository of choice for more detailed requirements.

Java 8 became a requirement as part of the development of the 3.2 version of OCMS.  If Java 7 is required, the last OC rev to allow support for Java 7 is 22362 committed on May 27, 2019.  In the subsequent commit, we upgraded the Spring version of OC to Spring 5 to enable support for Alfresco 6.

## Understand Configuration Files
Before installing OpenContent, it's important that you understand how OC is configured.  Please see the [OpenContent Configuration Guide](https://github.com/tsgrp/OpenContent/wiki/OC-Configuration-Files) for more information.

## Memory Requirements
JVM tuning can be a balancing act and ultimately depends on the expected server load and the number of running applications.  We typically recommend at least 2GB of total heap space for light load, and 4GB for normal production load.  4GB is required based on server load or if OpenContent is deployed along with other applications on the same server such as HPI and/or Apache Solr.  Some example settings from Tomcat:

**2 GB max heap**

Windows:
```console
set CATALINA_OPTS=-Xms512m -Xmx2048m
```

Linux:
```console
export CATALINA_OPTS="$CATALINA_OPTS -Xms512m -Xmx2048m"
```

**4 GB max heap**

Windows:
```console
set CATALINA_OPTS=-Xms256m -Xmx4096m
```

Linux:
```console
export CATALINA_OPTS="$CATALINA_OPTS -Xms256m -Xmx4096m"
```
### Java 7 Memory Requirements (Older versions of OC)
One thing to keep in mind when tuning OpenContent's JVM on older versions utilizing Java 1.7 or lower is that OC typically needs a higher PermGen space in the JVM due to the number of loaded classes.  We typically recommend that 256 MB are set aside for PermGen space when running Java 7 or lower.

On both Windows and Linux the parameter to add is:

```console
-XX:MaxPermSize=256m
```
PermGen Notes:
- Java 8 removed the need for PermGen space in the heap.
- When using a larger heap size (ex: 8 GB instead of 4 GB), there is generally no need to increase the MaxPermSize over recommended 256 MB amount.  This is because the PermGen space only needs to be large enough to hold the loaded classes.  Adding more PermGen space will only waste heap space.

### Alfresco Memory Settings
For Alfresco on Windows, you cannot edit the `CATALINA_OPTS` directly.  You must modify the service properties by following these steps:

1. Open a command prompt as an administrator
1. cd to `${alfresco.home}\tomcat\bin`
1. Execute the following command, replacing the token as appropriate: `tomcat7w.exe //ES//{alfresco-service-name}`
1. In the Java tab, modify the `-Xms`, `-Xmx` and `-XX:MaxPermSize` values as appropriate
1. Click OK

## Weblogic Deployments
When deploying to weblogic, there may be conflicts with the XML parsing jar files included in in OpenContent.  To fix these, remove the following jar files from OpenContent prior to deployment:

- `slf4j-api-*.jar`
- `xalan-*.jar`
- `xercesImpl-*.jar`
- `xml-apis-*.jar`
- `xmlbeans-*.jar`

Additional testing will be needed to account for changes made in WebLogic versions.

## JBOSS Deployments

When deploying to JBOSS, check out the [external properties page.](https://github.com/tsgrp/OpenContent/wiki/External-Properties#deploying-oc-on-jboss-wildfly)

## License File
OpenContent must be able to locate either a floating or a text-based license file in order to start up properly.  For client deployments, the license files are typically provided as part of the deployment process.

License files can be deployed as part of the OpenContent WAR or AMP (for Alfresco), or can be placed manually on the server in a shared classpath folder.  

License file location - outside the webapp:

- Alfresco: `${alfresco.home}/tomcat/shared/classes/alfresco/module/com.tsgrp.opencontent/license`
- Everything else: `${tomcat.home}/shared/classes/license` 

License file location - inside the webapp:

- Alfresco: `${alf.webapp.home}/WEB-INF/classes/alfresco/module/com.tsgrp.opencontent/license`
- Everything else: `${oc.webapp.home}/WEB-INF/classes/license` 

Note that with Tomcat's default settings, if license files are included in both locations, the `WEB-INF` license file inside the webapp will win.  For clarity, we recommending only including one or the other.

## Documentum Install
Before installing OpenContent, you must [build OpenContent](https://github.com/tsgrp/OpenContent/wiki/Building-OpenContent) based the target environment.  TSG typically performs this task for our clients.  The build will generate the necesary deployment files (a WAR file, or an AMP file for Alfresco).  

After building, verify the following properties:

- `WEB-INF/classes/dfc.properties`
  - Verify the docbroker and global registry information
- `WEB-INF/classes/project-placeholders.properties` and `WEB-INF/classes/override-placeholders.properties` 
  - Verify that properties from `dctm-defaults.properties` are overridden properly.  Remember that the override-placeholders has precedence over project-placeholders.  You must override the following properties:
    - Email server information: smtpServer, emailUser, emailPassword
    - dctm.dictionary.*

[Click here](https://github.com/tsgrp/OpenContent/wiki/Encrypting-a-Password) for instructions on how to encrypt passwords.

Inspect other properties files.  Ensure that defaults not overridden in your `project-placeholders.properties` or `override-placholders.properties` files are valid.  If any are not valid, override the property and rebuild.

To install OpenContent for Documentum, simply deploy the OpenContent.war file to your Java application server of choice.  Using Apache Tomcat as an example:

1. Stop Tomcat
1. Place the OpenContent.war file in the `${tomcat.home}/webapps` folder
1. Start Tomcat

### Documentum Formats
OpenContent relies on mime types rather than content types to ensure HPI and other applications can work with file formats in a cross-repository manner.  Therefore, you must ensure that the `dm_format` objects are setup properly.  See the table below:

Format Name | Mime Type | Notes
--- | --- | ---
json | application/json | Ensure the json format exists.  It should be installed with the hpi.dar.  In HPI 2.2 and below, a format with the name of `application/json` and mime type `application/json` is required as well.
msg | application/vnd.ms-outlook | This format should exist, but we have seen instances where a mime type is not set
?? | ?? | Inspect the file formats in the `WEB-INF/classes/oc-config-dctm.xml` file.  Ensure that any formats your users will work with are present and match values in your repository's `dm_format` table.

To manage formats in the repository, login to DA as a repository administrator (typically dmadmin). Navigate to Administration / Formats.  Search for the desired format, right click it and choose 'Properties' to manage the format's values.

### Shared DFC
In some client deployments, the DFC is located in a shared location on the server classpath rather than located within the individual war files.  If this is the case for your environment, the following jar files should be removed from the `OpenContent.war`:

- `dfc-*.jar`
- `aspectjrt-*.jar`
- `certj-*.jar`
- `cryptojce-*.jar`
- `cryptojcommon-*.jar`
- `jcmFIPS-*.jar`

## Alfresco Install
OpenContent is installed into Alfresco as an embedded sub-system:

1. Build the `tsgrp-opencontent.amp` from source.  See [[Building OpenContent]].  TSG typically executes this task for our clients.
1. Shutdown Alfresco server.
1. Install the OpenContent AMP to the alfresco repository.  This can be done a number of ways:
  - Run the `apply_amps` script in Alfresco's `bin` folder.  This option will apply _all_ AMPs in the `amps` folder.  Note that if your replacing an existing installation, you must use the `-force` argument.
  - Alternatively, you can install the OC AMP only using the mmt jar:
    - Navigate to the ${alfresco.home} directory. Open a command prompt at this location.
    - Run the command: 
      - `java -jar bin/alfresco-mmt.jar install amps/tsgrp-opencontent.amp tomcat/webapps/alfresco.war -force -verbose`
1. Verify the original alfresco.war in the ${alfresco.home}/tomcat/webapps directory was backed up to a file named alfresco.war-1234567890123.bak and a file called alfresco.war exists with a date modified of today.

1. Open the web-fragment.xml directly inside the new alfresco.war, and verify that the xml file exists and appears correctly.:
  * Open `${alfresco.home}/tomcat/webapps/alfresco.war/WEB-INF/lib/{2.alfrescoEmb_jar}\META-INF\web_fragment.xml`
  * Verify the file appears as:

        ```xml
        <web-fragment>
            <servlet>
                <servlet-name>OpenContent</servlet-name>
                <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
                <init-param>
                    <param-name>contextConfigLocation</param-name>
                    <param-value>/WEB-INF/classes/alfresco/module/com.tsgrp.opencontent/config/oc-rest-spring.xml</param-value>
                </init-param>
                <load-on-startup>1</load-on-startup>
            </servlet>
            <servlet-mapping>
                <servlet-name>OpenContent</servlet-name>
                <url-pattern>/OpenContent/*</url-pattern>
            </servlet-mapping>

            <filter>
                <filter-name>OCTimingFilter</filter-name>
                <filter-class>com.tsgrp.opencontent.rest.filter.OCTimingFilter</filter-class>
            </filter>
            <filter-mapping>
                <filter-name>OCTimingFilter</filter-name>
                <url-pattern>/OpenContent/*</url-pattern>
            </filter-mapping>
        </web-fragment>
        ```
1. Navigate to the `${alfresco.home}/tomcat/webapps/alfresco/WEB-INF/classes` folder
    - `project-placeholders.properties` and `override-placholders.propertes` (remember that override-placeholders has precedence). Verify the following properties:
        - Email server information: smtpServer, emailUser, emailPassword
1. If you're only installing OpenContent, start the Alfresco server.  If you're installing HPI and/or OpenAnnotate to the Alfresco server, continue on with the HPI/OA installation. 
  - The next step for the HPI/OA install would be to stop the server, so there's no point in starting it up, just to immediately stop it.

### Ensure Alfresco is Accessible via JMX
For some installations, it is necessary to access Alfresco via JMX, for example so that you can kick off Active Wizard jobs at will. See [Alfresco's Documentation](http://docs.alfresco.com/) for more information on how to enable JMX access to Alfresco:

- [Instructions for 5.2](http://docs.alfresco.com/5.2/tasks/jmx-access.html)
- [Instructions for 5.1](http://docs.alfresco.com/5.1/tasks/jmx-access.html)
- [Instructions for 5.0](http://docs.alfresco.com/5.0/tasks/jmx-access.html)
- [Instructions for 4.2](http://docs.alfresco.com/4.2/tasks/jmx-disable.html)

#### Connecting to Alfresco via JMX
To connect to Alfresco via JMX, insure that alfresco is started and follow these steps:

1. Open up `jconsole.exe`, which is found in the bin directory of your Java installation directory.
1. Depending on what type of system you are on (Linux vs. Windows) and how Alfresco is started (command line vs. Windows service), the Alfresco tomcat may display as a local java process.  Double click it to launch the JMX console.
1. If the alfresco Java process is not listed (typically on Windows when Alfresco is started as a service), first try connecting to the process with a blank Process Name.  If this doesn't work, you must connect via Remote Process.  Obviously, you must connect using this Remote Process method if Alfresco is running on another machine - just swap `localhost` and the port for the target alfresco host and port.
  - URL: `service:jmx:rmi:///jndi/rmi://localhost:50500/alfresco/jmxrmi`
  - Username: `controlRole`
  - Password: `change_asap` (or whatever you changed it to)
  - Click 'unsecure' if prompted

#### TSG Notes
On Alfresco 5.1.1, we have seen issues with connecting via JMX on a Windows machine when Alfresco is started as a service.  Note that this seems to be fixed with Alfresco 5.2.x.

- If you are following Alfresco's instructions only, you can connect to JMX only if the Alfresco tomcat is started from a command line.
  - Execute this statement to start up Alfresco in `${alfresco.home}/tomcat/bin`, replacing your alfresco tomcat service name appropriately: `tomcat7.exe //TS//alfrescoTomcat-1`
  - You should now be able to connect to alfresco tomcat via JMX
- If you would like to start up Alfresco tomcat as a service, follow Alfresco's instructions for setting up JMX, but additional properties are needed in the Java options as well.  See below.  Additionally, if the blank Process Name doesn't work for you, the connection string changes to:
  - `service:jmx:rmi:///jndi/rmi://localhost:50500/jmxrmi`

Note - if you connect via the blank Process Name on windows, but do no see the Alfresco item in the MBeans tab, you must connect with the Remote Process method.

*Additional Java Options needed for Alfresco 5.1.1*
```
-Dcom.sun.management.jmxremote.port=50500
-Dcom.sun.management.jmxremote.authenticate=false
-Dcom.sun.management.jmxremote.ssl=false
```

### Disable User Auto-Creation
By default, alfresco allows users to be created on the fly if a client tries to access a user that doesn't exist.  Typically this is not desired.  It is recommended to disable this feature by making the following update in `alfresco-global.properties`:

`create.missing.people=false`
