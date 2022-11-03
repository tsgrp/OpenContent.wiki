# Moving this page to the alfresco docs

This wiki is meant to provide a developer with the tools to build a custom OpenOverlay configuration for a user. This assumes that the environment is already configured to use OpenOverlay.

### Table Of Contents  
- [What is an Overlay?](#what-is-an-overlay)  
- [Adding a New Overlay Configuration to a Project](#adding-a-new-overlay-configuration-to-a-project)  
- [The Overlay Configuration XML](#the-overlay-configuration-xml)  
   - [Text Templates](#text-templates)  
   - [Overlays](#overlays)  
   - [Using Variables](#using-variables)  
   - [Useful Examples](#useful-examples)  
 
## What is an Overlay?
An overlay, also known as a watermark, is applied to the surface of the image and bonded to it preventing the user from moving or modifying the overlay. The overlay is applied using OpenOverlay and requires a few files to get it functioning. Below will detail how to wire up a new overlay configuration file and how to assemble it.  
## Adding a New Overlay Configuration to a Project
The `openoverlay-spring-config.xml` contains the following bean. The `constructor-arg` tag sets the reference to the overlay config file. Here it is named `oc-overlay-config.xml`. Replace the name of the overlay config file with the new file or modify the file already listed. @configBase@ will be replaced with the path to the config folder within the exploded alfresco directory.
```
<bean id="overlayConfigBean" class="com.tsgrp.openoverlay.core.XmlConfigFactory" factory-method="createInstance">  
    <!-- Spring note - even though these elements are 'constructor-arg' elements, they are really params for the createInstance factory method -->   
    <constructor-arg value="@configBase@oc-overlay-config.xml" />   
    <constructor-arg value="default" />   
</bean>	  
```
If your project does not use overlays by default, you'll need to turn it on in the properties file `opencontent-override-placeholders.properties`. AEV On-Prem is one of those projects. If the properties file does not exist add one at `{alfresco-home}\tomcat\shared\classes\alfresco\module\com.tsgrp.opencontent\opencontent-override-placeholders.properties`. Within this file add the property to turn on overlays. A restart of the alfresco tomcat is needed after this change.
```
## True if we want to apply overlays to our documents when loading them in Alfresco Enterprise Viewer, false otherwise.
annotation.shouldUseOverlays=true
```
## The Overlay Configuration XML
### Text Templates
`<text-templates />`  
The text template allows for reuse of certain text formatting within overlays.  
##### `<text-template />`
Properties:   
* name: unique id used as a reference for the template    
Example:   
```
<text-template name="default">
    <text font-size="12" font-family="Arial" embed-font="true" font-weight="none">Sample.</text>
</text-template>
```
##### `<text />`
Properties:  
* template: template to use for the overlay. If not specified the template named 'default' will be used. (not required for tags within `<text-template>`  
* font-size: the size of the font in points  
* font-family: the font/font-family to use  
* font-weight: bold is the currently the only supported option  
* font-style: italic is the currently the only supported option  
* color: color of font as a hex (i.e. #FFFFFF) or string (i.e. "red")  
* embed-font: true if the font should be embedded (defaults to false if not specified)  
Example:  
```
<text font-size="12" font-family="Arial" embed-font="true" font-weight="none" font-style="none" color="black">Text string goes here.</text>
```
### Overlays
`<overlay />`
Specifies the configuration for an overlay.  
Properties:  
* id: unique identifier for this overlay  
Example:  
```
<overlay id="mySampleOverlay">...</overlay>
```
#### `<block />`
Used as a container for a aspects of the overlay. Allows you to set it's position on the page, styling, and rotation. The following example has a rectangle placed within this parent block.  
Properties:  
* id: unique id for the overlay  
* x: x position   
* y: y position  
* alignment: defaults to left (right, left, center)  
* rotation: degrees, defaults to 0 (0, 90, 180, 270)  
* opacity: float between 0-1.0 (defaults to 1.0)  
Example:  
```
<block id="1" x="30" y="720" alignment="left" rotation="0" opacity="1">
    <rectangle x-offset="550" y-offset="0.5" background-color="black" border-width="0"/>
</block>
```
#### `<text />`
When within a block, these text elements can take advantage of a predefined template. Any property added to the text element will override what is set in the referenced template, or the default template if no template is specified.  
See [here](#text-) for properties.  
The following example's output will have formatting following that the default template but it will have red text and print `Updated Text.`.  
Example:  
```
<text template="default" color="red">Updated Text.</text>
```
#### `<image />`
Properties:  
* file: Path to image to use for overlay as either a absolute path or classpath.  
* scale: percentage to scale the image by  
Example:  
```
<image file="classpath:@imagesBase@ocforms-header-logo.png" scale="23%"/>
```
#### `<rectangle />`
Properties:  
* background-color: color of rectangle as a hex (i.e. #FFFFFF) or string (i.e. "red")  
* border-width: line width of rectangle (must be defined, if set to 0 will defaulted to 0.1)  
* x-offset: offset to add to the x position of the block coordinate to determine the upper right x position of the rectangle  
* y-offset offset to add to the y position of the block coordinate to determine the upper right y position of the rectangle  
Example:
```
<rectangle x-offset="550" y-offset="0.5" background-color="black" border-width="0" />
```
##### `<restrictions />`  
These tags set the container for restriction tags.
##### `<restriction />`  
These tags are used to limit which documents/scenarios apply to the specific overlay.  
Properties:  
* key: the oc name/variable key which the restriction will be applied to.  
* value: which specific value that needs to match for the overlay to be applied.  
Example:  
```
<overlay id="sample-portrait>
    <restrictions>
        <restriction key="page.orientation" value="portrait"/>
        <restriction key="ocContentRequest" value="true"/>
    </restrictions>
</overlay>
```
##### `<actions />`
### Using Variables  
Below are examples of variables that can be used throughout the configuration file. These keys are the oc names related to each property. Depending on the environment, and even object type, these keys will change.  
```
<block id="0" x="30" y="30" alignment="left" rotation="0">
    <text template="default" font-size="10">Status: ${status}</text>
</block>

```
#### Built-In Variables
There are also built in variables that do not need to relate to the specific object. Below are examples of these:  
`${currentDate}` resolves to the datetime that the overlay was created for the user. Ex: May 20th, 2020 11:10AM CST. It can also accept a formatting along with other datetime properties. `${currentDate~dd-MMM-yyyy}`  
```
<block id="0" x="30" y="30" alignment="left" rotation="0">
    <text template="default" font-size="10">Created On: ${currentDate}</text>
</block>
```
### Useful Examples
```
<overlay id="headerOnView">
    <restrictions>
        <restriction key="page.orientation" value="portrait"/>
        <restriction key="page.size" value="letter"/>
        <restriction key="objectType" value="Page Set Instance|simple_cr"/>
        <restriction key="ocContentRequest" value="true"/>
    </restrictions>
    <actions />
    <block id="0" x="580" y="730" alignment="right" rotation="0">
        <text template="default" font-size="10">${aw_status}</text>
    </block>
</overlay>
```
```
<overlay id="footerOnEmail">
    <restrictions>
        <restriction key="page.orientation" value="portrait"/>
        <restriction key="page.size" value="letter"/>
        <restriction key="objectType" value="Page Set Instance|simple_cr"/>
        <restriction key="ocEmail" value="true"/>
    </restrictions>
    <actions />
    <block id="0" x="30" y="20" alignment="left" rotation="0">
        <!-- extra space to line up with creation date -->
        <text template="default" font-size="10">Viewed On:  ${currentDate}</text>
    </block>
    <block id="0" x="580" y="30" alignment="right" rotation="0">
        <text template="default" font-size="10">Page ${currentPage} of ${totalPages}</text>
    </block>
</overlay>
```
```
<overlay id="engPortraitDraft">
	<restrictions>
		<restriction key="objectType" value="engDemo_document|engDemo_drawing|engDemo_procedure|engDemo_instructional"/>
		<restriction key="engDemo_status" value="Draft" />
	</restrictions>

	<block x="195" y="275" rotation="45" opacity="0.25">
		<text template="draft" />
	</block>
</overlay>
```
```
<overlay-config>
    <text-templates>
        <text-template name="default">
            <text font-size="12" font-family="Arial" embed-font="true" font-weight="none" font-style="none" color="black">This is the default text.</text>
        </text-template>
    </text-templates>
    <overlay id="oaSecureViewing">
        <restrictions>
            <restriction key="oaSecureViewing" value="true"/>
        </restrictions>
        <actions/>
        <block id="0" x="50" y="760" alignment="left" rotation="0" opacity="0.25">
            <text template="default" font-size="17" font-family="arial" font-weight="bold" color="red">Viewed by: ${displayName} on ${currentDate~dd-MMM-yyyy}</text>
        </block>
    </overlay>
</overlay-configs>
```