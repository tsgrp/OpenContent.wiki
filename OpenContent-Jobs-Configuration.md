# OpenContent Jobs
## What is a Job
A job is an action with an added layer to run that functionality. Whereas bulkupload needs to be selected to run, a job is configured to run. Certain properties are pased into a action that are preset and configured in a specific jobs configuration file. 
### More on Actions
Every job defined must point to an action.

[Action Bean Properties](https://github.com/tsgrp/OpenContent/wiki/Actions)
### More on Spring Beans
[Action Bean Properties](https://github.com/tsgrp/OpenContent/wiki/Actions#action-bean-properties)

## Description
OpenContent jobs have been implemented to utilize a quartz scheduler, that unless specified, is defaulted to never be triggered (thus requiring manual kickoff). A job itself is really a wrapper that takes in an action (think StartWorkflow, SendNotification type actions) and a map of predefined properties to kick off the action with. When defining a job bean (instance of class OpenContentQuartzJobImpl) at the minimum you have to inject the action you are using and the map of configurations you would like to use for that particular action. You can also inject in a cron expression to actually schedule the job. That job bean is then injected into the job manager bean being used, so that on start up it will read in all the configured jobs and their cron expressions (default is to never run – cron expression is set to the year 2299), and then schedule them.

After startup, the jobs will be scheduled with their appropriate cron expressions, but you can also manually trigger jobs via a new set of REST endpoints – giving the ability to execute a particular configured job once (Uses POST), pause it (Uses PUT), and also resume it (Uses PUT). Currently, all the endpoints take in a jobKey which is a unique identifier for a particular job (ex. DEFAULT.nameOfJobBean) – if you don’t know the name of the available job beans there is another way to get information on the currently configured jobs. There is another endpoint for getting all jobs (Uses GET) that just takes in a ticket and returns a list of all the configured jobs and some basic information on them, in this case being the applicable jobKey and the cron expression being used for it. 

## Files: 
### core-job-bean-config.xml
Use this file  to define the job. OpenContent Job Manager takes in a scheduler bean (property name is scheduler), Currently we only support a Quartz Implementation:
* ref com.tsgrp.opencontent.core.job.scheduler.QuartzJobSchedulerImpl

Within this file you will create a job similar to the example listed below:
```
   <bean id="job-purgeWorkflows" class="com.tsgrp.opencontent.core.job.OpenContentQuartzJobImpl">
        <property name="actionParameters" ref="PurgeWorkflowsParams" /> 
        <property name="actionExecuter" ref="action-purgeWorkflows" />
    </bean>
```
The naming convention for the bean id is the **job-{name of the job}**. The properties for the job will be defined in the **core-job-parameter-config.xml**. The configuration will be referenced in the list of jobs at the bottom of the file: 

```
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

Ex - oc.jobs.purgeworkflows.notificationWorkflow.historical.filterAfterDays=90
#### oc-job-failed-purge-results-email.ftl / oc-job-successful-purge-results-email.ftl
These two templates are used when sending an email for the purge job. If there are any errors that occur during the purge it will use the failed template, if everything works appropriately it will use the successful template (the email is sent to a configured list of emails, or none at all, at the project level or the external properties level

## Rest Endpoints
These endpoints will control the jobs that you have configured for manual use running and canceling of jobs.
### getAllJobs
* <HOSTNAME>:<PORT>/alfresco/OpenContent/jobs/getAllJobs
  * Request Type: GET
     * Parameters
        * ticket
     * Response
        * List of jobs with jobKey and applicable cron expression
### executeJobOnce
* <HOSTNAME>:<PORT>/alfresco/OpenContent/jobs/executeJobOnce
  * Request Type: POST
     * Parameters
        * ticket
        * jobKey
     * Response
        * True, if successfully kicked off the execution of the job
### resumeJob
* <HOSTNAME>:<PORT>/alfresco/OpenContent/jobs/resumeJob
    * Request Type: PUT
        * Parameters
            * ticket
            * jobKey
        * Response
            * True, if successfully resumed
### pauseJob
* <HOSTNAME>:<PORT>/alfresco/OpenContent/jobs/pauseJob
    * Request Type: PUT
        * Parameters
            * ticket
            * jobKey
        * Response
            * True, if successfully paused

# Jobs:
* [Purge Workflows Job](https://github.com/tsgrp/OpenContent/wiki/purge-workflows-job)