## Description
OpenContent jobs have been implemented to utilize a quartz scheduler, that unless specified, is defaulted to never be triggered (thus requiring manual kickoff). A job itself is really a wrapper that takes in an OC action and a map of predefined properties to kick off the action with. When defining a job bean (instance of class OpenContentQuartzJobImpl) at the minimum you have to inject the action you are using and the map of configurations you would like to use for that particular action. You can also inject in a cron expression to actually schedule the job. That job bean is then injected into the job manager bean being used, so that on start up it will read in all the configured jobs and their cron expressions (default is to never run – cron expression is set to the year 2299), and then schedule them.

After startup, the jobs will be scheduled with their appropriate cron expressions, but you can also manually trigger jobs via a new set of REST endpoints – giving the ability to execute a particular configured job once (Uses POST), pause it (Uses PUT), and also resume it (Uses PUT). Currently, all the endpoints take in a jobKey which is a unique identifier for a particular job (ex. DEFAULT.nameOfJobBean) – if you don’t know the name of the available job beans call the `getAllJobs` endpoint to see details for all jobs (see below). 

## More on Actions
Every job defined must point to an action.
[Action Bean Properties](https://github.com/tsgrp/OpenContent/wiki/Actions)

## More on Spring Beans
[Action Bean Properties](https://github.com/tsgrp/OpenContent/wiki/Actions#action-bean-properties)

## Files: 
### core-job-bean-config.xml
Use this file  to define the job. OpenContent Job Manager takes in a scheduler bean (property name is scheduler), Currently we only support a Quartz Implementation:
* ref com.tsgrp.opencontent.core.job.scheduler.QuartzJobSchedulerImpl

Within this file you will create a job similar to the example listed below:
```xml
   <bean id="job-purgeWorkflows" class="com.tsgrp.opencontent.core.job.OpenContentQuartzJobImpl">
        <property name="actionParameters" ref="PurgeWorkflowsParams" /> 
        <property name="actionExecuter" ref="action-purgeWorkflows" />
    </bean>
```
The naming convention for the bean id is the **job-{name of the job}**. The properties for the job will be defined in the **core-job-parameter-config.xml**. The configuration will be referenced in the list of jobs at the bottom of the file: 

```xml
<bean id="OCJobManager" class="com.tsgrp.opencontent.core.job.OpenContentJobManager" init-method="init" scope="singleton">
		<property name="scheduler" ref="OCJobScheduler" />
		<property name="configuredJobs">
            <list>
	      	    <ref bean="job-purgeWorkflows" />
	      	</list>
        </property>
	</bean>
```
The naming convention for the referenced bean is the same as the bean id you are creating. 
### core-job-parameter-config.xml
In this file, we will define the parameters for the job that will be run. Currently in this file we have configured query parameters for the Purge Workflows Job.

### core-job-parameters-config.xml
Individual beans that are maps of predefined properties for particular jobs
### core-job-defaults.properties
Contains any properties that are used in the core-job-parameters-config.xml

Ex:
```properties
oc.jobs.purgeworkflows.notificationWorkflow.historical.filterAfterDays=90
```

#### oc-job-failed-purge-results-email.ftl / oc-job-successful-purge-results-email.ftl
These two templates are used when sending an email for the purge job. If there are any errors that occur during the purge it will use the failed template, if everything works appropriately it will use the successful template (the email is sent to a configured list of emails, or none at all, at the project level or the external properties level

## Module Specific Jobs
Other modules can add similar files for jobs specific to that module.  For example, see `wizard-job-bean-config.xml` and `wizard-job-parameters-config.xml` for OC jobs specific to the `3.wizard` module.

## Load Balanced Environments
If OpenContent is load balanced across multiple servers, it is advised to only have jobs running on a single node to avoid collisions.  To do this, manipulated the following property in the [[External Properties]] override file:

```properties
# The isInstancePrimaryNode flag is used to determine whether or not we should allow for an instance of OpenContent to schedule
# configured jobs. We don't want to schedule jobs on secondary nodes in a clustered environment. By overriding the default value of
# the isInstancePrimaryNode to false in the external properties of a secondary node, the OpenContentJobManager will not schedule any
# configured jobs for that instance.
oc.isInstancePrimaryNode=true
```

The value should be set to `true` for the 'primary' OpenContent node that will run the jobs, and `false` for all other load balanced nodes in the cluster.


## Rest Endpoints
These endpoints will control the jobs that you have configured for manual use running and canceling of jobs.  API Documentation [can be found here.](https://www.tsgrp.com/OpenSource/apidoc/oc-rest/edge/#api-OpenContentJob).

### getAllJobs
* `${oc.rest.root}/jobs/getAllJobs`
  * Request Type: `GET`
     * Parameters
        * ticket
     * Response
        * List of jobs with jobKey and applicable cron expression
### executeJobOnce
* `${oc.rest.root}/jobs/executeJobOnce`
  * Request Type: `POST`
     * Parameters
        * ticket
        * jobKey
     * Response
        * True, if successfully kicked off the execution of the job
### resumeJob
* `${oc.rest.root}/jobs/resumeJob`
    * Request Type: `PUT`
        * Parameters
            * ticket
            * jobKey
        * Response
            * True, if successfully resumed
### pauseJob
* `${oc.rest.root}/jobs/pauseJob`
    * Request Type: `PUT`
        * Parameters
            * ticket
            * jobKey
        * Response
            * True, if successfully paused

## Jobs:

Job Name | Description
--- | ---
[[Purge Workflows Job]] | See wiki page
Automatically Close Forms | AW specific job that will close any form that is `Approved` and has all attached documents in `Effective` (states are configurable)