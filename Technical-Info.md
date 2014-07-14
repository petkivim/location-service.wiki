### Components

The Location Service is built with four main components:

- Admin application
- Endpoint application
- SQL database
- Solr index

Admin and endpoint applications are implemented in Java programming language, and they are based on Spring and Hibernate frameworks. Maven is used as the build management tool.

Admin and enpoint applications as well as Solr index are deployed on a Java application server, e.g. Tomcat. However, it's recommended to use Apache HTTP as a front end in production environment. Both admin and endpoint applications use SQL database (MySQL, Postgresql) for persistence. Use of Solr is recommended, but not required as the Location Service can be deployed also without it.

### Configuration

Admin and enpoint modules' configuration is based on Spring, and the configuration of Spring beans is mainly done by using XML configuration files. 

#### Enpoint

Endpoint module has the following configuration files.

* endpoint/src/main/webapp/WEB-INF/applicationContext.xml
* endpoint/src/main/webapp/WEB-INF/dispatcher-servlet.xml
* endpoint/src/main/webapp/WEB-INF/web.xml
* endpoint/src/main/webapp/WEB-INF/log4j.xml
* endpoint/src/main/webapp/WEB-INF/classes/config.properties
* endpoint/src/main/webapp/META-INF/context.xml

When installing the Endpoint module, ```config.properties``` configuration file must be modified. When installing for production use also ```applicationContext.xml``` file must be modified as the data source object's pool size settings must be updated. By default the pool size settings are set for development environment and the values are insufficient for production use.

#### Admin

Admin module has the following configuration files.

* admin/src/main/webapp/WEB-INF/applicationContext.xml
* admin/src/main/webapp/WEB-INF/dispatcher-servlet.xml
* admin/src/main/webapp/WEB-INF/restapi-v1-servlet.xml
* admin/src/main/webapp/WEB-INF/web.xml
* admin/src/main/webapp/WEB-INF/log4j.xml
* admin/src/main/webapp/WEB-INF/classes/config.properties
* admin/src/main/webapp/META-INF/context.xml

When installing the Admin module, ```config.properties``` and ```context.xml```configuration files must be modified. When installing for production use also ```applicationContext.xml``` file must be modified as the data source object's pool size settings must be updated. By default the pool size settings are set for development environment and the values are insufficient for production use.