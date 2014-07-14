### Components

The Location Service is built with four main components:

- Admin application
- Endpoint application
- SQL database
- Solr index

Admin and endpoint applications are implemented in Java programming language, and they are based on Spring and Hibernate frameworks. Maven is used as the build management tool.

Admin and enpoint applications as well as Solr index are deployed on a Java application server, e.g. Tomcat. However, it's recommended to use Apache HTTP as a front end in production environment. Both admin and endpoint applications use SQL database (MySQL, Postgresql) for persistence. Use of Solr is recommended, but not required as the Location Service can be deployed also without it.
