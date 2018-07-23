Writing your own OCEvent. 

There is an interface class named OCEvent where you must implement OCEvent.CreateObjectEvent, OCEvent.UpdateObjectEvent, or OCEvent.DeleteObjectEvent. 

Other properties that are necessary.

int priority = the order at which this event is executed against all other events. 1 = Highest Priority.

boolean enabled = if the event is enabled (note even if you have this set to false Spring is going to need to wire this bean up, it just won't be executed)

List<OCEventFilter> eventFilters = A list of filters to see whether an event should be excuted see also (Writing an OCFilter)

init = this is the method where you can wire your event to the Create, Update or Delete policy component. 

Example Bean of an Event.

	``//This will generated a random GUID before creating a document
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
	</bean>``