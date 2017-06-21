This guide overviews how to build OpenContent from source into an OpenContent.war.  Note that for Alfresco, you do not build an OpenContent.war file - OpenContent is an [Alfresco subsystem](https://github.com/tsgrp/OpenContent/wiki/Building-OpenContent-as-an-Alfresco-Subsystem) deployed via an AMP file.

Note - as of June 2017, OC utilizes Gradle 4.0.  See [[Upgrading Builds to Gradle 4.x]] for more information.

## Source
**Pull down OpenContent from SVN:**
* Repo: http://svn.tsgrp.com/repos/tsg/webservices/trunk/SourceCode/OpenContent  - can be placed in C:\Projects\OC\trunk\ for instance.  We will refer to this directory throughout this guide as `$OC_HOME`.

**Required resources:** Java JDK (min version 1.6), Apache Tomcat 6.x or above, Gradle

## OC Projects
OpenContent is not built from the root directory.  Instead, a project folder is created for every OC build and the build originates from this folder.  All projects are either stored in `$OC_HOME/projects/clients` or `$OC_HOME/projects/tsg`.

Before moving forward, decide which project you are going to build.  Be sure to talk to an OC technical architect before creating a new project.

## Configure Your Build Environment
To configure your build environment within your project folder, follow these steps:

1. Create a build properties for your machine in the format: `build-<COMPUTERNAME>.properties`.
1. Create a setenv for your machine in the format: `setenv-<COMPUTERNAME>.bat`.  This file is not needed for Alfresco builds and is only necessary for non-Alfresco builds if you would like Gradle to automatically deploy the `OpenContent.war` file.
1. Create an overlay folder for your machine in the 'overlay' folder.  Your overlay folder should have at least a 'classes' subfolder.  After creating, the folder structure should be: `./overlay/${your-overlay-name}/classes`.  Alternatively, you can use an existing overlay.

## Build Properties
Create your build-{computername}.properties` file using your computer’s given name (e.g., CLIFTON, NEWPORT, OHARE).  In the `.properties` file, the only required property is `overlay`.  Set this value to the overlay you would like to use during the build.  If you do not define an overlay, you must do so at build time with an -Poverlay switch in the gradle command.

You can also define a `warBaseName` property here.  This will tell the build to create a war file with a name other than `OpenContent.war`.

## Environment Variables
Since OC builds with Java, the `javac` command must be accessible on your `PATH`.  For non-Alfresco builds, you must also have a deploy directory set properly in order for the build to be able to automatically deploy the OC war file.  The build looks for an `OC_DEPLOY` environment variable.  Here is an example setenv bat file:

```bat
title OC
set TOMCAT_HOME=C:\Apache\apache-tomcat-7.0.52

:: Where OC Should be deployed
set OC_DEPLOY=%TOMCAT_HOME%\webapps
```

A *nix .sh script would be very similar but instead use Unix style scripting.

## Building OpenContent
If your project was setup with a build batch file, building OpenContent can be as simple as navigating to the command prompt and typing:

    build-oc

If you do not have a build script or prefer to call Gradle directly, typical commands include:

**Generate and deploy OpenContent.war**:
```
gradle clean build war deploy
```
**Generate tsgrp-opencontent.amp**:
```
gradle clean build amp
```
Special Alfresco AMP targets include::

* `amp` - build OC to an Alfresco AMP.  For the amp target to work properly, you must also include an `alfrescoHome` value your build properties file that points to the path to the root Alfresco install directory.
  * Note - since these are set in a properties file, remember to use forward slashes (or `\\`) in all path values.
* `installAmp` - build OC into an Alfresco AMP and install it.  `alfrescoHome` is required as well.

To see all tasks, simply run:

    gradle tasks

### Overriding COMPUTERNAME
By default, the Gradle build assumes that your machine's host name is the computername to use throughout the build.  However, you can override this with a `-P` switch in the build command like this:

    gradle clean build war deploy -Pcomputername=OTHERCOMPNAME

## Project properties
By default, OpenContent defaults certain version properties, contained within `$OC_HOME/build-files/build-defaults.properties`.

**Note - may not be up to date - check in SVN for actual defaults**
```properties
springVersion=3.2.14.RELEASE
dfcVersion=7.1
alfrescoVersion=5.1.2
alfrescoHome=C:/Alfresco/alfresco-enterprise-5.1.2
activitiVersion=5.13-alf-20140708
```

However, the `build.gradle` in your project can override these versions as needed.  Some notes about this process for core TSG projects:

1. We must build against the Spring version for the lowest version of Alfresco that is supported by OpenContent.  At the time of this writing, that is Alfresco 5.1, so the spring version must be 3.2.14.RELEASE.  This goes for Documentum and Hbase projects as well since all generic code needs to work on all three ECM platforms.
1. Similarly, the Activiti version should be set to the version of Activiti that is deployed with alfresco 5.1.

Here are a few examples:

**Alfresco Build for 4.2.3.1**
```groovy
...
project.ext.springVersion = "3.0.5.RELEASE"
project.ext.alfrescoVersion = "4.2.3.1"
project.ext.activitiVersion = "5.13-alf-20140708"
...
```

**Documentum Build for D6.7 and use Spring 3.1.2**
```groovy
...
project.ext.springVersion = "3.1.2.RELEASE"
project.ext.dfcVersion = "6.7.sp1"
...
```

**Solr Build for 5.3.1**
```groovy
...
project.ext.springVersion = "3.0.5.RELEASE"
...
```