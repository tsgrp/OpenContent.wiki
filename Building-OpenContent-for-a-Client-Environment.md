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
- Alfresco install path
- Content Model(s)
- Whether or not MSG emails should be converted to PDF by OpenContent.