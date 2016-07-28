Since OpenContent's folder structure contains many different modules across ECM platforms as well as client customizations, it's very important to understand it.   To start, pull down the OpenContent Source from TSG's SVN server:

http://svn.tsgrp.com/repos/tsg/webservices/trunk/SourceCode

Under here, you fill find the full OpenContent source.  The most important folder paths are discussed below:

## /OpenContent
The main source folder for OC.

### /OpenContent/build-files
Contains the master gradle build file for OC as well as some sample build scripts and jetty config file.

### /OpenContent/modules
Modules are split up into two categories: 'client' and 'tsg'.  All code under the 'tsg' folder must be completely core.  Client specific modules should be defined under the 'client' folder.

All modules are prefixed with a number.  The number is an easy reference for the build structure of OpenContent.  For example, the 1.core module is built before the 2.dctm module.  Any 2.x module is built before a 3.x module, and so on.  In this way, it's impossible for a developer to put Documentum specific code into a core module class.

### /OpenContent/modules/tsg
Core OC Modules:
* 1.x modules should be completely repository and implementation agnostic
* 2.x modules relate to the underlying repository or implementation
* 3.x modules build upon specific implementations of level 1 and 2 modules.
* 4.x modules build upon specific implementations of level 3 modules (ex: transformation implementations) or act as application specific implementations (ex: Active Wizard functionality).

Some quick notes on some modules folders:

1. 3.universal - this module name is often confusing.  It was originally called 'universal' to denote that the module contained code that didn't need a repository.  For example, the email functionality doesn't need Documentum or Alfresco.
1. 4.transformationXX - these are various transformer implementions used by used by OpenAnnotate to transform PDFs to images.
1. Deprecated Modules: None

### /OpenContent/modules/client
Client specific modules.  All client specific modules are at level 5.  Note that some 5. modules are here as an example, not necessarily for a client project.  See: `5.demo-workflow-templates` and `5.engineering-solution-demo`.

### /OpenContent/projects
The projects folder is where the root Gradle projects are for each specific build.  Out of the box core projects are stored in the 'tsg' folder.  Unsurprisingly, client-specific projects are in the 'clients' project.  The project folder is where you decide which implementations to use in your project.  For example, some projects will use 2.dctm while others will use 2.alfrecoEmb.  Some notes:

1. The Gradle build for all projects always **builds all modules**.  We enforce this since it prevents someone from defining a new method or changing a method signature in a core interface, and then forgetting to update the implementations that are not used on that project.
1. Each project can define which modules to include in the final OpenContent.war.  This way, even though all modules are built, they're not all included in the final deployment.

Check out more pages in the wiki for information on how to build an OpenContent project, create a new project and import a project to eclipse.

## /SOAPWebServices
This folder contains the SOAP wrappers around OpenContent services.  This folder is deprecated, no longer maintained and may be removed once SOAP is no longer supported by TSG.