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
### Overlays
#### Text Overlay
##### `<text template="default" font-size="10" font-weight="bold">Example Text</text>`
#### properties:
* template: template to use for the overlay. If not specified the default text template will be used
* font-size: the size of the font in points
* font-family: the font/font-family to use
* font-weight: bold is the currently the only supported option
* font-style: italic is the currently the only supported option
* color: color of font as a hex (i.e. #FFFFFF) or string (i.e. "red")
* embed-font: true if the font should be embedded (defaults to false if not specified)
#### Image Overlay
##### `<image file="classpath:@imagesBase@ocforms-header-logo.png" scale="23%"/>`
#### properties:
* file: Path to image to use for overlay as either a absolute path or classpath.
* scale: percentage to scale the image by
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