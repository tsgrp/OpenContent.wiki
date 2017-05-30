## What are Alfresco Behaviors?

Alfresco behaviors, otherwise known as Alfresco Policies, are methods that are run at pre-defined times inside core Alfresco code. For instance, if a user updates properties from Share, or from HPI, or through code, a corresponding onUpdateProperties behavior can trigger. Alfresco uses behaviors in its own code and in its own extensions. TSG utilizes behaviors to enforce additional extension points for client and core needs. Behaviors are typically considered as the custom code entry point for Alfresco clients for when repository level rules are not enough.

A more thorough overview of Alfresco behaviors is available at http://ecmarchitect.com/alfresco-developer-series-tutorials/behaviors/tutorial/tutorial.html. 

## How do I use Alfresco behaviors?

1) Determine what you need to happen
2) Look at available behavior timings and find best fit
3) Register your behavior
4) Implement your method
5) Debug away

Your tuning options will include

- Changing your behavior name
- Changing who executes the behavior code (system, admin, user)
- Behavior timing (First event, every event, transaction commit)
- Suppress other behaviors
- Retry mechanisms

## What behavior timings are available?

In Alfresco source, see all files that end with "*ServicePolicies":

- NodeServicePolicies
- CopyServicePolicies
- TransferServicePolicies
- CheckOutCheckInServicePolicies
- ContentServicePolicies
- LockServicePolicies
- NodeArchiveServicePolicies
- VersionServicePolicies

Some popular behaviors:

- onUpdateProperties
- onAddAspect
- onContentUpdate

### What are some examples of code that we'd want to implement in behaviors?

- Autofile documents
- Updating properties 

### What are some examples of code that we don't want to, or can't, implement in behaviors?

- Custom version number policy (have to use registerContentVersionPolicy (sp?) )