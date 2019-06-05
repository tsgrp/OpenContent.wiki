### Common Transformation Service Configuration

OpenContent has four PDF->PNG transformation service implementations: Ghostscript, IcePDF, ImageMagick, and MuPDF. Any of the transformation services may be used to transform a PDF document into a PNG image file. To use a PDF -> Transformer, you must follow the below steps. **_If you are using Ghostscript, ImageMagick, there is additional installation required that is detailed below._**

Modify your `project-bean-config.xml` file to include one of the following imports:

```xml
    <!-- (Ghostscript) -->
    <import resource="classpath:@configBase@transformation-ghostscript-bean-config.xml" />
    <!-- (ImageMagick) -->
    <import resource="classpath:@configBase@transformation-imagemagick-bean-config.xml" />
    <!-- (IcePDF) -->
    <import resource="classpath:@configBase@transformation-icepdf-bean-config.xml" /> 
    <!-- (MuPDF) -->
    <import resource="classpath:@configBase@transformation-mupdf-bean-config.xml" />

```

Update your project's `build.gradle` file to include the appropriate module. It should look something like one of the following two options:

```groovy
    <!-- (Ghostscript) -->
    project.ext.childProjectsToIncludeWar = [
        /* other modules... */,
        ":4.transformGhostscript"
    ]

    <!-- (ImageMagick) -->
    project.ext.childProjectsToIncludeWar = [
        /* other modules... */,
        ":4.transformimagemagick"
    ]

    <!-- (IcePDF) -->
    project.ext.childProjectsToIncludeWar = [
        /* other modules... */, 
        ":4.transformicepdf"
    ]

    <!-- (MuPDF) -->
    project.ext.childProjectsToIncludeWar = [
        /* other modules... */, 
        ":4.transformMuPdf"
    ]
```

For each transformer, you can control the mimetypes that it transforms by editing the individual transformer's `transformation-{TRANSFORMER}-bean-config.xml` file, editing the following attributes: 

```xml
<property name="supportedSourceMimetypes">
	<list>
		<!-- doc/dot, docx, docm -->
		<value>image/tiff</value>
	</list>
</property>
<property name="supportedTargetMimetypes">
	<list>
		<value>image/png</value>
	</list>
</property>
```

### ImageMagick And Ghostscript Additional Installation

ImageMagick relies on the Ghostscript software for rendering PDF documents into images files, so for both the Ghostscript and ImageMagick transformers, the Ghostscript software must be downloaded and installed. You can download the Ghostscript software [here](http://www.ghostscript.com/download/gsdnld.html).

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




#### ImageMagick (only) Software Installation

In order to use the ImageMagick transformation service, you need to first install the software. Download the latest version [here](http://www.imagemagick.org/script/binary-releases.php#windows). After the download completes, install the ImageMagick software and verify the installation was successfully by following the verification steps on the ImageMagick downloads page.

For Linux / Unix environments, it is generally better to compile ImageMagick from source. You can download ImageMagick's source [here](http://www.imagemagick.org/script/binary-releases.php#unix).  To unpackage and build the ImageMagick source, run the following commands:

```shell
sudo tar xvzf ImageMagick.tar.gz

sudo rm –rf ImageMagick.tar.gz

cd ImageMagick-6.9.2-6

sudo ./configure --prefix=/opt/ImageMagick-6.9.2-6

sudo make

sudo make install
```

#### ImageMagick Configuration Options

The default settings for the ImageMagick installation creates a `MAGICK_HOME` system environment variable that refers to the location of the ImageMagick installation. If you chose to not let the installer create a `MAGICK_HOME` system environment variable, you must either create one or configure a Spring OC property `imageMagickPath` that is the absolute path of your ImageMagick installation (for more information on creating OC Spring properties, see this [wiki page](https://github.com/tsgrp/OpenContent/wiki/OC-Configuration-Files)). If you do not configure either the `MAGICK_HOME` system environment variable or the `imageMagickPath` Spring property correctly, you will see the following exception:

    Image Magick is not correctly configured. Please ensure that you have either injected 'imageMagickPath' or have the 'MAGICK_HOME' environmental variable configured.

If you are using the `imageMagickPath` Spring property, be sure to escape your backslashes. Your property definition should look something like the following:

    imageMagickPath=C:\\Program Files\\ImageMagick-6.8.9-Q16

***

A second configuration option forces a file to be written out that contains the command script that ImageMagick runs when performing the PDF to PNG transformation. This is very useful for debug purposes. To enable this functionality, configure the Spring property `imageMagickDebugMode` like the following:

    imageMagickDebugMode=true

This functionality is turned off by default. **NOTE: This should not be used in a deployment as it is very thread UN-safe.**

***

To limit the amount of time allowed for ImageMagick to complete an image transformation operation, specify the timeout (in seconds) using the `imageMagickTransformationTimeout` property. This limit is in place to prevent ImageMagick from freezing the system when attempting to transform large images.

    imageMagickTransformationTimeout=120

### MuPDF Installation and Configuration Options

#### MuPDF Installation
Install MuPDF from the snap server: \\TSGSNAPSERVER\install\MuPDF and unzip to your C drive. The default path of installation is "C:/mupdf-1.14.0" but the `mu.path` attribute can be overrided in `opencontent-override-placeholders.properties`.

### MuPDF Configuration Options
In transformation-mupdf-defaults.properties the following can be edited: mu.path, mu.options, mu.debugMode, mu.maxThreadCount, mu.maxQueueSize, mu.threadKeepAliveTime, mu.threadTimeout, mu.threadKillAfter. For more information on these injectable properties, see https://github.com/tsgrp/OpenContent/wiki/MuPDF-Information-&-Configuration-Options.