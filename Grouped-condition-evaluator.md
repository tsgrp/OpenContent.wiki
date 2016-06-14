## How to Use
Condition configurations allow us to define when an action will evaluate as "valid" or "invalid" for a user to execute. There are two groupings that we can put conditions in: a required list, or a grouped map. If a condition is a required condition, that condition MUST be satisfied for the action to be "valid". So if you configure 5 conditions in the "required" condition list, they all must evaluate to true in order for that action to be considered valid. Grouped conditions are a bit more complex - they allow us to configure an action to evaluate to "valid" when one condition OR a different condition evaluate true.

Here's an example.

```xml
<bean id="action-makePancakes" class="com.tsgrp.opencontent.core.action.executer.MakePancakesActionExecuter" parent="AbstractActionExecuter" scope="prototype">
    <property name="requiredConditionEvaluatorList">
        <list>
            <value>condition-haveegg</value>
            <value>condition-haveflour</value> 
            <value>condition-havebakingpowder**</value>
        </list>
    </property>
    <property name="groupedConditionEvaluatorList">
        <list>
	    <!-- each list is a set of required conditions -->
            <list>
	        <value>condition-have2percentmilk</value> <!-- if we put multiple conditions in this level of a list, they are ANDed -->
            </list>
            <!-- each separate list's ANDed results are then OR'd -->
            <list>
	        <value>condition-havewholemilk</value>
            </list>
        </list>
    </property>
    <property name="description" value="A user can make a pancake." />		
</bean>
```

In the above scenario, the conditions "haveegg", "haveflour", and "havebakingpowder" must ALWAYS pass for the action to evaluate to "valid", and either "have2percentmilk" OR "havewholemilk" must pass to evaluate the action to "valid".

In an expression:

    actionValidity = (haveegg && haveflour && havebakingpowder && (have2percentmilk || havewholemilk));

## Detailed description
A grouped condition evaluator gives the flexibility to have groups of conditions for each action in Open Content. A groupedConditionEvaluatorList can have one to many groups. A group is a list of required conditions. Within a single group, which we can consider a subset, there is a list of conditions that must all evaluate to true for that group to be truthy. There can be many groups, all with their own subset of conditions. When evaluating whether or not a Grouped Condition Evaluator is true, at least one group must pass (all of the conditions in that group are true as well), this is computed by ORing together each group. For example, if group A is true and group B is false, the block passes. Here are some example configurations:

Here’s a configuration for showing the edit form action to a user. A user should only be able to edit an unlocked form, or if it is locked, the user must be the lock owner.
```html
<list>
	<!-- each list is a set of required conditions -->
	<list> //group 0
		<value>condition-unlocked</value> //lets assume this condition is true
	</list>
	<!-- each separate list's ANDed results are then OR'd -->
	<list> //group 1
		<value>condition-lockedbyme</value> //this would be false
	</list>
</list>
```

You can think of each group as a single independent block of logic. Evaluate each list as its own logical expression. In group 0, we check if a document is unlocked. In our example it is so that single condition is true and since there are no other conditions on that group, group 0 evaluates to true. Now lets take the same approach to group 1. Is the document locked by the logged in user? Let’s assume is not, then that condition is false, and thus group 1 is as well. Now we have simplified the above block to something like this:
```html
<list>
	<list>
		#TRUE
	</list>
	<list>
		#FALSE
	</list>
</list>
```
When we compare the groups together we get TRUE || FALSE => TRUE.

In this example, with multiple conditions in each group, we see that conditions within a group are ANDed together:
```html
<list>
    <list>
	<value>condition-isawizardform-conditionevaluator</value>
	<value>condition-iswizardformindraftstate-conditionevaluator</value>				         
        <value>condition-isuserformowneroradministrator-conditionevaluator</value>
    </list>
</list>
```
Note that we have only one group. This allows the flexibility to use grouped condition evaluators as simple required conditions evaluators, without any extra work.

In addition to ORing together groups, conditions common to all groups can be placed in the outer wrapping required conditions list like so:

```html
<property name="requiredConditionEvaluatorList">
			<list>
				<value>condition-isawizardform-conditionevaluator</value>
				<value>condition-isanyobjectinworkflow-conditionevaluator</value>
			</list>
		</property>
		<property name="groupedConditionEvaluatorList">
			<list>
				<list>
					<value>condition-isawizardadministrator-conditionevaluator</value>
				</list>
				<list>
					<value>condition-isuserinaepprocwritersgroup-conditionevaluator</value>
				</list>
			</list>
		</property>
```

**Note:** One constraint placed on the evaluator is that there can be only one level deep of lists/groups. You can’t nest groups at infinium.