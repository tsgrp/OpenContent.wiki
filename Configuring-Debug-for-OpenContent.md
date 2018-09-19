Debugging allows you to step through your code as it's running.  It's immensely helpful.

## OC for Alfresco on Windows
Since Alfresco's tomcat instance is installed as a service, configuring it to debug can be difficult.  Follow the steps below to set up Alfresco for debugging:

### Launch Tomcat Properties Dialog
1. Make sure your Alfresco server is down.
1. Open a command prompt.  If you are using windows 7, you must run cmd.exe as Administrator (right click the shortcut and choose 'Run as Administrator').
1. Navigate to `$ALFRESCO_HOME/tomcat/bin`
1. Find the `{alfrescoServiceName}w.exe` file By default it's `alfrescoTomcatw.exe`, but can be something different if you have more than one alfresco installed. For example: `alfrescoTomcat-2w.exe`
1. Execute: `{alfrescoServiceName}w.exe //ES/{service-name}`, changing the parts in brackets as necessary.
    - Default: `alfrescoTomcatw.exe //ES/alfrescoTomcat` 
    - Another Example: `alfrescoTomcat-2w.exe //ES/alfrescoTomcat-2`
    - Note, on Alfresco 4.x, this changes to `tomcat6w.exe //ES/{alfresco-service-name}`.  For example: `tomcat6w.exe //ES/alfrescoTomcatnum1`
1. This will launch the alfrescoTomcat Properties dialog

### Configuring Debug
To allow remote debuggers, add the following two lines to the bottom of the Java Options textarea:

```
-Xdebug
-Xrunjdwp:transport=dt_socket,address=8000,server=y,suspend=n
```
Source: http://www.bytefoundry.co.uk/blog/?p=54

Note that if you have multiple tomcats on your machine, you may need to change the socket address to another value other than 8000.  For example, your Tomcat that hosts OpenAnnotate/HPI/AW Admin may already be using port 8000.  You can tell for sure in either place by looking in the following file: `$tomcat.home/bin/catalina.bat`.  Then look for what the `JPDA_ADDRESS` variable is set to.

[Check out this article on the TSG wiki](http://wiki.tsgrp.com/index.php/Debugging_a_Tomcat_runtime_in_Eclipse) for instructions on how to set up Eclipse to debug.  See below for instructions specific to OpenContent.

## OC for Anything Else

### Configuring Debug
The TSG wiki has a nice article on how to configure debug in Eclipse.  [Check it out here](http://wiki.tsgrp.com/index.php/Debugging_a_Tomcat_runtime_in_Eclipse).  It's for an older version of Tomcat and Eclipse, but the process hasn't changed.  See below for instructions specific to OpenContent.

## Configuring Eclipse to Debug

1. Open the Debug Configurations dialog
2. Create a new Remote Java Application debugger
3. Set the project to 1.core (or any other oc project - it doesn't really matter)  If none of your projects are showing up, go back and confirm that you followed the steps to import the project into Eclipse correctly.  You should see the modules listed in your package explorer.
4. Set the port to your JPDA_ADDRESS port, typically either 8000 or 9999
5. In the source tab, add anything running on the target tomcat that you'd like to debug.  Typically, this is all of the OC projects along with everything else you need.
6. Save and debug!