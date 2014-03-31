**NOTE** - this guide is in development and not complete

## Supported Versions
### ECM Respository
OpenContent is supported on the following ECM platforms:

ECM Platform | Minimum Version
--- | ---
EMC Documentum | 5.3 SP6.5 and above
Alfresco | 4.0.2.9 and above

### Java
OpenContent requires Java 1.5 or above.  Consult your repository of choice for more detailed requirements.  For example, Alfresco 4.0 and 4.1 require Java 1.6.  Alfresco 4.2 requires Java 1.7.

## Download
If you are installing a TSG product that utilizes OpenContent (for example, HPI), you already have the OpenContent download necessary.  However, OpenContent can also be downloaded from our downloads page here: http://www.tsgrp.com/misc/SourceCode.jsp

## Understand Configuration Files
Before installing, it's important that you understand how OC is configured.  Please see read the OpenContent Configuration guide [here](https://github.com/tsgrp/OpenContent/wiki/OC-Configuration-Files).

## Documentum Install
Before installing OpenContent, you must update configurations based on your environment.  Open the OpenContent.war file using a Zip viewer such as 7-zip and edit the following files.  Alternatively, you can explode the war file, edit the configuration files, and then re-create the war file.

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

## Alfresco Install
1. Download the tsgrp-opencontent.amp.
2. Copy tsgrp-opencontent.amp to {ALFRESCO_HOME}/amps folder.
3. Shutdown Alfresco server.
4. Delete the {ALFRESCO_HOME}/tomcat/webapps/alfresco directory.
5. Navigate to the {ALFRESCO_HOME} directory. If using Windows, open a command prompt at this location.
6. Run the command: `java -jar bin/alfresco-mmt.jar install amps/tsgrp-opencontent.amp tomcat/webapps/alfresco.war -force -verbose`
7. Verify the original alfresco.war was backed up to a file named alfresco.war-1234567890123.bak and a file called alfresco.war exists with a date modified of today.
8. Start the server.
9. Stop the server.
10. Add servlet mappings to OC's REST API:
    * Open {ALFRESCO_HOME}/tomcat/webapps/alfresco/WEB-INF/web.xml.
    * After the other `<servlets>`, add the following:

        ```html
        <!-- TSG OpenContent -->
        <servlet>
            <servlet-name>rest</servlet-name>
            <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
                <init-param>
                    <param-name>contextConfigLocation</param-name>
                    <param-value>/WEB-INF/classes/oc-rest-spring.xml</param-value>
                </init-param>
            <load-on-startup>1</load-on-startup>
        </servlet>
    
        <servlet-mapping>
            <servlet-name>rest</servlet-name>
            <url-pattern>/rest/*</url-pattern>
        </servlet-mapping>
        <!-- End TSG OpenContent -->
        ```
11. Start the server.