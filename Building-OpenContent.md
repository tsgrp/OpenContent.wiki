# Configure Your Build Environment
To configure your build environment, follow these steps:

1. Create a build properties for your machine in the format: build-<COMPUTERNAME>.properties.  See below for important settings in this file
1. Create a setenv for your machine in the format: setenv-<COMPUTERNAME>.bat.  This file is not needed if you have the environment variables configured elsewhere.
1. Create an overlay folder for your machine in the 'overlay' folder.  Your overlay folder should have at least a 'classes' subfolder.  After creating, the folder structure should be: ./overlay/<your-overlay-name>/classes.  Alternatively, you can use an existing overlay.

# Build Properties Settings
The only required property is the overlay property.  Set this value to the overlay you would like to use during the build.  If you do not define an ovelay, you must do so at build time with an -Poverlay switch in the gradle command.

You can also define a warBaseName here.  This will tell the build to create a war file with a name other than OpenContent.war.  Note that this setting only works for REST builds.

