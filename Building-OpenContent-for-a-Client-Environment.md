While [[Building OpenContent]], you may want to build for a client environment.  Here is the information that you will need in order to setup the proper overlays:

## OC Specific Information
- Application Server (i.e. Tomcat) installation folder
- Application Server Java version
- Full URL (including port if not 80) where HPI, OpenContent, Wizard, and OpenAnnotate will be installed.
- SMTP Server information - if email will be sent from OpenContent
  - SMTP Server Name and port
  - User/password - if authentication is needed
  - TLS Required?
- Picklists for HPI

## Documentum Specific Information
- Documentum Version
- dfc.properties
- Docbase name
- Repository superuser account information.  OpenContent uses this during startup to read the repository Data Dictionary
  - Username
  - TSG Encrypted Password.  See [[Encrypting a Password]]

## Alfresco Specific Information
- Alfresco Version
- Full URL to `/alfresco`
  - Since OC is installed as an Alfresco subsystem, TSG recommends that HPI, OpenAnnotate, and the Wizard admin be installed to a different Tomcat server in production environments.  This means that you will need to [handle CORS appropriately](https://github.com/tsgrp/hpi/wiki/Enabling-Cross-Origin-Resource-Sharing-(CORS))
- Alfresco install path
- Content Model(s)
- Whether or not MSG emails should be converted to PDF by OpenContent.

## JBoss / Weblogic Specific Information
- Clients will sometimes use an Apache server other than Tomcat.
- Some Apache server's other than tomcat use a shared classpath and include jar's of their own.
- Thus jars included by the server itself, or other webapps can conflict with those we have in OC.
- Because of this The following jars should be remove from the generated OpenContent build
    - `xalan-x.x.x.jar`
    - `xercesImpl-x.x.x.jar`
    - `xml-apis-x.x.x.jar`
    - `xmlbeans-x.x.x.jar`
- The following .class files will need to be removed from their corresponding JARs
    - `stax-api-x.x.x.jar` - `QName.class`
    - `axis2-x.x.x.jar` - `QName.class`