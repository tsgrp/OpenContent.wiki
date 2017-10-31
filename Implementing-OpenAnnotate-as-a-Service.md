## Overview
In order to implement OpenAnnotate as a service, the external launcher needs to be given a `display name` that the user will be making annotations under and a `document ID` for the document to be viewed in OpenAnnotate.

## Retrieving Display Name
The user's display name will ideally come from the the user already logged in and launching OpenAnnotate. If this is the case, a webscript should be written to retrieve the user's display name using the user node ref.  There is also an option for the user to enter `prompt` as the display name. Doing so will hit an endpoint where the user will be asked to enter a display name before being allowed to annotate the document, and any annotations made will be done so under the display name entered.

## Retrieving the Document ID
This document ID  must be the ID for the document in our external OpenAnnotate server.  If the file already exists in our server, the document ID is easily retrieved from this.  Otherwise, the document must first be uploaded to this server.  An endpoint will be hit that does the three things below.  It must be given the noderef for the document, the file's current name, version, and mimetype, as well as an active ticket for the external server. 
1. Build the legacy ID for the document. This consists of the document ID that the user presently has for the document, as well as the version number for this document.
2. Query the legacy ID. The legacy ID built above will be searched in our external server. A query needs to be built so that the `legacy ID` property of all objects of type `Document` are checked to see if they match the legacy ID that is sent. This query, as well as the active ticket mentioned above, need to be sent to the server. If there exists a document in our server that has this legacy ID as a property, the document ID of that document will be returned to the user. Otherwise, the endpoint will execute it's third task.
3. Upload the document. The noderef for the document needs to be transformed into a byte stream that will then be written to a Java file.  A map needs to be created, containing the `parentId`, `objectType`, `prop-legacyId`, `prop-clientId`*, and the newly created Java file. A header also needs to be created for this request, specifying that the content for this upload is `multipart/form-data`. This map and header are sent to our endpoint in an AJAX POST request. The endpoint then creates an Enhanced Complete Object from the file sent, and sets its properties to match the other values sent in the map. This object is then sent to the server, which sends back the document ID in response. This document ID is then sent on to the external launcher.  
*Please contact TSG to receive a valid client ID.

## Build the URL
The final URL for accessing OpenAnnotate as a Service should include `?docId={{document ID}}&displayName={{user display name}}` at the end.

 