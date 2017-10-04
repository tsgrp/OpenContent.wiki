If you are looking to set your project up to use Logstash there are a couple important places that you need to line up.

# HPI

If you want to start logging out events in HPI all you have to do is reference the logstashservice.js and create a log event. An example of being able to log out in HPI is:
    
    var logEvent = new LogstashService.LogEvent({'event': 'Super Sweet Log Event'});
    LogstashService.sendMetrics(logEvent);

This will create a generic log in oc-logstash.log by default. that will look like this.

    OCMS-PERFORMANCE: 2017-10-04T09:46:51,718 DEBUG [com.tsgrp.opencontent.core.logstash.RESTLogstash] 2017-10-04T13:46:47.753Z username Super Sweet Log Event 0 [Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/60.0.3112.113 Safari/537.36]

Out of the box this will give you some metrics on when a certain event is called, by who, and what browser they are using.

If you want something additional (I.E a Claim Number for an Insurance Scenario) or favorite color you can add strings "ad-hoc" by including a 'keys' String array.

    var logEvent = new LogstashService.LogEvent({'event': 'Super Sweet Log Event', 'keys': ["123456", "Red"]});
    LogstashService.sendMetrics(logEvent);

Your log will now look like this

    OCMS-PERFORMANCE: 2017-10-04T09:46:51,718 DEBUG [com.tsgrp.opencontent.core.logstash.RESTLogstash] 2017-10-04T13:46:47.753Z username Super Sweet Log Event 0 [Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/60.0.3112.113 Safari/537.36] 123456 Red

# OpenContent

In OpenContent by default all actions are logged to oc-logstash.log

If you want to access it in a 5. module or any other place you can make a call to LogstashUtil.createLogstashLog.

## Note at this point you will be collecting data that is usable for Logstash, you can either continue or install later on.

# Logstash

You will need to download Logstash from Elastic. As well as Elastic Search. 

https://www.elastic.co/products/logstash

https://www.elastic.co/downloads/elasticsearch

After you unzip and before you run it you will need to create a logstash.conf file in the ROOT directory. 

    input{
        file{
            path => ["{OC_LOG_HOME}oc-logstash.log"]
            start_position => beginning
            ignore_older => 0
            codec => multiline {
                pattern => "^%{TIMESTAMP_ISO8601}"
                negate => true
                what => "previous"
            }
          }
        }
    filter{
        grok {
            # Parsing the unreadable logstash data into something more structured and queryable, using the patterns defined in the parents_dir.
            patterns_dir => ["../patterns"]
            match => [
                # OCMS-PERFORMANCE: 2017-10-04T09:46:51,718 DEBUG [com.tsgrp.opencontent.core.logstash.RESTLogstash] 2017-10-04T13:46:47.753Z username Super Sweet Log Event 0 [Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/60.0.3112.113 Safari/537.36]
                "message","OCMS-PERFORMANCE:\s+%{TIMESTAMP_ISO8601:log_server_timestamp}\s+%{LOGLEVEL:log_level}\s+%{JAVACLASSLONG:log_class}\s+%{TIMESTAMP_ISO8601:log_client_timestamp}\s+%{USERNAME:log_user}\s+%{CHARSNUMSDASHESPARENSFWDSLASHES:log_event}\s+%{NONNEGINT:log_event_duration:int}\s+\[%{ANYCHAR:log_browser}\]"
            ]
        }
        date{
            match => [ "log_server_timestamp", "yyyy-MM-dd HH:mm:ss,SSS" ]
            timezone => "America/Chicago"
            target => "log_server_timestamp"
        }
        date{
            match => [ "log_client_timestamp", "yyyy-MM-dd HH:mm:ss,SSS" ]
            timezone => "America/Chicago"
            target => "log_client_timestamp"
        }
    }
    output{
    #uncomment this for debugging purposes. The logs will be outputted to the local machine
        stdout{
            codec => rubydebug
        }
        elasticsearch {
            index =>  "logstash-stats"
        }
    }


A couple important places in this conf file, under the file > path make sure the location to the oc-logstash.log file is correct. And the directory to the ../patterns folder is correct.

In that patterns folder we will need to create a blank text file to hold some custom TSG Patterns that are used in the above grok-pattern. These are just regex. Populate the text file with these to start

    #TSG CUSTOM
    THREADID [A-z0-9\[\]\-]+
    CUSTOMMETHOD [A-z<>]+
    JUSTNOTTAB .[^\t]+
    CUSTOMJAVACLASS (?:[(,a-zA-Z0-9-]+\.)+[A-Za-z0-9$_]+
    JAVACLASSLONG \[(?:[a-zA-Z0-9]+\.)+[A-Za-z0-9$_ .]+\]
    \[[a-zA-Z0-9-]+\]
    NUMBERS [0-9]+
    CHARSNUMSDASHESPARENSFWDSLASHES [0-9a-zA-Z\-()\/]+
    STRINGBETWEENBRACKETS \[(.*?)\]
    ANYCHAR .+

Elastic search can be run by executing elasticsearch.bat from the %ELASTIC_SEARCH_HOME%/bin folder.

Logstash can be run by executing logstash.bat -f ../logstash.conf from the %LOGSTASH_HOME%/bin folder.

# Kibana

In order to complete an ELK Stack (Elastic Search, Logstash, Kibana) you will need to download Kibana. 

https://www.elastic.co/downloads/kibana

After downloading, kibana can be run by executing kibana.bat from the %KIBANA_HOME%/bin folder. 

You can access Kibana by going to localhost:5601.

![](https://files.slack.com/files-pri/T04UA5NRT-F7CLU2PPA/pasted_image_at_2017_10_04_10_44_am.png)

Insert an index pattern (for this configuration it should be logstash-stats and click Create.

It will bring you to a page with fields, and you should see some of the fields you defined in your logstash.conf file listed.

![](https://files.slack.com/files-pri/T04UA5NRT-F7CM09056/pasted_image_at_2017_10_04_10_52_am.png)

From there you should be able to go to the Discover tab and see a print out of your logs.

![](https://files.slack.com/files-pri/T04UA5NRT-F7CM24W1E/pasted_image_at_2017_10_04_10_54_am.png)