This guide overviews how to build OpenContent from source into an OpenContent.war.  Note that for Alfresco, you do not build an OpenContent.war file - OpenContent is an [Alfresco subsystem](https://github.com/tsgrp/OpenContent/wiki/Building-OpenContent-as-an-Alfresco-Subsystem) deployed via an AMP file.

Note - as of June 2017, OC utilizes Gradle 4.0.  See [[Upgrading Builds to Gradle 4.x]] for more information.

## Source
**Pull down OpenContent from SVN:**
* Repo: http://svn.tsgrp.com/repos/tsg/webservices/trunk/SourceCode/OpenContent  - can be placed in C:\Projects\OC\trunk\ for instance.  We will refer to this directory throughout this guide as `$OC_HOME`.

**Required resources:** Java JDK version 1.7+, Apache Tomcat version 6+, Gradle version 4.x

## OC Projects
OpenContent is not built from the root directory.  Instead, a project folder is created for every OC build and the build originates from this folder.  All projects are either stored in `$OC_HOME/projects/clients` or `$OC_HOME/projects/tsg`.

Before moving forward, decide which project you are going to build.  Be sure to talk to an OC technical architect before creating a new project.

## Configure Your Build Environment
To configure your build environment within your project folder, follow these steps:

1. Create a build properties for your machine in the format: `build-<COMPUTERNAME>.properties`.
1. Optionally, create an overlay folder in the 'overlay' folder.  Your overlay folder should have at least a 'classes' (or 'config' for alfresco projects) subfolder.  After creating, the folder structure should be: `./overlay/${your-overlay-name}/classes`.  Alternatively, you can use an existing overlay.

Overlay folders allow you to build from the same project, but override project files based on the overlay specified at build time.

Note that environment specific information **should not** be in an overlay.  These configurations should be an an [[External Properties]] file.  Using this approach, the OC war/amp should be identical between all environments.

## Build Properties
Create your `build-{computername}.properties` file using your computer’s given name (e.g., CLIFTON, NEWPORT, OHARE).  The following properties are available:

Property | Description
--- | ---
overlay | The name of the overlay folder to use, if any
ocWarDeployDir | The directory that the `deploy` target will use to deploy the OpenContent.war file.  Defaults to `build/war`, but is typically overridden to your Tomcat webapps folder.
warBaseName | Tells the build to create a war file with a name other than `OpenContent.war`.
alfrescoHome | Required for Alfresco builds.  Points to the path to the root Alfresco install directory

Build properties are defaulted in `OpenContent\build-files\build-defaults.properties`.  Properties in your `build-{computername}.properties` file take precedence.

## Building OpenContent
Typical build commands include:

**Generate and deploy OpenContent.war**:
```
gradle clean build war deploy
```
**Generate tsgrp-opencontent.amp**:
```
gradle clean build amp -Poverlay=env
```
Special Alfresco AMP targets include::

* `amp` - build OC to an Alfresco AMP.  For the amp target to work properly, you must also include the `alfrescoHome` value in your build property.
  * Note - since these are set in a properties file, remember to use forward slashes (or `\\`) in all path values.
* `installAmp` - build OC into an Alfresco AMP and install it.  `alfrescoHome` is required as well.

To see all tasks, simply run:

    gradle tasks

### Overriding COMPUTERNAME
By default, the Gradle build assumes that your machine's host name is the computername to use throughout the build.  However, you can override this with a `-P` switch in the build command like this:

    gradle clean build war deploy -Pcomputername=OTHERCOMPNAME

## Project properties
By default, OpenContent defaults properties, contained within `$OC_HOME/build-files/build-defaults.properties`.

**Note - may not be up to date - check in SVN for actual defaults**
```properties
springVersion=3.2.14.RELEASE
dfcVersion=7.1
alfrescoVersion=5.1.2
alfrescoHome=C:/Alfresco/alfresco-enterprise-5.1.2
activitiVersion=5.13-alf-20140708
```

However, the `build.gradle` and your `build-{computername}.properties` in your project can override these versions as needed.  Some notes about this process for core TSG projects:

1. We must build against the Spring version for the lowest version of Alfresco that is supported by OpenContent.  At the time of this writing, that is Alfresco 5.1, so the spring version must be 3.2.14.RELEASE.  This goes for Documentum and Hbase projects as well since all generic code needs to work on all three ECM platforms.
1. Similarly, the Activiti version should be set to the version of Activiti that is deployed with alfresco 5.1.

Here are a few example project `build.gradle` files:

**Alfresco Build for 4.2.3.1**
```groovy
project.ext.springVersion = "3.0.5.RELEASE"
project.ext.alfrescoVersion = "4.2.3.1"
project.ext.activitiVersion = "5.13-alf-20140708"
```

**Documentum Build for D6.7 and use Spring 3.1.2**
```groovy
project.ext.springVersion = "3.1.2.RELEASE"
project.ext.dfcVersion = "6.7.sp1"
```

**Solr Build for 5.3.1**
```groovy
project.ext.springVersion = "3.0.5.RELEASE"
```

When overriding these properties in a `build-{computername}.properties` file, simply omit the "project.ext".  For example:

**Override the Alfresco and Activiti versions in a build-comp**
```properties
alfrescoVersion=5.2.0
activitiVersion=5.19.0.3
springVersion=3.2.17.RELEASE
```

***Additional Build Options***
If there is a need to isolate the Gradle dependencies for OpenContent, Gradle supports a `-g` command line option to specify a different filesystem location for the Gradle cache for that build. If you specify this option, Gradle will re-fetch dependencies and store them in that particular filesystem location. To use this in OC, here is an example command:

`gradle amp -g /Users/testuser/newgradlecachefolder`