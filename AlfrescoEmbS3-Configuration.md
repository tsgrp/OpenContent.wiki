This page serves as a guide on configuring the 3.AlfrescoEmbS3 project in OpenContent. 

## Configuration Files

### project-bean-config
The following beans need to be wired up:

    <bean id="content" parent="ContentWrapper" class="com.tsgrp.opencontent.alfresco.content.AlfrescoEmbS3ContentImpl">
        <property name="s3KeyAttr" value="${aws.keyAttrName}" />
    </bean>

    <bean id="extendedContent" class="com.tsgrp.opencontent.alfresco.extendedcontent.AlfrescoEmbS3ExtendedContentImpl"  >
        <property name="s3KeyAttr" value="${aws.keyAttrName}" />
    </bean>

	<bean id="S3Config"
		class="com.tsgrp.opencontent.s3.spring.S3Config" scope="singleton"
		init-method="init" depends-on="DictionaryService">
		<constructor-arg ref="hierarchicalConfiguration" />
		<property name="dictionaryService" ref="DictionaryService" />
	</bean>`

### project-placeholders.proeprties
The following properties are needed in the project:

s3.accessKey= 

s3.secretAccessKey= 

s3.region= 

s3.bucketName= 

s3.keyAttrName=

### Model.xml

The aws.keyAttrName utilized above will need to be added as a property or as a non mandatory aspect in the object's model.xml