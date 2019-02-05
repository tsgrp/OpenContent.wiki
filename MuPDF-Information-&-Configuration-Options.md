## Information
Ghostscript was originally the primary PDF->PNG transformer of choice for OCMS. In commits 21162 & 21165, an enhancement was made to default MuPDF, a faster and better command line transformer. See: https://github.com/tsgrp/HPI/issues/1832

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

## Configuration Instructions/Options
1) If applicable, update your project's build.gradle- replacing the ghostscript line with ":4.transformMuPdf" 
2) Install muPDF: \\\TSGSNAPSERVER\install\MuPDF
3) Add the path of your environment-specific MuPDF installation to opencontent-override-placeholders.properties.
* Example: mu.path=C:/mupdf-1.14.0
4) Optional: inject any additional transformation configuration options via muOptions, a comma-separated list of options to be passed into the mupdf command
* Example: mu.options=-A 0
* See documentation for additional options to configure: https://mupdf.com/docs/index.html
