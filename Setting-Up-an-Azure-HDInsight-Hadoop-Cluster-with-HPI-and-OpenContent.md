## Set up storage account
Inside the Azure console, navigate to Storage accounts and click **Add** to create a new storage account. Name your account and modify the default settings as necessary.  Click **Review + create** to create storage account.
## Set up cluster in Azure console
Inside the Azure console, navigate to HDInsight Clusters and click **Add** to create a new cluster. Name your cluster, **select HBase as the cluster type**, and create login password. In the storage section of the setup, select the storage  account created above.  Make any other necessary changes to the cluster, and click **Review + create**. 
## Obtain relevant setup information about your cluster from Ambari
Once your cluster is made and deployed, you can access its dashboard under **Home>HDInsight clusters> *your cluster name***.  From here, you can click on the link beneath URL to open up the Ambari dashboard for the cluster. Once in the Ambari cluster, it is important to note the three ZooKeeper URLs which can be found under the ZooKeeper tab. These will be used to connect your Open Content and Solr instances. **Note: in some TSG documentation, these ZooKeeper URLs are sometimes refereed to as zk1,zk2,zk3**.
## Install and setup solr
See the documentation for[Installing Solr](https://github.com/tsgrp/OpenContent/wiki/Solr-Installation)here.  