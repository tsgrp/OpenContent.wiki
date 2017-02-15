Sometimes, we really need to see what is going on at the DB level, which isn't always the easiest to setup in Alfresco. Luckily, P6Spy makes setting this up extremely simple for Tomcat.

1. Download [P6Spy from Maven.](http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22p6spy%22) If you are using Java 1.6 or later, you will need P6Spy 1.3.

2. Move both the **p6spy-\<VERSION\>.jar** and **spy.properties** files into \<ALFRESCO_HOME\>\tomcat\lib.

3. Open up **spy.properties** and un-comment the line reading `driverlist` and add in your DB driver
<br>          eg for OOTB PostGres: `driverlist=org.postgresql.Driver`

4. Open up \<ALFRESCO_HOME\>\tomcat\shared\classes\\**alfresco-global.properties** and modify both your `db.driver` and `db.url` properties to include P6Spy
<br>          eg: `db.driver=com.p6spy.engine.spy.P6SpyDriver`
              `db.url=jdbc:p6spy:postgresql://localhost:5432/${db.name}`

5. When you startup Alfresco, there should now be a spy.log in the same directory as alfresco.log (\<ALFRESCO_HOME\> be default) which contains all of your DB statements getting run.
