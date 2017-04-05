## What is an action?

An action is a piece of java code that is run by their corresponding action in HPI. Each action is represented by a spring bean that looks like the following:

    <bean id="action-uploadNewVersion" class="com.tsgrp.opencontent.core.action.executer.UploadNewVersionActionExecuter" parent="AbstractActionExecuter" scope="prototype">
        <property name="requiredConditionEvaluatorList">
            <list>
                <value>condition-write-conditionevaluator</value>
                <value>condition-unlocked</value>
            </list>
        </property>
		<property name="description" value="A user uploads a new version of an object into the repository." />
    </bean>

## Action Bean Properties
The most important property in an action bean is the requiredConditionEvaluatorList. This property is a list of conditions that must be met for the action to be able to be run. In the example above, in order to upload a new version of a document, the user must have write permissions on the object and the object must be unlocked. If these conditions are not met, the action does not show up in HPI and if the action code is run somehow without the conditions being met, the action may fail.

There is also the description property which describes what the action does. This is shown to users in HPI Admin when it is configured.

Depending on the action, there may be other action-specific properties, but the above two are on every action.

## Where are the action beans?
The following files in core OC modules hold the action beans:
* core-action-bean-config.xml
* universal-action-bean-config.xml
* wizard-action-bean-config.xml 
* alfrescoEmb-bean-config.xml (Alfresco projects only)
* dctm-bean-config.xml (Documentum projects only)
* hbase-action-bean-config.xml (Hbase projects only)
* wizard-alfresco-action-bean-config-overrides.xml (Alfresco Active Wizard projects only)
* wizardDctm-action-bean-config.xml (Documentum Active Wizard projects only)

## Overriding an Action Bean
Clients may want different conditions for a specific action, or have custom code that needs to be run when an action is executed. In these cases, you will need to override an action bean in your project-bean-config.xml (or project-action-bean-config.xml if your project has one). Copy and paste the action bean you want to override.

### Running Custom Code
If you want to run different Java code than what is in the action executer, you first need to create a new class in your 5.clientName module. This class should extend the AbstractActionExecuter. Then, in the copied action bean, you want to change the class parameter to point to the class you created.

### Changing Action Conditions
Some clients may want to change the conditions that must be met for an action to be accessible to a user. There are many existing conditions, and generalized conditions that can be used to create custom conditions for your client. The existing conditions can be found in core-condition-bean-config.xml, universal-condition-bean-config.xml, etc. 

To change the conditions on an action, in the condition list, add the name of the condition bean that you want to be required to the list of requiredConditionEvaluatorList.

## Group Condition Evaluators
[Read Here](https://github.com/tsgrp/OpenContent/wiki/Grouped-condition-evaluator)