# Writing your own OCEvent. 

There is an interface class named OCEvent where you must implement OCEvent.CreateObjectEvent, OCEvent.UpdateObjectEvent, or OCEvent.DeleteObjectEvent. You can wire your event beans up from anywhere as long as you reference ocPolicyComponent that will automatically get attached.

Other properties that are necessary.

> int priority = the order at which this event is executed against all other events. 1 = Highest Priority.

> boolean enabled = if the event is enabled (note even if you have this set to false Spring is going to need to wire this bean up, it just won't be executed)

> List<OCEventFilter> eventFilters = A list of filters to see whether an event should be excuted see also (Writing an OCFilter)

> init() = this is the method where you can wire your event to the Create, Update or Delete policy component. 

> String eventType = BEFORE_CREATE, AFTER_CREATE : BEFORE_UPDATE, AFTER_UPDATE : BEFORE_DELETE, AFTER_DELETE to specify when the event should occur.

Example Bean of an Event.

	//This will generated a random GUID before creating a document
	<bean id="referenceIdInjectionEvent" class="com.tsgrp.opencontent.core.event.InjectValueEvent" init-method="init">
		<property name="ocPolicyComponent" ref="ocPolicyComponent"/>
		<property name="priority" value="1" />
		<property name="enabled" value="true" />
		<property name="attribute" value="tsg_referenceID" />
		<property name="value" ref="uuidGenerator" />
		<property name="eventType" value="BEFORE_CREATE" />
		<property name="additionalParamsBool" value="false" />
		<property name="eventFilters">
        	<list value-type="com.tsgrp.opencontent.core.event.OCEventFilter">
				<ref bean="objectTypeTsgDoc" />
        	</list>
    	</property>
	</bean>

# Writing your own OCEventFilter

There is a OCEventFilter interface where you must implement an #evaluate() method that returns a boolean. We currently have a couple OOTB filters that are nice to use.

## RegexFilter
Here is an example bean setup for a non-redacted document. We look for all documents that have **REDACTED** in the name and then take the **invert** (testPDF-REDACTED.pdf)

     <bean id="nonRedactedFilter" class="com.tsgrp.opencontent.core.event.RegexFilter">
    	<property name="invert" value="true" />
    	<property name="attributesRegexMap" ref="nonRedactedRegex" />
    	<property name="additionalParamsBool" value="false" />
     </bean>
    
    <bean id="nonRedactedRegex" class="java.util.HashMap" scope="singleton">
         <constructor-arg>
              <map key-type="java.lang.String" value-type="java.lang.String">
                    <entry key="objectName" value="^.*?(?:REDACTED).*$" />
              </map>	
	     </constructor-arg>
     </bean>

## ObjectTypeFilter

Here is an example of bean setup for an objectType filter looking for a tsg:controlledDocument. You can pass in a list of ObjectTypes that can be keyed off of it. 

    <bean id="objectTypeTsgControlled" class="com.tsgrp.opencontent.core.event.ObjectTypeFilter">
    	<property name="invert" value="false" />
    	<property name="objectTypes">
    		<list value-type="java.lang.String">
    			<value>tsg:controlledDocument</value>
    		</list>
    	</property>	
    </bean>

## MimeTypeFilter

Here is an example of bean setup for a mimetype filter. (sample one used for thumbnailing right now)

	<bean id="thumbnailMimeTypeFilter" class="com.tsgrp.opencontent.core.event.MimeTypeFilter">
    	<property name="invert" value="false" />
		<property name="mimeTypeWhiteList">
			<list>
				<value>image/jpeg</value>
				<value>image/jpg</value>
				<value>image/gif</value>
				<value>image/tiff</value>
				<value>image/png</value>
				<value>image/bmp</value>
				<value>application/pdf</value>
			</list>
		</property>
    </bean>

## ContentLengthFilter

Here is an example bean for measuring documents over 5MB of size. Size is in bytes and inclusive means (>=) (note this should only be used on CREATES)

    <bean id="fileGreaterThan5MBFilter" class="com.tsgrp.opencontent.core.event.ContentLengthFilter">
    	<property name="contentSizeThreshold" value="5242880" />
    	<property name="invert" value="false" />
    	<property name="inclusive" value="true" />
    </bean>
