### Prerequisites
Know how to [build OpenContent](https://github.com/tsgrp/OpenContent/wiki/Building-OpenContent-as-an-Alfresco-Subsystem) on top of Alfresco.

### Starting Elasticsearch and Kibana
* Download [Elasticsearch](https://www.elastic.co/downloads/elasticsearch) and extract files.

* Download [Kibana](https://www.elastic.co/downloads/kibana) and extract files (make sure to download same version as elasticsearch).

* Navigate to `<elasticsearch_home>/bin` and run `elasticsearch.bat` from a command prompt. Once deployed you should be able to see some verification JSON at `localhost:9200`

* Navigate to `<kibana_home>/bin` and run `kibana.bat` from a command prompt.  Once deployed you should be able to see Kibana at `localhost:5601`. Kibana is a dashboard/visualization tool that allows you to view/monitor your Elasticsearch indices.

### Building OpenContent
* Now that you have elasticsearch and kibana up and running, all you need to do is build OpenContent using the `hpi-demo-alf` project with some slight adjustments.

* Navigate to the `build.gradle` for `hpi-demo-alf` and uncomment the `:2.elasticsearch` and `:3.elasticsearchAlfresco` modules. 

* Navigate to the `project-bean-config.xml` for `hpi-demo-alf` and uncomment the imports for `elasticsearch-bean-config.xml` and `alfresco-elasticsearch-bean-config.xml`.

* In the `2.elasticsearch` module, you will find `elasticsearch-defaults.properties`. These are the default configurations for an elasticsearch setup. You may have to override some of these in your `override-placeholders.properties`

    * Note: OCMS sets document icons in the search results based on the what the mimetype is on the object. Use `elasticsearch.mimeTypeAttrName` to set a property as the mimetype. For example, if documents in your index have a `tsg:nativeMimetype` property that signifies the mimetype, then set this as the value for `elasticsearch.mimeTypeAttrName`

One more thing to take note of is the `objectTypeFilter` bean in `alfresco-elasticsearch-bean-config.xml` in the `3.elasticsearchAlfresco` module. Due to the `invert` property being set, this is a blacklist for objectTypes that we don't want to be indexed. This is useful because other things (user preferences for example, which we don't want to be indexed) trigger our onCreate and onUpdate events that handle our elasticsearch indexing. Adding objectTypes to this list will filter them out. For reference, our event listeners can be found in `ExternalIndexEvent.java`

After making these changes you should be good to go. Build OpenContent with the `hpi-demo-alf` project and get OCMS up and running.

### Creating an index in elasticsearch
* If you don't have it already download and install [Postman](https://www.postman.com/downloads/). This will allow us to make a POST request to OpenContent and create an index.

* Take a look at the `/elasticsearch/createIndex` endpoint in `RESTElasticsearch.java`. This is the endpoint we will hit with Postman. It will use `elasticsearch-schema.json` for our index mapping.

* Before we hit that endpoint we will have to retrieve a ticket from OpenContent. In Postman, make a GET request to `http://localhost:8080/alfresco/OpenContent/authentication/newSessionSimple` and add username and password paramaters which correspond to your OCMS login.  Execute the request. This should return you a ticket number with a `TICKET_` prefix.

* Now, with our ticket number, we can execute our create index POST request. Make the request to `http://localhost:8080/alfresco/OpenContent/elasticsearch/createIndex` and add `ticket` as a parameter and input our ticket number as the value (the entire thing, including `TICKET_`).

* If successful, you will receive a response saying the index was successfully created. If so, you should be able to view the newly created index in Kibana in the `Management` section under `Index Management`.

You've now successfully created your elasticsearch index! You should be able to upload, modify, and delete documents in OCMS and see them indexed and displayed in the Kibana dashboard. 
 




 