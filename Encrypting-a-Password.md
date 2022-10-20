# This page is being moved to the alfresco documentation

## Encrypting Text for OpenContent
Some OpenContent configurations require a password encrypted with the `TsgEncrypter`.  Follow these steps to obtain an encrypted password:

1. Navigate to a directory that contains the tsgrp.jar file and open a command prompt
    * The OpenContent jar is included in the OpenContent AMP and will be deployed to `${alfresco.tomcat.home}/webapps/alfresco/WEB-INF/lib`
1. Execute the following Java command, replacing the name of the jar file if the version has changed, and changing 'myText' with your text string:
    * `java -classpath ./tsgrp-2.0.3.jar com.tsgrp.util.TsgEncrypter myText`

### Working with Encrypted Values
Encrypted values can be placed in properties files like the following:

```properties
my.property=@{the-tsg-encrypted-value}
```

Note that when utilizing this token strategy with a custom property in an extension AMP, the property must be injected via Spring for the value to be read properly by the extension code.

## DON'T MOVE - Obtaining a Documentum Encrypted Password
Some Documentum configurations (ex: dfc.properties) require a password encrypted with the DFC.  Follow these steps to obtain an encrypted password:

1. Navigate to a directory that contains the dfc.jar file
1. Open a command prompt and ensure that the dfc.jar is on your classpath: ``set CLASSPATH=./dfc.jar``
1. Execute the following command, replacing 'myPassword' with the password value: ``java com.documentum.fc.tools.RegistryPasswordUtils myPassword``
