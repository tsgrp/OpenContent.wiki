OpenContent is deployed as an Alfresco Subsystem, so building it is a little different than building an OpenContent.war file.

Alfresco uses OC as a subsystem that we will install using Gradle.

* Install Alfresco using the installer for your OS.
* Once Alfresco is installed, pull down OpenContent:     
    * Repo: http://svn.tsgrp.com/repos/tsg/webservices/trunk/SourceCode/OpenContent - Can be placed in C:\Projects\OC\trunk for instance

We are going to install OC as a Subsystem of Alfresco:
* Start up Alfresco normally to allow it to initialize and create the database.
* Navigate to the project directory you want to run from: e.g. OC/projects/clients/cmhr or OC/projects/tsg/hpiAlfresco
* Create a build-YOURCOMPUTER.properties file and create the alfrescoHome property:

    * ```alfrescoHome```: points to the root alfresco directory (where tomcat and alf_data are contained, e.g. C:/Alfresco/alfresco-enterprise-4.2.1) 

* Run the following from cmd line while inside the project directory in OC: ```gradle installAmp```
    * The ```gradle installAmp``` command will attempt to delete your ALFRESCO_HOME/webapps/alfresco directory. Gradle does not do this quickly, so feel free to delete alfresco directory yourself to save build time.
    * **NOTE: You must build with at least Java 7 for Alfresco 4.1+ - otherwise the gradle command will fail. If you are building with Alfresco 4.0.x, you must use Java 6.**
* You can also run the following command to deploy files directly into your exploded webapp: ```gradle installDevelopmentAmp```
* Add servlet mappings to OC's REST API (web.xml):

    * Open alfresco/tomcat/webapps/alfresco/WEB-INF/web.xml
    * Open OC/Trunk/war/WEB-INF/web.xml
    * Copy the ```<servlet>``` and ```<servlet-mapping>``` xml groups from the source code web.xml to Alfresco's web.xml

* Start Alfresco and verify that you can hit REST endpoints (or just try to log in using HPI or whatever you're using to access the repository)

**TODO: what about SOAP stubs (For flex / AW Admin?)**