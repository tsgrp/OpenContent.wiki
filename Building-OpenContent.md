This guide overviews how to build OpenContent from source into an OpenContent.war.  Note that for Alfresco, you do not build an OpenContent.war file - OpenContent is deployed as an Alfresco subsystem.

## Configure Your Build Environment
To configure your build environment, follow these steps:

1. Create a build properties for your machine in the format: build-<COMPUTERNAME>.properties.
1. Create a setenv for your machine in the format: setenv-<COMPUTERNAME>.bat.  This file is not needed if you have the environment variables configured elsewhere.
1. Create an overlay folder for your machine in the 'overlay' folder.  Your overlay folder should have at least a 'classes' subfolder.  After creating, the folder structure should be: ./overlay/${your-overlay-name}/classes.  Alternatively, you can use an existing overlay.

## Build Properties
The only required property is the overlay property.  Set this value to the overlay you would like to use during the build.  If you do not define an ovelay, you must do so at build time with an -Poverlay switch in the gradle command.

You can also define a warBaseName here.  This will tell the build to create a war file with a name other than OpenContent.war.  Note that this setting only works for REST builds.

## Environment Variables
You must have environment variables set properly for the OC build to work.  Here are the important properties to set:

* **OC_ROOT** - should point to the root folder for your OpenContent instance.  This folder should contain the OpenContent and SOAPWebServices folders.
* **OC_HOME** - should point to your project folder.  If you copy your setenv from another project be sure to update your OC_HOME or you'll end up building your old project unexpectedly!  This can also happen when branching and merging between branches.  If your build seems off, double check your OC_HOME.
* **OC_DEPLOY** - should point to the folder where you want the OpenContent.war to be deployed to

If your build uses SOAP, you must definte these additional properties:

* **AXIS2_HOME**
* **OC_SOAP_PROJECT** - the path to the SOAP project you'd like to build
* **OC_SOAP_BUILD_ARGS** - additional build args.  Typically contains the path to the final war file the soap build generates

## Building OpenContent
If your project was setup with a build batch file, building OpenContent can be as simple as navigating to the command prompt and typing:

    build-oc

By default, the build-oc script calls the current machine's setenv and then executes the following gradle command:

    gradle -x test clean war deploy


If you would like to run the gradle command directly, there are some other helpful tasks that you may want to use, including:

* jettyRunWar - build and run OC in Jetty
* assembleAmpConfigs - used for Alfresco

Note that these extra tasks only make sense when building for REST only.  If your project uses a SOAP build, you must build the OC.war via a gradle command and then an Ant build of the SOAP project.  The default build-OC-with-soap.bat script does all this for you.

To see all tasks, simply run:

    gradle tasks





**Pull down OpenContent and SOAP from SVN:**
* Repo: http://svn.tsgrp.com/repos/tsg/webservices/trunk/SourceCode  - can be placed in C:\Projects\OC\trunk\SourceCode for instance. This will make your SourceCode folder contain both OpenContent and SOAPWebServices folders.

**Pull down HPI from SVN:**
* Repo: http://svn.tsgrp.com/repos/hpi/trunk/code – can be placed in C:\Projects\HPI\trunk\code for instance

* Required resources: Java JDK (min version 1.6), Apache Ant, Axis2 version 1.4.1 (exact version required), Apache Tomcat 6.x, Gradle
* Go to \SourceCode\OpenContent\projects\tsg\wizardDctm
* Using WAVELAND’s files as an example, write your own build-{computername}.properties and setenv-{computername}.bat files using your computer’s given name (e.g., CLIFTON, NEWPORT, OHARE).
Don’t worry, the files are short
* For the .properties file, simply change the name to your computer’s name. Use this properties file to specify which overlay you intend to use (see the overlay folder for examples. overlays are usually responsible for specifying which Dctm docbase to connect to, as well as any computer-specific files, such as a rebel.xml for jRebel, or any other files that you want overridden only on your personal build).
* For the .bat file, alter the paths to fit the appropriate directories on your machine
* Once the .properties and .bat files are set up, open a command prompt in the wizardDctm folder and run "build-OC.bat". If everything has been set up appropriately, and if GRADLE_HOME/bin is on your path, the OpenContent.war will build and deploy to the TOMCAT_HOME/webapps folder specified in your .bat file.
* In your TOMCAT_HOME/bin folder, open a command prompt and enter the following two commands: "set JAVA_OPTS=-XX:PermSize=128m", then run "catalina start". If you wish to debug OpenContent remotely (using Eclipse or another IDE), instead run "catalina jpda start".