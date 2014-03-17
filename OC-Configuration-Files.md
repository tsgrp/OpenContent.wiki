When installing and setting up OpenContent, it's important to understand how configuration settings work.

### Spring Properties Files
Spring loads properties files into the system in a specific order to allow overriding.  In general, properties are loaded in the following order (first wins):

1. override-placeholders.properties
1. project-placeholders.properties
1. *-defaults.properties

Therefore, if you you want to override a property in one of the defaults, you should place the overridden value in one of the two higher level properties files.  Technically, it doesn't matter which, as long as the final value is correct for your system.  However, TSG uses the following strategy:

- use project-placeholders.properties for values that do not change between environments (ex: DEV, QA, PROD).
- use override-placeholders.properties for values that will change between environments.


### Apache Commons Hierarchical Config Files
These files commonly start with 'oc-config'.  The actual hierarchical config files are XML, with the settings provided in a .properties file.  We are slowly deprecating these files in lieu of the Spring properties files described above.  Many of the properties in these files are no longer set, but if you run into some older code that uses these properties files, you may need to make updates.