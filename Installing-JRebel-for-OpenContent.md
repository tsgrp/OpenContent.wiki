[JRebel](http://zeroturnaround.com/software/jrebel/) allows you to save your file in Eclispe/IntelliJ and see changes *right away*.  No more stop server/ build / start server cycle.  

Check out the [presentations here](http://zeroturnaround.com/software/jrebel/learn/presentations/) for more information on what JRebel does and how it works.  You can also [watch this 3 minute video](http://player.vimeo.com/video/100123485).

Here's how to install JRebel for use with OpenContent:

## Install JRebel
There are two options for installing JRebel - you can either install as a plugin to your IDE, or install JRebel as a standalone tool. The Standalone installation is recommended for OpenContent.

### Install JRebel Standalone
1. Download JRebel from: https://zeroturnaround.com/software/jrebel/download/ (Switch the view to "I have a license")
1. Unzip the archive to an empty folder.  For example: `C:\jrebel`
1. Optionally, create a `REBEL_HOME` environment variable, pointing to the root JRebel install folder.
1. Open a command prompt in the bin folder.  Run the `activate-gui.cmd` or `activate-gui.sh` file.
1. Type of license: License Server URL.  Contact the TSG JRebel admin (George as of 8/2014) for the license server URL.
1. Follow the prompts to activate your license.  If it asks you for a license server email address, use your TSG email
1. Set your JRebel username:
  - Edit the `C:\Users\<your-user\.jrebel\jrebel.properties` (Windows) or `~/.jrebel/jrebel.properties` (Linux) file
  - Add a `rebel.user` property and set the value to your TSG email address
  - Save the file

### IDE Installation
TODO

Note (8/2014) - I prefer installing it as a standalone tool - if anyone would like to update this guide for IDE installation, have at it.  Just make sure one of the steps is to set the rebel.user.

Note (6/2017) - I installed the IDE version and had to follow almost all of the standalone steps. Changed title to recommend standalone installation.

## Configure Your Server
See the [[Configuring JRebel for OpenContent]] page to get started using JRebel!

## Offline Access
You may have noticed that the JRebel license server is inside the TSG firewall.  If you need to develop outside the office and you'd like to use JRebel, you have two options:

1. VPN into the TSG network
1. Generate an offline JRebel license token

VPN access to the TSG network should be self explanatory.  If you'd like to generate an offline access token, follow these steps:

1. Verify you can access the license server.  You should be able to if you're in the office, or you're connected to the TSG network via VPN.  Note that if you're on VPN, you must access the server using the full path: `${servername}.tsg.office`
1. Generate an offline token by running the following command (replacing the license URL with the correct value) from the root JRebel install folder:
```
java -Drebel.license.url=http://your.server:9000/01234abcd01234abcd -jar jrebel.jar -go-offline
```

Note that the default offline period is 24 hours.  If you'd like a token for additional time, you can request up to 15 days by specifying a number 2-15 at the end of the command.  For example:

```
java -Drebel.license.url=http://your.server:9000/01234abcd01234abcd -jar jrebel.jar -go-offline 7
```

Generating an offline token will keep one seat occupied on the server for the amount of time you're offline.  If you're back in the office before the time expires, you can release your offline token by executing:

```
java -Drebel.license.url=http://your.server:9000/01234abcd01234abcd -jar jrebel.jar -go-online
```

## License Analytics
If you're interested in how many licenses are in use or how much time we're saving, you can log into the JRebel License Server as the read-only user `tsguser@tsgrp.com`.  Talk to the OC PM to get the password.

### What to do if no licenses are available
Hopefully we don't run into this issue, but if we're out of licenses you have a couple options:

#### Ask someone to stop using JRebel
Look at the list of people using JRebel at TSG.  Perhaps there's someone with a Tomcat up, but they're not actively developing.  That person should remove JRebel from their `JAVA_OPTS` and restart their Tomcat, freeing a license up for you.

If that doesn't work, we can us the following priority order for dibs on the licenses:

1. Anyone working on OC / Alfresco
  - Restart time ~ 5-10 minutes
1. Anyone working with client development environments that take a long time to restart
  - Restart time (ex from one client) ~ 7-15 minutes
1. Anyone working with OC / Documentum
  - Restart time ~ 3 minutes
1. Anyone else
  - Restart time ~ ???

#### Request a trial license
If all else fails, you can always request to receive [a trial license](https://zeroturnaround.com/software/jrebel/trial/us/) from ZeroTurnaround