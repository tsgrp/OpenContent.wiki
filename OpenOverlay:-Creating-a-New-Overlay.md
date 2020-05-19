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
### Overlays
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