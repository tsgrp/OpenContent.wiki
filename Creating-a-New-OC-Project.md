To create a new OC project, simply copy the most similar project any make a few tweaks.  This guide will walk you through what tweaks to make.

## Copy a Project Folder
While it's possible to copy an existing client project folder, it's recommended to copy the tsg/templateProject.  This way, you're sure to start off with a clean project.  Either way, be sure to put the project folder in either 'clients' or 'tsg' appropriately.

Note - please be sure to give the project a good name, especially for client projects.  When naming a client project, do not simply use the client name.  A good name for a client project folder follows the formate: **<client-name>-<project-name>**.  For example: AcmeCorp-TheProject.  Naming a project with only the client name gets very confusing when a client has more than one project (now or in the future).

## Tweak Settings
Tweak the following settings to setup your project:

### build.gradle
* If you're using 2.dctm, set the project.ext.dfcVersion to the DFC version you would like to use.  The default value is in 2.dctm's build.gradle
* Configure the modules to include in the war file by setting the project.ext.childProjectsToIncludeWar array

### settings.gradle
Set the root project name by changing the rootProject.name setting.  This will change the names of the generated jar files as well as the project name in your IDE.  

**Do not change any other lines in this file without bringing the change to the weekly OC meeting.**

### classes/project-bean-config.xml
Update this file to pull in the spring bean configs for the modules you are using in OpenContent.  See similar projects for more detail. 

## REST or SOAP?
Depending on your project, you will either be building a REST-only OpenContent.war, or a version that has the SOAP services included.  As of this writing, only the ActiveWizard requires SOAP.  All other projects should be REST-only.  Once you decide, create build bat file to make building easier.  Template build scripts can be found in the $OC_ROOT/build-files folder.  The applicable files are build-OC.bat and build-OC-with-soap.bat.

## Repository-specific actions

### Documentum
Before running OC against Documentum, place the correct dfc.properties in the classes folder of your project.

## svn:ignore
After building your project and importing it to eclipse, ensure that the following directories and files are ignored by SVN.  We do not want these paths in our source control:
* /.gradle
* /.settings
* /bin
* /build
* .classpath
* .project

If one of the above paths/files are accidentally committed to SVN, please delete and add it to the ignore list.

## What's Next?
Now that you've created your project, check out how you can get started [[Building OpenContent]].
