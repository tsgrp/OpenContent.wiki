Since OpenContent's folder structure contains many different modules across ECM platforms as well as client customizations, it's very important to understand OC's folder structure.  To start, pull down the OpenContent Source from TSG's SVN server:

http://svn.tsgrp.com/repos/tsg/webservices/trunk/SourceCode

Under here, you fill find the full OpenContent source.  The most important folder paths are discussed below:

# /OpenContent
The main source folder for OC.

## /OpenContent/build-files
Contains the master gradle build file for OC as well as some sample build scripts and jetty config file.

## /OpenContent/modules
Modules are split up into two categories: 'client' and 'tsg'.  All code under the 'tsg' folder must be completely core.  Client specific modules should be defined under the 'client' folder.

All modules are prefixed with a number.  The number is an easy reference for the build structure of OpenContent.  For example, the 1.core module is built before the 2.dctm module.  Any 2.x module is built before a 3.x module, and so on.  In this way, it's impossible for a developer to put Documentum specific code into a core module class.

## /OpenContent/modules/tsg
Core OC Modules:
* 1.x modules should be completely repository and implementation agnostic
* 2.x modules relate to the underlying repository or implementation
* 3.x modules build upon specific implementations of level 1 and 2 modules.
* 4.x modules build upon specific implementations of level 3 modules (ex: transformation implementations) or act as application specific implementations (ex: Active Wizard functionality).

## /OpenContent/modules/client
Client specific modules.  All client specific modules are at level 5.

## /OpenContent/projects


# /SOAPWebServices
This folder contains the SOAP wrappers around OpenContent services.  This folder is deprecated, no longer maintained and may be removed once SOAP is no longer supported by TSG.