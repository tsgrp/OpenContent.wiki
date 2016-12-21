#Securing Your Solr
Generally, firewall rules are enough to secure your Solr instance to prevent any old end user from being able to hit your Solr Instance. If you require more security, Solr can be configured with Basic Authentication (or Kerbros, which is out of scope for this document). You will want to enable SSL on this Solr instance if you intend to use this since passwords will be passed in plain text if you don't (https://cwiki.apache.org/confluence/display/solr/Enabling+SSL)

##security.json
To use Authentication in Solr, the first thing we have to do is upload a security.json file to our Zookeeper instance that will be shared for all of the Solr instances. 

1. Create a file named `security.json` somewhere on the filesystem of the machine (we would recommend `/solr/bin` next to the startup script) that looks like this:

```
{
	"authentication": {
		"blockUnknown": true,
		"class": "solr.BasicAuthPlugin",
		"credentials":{"solr":"IV0EHq1OnNrj6gvRCwvFwTrZ1+z1oBbnQdiVC3otuq0= Ndd7LKvVBAaZIF0QAVi1ekCfAJXr1GGfLtRUXhgrF8c="}
	}
}
```

which will turn on the BasicAuthPlugin and create a "starter" user with a username of `solr` and a password of `SolrRocks` (we'll change this in the next step).

1. Once you have created this file, we have to upload it to the Zookeeper ensemble using the following command from the solr/bin directory:

Windows:
```
..\server\scripts\cloud-scripts\zkcli.bat -zkhost localhost:2181 -cmd putfile /security.json security.json
```

Linux:
```
../server/scripts/cloud-scripts/zkcli.sh -zkhost localhost:2181 -cmd putfile /security.json security.json
```

where the last instance of `security.json` is the full path of the `security.json` file you created in the step above.

1. Now we have to restart all of the Solr instances that are a member of the ensemble to enable the security plugin.

1. After the servers have restarted, we will have a "secured" solr instance that requires basic authentication to do anything in Solr (but with a default password). To change the password, run the following post using your favorite tool (curl, PostMan, etc):

```
