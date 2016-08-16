### Common Transformation Service Configuration

OpenContent has two transformation service implementations: IcePDF and ImageMagick. Either transformation service may be used, but both assume you want to transform a PDF document into a PNG image file. To use either IcePDF or ImageMagick, you must follow the below steps. **_If you are using ImageMagick, there is additional installation required that is detailed below._**

Modify your `project-bean-config.xml` file to include one of the following imports:

    <!-- (ImageMagick) -->
    <import resource="classpath:@configBase@:transformation-imagemagick-bean-config.xml" />
    <!-- (IcePDF) -->
    <import resource="classpath:@configBase@:transformation-icepdf-bean-config.xml" /> 

Update your project's `build.gradle` file to include the appropriate module. It should look something like one of the following two options:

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

### ImageMagick Additional Installation

#### ImageMagick Software Installation

In order to use the ImageMagick transformation service, you need to first install the software. Download the latest version [here](http://www.imagemagick.org/script/binary-releases.php#windows). After the download completes, install the ImageMagick software and verify the installation was successfully by following the verification steps on the ImageMagick downloads page.

For Linux / Unix environments, it is generally better to compile ImageMagick from source. You can download ImageMagick's source [here](http://www.imagemagick.org/script/binary-releases.php#unix).  To unpackage and build the ImageMagick source, run the following commands:

`sudo tar xvzf ImageMagick.tar.gz`

`sudo rm –rf ImageMagick.tar.gz`

`cd ImageMagick-6.9.2-6`

`sudo ./configure --prefix=/opt/ImageMagick-6.9.2-6`

`sudo make`

`sudo make install`


ImageMagick relies on the Ghostscript software for rendering PDF documents into images files, so the Ghostscript software must be downloaded and installed as well. You can download the Ghostscript software [here](http://www.ghostscript.com/download/gsdnld.html).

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