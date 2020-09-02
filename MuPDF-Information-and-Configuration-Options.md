MuPdf is not the current default transformer for OpenContent. Follow the instructions below to update your OpenContent to use MuPdf
## Configuration Instructions
1) Open your OpenContent.war (or alfresco.war) and navigate to the project-bean-config.xml file. The OpenContent.war path will look similar to: _WEB-INF\classes\project-bean-config.xml_. The alfresco.war path will look similar to : _WEB-INF\classes\alfresco\module\com.tsgrp.opencontent\config\project-bean-config.xml_
2) In the project-bean-config.xml update it so the **transformation-mupdf-bean-config.xml** resource being imported is the first **transformation-** resource.
3) Install the latest windows or linux version of muPDF
4) Add the path of your environment-specific MuPDF installation to opencontent-override-placeholders.properties. Ex: mu.path=C:/mupdf-1.14.0
5) Optional: change default properties/inject any additional transformation configuration options into transformation-mupdf-defaults.properties (see below)

## Configuration Options
The following are the configurable properties for MuPDF Transformation:

**mu.path**
The path to the installation of MuPDF to use to transform PDFs to PNGs.
Default Value="C:/mupdf-1.14.0"

**mu.options**
A comma-separated list of options to be passed into the mupdf command. See https://mupdf.com/docs/manual-mutool-convert.html for more info.
Default Value=""
Example: 'mu.options=-A 0' will turn anti-aliasing off

**mu.debugMode**
True if this is being run in debug mode and a temporary file should be created for MuPDF's stderr stream & command, false otherwise.
Default Value=false

**mu.maxThreadCount**
The most MuPDF transformation threads that can be running at a single time.  Setting this property to 0 disables thread limiting.
Default Value=0

**mu.maxQueueSize**
The maximum number of MuPDF transformations that will back up into the queue.  Unused if maxThreadCount is not defined.
Default Value=100

**mu.threadKeepAliveTime**
The maximum idle time (in milliseconds) a thread will be kept alive. Unused if maxThreadCount is not defined.
Default Value=5000

**mu.threadTimeout**
Can be set to kill a Linux thread after a certain amount of time.. ex 10s, 5s, 1s.
Default Value=""

**mu.threadKillAfter**
Can be set to send a brute force kill in Linux after a certain amount of time.. ex 10s, 5s, 1s of sending original kill signal.
Default Value=""
