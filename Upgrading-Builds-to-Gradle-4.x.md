Beginning in June 2017, we will be upgrading to use Gradle 4.x for all Gradle builds.  

### Upgrade Instructions
1. Download the latest Gradle 4.x version and extract the binaries to `${GRADLE_HOME}`
1. Ensure that `${GRADLE_HOME}/bin` is in your `PATH`.  Verify your version of gradle by opening up a command prompt and running `gradle -version`
1. Build as usual (see Alfresco Notes below)
1. If you see anything odd, the first thing to try is to delete the `.gradle` and `.settings` folders in your project folder.

On that last point, I saw something really weird with the OA build.  For some reason, it wasn't including the `override-placeholders.properties` file in the WAR.  After deleting the `.gradle` and `.settings` folders, it worked fine.

### Alfresco Notes
1. You must include the `build` target in your build command.  For example: `gradle clean build amp` or `gradle clean build installAmp`.  If you forget the `build` command, not all jars will be included in the resulting amp file.
1. For OC builds only, you must include `war.enabled = false` after the line where it pulls in the common build.  See `projects\tsg\hpi-demo-alf\build.gradle` for an example.  If you forget to do this, the entire `OpenContent.war` will be included in your amp, making the size approach 200mb.