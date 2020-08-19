OpenContent utilizes a web-fragment.xml to configure the OpenContent servlet, which allows us to set this up without modifying the internal Alfresco web.xml. However if your application server does not use Servlet 3.0+, or cannot register the web-fragment, you will need to add the OpenContent servlet definition to Alfresco's web.xml.

The following should be added at the end of the Alfresco web application's web.xml

```xml
<servlet>
    <servlet-name>OpenContent</servlet-name>
    <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
    <init-param>
        <param-name>contextConfigLocation</param-name>
        <param-value>/WEB-INF/classes/alfresco/module/com.tsgrp.opencontent/config/oc-rest-spring.xml</param-value>
    </init-param>
    <load-on-startup>1</load-on-startup>
</servlet>
<servlet-mapping>
    <servlet-name>OpenContent</servlet-name>
    <url-pattern>/OpenContent/*</url-pattern>
</servlet-mapping>
​
<filter>
    <filter-name>OCTimingFilter</filter-name>
    <filter-class>com.tsgrp.opencontent.rest.filter.OCTimingFilter</filter-class>
</filter>
<filter-mapping>
    <filter-name>OCTimingFilter</filter-name>
    <url-pattern>/OpenContent/*</url-pattern>
</filter-mapping>
​
<servlet>
    <servlet-name>OpenContentHome</servlet-name>
    <jsp-file>/WEB-INF/classes/alfresco/module/com.tsgrp.opencontent/index.html</jsp-file>
</servlet>
<servlet-mapping>
    <servlet-name>OpenContentHome</servlet-name>
    <url-pattern>/OpenContent</url-pattern>
</servlet-mapping>
```