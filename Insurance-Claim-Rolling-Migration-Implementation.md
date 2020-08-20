# Rolling Migrations
## Background
* The rolling migration foundation is in the 5.insurance module (see OC commit #25972, OCMS commit #25756)
* Claim folder is created through /insurance/getOrCreateClaimFolder
* The /insurance/rollingClaimMigration endpoint is hit from View All Documents
* Claim folder is locked
* Existing folder children are returned on the OC Query with is_rolling_migration=true on the state to indicate a migration is in progress
* A migration kicks off asynchronously to query the source system and roll over any documents that are not already in the claim folder
* When finished, the claim is unlocked indicating to the front end that the migration is complete

## Configuration
* Add InsuranceClaimImpl#migrateClaimDocuments implementation
* Import the 5.insurance module into the OC project
* Add insurance-bean-config to the project-bean-config: `<import resource="classpath:@configBase@insurance-bean-config.xml" />`
* Enable rolling migrations through VAD configuration in OCMS admin

## Testing
See [wiki](https://github.com/tsgrp/HPI/wiki/Demo-Servers#rolling-migration-from-external-system)


***

# CMOD/Alfresco Rolling Migration Implementation
By: Katie Garelli & Elizabeth Graham

## Background:
CMOD is an IBM project (Content Management on Demand). CMOD systems tend to be massive (in some cases billions of records). Taking each file, transforming each AFP to a PDF, and utilizing a bulk migration to move into a new system may not be feasible. Therefore we would use a rolling migration for content.

Common content formats in cmod include:
* text / line data from mainframe. Also sometimes called greenbar reports.
stored in 1 big file all squished together and each doc has a pointer to where their specific content starts & ends. In order to migrate this we need to pull out each doc’s specific content and transform appropriately.
* PDF - no transformation required on our end (we can simply use odwek to pull content)

###  CMOD Database Setup:
* Cmod has a sort of “Built in prefix mode” - tables are segmented. 
* The different DB names are the different application types
* Most have the number 1 since there isn't that much test data but these will increment once a certain db size is reached.
* Good play to migrate these into nosql solution because of the volume and comparison
* Doc ids from cmod are usually a really big string that's a combination of various metadata values

* Cmod has 3 levels
 * Application - used to index and load a particular file
 * Application group - what sets up the tables within the DB
 * Folder - what an end user uses to enter a query string etc - and that maps to the DB field
 * You could create a folder called “account info” that spans multiple things like checks, statements, letters etc. that allows you to send a query to pull data from all of these categories rather than getting account number for just checks for example you would get it for all 3 of these categories

### CMOD Web Clients
OnDemand Client: 
This client is used to search through cmod, view docs and metadata, etc. Its the main web client for CMOD.
After logging in there will be a list of folders they have access to
Clicking on the folder allows you to see a view that the admin configured for the folder
Ex: Admin says users can query on a date range for the folder so in the on demand client the user will have the option to query on that date range
After querying, docs will appear in a table. Clicking on the doc row allows you to open it in the doc viewer. 
Note that coloring of APF docs in the cmod doc viewer is an overlay and is configurable. It is not a part of the documents themselves.

OnDemand Administrator:
This is where all the folders get configured
Field Definition shows the fields that are searchable 
Field information shows how each field maps to the fields in the application group
If you look under application Groups it shows each Database the group corresponds to as the Identifier Column
Interacting with CMOD (2 APIs)

###  APIs
ODWEK:
This is the built in Java api that comes with CMOD. It allows for querying and pulling content. It also allows for transformation of content but it appears that the transformation executables are licensed separately (so we would need a client to have access to these in order to utilize them)
ODWEK resource: http://www.redbooks.ibm.com/redbooks/pdfs/sg247646.pdf

SUNRISE:
* API licensed by Crawford Partners
* Allows for querying and transforming to PDFs. Transforms AFPs to PDFs easily.
* Most people use json to interact with sunrise api
* There is also a web client to interact with the sunrise api
* INI file is used as a transform configuration
* (TODO: include postman collections from David)
* You can do a query in sunrise that’ll give back a bunch of docIds
* Query format is similar to sql (select * from {folder})
* Then you'll have to retrieve the doc by docId in order to get the content

## Configuration

Rolling Migration Demo Project setup:
* The CMOD -> Alfresco rolling claim implementation is currently deployed to the Crawford server
* See Crawford Server Connection Wiki: https://wiki.tsgrp.com/index.php/CMOD
* Alfresco: Version 5.1.2 (Chosen to mimic edge2)
* Installed OM-amp

###  Open Content:
* Project: hpi-demo-alf
* Import the 5.cmodAlfresco module via build.gradle, settings.gradle
* Add activemq dependencies to the build.gradle:
> 	compile 'org.apache.activemq:activemq-client:5.15.9'
> 	compile 'org.apache.activemq:activemq-broker:5.15.9'
> 	compile 'org.apache.activemq:activemq-pool:5.15.9'
> 	compile 'org.apache.activemq:activemq-kahadb-store:5.15.9'
> 	compile 'org.apache.activemq:activemq-spring:5.15.9'
> 	compile 'org.apache.activemq:activemq-http:5.15.9'
> 	compile 'org.eclipse.jetty:jetty-server:11.0.0-alpha0'

> 	// Any jars that are required during RUNTIME (NOT compile) of an Alfresco project should be
> 	// included here. These jars will be copied into the final AMP lib folder.
> 	// MAKE SURE YOU USE THE SAME VERSION JARS AS LISTED ABOVE IN 'compile'
> 	ampLibAdditionalOC (
>         'org.apache.activemq:activemq-client:5.15.9',
>         'org.apache.activemq:activemq-broker:5.15.9',
>         'org.apache.activemq:activemq-pool:5.15.9',
>         'org.apache.activemq:activemq-kahadb-store:5.15.9',
>         'org.apache.activemq:activemq-spring:5.15.9',
>         'org.apache.activemq:activemq-http:5.15.9',
>         'org.eclipse.jetty:jetty-server:11.0.0-alpha0'
> 	)
* Add the following properties to an override-placeholders.properties:
> jms.brokerUrl=tcp://EC2AMAZ-MIRLOQ4:61616
> jms.destination.queue=messageQueue1
> jms.reply.queue=DEV.QUEUE.1
> cmod.server=ec2amaz-mirloq4
> cmod.username=TSG
> cmod.password=cTi$TSG01&
> cmod.folder.names=Insurance Claims
> oc.document.query.attribute=insuranceDemo_policyNumber
> cmod.document.query.attribute=id
> claims.lock.duration=7200
* Add insurance-cmod-bean-config to the project-bean-config: `<import resource="classpath:@configBase@insurance-cmod-bean-config.xml" />`
* Enable rolling migrations through VAD configuration in OCMS admin
* Build: gradle clean build amp
* Install the OC amp as well as required amps to Alfresco

### OCMS:
* Project: hpi-demo-alf
* Build: grunt clean tomcat --project=hpi-demo-alf --env=bissell --release --unminified

### Open Migrate:
* Project: sample-activemq-cmod-to-alfresco
* Build: gradle clean build
* Run: setenv-bissell.bat, om.bat (java 8 required)
* Utilizes the GenericJmsMigrationQueue to migrate queue items as they come in
* OC provides each queue item with all metadata from ODWEK
* Gets content using the CmodOdwekContentFileReaderListener
* Uses the MigrationTargetAlfrescoCMIS to migrate each document’s content and metadata into Alfresco
* The last queue item sends a response to the reply queue to indicate that the migration has finished and OC can unlock the claim (note: there is a 5 minute timeout configured in OC that might need to be adjusted for larger migrations)
* Migration utilized ODWEK only and has only been tested with PDFs

### ActiveMQ:
* http://activemq.apache.org/components/classic/download/
* Download, unzip, add to the path environment variable, and start using “activemq start” (note: java 8 required, and also ensure activemq is running before Alfresco starts up to avoid connection problems)
* View queues at: http://localhost:8161/admin/queues.jsp


## Outstanding Issues:
### Caching issue in OM
Migration restart is required if remigrating the same claim after you delete the claim folder in share. To recreate issue:
* Start rolling migration
* Use rolling migration to migrate claim by launching /Claim endpoint
* Navigate to share and delete the newly created claim folder
* Leave OM running
* Launch claim endpoint again
* Expected behavior: claim re-migrates and we see docs in ocms
* True behavior: OM errors saying it cant find the parent
* Thought: Is it possible that OM pulls from the queue in a different order than OC is expecting such that the item sending the response from OM isn't the last item OC sent, and OC then thinks OM is done before it is actually complete?

### Database column information
* DOC_LEN is the document length (the size in byte of the original document)
* COMP_LEN is the Compression length (the size in byte after compression).
* How can the compressed size be greater then the original size? Compression for AFP documents is based on the output data file produced by ACIF, and not the input file, which could have been line data. When ACIF formats line data with a page definition, it may increase the size of the data by adding AFP controls for positioning text.
* See: https://cmod.wiki/index.php/Content_Manager_OnDemand_Database_Tables

