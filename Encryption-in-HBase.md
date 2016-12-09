
***
There are two options for encryption in HBase: Storing key id's with each object and connecting to a server to get the actual keys or storing the keys in a config file and everything uses those keys. 

## Storing the keys locally
Trunk defaults to storing the key locally. 
To set the Content Encryption Key, put in your override-placeholders.properties 
    `content.encryption.key=KEYNAME`
NOTE: KEYNAME's MUST be have a length that is a multiple of 16.

To set the Metadata Encryption Key, you need to go into your projects project-bean-config.xml and set up the EncryptionAttrMap. Here is an example set up:
       
***
  `<bean id="EncryptionAttrMap" class="java.util.HashMap">
            <constructor-arg index="0">
              <map>
            	  <entry key="objectName_s" value="1234567890123456" />
            </map>
        </constructor-arg>    
    </bean>`
In this example OpenContent would encrypt the objectName of an object with the key "1234567890123456".
NOTE: OpenContent expects the repo names of the attribute you wish to encrypt

***
