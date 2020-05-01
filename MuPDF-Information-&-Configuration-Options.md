## Information
Ghostscript was originally the primary PDF->PNG transformer of choice for OCMS. In commits 21162-21173, an enhancement was made to default MuPDF, a faster and better command line transformer. See: https://github.com/tsgrp/HPI/issues/1832

Additions/changes:

**1.core-client**
* renamed GhostscriptTransformationOptions to ArtifexTransformationOptions because it is used by both Ghostscript and MuPDF
* Added MuTransformationRequestContext, which contains the injected variables from transformation-mupdf-bean-config.xml

**1.transformation-utils**
* TransformationUtils#processAndValidateTransformationOptionsForMuPDF validates options inputted via rest endpoint
* MuPDFTransformThread.java allows for multi-threading
* MuPdfTransformer.java wraps injectables together, calls the TransformationUtils function to prepare other options, makes the call to the MuPdfTransformer.java in the '4.' module, and cleans up temp files after the process completes

**4.transformMuPdf**
* new module that replaces 4.transformGhostscript in build files
* MuPdfTransformer.java builds up command line arguments, executes the command via Process Builder, and writes the transformed png's content to the output stream

## Configuration Instructions
1) If applicable, update your project's build.gradle- replacing the ghostscript line with ":4.transformMuPdf" 
2) Install the windows or linux version of muPDF from \\\TSGSNAPSERVER\install\MuPDF
3) Add the path of your environment-specific MuPDF installation to opencontent-override-placeholders.properties. Ex: mu.path=C:/mupdf-1.14.0
4) Change the bean in your project-bean-config.xml to include the "transformation-mupdf-bean-config.xml" instead of the ghostscript bean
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
