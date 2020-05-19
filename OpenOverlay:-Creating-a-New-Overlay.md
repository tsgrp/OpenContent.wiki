# Summary
This wiki is meant to provide a developer with the tools to build a custom OpenOverlay configuration for a user. 

# Table Of Contents
- [What is an Overlay?](#what-is-an-overlay)  
- [Adding a New Overlay Configuration to a Project](#adding-a-new-overlay-configuration-to-a-project)  
- [The Overlay Configuration XML](#the-overlay-configuration-xml)  
   - [Text Templates](#text-templates)  
   - [Overlays](#overlays)  
   - [Built-In Variables](#built-in-variables)  
   - [Useful Examples](#useful-examples)  
 
## What is an Overlay?
## Adding a New Overlay Configuration to a Project
```
<bean id="overlayConfigBean" class="com.tsgrp.openoverlay.core.XmlConfigFactory" factory-method="createInstance">  
    <!-- Spring note - even though these elements are 'constructor-arg' elements, they are really params for the createInstance factory method -->   
    <constructor-arg value="oc-overlay-config.xml" />   
    <constructor-arg value="default" />   
</bean>	  
```
## The Overlay Configuration XML
### Text Templates
##### `<text-templates/>`
##### `<text>` 
### Block container
Used as a container for the overlay. Allows you to set it's position on the page, styling, and rotation.
Example:
```
<!-- Bottom Line -->
<block id="1" x="30" y="720" alignment="left" rotation="0" opacity="1">
    <rectangle x-offset="550" y-offset="0.5" background-color="black" border-width="0"/>
</block>
```
properties:
* id: unique id for the overlay
* x: x position 
* y: y position
* alignment: defaults to left (right, left, center)
* rotation: degrees, defaults to 0 (0, 90, 180, 270)
* opacity: float between 0-1.0 (defaults to 1.0)
### Overlays
#### Text
##### `<text template="default" font-size="10" font-weight="bold">Example Text</text>`
#### properties:
* template: template to use for the overlay. If not specified the default text template will be used
* font-size: the size of the font in points
* font-family: the font/font-family to use
* font-weight: bold is the currently the only supported option
* font-style: italic is the currently the only supported option
* color: color of font as a hex (i.e. #FFFFFF) or string (i.e. "red")
* embed-font: true if the font should be embedded (defaults to false if not specified)
#### Image
##### `<image file="classpath:@imagesBase@ocforms-header-logo.png" scale="23%"/>`
#### properties:
* file: Path to image to use for overlay as either a absolute path or classpath.
* scale: percentage to scale the image by
#### Rectangle
##### `<rectangle x-offset="550" y-offset="0.5" background-color="black" border-width="0"/>`
#### properties:
* background-color: color of rectangle as a hex (i.e. #FFFFFF) or string (i.e. "red")
* border-width: line width of rectangle (must be defined, if set to 0 will defaulted to 0.1)
* x-offset: offset to add to the x position of the block coordinate to determine the upper right x position of the rectangle
* y-offset offset to add to the y position of the block coordinate to determine the upper right y position of the rectangle
##### `<overlay/>`
properties: `id` 
##### `<restrictions/>`  
##### `<restriction/>`  
##### `<actions/>`
##### `<block/>`
##### `<text/>`
properties: `template`  
##### `<image/>`
properties: `id`, `file`, `scale`  
##### `<rectangle/>`

### Built-In Variables
### Useful Examples