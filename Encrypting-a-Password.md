## Obtaining a TSG Encrypted Password
Some TSG configurations require a password encrypted with the TsgEncrypter.  Follow these steps to obtain an encrypted password:

1. Navigate to a directory that contains the tsgrp.jar file
1. Open a command prompt and ensure that the tsgrp.jar is on your classpath: ``set CLASSPATH=./tsgrp-1.5.2.jar``
1. Execute the following command, replacing 'myPassword' with the password value: ``java com.tsgrp.util.TsgEncrypter myPassword``

Note: if you are having issues with using the "CLASSPATH" variable (Linux has some issues with this), you can also use the following command:

```Batchfile
java -classpath ./tsgrp-1.5.2.jar com.tsgrp.util.TsgEncrypter myPassword
```

## Obtaining a Documentum Encrypted Password
Some Documentum configurations (ex: dfc.properties) require a password encrypted with the DFC.  Follow these steps to obtain an encrypted password:

1. Navigate to a directory that contains the dfc.jar file
1. Open a command prompt and ensure that the dfc.jar is on your classpath: ``set CLASSPATH=./dfc.jar``
1. Execute the following command, replacing 'myPassword' with the password value: ``java com.documentum.fc.tools.RegistryPasswordUtils myPassword``
