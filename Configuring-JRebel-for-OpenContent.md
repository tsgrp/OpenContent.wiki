[JRebel](http://zeroturnaround.com/software/jrebel/) allows you to save your file in Eclispe/IntelliJ and see changes *right away*.  No more stop server/ build / start server cycle.

You need to activate your JRebel license before configuring JRebel to work with your environment.  See the [[Installing JRebel for OpenContent]] page for more details.

Note that TSG has a limited number of floating JRebel licenses. Each java process (ex: Tomcat) that you start with JRebel active takes up a license.  For this reason, please only start up a Tomcat with JRebel if you're going to be actively developing.  Also, remember that if you have Alfresco Tomcat up with JRebel, but you have another Tomcat running OpenAnnotate, if both are configured to startup with JRebel, you're taking up two licenses on the server.

If you're having issues with JRebel, see the [[Troubleshooting JRebel for OpenContent]] page.

## OC for Alfresco on Windows
Since Alfresco's Windows tomcat instance is installed as a service, configuring it for can be difficult.  Follow the steps below to setup Alfresco for JRebel on Windows:

### Launch Tomcat Properties Dialog
See [this page](https://github.com/tsgrp/OpenContent/wiki/Configuring-Debug-for-OpenContent#launch-tomcat-properties-dialog) for instructions on how to launch the tomcat properties dialog.

Or open regedit, find your service name, and edit the Java Options.

### Configuring JRebel
If you want to use JRebel on your Alfresco Tomcat, add the following lines to the bottom of the Java Options textarea:

**JRebel 7.x or above**
```
-Xverify:none
-agentpath:C:/jrebel/lib/jrebel64.dll
-Drebel.properties=C:\Users\{your-user}\.jrebel\jrebel.properties
```

**JRebel 5.x or 6.x**
```
-Xverify:none
-javaagent:C:/jrebel/jrebel.jar
-Drebel.properties=C:\Users\{your-user}\.jrebel\jrebel.properties
```

Replace the path to your jrebel jar or dll with the actual path. Note that unlike a normal catalina.bat file, you cannot use your %REBEL_HOME% environment variable. You must include the entire path.

Obviously, the path to your jrebel.properties is just an example.  Replace it with the actual path.

After saving your changes, restart your Alfresco Tomcat.  The first time you start up your server with JRebel 7.x, Jrebel will send you an activation URL.  You need to activate your license by clicking the link before JRebel will work properly.  Activate using the link and restart your server to start using JRebel.

## OC for Anything Else

### Configuring JRebel
Ensure JRebel is installed and you have a %REBEL_HOME% environment variable.  Edit your ${tomcat.home}/bin/catalina.bat file and add the following lines below the big comment at the top:

**JRebel 7.x or above**
```
rem use JRebel
set JAVA_OPTS=-agentpath:%REBEL_HOME%\lib\jrebel64.dll %JAVA_OPTS%
```

**JRebel 5.x or 6.x**
```
rem use JRebel
set JAVA_OPTS=-javaagent:%REBEL_HOME%\jrebel.jar %JAVA_OPTS%
```

As with above, the first time you start up your server with JRebel 7.x, Jrebel will send you an activation URL.  You need to activate your license by clicking the link before JRebel will work properly.  Activate using the link and restart your server to start using JRebel.

**Alfresco OC on Mac Example**
```
$ cat tomcat/bin/setenv-jrebel.sh
#!/bin/bash
export REBEL_HOME=/Applications/alfresco-content-services/tomcat/jrebel
export JAVA_OPTS="-agentpath:$REBEL_HOME/lib/libjrebel64.dylib -Drebel.log=true $JAVA_OPTS"
```

## Example rebel.xml for OpenContent
JRebel works by recognizing a `rebel.xml` file on the classpath that points to where classes should be loaded from.  In general, this will be the default output folder for any project in Eclipse or IntelliJ.  

First, create a new rebel.xml in your overlay's classes folder (non-Alfresco projects) or config folder (Alfresco projects).  **Do NOT commit a rebel.xml to a non-development overlay folder**.

For example, you would create a rebel.xml in: `projects/tsg/hpi-demo-dctm/overlay/callisto/classes` and/or `projects/tsg/hpi-demo-alf/overlay/callisto/config`.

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

For more information about the rebel.xml file, [see the JRebel documentation here](http://manuals.zeroturnaround.com/jrebel/standalone/config.html).