TODO - Installation Guide Needed.  Thoughts/Notes:

1. Installation should be based on what we include on our downloads page
1. Include instructions on deploying OpenContent for Standalone Tomcat (for Dctm or Solr) and Alfresco
1. Eventually, we'll need instructions for configuring Activiti when users need to use:
    - Active Wizard
    - HPI Notifications


Property files explanation
- defaults properties - defaults, shouldn't be modified
- project-placeholders - settings for your project (values should not change per environment)
- override-placeholders - settings that may change per environment.  Properties here always win.


Update before install:
- WEB-INF/classes/dfc.properties
  - docbroker and global registry information
- WEB-INF/classes/dctm-defaults.properties ? or tell users to put in project-placeholders.properties?
  - smtp information
- WEB-INF/classes/project-placeholders.properties
  - smtp information
  - dctm dictionary user name / password encrypted with the tsgrp.jar (must be a superuser)

Inspect other properties files.  Ensure that defaults not overridden in your project-placeholders.properties file are valid.  If any are not valid, override the property.
