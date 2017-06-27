Use this page to troubleshoot JRebel issues as it relates to OpenContent.  If you come across a scenario not referenced on this page, please add the solution!

## JRebel is not printing any output to the console log
If you don't see the JRebel output at all in the log files (see below) then ensure that your JAVA_OPTS variable is properly configured and pointing to a valid `jrebel.jar` file.  See the [[Configuring JRebel for OpenContent]] page for more details.

If your `JAVA_OPTS` are correct, you can generate a jrebel.log file by adding the 

```
-Drebel.log=true
```
JVM property.  This will generate a log file in the JRebel home directory that should give you a better idea of what's going on.  Side note, if you contact JRebel support (talk to the OC PM about referencing the TSG order number), they're probably going to want this log file.

## Verify that JRebel is Starting Properly
After configuring JRebel starting your Tomcat server, you should see the message below indicating JRebel successfully started near the top of the console output.

Note that for Alfresco, this output is written to the `tomcat/logs/<service-name>-stdout.<date>.log` file.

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

## JRebel is loading, but says my license is invalid
If you see a message in the JRebel startup that looks like this:

```
2014-08-06 08:41:08 JRebel:  UNABLE TO INITIALIZE LICENSING - NO LICENSE FOUND
2014-08-06 08:41:08 JRebel:                                                           
2014-08-06 08:41:08 JRebel:  Please run JRebel Configuration Wizard to apply for      
2014-08-06 08:41:08 JRebel:  evaluation license.    
```

First, ensure that you ran the licensing tool as described on the [[Installing JRebel for OpenContent]] page.  If your license has been validated, then the problem is most likely that for some reason JRebel isn't picking up your `rebel.properties` file.  To fix the issue add the `rebel.properties` JVM property upon startup.  For example:

***Alfresco Windows JVM Args***
```
-Xverify:none
-javaagent:C:\jrebel\jrebel.jar
-Drebel.properties=C:\Users\gsteimer\.jrebel\jrebel.properties
```

***JVM Args for Anything Else***
```
set JAVA_OPTS=-javaagent:%REBEL_HOME%\jrebel.jar -Drebel.properties=C:\Users\gsteimer\.jrebel\jrebel.properties %JAVA_OPTS%
```

You may also see a message like this:
```
2017-06-27 10:23:16 JRebel:  UNABLE TO INITIALIZE LICENSING - NO LICENSE FOUND
2017-06-27 10:23:16 JRebel:  Failed to acquire a seat from License Server!
```

If this is the case, and you are on Alfresco with two Tomcats (one for alfresco, another for HPI/OA/WizardAdmin), whichever server you start up first will get the JRebel seat.  Given that you probably want to have JRebel for OC, be sure to start up your Alfresco tomcat _before_ the external Tomcat.

If this doesn't fix your problem, generate the `jrebel.log` file as described above to get more information.

## JRebel is wiring up my Alfresco Behaviors multiple times
If you're using JRebel with Alfresco behavior classes, the behaviors will get re-initialized each time JRebel reloads the jar file.  This causes behaviors to run multiple times - 1 + the number of times JRebel has reloaded the jar.  For some behavior classes, this is ok.  For others, like `TSGControlledDocBehaviors` it can cause errors or other serious issues (Ex: document lifecycle out of sync).

There are two ways to get around this problem

### Account for class reloading in code
To account for this in code, ensure that the behaviour's `init()` method handles the case where the class is initialized more than once.  For example:

```java
    private static boolean initialized = false;	
	public void init()
	{		
	    logger.info("in init");
	    if (initialized) { return; } else { initialized = true; }
	    logger.info("still in init - behaviours will be bound");
	    //normal initialize code follows...
        }
```


### Exclude behaviours from JRebel
To exclude behaviours from JRebel reloading, ignore the correct packages in your `rebel.xml`.  For example:

```xml
<dir name="C:\projects\OpenContent\webservices\SourceCode\OpenContent\modules\tsg\2.alfrescoEmb\bin">
	<exclude name="com/tsgrp/alfresco/behaviour/**" />
	<exclude name="com/tsgrp/alfresco/wizard/behaviour/**" />
</dir>
```

## OpenContent is failing all the sudden - what's going on?
When developing with JRebel it's important to remember that the OC projects in your `rebel.xml` are always loaded from where your IDE is placing them.  Because of this, **it doesn't matter what's in the OC jar files** on the server in `WEB-INF/classes`.  If OC stops working all of the sudden, try these common fixes:

### Rebuild your IDE workspace
Clean and refresh your Eclipse or IntelliJ workspace.  Ensure that eclipse has the latest build.  If you come in to the office, pull the latest from SVN, build OC and start Tomcat with JRebel, odd things can happen.  Remember to refresh your IDE workspace after every svn:update.

### Rebel.xml pointing to the expected location?
Check your deployed `rebel.xml` file.  

Does it **include the expected OpenContent modules**?  For example, you may have copied an old rebel.xml file that tells JRebel to look at `2.dctm/bin` but you really want it to look at `2.alfrescoEmb/bin`.

Does it match **where your IDE is building .class files**?  It's common for this to get out of synch after creating or merging a branch.  For example, you may have been developing on trunk with jrebel looking at your trunk workspace.  After creating a feature branch in a separate workspace, you don't see any of your feature branch OC updates working at all.  This is because after you branched, your rebel.xml is still looking at your trunk workspace.  To fix, update your rebel.xml in your branch to point to your branch workspace.  When merging back, ideally, don't merge any rebel.xml files.  If you do, you'll have to remember to change them back to your trunk workspace.  You only need to worry about this if you create a fresh checkout of your branch.  If you're using `svn:switch` and keeping the same IDE workspace, then this is less of an issue.

### Code working without JRebel?
If you still can't figure out what's going on, take JRebel out of the equation.  Stop your server and comment out or remove the `-javaagent:%REBEL_HOME%\jrebel.jar` from your `JAVA_OPTS`.  Rebuild OC and restart your server - do you still see issues?  If not, then likely JRebel was loading .class files from somewhere you're not expecting.  If you still see issues, then hey - don't shoot the messenger... It's your code.

## Tips for debugging while JRebel is active
If you're trying to debug and hot deploy code with JRebel at the same time, the debugger can get tripped up.  Try working this way when you're debugging and want to modify code:

1. Disconnect the debugger
1. Update your code
1. Run the code again without the debugger so JRebel picks up the changes and hot deploys the new code
1. Connect the debugger again

After the hot deploy happens and you reconnect the debugger, you should be able to debug through your updated code.
