# HBase Shell

After running the hbase shell, enter the following command to add a jar to the classpath:

```require 'oc-wizardHbase.2.hbase-2.5.jar'```

This will register all classes in that jar as available in hbase shell to format your columns. The class that you use needs to have a method that takes in a byte[] as its only parameter:

```java
public static String formatString(byte[] byteArray) 
{
    return "Your Formatted String";
}
```

The below query will format the 'objectName_s' column as a string:

```
scan 'documents', {COLUMNS => 'P:objectName_s:c(com.tsgrp.opencontent.hbase.utilities.HBaseShellFormatters).formatString'}
```

This query will format the 'modifiedDate_dt' column as a date:
```
scan 'documents', {COLUMNS => 'P:modifiedDate_dt:c(com.tsgrp.opencontent.hbase.utilities.HBaseShellFormatters).formatDate'}
```

## Filters
```scan 'documents', {FILTER => "SingleColumnValueFilter ('p', 'objectId_s', =, 'binary:1')"}```
