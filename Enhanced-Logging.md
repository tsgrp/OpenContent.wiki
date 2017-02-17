# Overview:

Enhanced Logging is a feature in OpenContent that records metrics for certain events that occur, These events consist of: 
* A document being versioned, (version)
* A document being updated (update)
* Getting the content of a document (getContent)
* Canceling a checkout for a document (cancelCheckout)
* Checking out a document (checkout)
* A User logging in (login)
* A User logging out (logout)

The metrics included in these events include how long the task took, on what document the event took place on, what properties that document had, and what user called the event (except for the login and logout events), All of this data is stored in a JSON file that is specified with its bean. That JSON file can then be uploaded to Kibana for analytics. 
# Enabling:
To enable Enhanced Logging insert the following bean into the project-bean-config.xml. 

`<bean id="EnhancedLogging" class="com.tsgrp.opencontent.core.logging.EnhancedLogging">
		<property name="events">
			<list>
			 <value>getContent</value>
				<value>update</value>
				<value>checkout</value>
				<value>cancekCheckout</value>
				<value>create</value>
				<value>login</value>
				<value>logout</value>
			</list>
		</property>
		<property name="timeZone" value="America/Chicago"/>
		<property name="maxThreads" value="6"/>
		<property name="pathTologFile" value="C:\logging\log.json"/>
	</bean>`

The events list contains the events you wish to take metrics on. The possible events are version, update, getContent, cancelCheckout, checkout, login, and logout. The timeZone property should match what timezone the Kibana instance is in. The pathToLogFile should be the exact path to the json file that we are logging to. If no path is given then the file will be created in the the tomcat bin folder with the name oc-enhancedLogging,json. The maxThreads property indicates how many threads the logger should have active at once, by default the value is 5.

##ELK Setup:
1. Download and unzip elasticsearch https://www.elastic.co/downloads/elasticsearch
1. Run bin/elasticsearch.bat.
   - the last line in the console should say started
1. Hit localhost:9200 to check that elasticsearch is running. 
1. If curl is not installed on your machine, install the Chrome Sense plugin. The Sense plugin is automatically configured to work with ElasticSearch. 
1. Download and unzip kibana https://www.elastic.co/downloads/kibana.
1. Run bin/kibana.bat. 
   - the following line should appear `[info][status][plugin:elasticsearch@1.0.0] Status changed from yellow to green - Kibana index ready`.
1. Hit localhost:5601 to check that kibana is up and running. Ignore any messages about missing indices, since non have been built yet.
1. Download and unzip logstash https://www.elastic.co/downloads/logstash
1. Logstash config files
  - "sample-logs.conf" goes in the root logstash folder.
  - Create a patterns folder in the root folder of logstash and put the patterns.txt file inside of it. 
1. Now open up the “sample-logs.conf” file and alter the path locations to your om, oc, and json logs.
1. Open a command window inside the logstash bin folder. Run the following command in logstash “logstash -f sample-logs.conf”
1. To check whether or not anything hit the elastic search database enter the following command in the sense plugin: 
  - GET /_search
    - It will display the amount of hits in the database if anything is there. 
1. If for ever reason a database clear is necessary type in this command into the sense plugin:
  - DELETE /logstash-stat
1. Now go to Kibana at localhost:5601, You should be at a page titled “Configure an index pattern”. On this page select the Time-field name box and select “log_timestamp” and click the create button
1. Kibana config import
  - In Kibana go to the Management tab and click on the Saved Objects header.
  -From here you can import the file “sample-configs.json” file

# Rest Endpoint Time Tracking
Enhanced Logging as allows the ability to time how long a REST endpoint takes from start to finish and logs it to the oc-debug.log. To enable it add the following property to the authenticationHandlerInterceptor bean in the oc-rest-spring.xml.

`<property name="restCallsToTime">
			<list>
                           <value>/content/</value>
			</list>
		</property>`

The above example would log any endpoint containing the /content/ string in its url. These values can be as specific or general as needed.