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
Bring back only the row keys one time

```
scan 'bsa_documents', {FILTER=>"KeyOnlyFilter() AND FirstKeyOnlyFilter()"}
```

Bring back only documents with a rel_parent_s equal to this value:

```
scan 'documents', {FILTER => "SingleColumnValueFilter ('p', 'rel_parent_s', =, 'binary:60492522-25ff-4298-aa68-2120f5c44ff4-1.0')"}
```

## Queries
#### dump a the properties of a particular column family (just the P column family in the below example)
```scan 'documents', {COLUMN => ['P']}```

#### dump a table of the objectId_s and objectName_s columns of the documents table and format it as a string:
```scan 'documents', {COLUMN => ['P:objectId_s:toString','P:objectName_s:toString']}```

## Deleting Documents
#### delete an entire row:
```deleteall 'documents', '50faaece-71db-42aa-9306-856be9884dee-0.1'```

## Deleting Tables
#### delete all tables
```
disable 'bsa_documents'
disable 'bsa_acls'
disable 'bsa_users'
disable 'bsa_groups'
disable 'bsa_shortLinks'
drop 'bsa_documents'
drop 'bsa_acls'
drop 'bsa_users'
drop 'bsa_groups'
drop 'bsa_shortLinks'
```

## Compaction via Block Encoding and Compression

Block Encoding/Compression make a HUGE difference for storing data in HBase as we duplicate a bunch of information when properties are stored as separate columns in the P properties family. The below can be used to encode/compress:

```
major_compact 'bsa_documents'

alter 'bsa_documents', { NAME => 'P', DATA_BLOCK_ENCODING => 'FAST_DIFF' }
alter 'bsa_documents', { NAME => 'C', DATA_BLOCK_ENCODING => 'PREFIX' }
alter 'bsa_documents', { NAME => 'P', COMPRESSION => 'snappy' }

major_compact 'bsa_documents'


hadoop fs -ls -R /apps/hbase/data/data/default/bsa_documents
```