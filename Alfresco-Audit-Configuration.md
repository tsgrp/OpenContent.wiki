Alfresco has three built-in audit data producers:
* Alfresco-api - Low level summary of services and methods. Used for auditing workflow instantions, CRUD operations on users, listing search parameters, etc.
* Alfresco-node - used only to track data from the beforeDeleteNode policy
* Alfresco-access - High level auditing that encompasses a wide array of events including:
  - Logins (success and failures)
  - CRUD on nodes
  - Property updates
  - Aspect addition/removal
  - Content reads/updates
  - Check in/out and cancel
  - Versioning

This post will show you how to configure the Alfresco-access audits and send them to the ocAudit application so they will be accessible by HPI and the Alfresco Share dashlet

# Configuring Alfresco-Access Audits
## Configuring the ocAudit.xml
The first step is to configure the ocAudit application to accept alfresco-access audits. If you have installed the OpenContent amp, the ocAudit.xml should already be configured and installed. It can be found at `${alfrescoHome}/tomcat/webapps/alfresco/WEB-INF/classes/alfresco/extension/audit`. The ocAudit.xml is configured with all possible alfresco-access audit pathmappings, so all data for an enabled event will be stored in the audit.

## Enabling and Configuring Alfresco-access audits


  