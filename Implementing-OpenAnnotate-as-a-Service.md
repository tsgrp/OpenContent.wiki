## Overview
In order to test our OpenAnnotate as a Service, your integration must simply upload the PDF document for annotation. The upload endpoint will then return an annotation URL to your integration.  All you need to do from there is put a displayName for the user on the URL, and open in a browser window to start annotating!

## Uploading Document to OAaaS
In order to upload the document to OAaaS, a POST request must be made to `openannotate.tsgrpaws.com:9080/OpenContent/rest/annotation/externalReview?legacyId={legacy ID}`.  
The `legacy ID` parameter should be a unique ID for the document & document version uploaded, such as `nodeRef + versionLabel` for Alfresco systems.  

The body for this request should be a map containing the following: 
 
>`parentId` the folder that the file should be uploaded to  
>`objectType` - `Document` (case-sensitive)  
>`prop-legacyId` - the legacy ID built above .
>`prop-clientId` - A valid OAaaS Client Id. Please contact TSG to receive a valid OAaaS Client ID, prior to creating an integration.
>`files` - A file representation of the document's content

The header of the request should specify `multipart/form-data`.  The body of the returned response will a be the annotation url of the document in OAaaS.

## View and Annotate the Uploaded Document in OpenAnnotate
The URL to view the document in OpenAnnotate is almost complete!  The user's Display should be appended onto the end to avoid them getting prompted to enter it themselves.  To add the display name to the url returned, simply append `&displayName={display name}`, where `{display name}` is the user's display name.  Once that's been appended, you'll simply need to open the 

## Advanced Integrations
If you'd like your integration to not have to send the content of the document everytime, you could send an initial request to check if the document is already present in OAaas.  To do so, make a GET request to `openannotate.tsgrpaws.com:9080/OpenContent/rest/content/queryLegacyId?legacyId={legacy ID} `.  The request will return null if no match document is already present in OAaaS.  In that case the document must be uploaded normally.  If the REST endpoint instead returns a UUID for the document, it already exists in the system, and the entire POST body my be omitted for the request to `openannotate.tsgrpaws.com:9080/OpenContent/rest/annotation/externalReview?legacyId={legacy ID}`, which will still return the proper annotation URL.