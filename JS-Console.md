Documentum has DQL and api for scripts, but Alfresco doesn't have a very quick way to run a quick update query, update an attribute value, or apply an aspect. That is the case until you install js-console into your alfresco repository:

http://share-extras.github.io/addons/js-console/

Once you install this into your repo, you can write ad-hoc webscripts to do a variety of things:

##### Ex: Set the attribute "cm:workingCopyLabel" on a particular node with a value of "(Working Copy)".
```javascript
var referenceType = "node";
// Store type, store id, node id
var reference = ["workspace", "SpacesStore", "1749f8a9-d62d-49c4-a923-5a704ce25683"];
var foundNode = search.findNode(referenceType, reference);
foundNode.properties["cm:workingCopyLabel"] = "(Working Copy)";
print(foundNode.properties["cm:workingCopyLabel"]);
foundNode.save();
```