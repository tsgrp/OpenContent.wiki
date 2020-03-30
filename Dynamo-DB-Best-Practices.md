# **Building Open Content For A Dynamo Project**
* Pull down trunk Open Content. 
* Navigate to <OpenContent_Location>/SourceCode/OpenContent/projects/tsg folder.
* Select the ocms-demo-dynamo-es project and create a build file and an overlay inside the overlay folder. 
* Before building you will need to install AWS CLI on your local machine.
* Open a command prompt from the project and run "gradle clean war"
* Take the built war from the build/libs folder inside the project and place it in the "webapps" folder on your tomcat. 
* Make sure to copy the hpi configs to the local system property you defined in your OC properties file.

# **Building OCMS For A Dynamo Project**
* Pull down trunk OCMS
* Navigate to <OCMS_Location>/code/project/ocms-demo-dynamo folder.
* Create a  new env folder with your <COMPUTERNAME> by copying the existing env in the folder and renaming it.
* Inside the env folder, rename the JSON to be <COMPUTERNAME>.json and edit it with the properties for your environment.
* Navigate back to <OCMS_Location>/code
* Open a command prompt from the project and run "npm install"
* To build and deploy ocms run "grun clean tomcat --project=ocms-demo-dynamo --env=<COMPUTERNAME>"

To startup your local environment, go to <APACHE_TOMCAT_HOME>/bin and kick off the startup.bat. 