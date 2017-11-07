## Overview
In order to use our OpenAnnotate as a service, the document must first be uploaded to our HBase. Then the uploaded document can be viewed and annotated in OpenAnnotate.

## Uploading Document to HBase
In order to upload the document to HBase, a POST request must be made to `openannotate.tsgrpaws.com:9080/OpenContent/rest/annotation/queryAndUploadDocument?legacyId={legacy ID}` where the `legacy ID` should include the current document ID, the document's version number, and your client ID.  Please contact TSG to receive a valid client ID.  The body for this request should be a map containing the following: 
 
>`parentId` the folder that the file should be uploaded to  
>`objectType` Document (case-sensitive)  
>`prop-legacyId` the legacy ID built above  
>`prop-clientId` the same client ID used above  
>`files` a Java IO file of the document to be uploaded  

The header of the request should specify `multipart/form-data`.  The body of the returned response should be the HBase document ID for the newly uploaded document. 

## View and Annotate the Uploaded Document in OpenAnnotate
The URL to view the document in OpenAnnotate is `openannotate.tsgrpaws.com:9080/OpenAnnotate/login/stored.htm?docId={document ID}&displayName={display name}`.  The `document ID` parameter is the HBase document ID from the POST response above and `display name` is the name under which the user is annotating the document.