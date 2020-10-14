# **Building Open Content For A Dynamo Project**

This wiki includes the basic commands and configurations for setting up a tomcat pointing to a DynamoDB instance.

# **Prerequisites**
1. Pull down trunk Open Content.
1. Obtain a set of OCMS configs.  
1. Install AWS CLI on your local machine:
   * To configure AWS run `aws configure` in a command prompt and follow the prompts. The configuration values can be found in `build-HOWE.properties`.
1. Download and install [Elasticsearch / Kibana](https://github.com/tsgrp/OpenContent/wiki/Setting-up-Alfresco-with-Elasticsearch#starting-elasticsearch-and-kibana) if using an external search.

## Configuration before building: 
* If you would like to use your local filesystem as storage instead of S3, you will have to change the `ConfigService` and `ContentStorage` beans in the `project-bean-config.xml` to use the Filesystem classes. You will also have to replace the `S3Config` bean with this.
```
    <bean id="DictionaryService"
          class="com.tsgrp.opencontent.core.config.LocalDictionaryServiceImpl"
          init-method="init">
        <property name="localConfigBase" value="C:/dev/Configs/dynamo-configs"/>
        <property name="OCConstantNames">
            <map>
            </map>
        </property>
    </bean>
```

### Using custom keys (composite primary keys): 

OpenContent can be setup to run on top of DynamoDB without an external search using custom partition and sort keys.  This is done by updating the Data Dictionary (Object Type Config).  To configure an object type, add the following properties to the OTC JSON for **both** the parent and child type: 
* prefixKey - the **repo name** of a single attribute with high-cardinality.  i.e - `claimNumber_s` for a `Claims Document` type.  This tells Dynamo to create a [partition](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.Partitions.html) for a given claim, allowing for fast, efficient storage and retrieval without the need for an external search.
* sortKey -  a comma separated list of the **repo name(s)** of attribute(s) with low-cardinality.  i.e - 'policyNumber_s`. This property tells Dynamo how to order and distinguish between items within a partition. There are also two constants available to use within a sort key:  
  * `UUID` - will be replaced with a java UUID 
  * `VERSION` - either 0.1 or 1.0 depending on the value of the `createObjectWithMinorVersion` configuration property.

Note: a sort key of "UUID,VERSION" is a good default value for a sort key if no other attributes can be used.

For more information on selecting the best partition and sort keys, review the [AWS blog here.](https://aws.amazon.com/blogs/database/choosing-the-right-dynamodb-partition-key/)
### Using a native Dynamo Picklist:

Using a native Dynamo picklist is only available to object types using a distinct partition and sort key. (See configuration above)

To use the DynamoPicklistImpl - add an entry to the `project-oc-picklists` xml structured in the following format:
 
`#DYNAMO#query|partitionKey|{acceptable dynamo filter query}|{Dynamo Item attribute to return}`

A claims example of this would be: 

`<entry key="tags" value="#DYNAMO#query|$claimNumber_s$|objectType_s = 'docType:Claims Document' AND claimNumber_s = 'claimNumber:$claimNumber_s$'|tags_ss"/>`

This picklist will query for the entire partition, in this case an entire claim, and filter the results to only include documents (not the parent claim folder) - returning the value(s) for the tags_ss property on each item in the filtered results.

# **Building OC For A Dynamo Project**
1. Navigate to <OpenContent_Location>/SourceCode/OpenContent/projects/tsg folder.
1. Select the ocms-demo-dynamo-es project and create a build file and an overlay inside the overlay folder.
   * In order to create your own dynamoDB tables for development, update the following `dynamo.table....` property values in your `override-placeholders.properties` file to be prefixed with your initials:
* ```
dynamo.table.documentProperties={initials}_documentProperties
dynamo.table.documentAudits={initials}_documentAudits
dynamo.table.acls={initials}_acls
dynamo.table.users={initials}_users
dynamo.table.groups={initials}_groups
dynamo.table.shortLinks={initials}_shortLinks
```
1. Open a command prompt from the project and run `gradle clean war`. Take the built war from the build/libs folder inside the project and place it in the "webapps" folder on your tomcat. 
   * Optionally: if a ocWarDeployDir is specified, you can use the `gradle clean build war deploy` command to auto deploy to the configured folder path. 

# **Building OCMS For A Dynamo Project**
* Pull down trunk OCMS
* Navigate to <OCMS_Location>/code/project/ocms-demo-dynamo folder.
* Create a  new env folder with your <COMPUTERNAME> by copying the existing env in the folder and renaming it.
* Inside the env folder, rename the JSON to be `<COMPUTERNAME>.json` and edit it with the properties for your environment.
* Navigate back to <OCMS_Location>/code
* Open a command prompt from the project and run `npm install`
* To build and deploy ocms run `grunt clean tomcat --project=ocms-demo-dynamo --env=<COMPUTERNAME>`

# **Building AEV For A Dynamo Project**
1. Pull down trunk AEV
1. Create a `build-<COMPUTERNAME>.properties` - specify a overlay to use and deploy directory. 
1. Copy a basic overlay such as briar-dctm.  Update the OC endpoints and add any additional configuration properties needed.
1. Build and deploy using: `grunt deployWar`. See the AEV build [wiki](https://github.com/tsgrp/OpenAnnotate/wiki/Building-and-Deploying-OpenAnnotate#building-openannotate) for more information.

# **Post Setup and OCMS Admin Configuration**
* Use the `dynamo/initDynamoEnvironment` REST endpoint to initialize the proper dynamo tables, add default values, and setup the external index if using an external search.  After the tables and users are created the `dynamo/setupDynamoEnvironment` can be used to recreate tables and default objects.
* Make sure the root folder is blank for the `Create Folder` action
* Make sure `IndexerMode` is disabled


