Gradle makes importing OpenContent to Eclipse easy!

## With the Gradle Plugin
If you have a the [STS Gradle Plugin](http://docs.spring.io/sts/docs/2.9.0.old/reference/html/gradle/installation.html) for Eclipse installed, follow these steps to import a project to Eclipse:

1. In Eclipse, select File -> Import...
1. Select Gradle -> Gradle Project and click 'Next'.
1. Browse to the project root folder.  For OC, this will be the project folder under projects/tsg or projects/client.  There should be a build.gradle file inside it.  Once you've selected the root folder, click the 'Build Model' button.
1. Gradle will do its thing.  Once it's done, make sure that all projects (the parent project and all child projects) are selected.  Accept all defaults and click 'Finish'.

If dependencies change, you can pull in the new jar files by right clicking the project and choosing Gradle -> Refresh Dependencies

## Without the Gradle Plugin
If you don't have the gradle plugin, never fear - you can still import OC into eclipse:

1. Browse to the project folder and open a command prompt.
1. Type the following command: `gradle cleanEclipse eclipse`
1. The previous command should generate .classpath and .project files in the project root directory.
1. In Eclipse, select File -> Import...
1. Choose General -> Existing Projects into Workspace... and click 'Next'.
1. Select the project folder as the root directory.  Accept all defaults and click 'Finish'.

If dependencies change, you can pull in the new jar files by executing `gradle cleanEclipse eclipse` again and then refreshing the projects in Eclipse.
