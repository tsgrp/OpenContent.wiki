This page serves as a guide on configuring the 3.AlfrescoEmbS3 project in OpenContent. 

## Configuration Files

### project-bean-config
The following beans need to be wired up:

    <bean id="content" parent="ContentWrapper" class="com.tsgrp.opencontent.alfresco.content.AlfrescoEmbS3ContentImpl">
        <property name="s3KeyAttr" value="${s3.keyAttrName}" />
    </bean>

    <bean id="extendedContent" class="com.tsgrp.opencontent.alfresco.extendedcontent.AlfrescoEmbS3ExtendedContentImpl"  >
        <property name="s3KeyAttr" value="${s3.keyAttrName}" />
    </bean>

    <!-- wire up to get video screenshot annotations to work when streaming content -->
    <bean id="XFDFAnnotationImpl" parent="AbstractAnnotation"
		class="com.tsgrp.opencontent.universal.annotation.XFDFAnnotationImpl" />
		
	<bean id="Annotation" parent="XFDFAnnotationImpl"
		class="com.tsgrp.opencontent.annotation.AlfrescoEmbS3XFDFAnnotationImpl">
		        <property name="s3KeyAttr" value="${s3.keyAttrName}" />
	</bean>

	<bean id="S3Config"
		class="com.tsgrp.opencontent.s3.spring.S3Config" scope="singleton"
		init-method="init" depends-on="DictionaryService">
		<constructor-arg ref="hierarchicalConfiguration" />
		<property name="dictionaryService" ref="DictionaryService" />
	</bean>`

### project-placeholders.proeprties
The following properties are needed in the project:

aws.region=us-east-2

aws.s3.bucket.name=allstate-video-content-link

aws.s3.upload.maxSizeForSingleStream=2000000

These values should be TSG encrypted and placed within @{ }
aws.accessKey=

aws.secretAccessKey=

s3.keyAttrName=insuranceDemo_externalContentKey

content.presigned.url.max.age=900

// path to ffmpeg on local computer can also forego this and set ffmpeg on system path

FFMPEG.path=C:/Program Files/FFmpeg/bin/

FFPROBE.path =C:/Program Files/FFmpeg/bin/ffprobe

### Model.xml

The s3.keyAttrName utilized above will need to be added as a property or as a non mandatory aspect in the object's model.xml