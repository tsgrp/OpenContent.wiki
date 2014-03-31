**NOTE** - this guide is in development and not complete

## Repository Support
OpenContent is supported on the following ECM platforms:

ECM Platform | Minimum Version
--- | ---
EMC Documentum | 5.3 SP6.5 and above
Alfresco | 4.0.2.9 and above

## Download
If you are installing a TSG product that utilizes OpenContent (for example, HPI), you already have the OpenContent download necessary.  However, OpenContent can also be downloaded from our downloads page here: http://www.tsgrp.com/misc/SourceCode.jsp

## Understand Configuration Files
Before installing, it's important that you understand how OC is configured.  Please see read the OpenContent Configuration guide [here](https://github.com/tsgrp/OpenContent/wiki/OC-Configuration-Files).

## Documentum Install

Update before install:
- WEB-INF/classes/dfc.properties
  - docbroker and global registry information
- WEB-INF/classes/dctm-defaults.properties ? or tell users to put in project-placeholders.properties?
  - smtp information
- WEB-INF/classes/project-placeholders.properties
  - smtp information
  - dctm dictionary user name / password encrypted with the tsgrp.jar (must be a superuser)

Inspect other properties files.  Ensure that defaults not overridden in your project-placeholders.properties file are valid.  If any are not valid, override the property.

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