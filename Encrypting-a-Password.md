# This page is being moved to the alfresco documentation

## Encrypting Text for OpenContent
Some OpenContent configurations require a password encrypted with the `TsgEncrypter`.  Follow these steps to obtain an encrypted password:

1. Navigate to a directory that contains the tsgrp.jar file and execute the following command (replacing the jar version and your text to encrypt with the correct values):
  * The OpenContent jar is included in the OpenContent AMP and will be deployed to `${alf.home}/
1. Execute the following Java command, replacing the name of the jar file if the version has changed, and changing 'myText' with your text string:
  * `java -classpath ./tsgrp-2.0.3.jar com.tsgrp.util.TsgEncrypter myText`

### Working with Encrypted Values
Encrypted values can be placed in properties files like the following:

```properties
my.property=@{the-tsg-encrypted-value}
```

Note that when utilizing this token with a custom property in an extension AMP, the property must be injected via Spring for this to work properly.

## DON'T MOVE - Obtaining a Documentum Encrypted Password
Some Documentum configurations (ex: dfc.properties) require a password encrypted with the DFC.  Follow these steps to obtain an encrypted password:

1. Navigate to a directory that contains the dfc.jar file
1. Open a command prompt and ensure that the dfc.jar is on your classpath: ``set CLASSPATH=./dfc.jar``
1. Execute the following command, replacing 'myPassword' with the password value: ``java com.documentum.fc.tools.RegistryPasswordUtils myPassword``
