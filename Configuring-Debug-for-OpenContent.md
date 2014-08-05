Why do either of these things?
- Debug allows you to step through your code as it's running.  It's immensely helpful.
- [JRebel](http://zeroturnaround.com/software/jrebel/) allows you to save your file in Eclispe/IntelliJ and see changes *right away*.  No more stop server/ build / start server cycle.

**NOTE** - You need to activate your JRebel license before configuring JRebel to work with your environment.  See the [[Installing JRebel for OpenContent]] page for more details.

## OC for Alfresco on Windows
Since Alfresco's tomcat instance is installed as a service, configuring it to debug and recognize JRebel can be difficult.  Follow the steps below to setup debug and/or JRebel:

### Launch Tomcat Properties Dialog
1. Make sure your Alfresco server is down.
1. Open a command prompt.  If you are using windows 7, you must run cmd.exe as Administrator (right click the shortcut and choose 'Run as Administrator').
1. Navigate to `$ALFRESCO_HOME/tomcat/bin`
1. Execute: `tomcat7w.exe //ES/alfrescoTomcat`
  - Change the tomcat exe name depending on your Alfresco / Tomcat version and the service name as necessary.  
  - For example, you could have something like: `tomcat6w.exe //ES/alfrescoTomcatnum1`
1. This will launch the alfrescoTomcat Properties dialog

### Configuring Debug
To allow remote debuggers, add the following two lines to the bottom of the Java Options textarea:

```
-Xdebug
-Xrunjdwp:transport=dt_socket,address=8000,server=y,suspend=n
```
Source: http://www.bytefoundry.co.uk/blog/?p=54

Note that if you have multiple tomcats on your machine, you may need to change the socket address to another value other than 8000.  For example, your Tomcat that hosts OpenAnnotate/HPI/AW Admin may already be using port 8000.  You can tell for sure in either place by looking in the following file: `$tomcat.home/bin/catalina.bat`.  Then look for what the `JPDA_ADDRESS` variable is set to.

[Check out this article on the TSG wiki](http://wiki.tsgrp.com/index.php/Debugging_a_Tomcat_runtime_in_Eclipse) for instructions on how to setup Eclipse to debug.  See below for instructions specific to OpenContent.

### Configuring JRebel
If you want to use JRebel on your Alfresco Tomcat, add the following two lines to the bottom of the Java Options textarea:

```
-Xverify:none
-javaagent:<path-to-your-jrebel.jar>
```

Replace the path to your jrebel.jar with the actual path. Note that unlike a normal catalina.bat file, you cannot use your %REBEL_HOME% environment variable. You must include the entire path to your jrebel.jar

After saving your changes, restart your Alfresco Tomcat and you should be good to go!

## OC for Anything Else

### Configuring Debug
The TSG wiki has a nice article on how to configure debug in Eclipse.  [Check it out here](http://wiki.tsgrp.com/index.php/Debugging_a_Tomcat_runtime_in_Eclipse).  It's for an older version of Tomcat and Eclipse, but the process hasn't changed.  See below for instructions specific to OpenContent.

### Configuring JRebel
Ensure JRebel is installed and you have a %REBEL_HOME% environment variable.  Edit your ${tomcat.home}/bin/catalina.bat file and add the following lines below the big comment at the top:

```
rem use JRebel
set JAVA_OPTS=-javaagent:%REBEL_HOME%\jrebel.jar %JAVA_OPTS%
```

## Configuring Eclipse to Debug

1. Open the Debug Configurations dialog
1. Create a new Remote Java Application debugger
1. Set the project to 1.core (or any other oc project - it doesn't really matter)
1. Set the port to your JPDA_ADDRESS port, typically either 8000 or 9999
1. In the source tab, add anything running on the target tomcat that you'd like to debug.  Typically, this is all of the OC projects along with everything else you need.
1. Save and debug!

## Example rebel.xml for OpenContent
JRebel works by recognizing a `rebel.xml` file on the classpath that points to where classes should be loaded from.  In general, this will be the default output folder for any project in Eclipse or IntelliJ.  

First, create a new rebel.xml in your overlay's classes folder (non-Alfresco projects) or config folder (Alfresco projects).  For example: `projects/tsg/wizardDctm/overlay/callisto/classes` and `projects/tsg/wizardAlfresco/overlay/callisto/config`.

Once you have the file created, set the output folders you want JRebel to watch.  In order for JRebel to work effectively, your IDE should be setup to update .class files whenever you make an update and save.  In Eclipse, the project should be configured to "Build Automatically".  Here's an example rebel.xml using Eclipse output folders:

```XML
<?xml version="1.0" encoding="UTF-8"?>
<application xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
             xmlns="http://www.zeroturnaround.com" 
             xsi:schemaLocation="http://www.zeroturnaround.com http://www.zeroturnaround.com/alderaan/rebel-2_0.xsd">

	<classpath>
		<dir name="C:\projects\OpenContent\webservices\SourceCode\OpenContent\modules\tsg\1.core\bin"></dir>
		<dir name="C:\projects\OpenContent\webservices\SourceCode\OpenContent\modules\tsg\1.core-client\bin"></dir>
		<dir name="C:\projects\OpenContent\webservices\SourceCode\OpenContent\modules\tsg\2.activiti\bin"></dir>
		<dir name="C:\projects\OpenContent\webservices\SourceCode\OpenContent\modules\tsg\2.dctm\bin"></dir>
		<dir name="C:\projects\OpenContent\webservices\SourceCode\OpenContent\modules\tsg\3.activitiDctm\bin"></dir>
		<dir name="C:\projects\OpenContent\webservices\SourceCode\OpenContent\modules\tsg\3.universal\bin"></dir>
		<dir name="C:\projects\OpenContent\webservices\SourceCode\OpenContent\modules\tsg\3.wizard\bin"></dir>
		<dir name="C:\projects\OpenContent\webservices\SourceCode\OpenContent\modules\tsg\3.wizard-client\bin"></dir>
		<dir name="C:\projects\OpenContent\webservices\SourceCode\OpenContent\modules\tsg\4.wizardDctm\bin"></dir>
	</classpath>

</application>
```
Choose the output folders you'd like JRebel to monitor using a ```<dir>``` element for each folder.

## Verify that JRebel is Starting Properly
After configuring JRebel starting your Tomcat server, you should see the following message indicating JRebel successfully started near the top of the console output:

```
2014-08-05 11:16:20 JRebel: #############################################################
2014-08-05 11:16:20 JRebel:
2014-08-05 11:16:20 JRebel:  JRebel 5.6.1 (201407221437)
2014-08-05 11:16:20 JRebel:  (c) Copyright ZeroTurnaround OU, Estonia, Tartu.
2014-08-05 11:16:20 JRebel:
2014-08-05 11:16:20 JRebel:  Over the last 30 days JRebel prevented
2014-08-05 11:16:20 JRebel:  at least 0 redeploys/restarts saving you about 0 hours.
2014-08-05 11:16:20 JRebel:
2014-08-05 11:16:20 JRebel:  Over the last 365 days JRebel prevented
2014-08-05 11:16:20 JRebel:  at least 67 redeploys/restarts saving you about 2.2 hours.
2014-08-05 11:16:20 JRebel:
2014-08-05 11:16:20 JRebel:  License acquired through license server
2014-08-05 11:16:20 JRebel:  at address http://localhost:9000.
2014-08-05 11:16:20 JRebel:
2014-08-05 11:16:20 JRebel:  Product licensed to Technology Services Group, Inc..
```

Additionally, during startup, you should see any configured watch directories written to the console:  For example:

```
2014-08-05 11:17:41 JRebel: Directory 'C:\projects\OpenContent\webservices\SourceCode\OpenContent\modules\tsg\1.core\bin' will be monitored for changes.
2014-08-05 11:17:59 JRebel: Monitoring properties in 'C:\Apache\apache-tomcat-7.0.52\webapps\OpenContent\WEB-INF\classes\override-placeholders.properties'.
```

