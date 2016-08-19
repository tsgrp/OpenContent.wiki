When building an Activiti template, you will probably want an email notification to go out when the route completes successfully or when the workflow is aborted.  This can be done in a similar way as [[Configuring Task Emails]].

### Basic Configuration
For out of the box configuration with no code updates, follow this process:

1. Create your activiti process tempalte
1. On the process itself, add the following task listened:
  - Event: end
  - Class: `com.tsgrp.opencontent.activiti.listener.SendEndWorkflowEmailsListener`

### Customizing
See the task emails page referenced above for the general approach.  

- The FTL templates can be overridden by overlaying the FTL files in your project with new copies, or changing the FTL entirely by specifying overrides in your `project-placeholders.properties`.
- Extend this listener with your own.  This is also possible for more extensive changes.  For example, if you want to use different FTL templates based on the workflow process.