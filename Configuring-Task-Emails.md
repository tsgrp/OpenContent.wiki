When building an activiti template, you often want an email to be sent out to any assigned users or candidate groups announcing when a task has entered the user's inbox.  This page describes how to do that.

Note - to configure emails for when a workflow finishes see [[Configuring Workflow Completed or Aborted Emails]].

## Basic Configuration
To configure this out of the box with no code updates, follow this process:

1. Create your activiti template.
1. For any user-based task you would like to send emails out for, add the following task listener:
  - Class: `com.tsgrp.opencontent.activiti.listener.SendTaskEmailsListener`
  - Event: assignment
    - Note - if you set this to the Create event, emails will send properly for any users assigned to the task; However, emails will _not_ be sent out if the user delegates to another user.  Putting this listener on the Assignment event handles both of these cases (initial task assignment and delegates).
1. For any group-based task you would like to send emails out for, add *two* task listeners:
  - Class: `com.tsgrp.opencontent.activiti.listener.SendTaskEmailsListener`
  - Events: create and assignment (add the class to both events)

### Group based tasks
Group based tasks fire differently than user tasks.  Here's why we have the listener on there twice:

- We want emails to be sent out to all users in the group when the task is created, hence the `create` event.
- We want an email to be sent out after a delegate, hence the `assignment` event.  So, this scenario is handled:
  - Group A gets a task, emails go out to all users
  - User X acquires and delegates to User Y
  - User Y gets an email, notifying him/her of the task

However, the downside of this is that User X will also get an email when he/she acquires the task.  See [this HPI enhancement](https://github.com/tsgrp/HPI/issues/1158) to check the status on this.  Perhaps this will no longer be an issue in the future?

## Customizing
There are a few options for customizing the task emails, depending on how fancy you want to get

### Changing the email From
To change what email address the task alert emails come from, simply override the `activiti.default.email.from` property from `activiti-defaults.properties` in your `project-placeholders.properties file`

### Changing the email template for all tasks with this listener
#### Option 1 - override the template in your project
For this option, simply override the `oc-task-notification.ftl` and/or `oc-task-notification-subject.ftl` files in your project

#### Option 2 - provide new FTL templates
- Create new FTL templates in your project
- Override the `activiti.task.email.template` and `activiti.task.email.template` properties from `activiti-defaults.properties` in your `project-placeholders.properties file`

### Using different email templates for different tasks
This is where it gets a little more difficult and there's code involved.  Here's what you'd want to do

1. Override and/or create the necessary FTL templates in your project
1. Create a custom class to extend the SendTaskEmailsListener.java and override the methods necessary to do what you want it to do.  For example, for Task X, use FTL A; For Task Y, use FTL B, etc.
1. Use your custom listener in your Activiti template(s).