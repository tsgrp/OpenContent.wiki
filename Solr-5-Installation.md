Visit this page for more information on [Apache Solr installation](https://cwiki.apache.org/confluence/display/solr/Getting+Started).
*Note: Despite Linux commands being displayed in the reference wiki, logic is still applicable for both Linux and Windows.*

##Installing Solr

1. Download solr zip from one of the mirrors [here](https://www.apache.org/dyn/closer.cgi/lucene/solr/). 

1. Extract the contents of the zip file onto your machine. This file path will be referred to as {solrHome}.

1. Navigate to the `bin` directory and open a new command prompt from there. Start solr using the `solr start -e schemaless` to use with project without a modified schema or the `solr start` command to use with projects with a modified schema.

1. Verify that you can navigate to the following URL: `http://localhost:8983`.

1. Stop solr using the `solr stop -all` command.

##Additional Solr Setup for OM
If using solr as the target for a migration, execute the following steps.

1. Ensure solr is not running.

1. Create a directory named `solr-home`. Inside, create another directory named `data`. This directory will hold the data of the files involved in the migration.

1. Navigate to your trunk HPI and then into `{trunkHPI}/demo-setup/solr/solr-core`. Copy the portal folder located here and paste it in this directory of your solr instance `{solrHome}/server/solr`. This directory servers to configure a "portal" within solr. Here you can define and [configure a schema]() for your instance of solr.
