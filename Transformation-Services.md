### Common Transformation Service Configuration

OpenContent has three PDF->PNG transformation service implementations: MuPDF, Ghostscript, and PDFium. Any of the transformation services may be used to transform a PDF document into a PNG image file. To use a PDF -> Transformer, you must follow the below steps. **_For each implementation there is additional installation required that is detailed below._**

Modify your `project-bean-config.xml` file to include one of the following imports:

```xml
    <!-- (MuPDF) -->
    <import resource="classpath:@configBase@transformation-mupdf-bean-config.xml" />
    <!-- (Ghostscript) -->
    <import resource="classpath:@configBase@transformation-ghostscript-bean-config.xml" />
    <!-- (PDFium) -->
    <import resource="classpath:@configBase@transformation-pdfium-bean-config.xml" />
```

Update your project's `build.gradle` file to include the appropriate module. It should look something like one of the following two options:

```groovy
    <!-- (MuPDF) -->
    project.ext.childProjectsToIncludeWar = [
        /* other modules... */, 
        ":4.transformMuPdf"
    ]

    <!-- (Ghostscript) -->
    project.ext.childProjectsToIncludeWar = [
        /* other modules... */,
        ":4.transformGhostscript"
    ]

    <!-- (PDFium) -->
    project.ext.childProjectsToIncludeWar = [
        /* other modules... */, 
        ":4.transformPdfium"
    ]
```

For each transformer, you can control the mimetypes that it transforms by editing the individual transformer's `transformation-{TRANSFORMER}-bean-config.xml` file, editing the following attributes: 

```xml
<property name="supportedSourceMimetypes">
	<list>
		<value>application/pdf</value>
	</list>
</property>
<property name="supportedTargetMimetypes">
	<list>
		<value>image/png</value>
	</list>
</property>
```
### MuPDF Installation and Configuration Options

#### MuPDF Installation
Install MuPDF from the snap server: \\TSGSNAPSERVER\install\MuPDF and unzip to your C drive. The default path of installation is "C:/mupdf-1.14.0" but the `mu.path` attribute can be overrided in `opencontent-override-placeholders.properties`.

#### MuPDF Configuration Options
In transformation-mupdf-defaults.properties the following can be edited: mu.path, mu.options, mu.debugMode, mu.maxThreadCount, mu.maxQueueSize, mu.threadKeepAliveTime, mu.threadTimeout, mu.threadKillAfter. For more information on these injectable properties, see https://github.com/tsgrp/OpenContent/wiki/MuPDF-Information-&-Configuration-Options.

### Ghostscript Installation and Configuration Options

#### Ghostscript Installation
You can download the Ghostscript software [here](http://www.ghostscript.com/download/gsdnld.html).

#### Ghostscript Configuration Options
The settings for the Ghostscript installation's location must be configured via a Spring OC property `ghostscript.path` that is the absolute path of your Ghostscript installation (for more information on creating OC Spring properties, see this [wiki page](https://github.com/tsgrp/OpenContent/wiki/OC-Configuration-Files)). 

If you are using the `ghostscript.path` Spring property, be sure to escape your backslashes. Your property definition should look something like the following:

    ghostscript.path=C:\\Program Files\\gs\\gs9.18\\bin

***

Ghostscript transformations can be tweaked and tuned via several parameters.  Parameter that should be placed on everything Ghostscript transformation can be specified an changed via the `ghostscript.options` variable.  `-dTextAlphaBits=4`, for example specifies the amount of anti-aliasing to do on text.  For more info on potential options see https://www.ghostscript.com/doc/current/Use.htm#Options for more info. :

    ghostscript.options=-sDEVICE=png16m,-dGraphicsAlphaBits=4,-dTextAlphaBits=4,-dShowAnnots=false,-dShowAcroForm=true,-q,-dNOPAUSE


***

A configuration option useful for debugging forces a file to be written out that contains the command script that Ghostscript command runs when performing the PDF to PNG transformation, whichs very useful for debug purposes. To enable this functionality, configure the Spring property `ghostscript.debugMode` like the following:

    ghostscript.debugMode=true

This functionality is turned off by default. **NOTE: This should not be used in a deployment as it is very thread UN-safe.**