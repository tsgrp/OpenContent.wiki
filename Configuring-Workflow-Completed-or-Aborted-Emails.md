When building an Activiti template, you will probably want an email notification to go out when the route completes successfully or when the workflow is aborted.  This can be done in a similar way as [[Configuring Task Emails]].

### Basic Configuration
For out of the box configuration with no code updates, follow this process:

1. Create your activiti process template
  - Note - the end event must have the name `End`, which is Activiti's default.  If you change the name, code updates are necessary.  See below. 
1. On the process itself, add the following task listener:
  - Class: `com.tsgrp.opencontent.activiti.listener.SendEndWorkflowEmailsListener`
  - Event: end

### Customizing
See the task emails page referenced above for the general approach.  

- The FTL templates can be overridden by overlaying the FTL files in your project with new copies, or changing the FTL entirely by specifying overrides in your `project-placeholders.properties`.
- Extend this listener with your own.  This is also possible for more extensive changes.  For example, if you want to use different FTL templates based on the workflow process.

#### Changing the end event name
If you must change the `End` event name, the out of the box code will not work properly.  In this case, extend the `SendEndWorkflowEmailsListener` and override the `getEndActivityName` method to return your end event name.