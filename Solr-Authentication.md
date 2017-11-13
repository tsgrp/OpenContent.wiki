# Securing Your Solr
Generally, firewall rules are enough to secure your Solr instance to prevent any old end user from being able to hit your Solr Instance. If you require more security, Solr can be configured with Basic Authentication (or Kerbros, which is out of scope for this document). You will want to enable SSL on this Solr instance if you intend to use this since passwords will be passed in plain text if you don't (https://cwiki.apache.org/confluence/display/solr/Enabling+SSL)

**NOTE:** Not all authentication plugins are supported for all Solr versions and deployment types. For example, the basic auth plugin is supported only in a Solr Cloud deployment until version 6.5. As of 6.5, it's supported in a standalone deployment.

## security.json
To use Authentication in Solr, the first thing we have to do is upload a security.json file to our Zookeeper instance that will be shared for all of the Solr instances. 

1. Create a file named `security.json` somewhere on the filesystem of the machine (we would recommend `/solr/bin` next to the startup script) that looks like this:

  ```javascript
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
  sh ../server/scripts/cloud-scripts/zkcli.sh -zkhost localhost:2181 -cmd putfile /security.json security.json
  ```

1. Now we have to restart all of the Solr instances that are a member of the ensemble to enable the security plugin.

1. After the servers have restarted, we will have a "secured" solr instance that requires basic authentication to do anything in Solr (but with a default password). To change the password, run the following post using your favorite tool (curl, PostMan, etc):

  ```bash
  curl --request POST --url http://jarvis3:8983/solr/admin/authentication -u solr:SolrRocks --header 'content-type: application/json' --data '{"set-user": {"solr" : "newPassword"}}'
  ```

  where
    - jarvis3:8983 = the ip/servername of one of the Solr instances that is a member of the Zookeeper ensemble
    - -u solr:SolrRocks tells this cURL command to authenticate using solr:SolrRocks as the username/password
    - newPassword = password that you want to use for your authentication (isn't stored in plaintext anywhere, only supplied at runtime of this command).

1. You now have a secured Solr SolrCloud instance that will require all calls to pass in a username/password for every command. You will also notice that the Solr admin will ask you for a username/password.