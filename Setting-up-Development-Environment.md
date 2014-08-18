### Table of contents

* [Software Requirements](Setting-up-Development-Environment#software-requirements)
* [Database](Setting-up-Development-Environment#database)
* [Solr](Setting-up-Development-Environment#solr)
* [Getting the code](Setting-up-Development-Environment#getting-the-code)
* [Building the code](Setting-up-Development-Environment#building-the-code)
* [IDE Setup](Setting-up-Development-Environment#ide-setup)
  * [Endpoint settings](Setting-up-Development-Environment#endpoint-settings)
  * [Admin settings](Setting-up-Development-Environment#admin-settings)
  * [Mail settings](Setting-up-Development-Environment#mail-settings)
  * [Netbeans](Setting-up-Development-Environment#netbeans)
* [Running the application](Setting-up-Development-Environment#running-the-application)

This document describes how a developer's workstation can be setup.

### Software Requirements

* Linux or Windows
* MySQL 5.X or Postgres 9.x
* Java 6 or 7
* Tomcat 6 or 7
* Solr 4.7.0
* Maven 3.x

### Database

Setting up the database is explained [[here|Installation#database]].

**NB!** If you want to create or update the database schema automatically using Hibernate's auto update feature(```hbm2ddl.auto=update```), the default database users have insufficient rights as they cannot create or drop databases/tables. In development environment you can create a new user with all the privileges or grant all the privileges to the default database users (loc_ser_login, loc_ser_admin, loc_ser).

### Solr

Setting up Solr for production environment is explained [[here|Installation#solr]].

_Alternatively_, in the development environment Solr doesn't necessarily have to be deployed in Tomcat. The simplest way is to download Solr and use the example index that's included in the package. Just copy the Location Service's [schema.xml](https://raw.githubusercontent.com/petkivim/location-service/master/solr/schema.xml) in 

```
solr/example/solr/collection1/conf
``` 

folder and deploy Solr in Jetty that's included in the example index. To launch Jetty with the Solr WAR,  just run the start.jar.

```
user:~/solr/example$ java -jar start.jar
```

This will start up the Jetty application server on port 8983, and use your terminal to display the logging information from Solr.

You can see that the Solr is running by loading http://localhost:8983/solr/ in your web browser. This is the main starting point for Administering Solr. 

**NB!** The Location Service has been tested only with Solr 4.7.0, but other versions of Solr may work as well.

**NB!** If you deploy Solr in Jetty, remember to update ```solr.host``` property in Enpoint and Admin modules' configuration files as the default host is ```http://localhost:8080/solr/```. The port number must be changed from 8080 to 8983.

### Getting the code

There are several of ways to get code, e.g. download it as a [zip](https://github.com/petkivim/location-service/archive/master.zip) file or clone the git repository.

```
git clone https://github.com/petkivim/location-service.git
```

The code is located in the ```src``` folder and the application is made up of two modules ```endpoint``` and ```admin```.

### Building the code

Location Service uses maven as the build management tool. In order to build the whole project and generate the two war files (endpoint.war and admin.war), you must run the maven command below from the ```src``` directory.

```
mvn clean install
```

Running the above maven command generates the war files under the directories presented below:

```
src/endpoint/target/endpoint.war
```

and

```
src/admin/target/admin.war
```
 
### IDE Setup

The project can be imported into different IDEs, but currently this section covers only Netbeans. However, some modifications are required regardless of the IDE that's being used.

#### Endpoint settings

Update config.properties configuration file. The following properties must be updated: ```service.webPath```, ```db.user```, ```db.password```, ```db.jdbcUrl```, ```mail.host```, ```mail.port```, ```mail.user```, ```mail.password```.

**NB!** If you're using the default database users (loc_ser_login, loc_ser_admin, loc_ser) created by the ```create_db_users.sql```script, there's no need to update ```db.user``` and ```db.password``` properties.

```
src/endpoint/src/main/webapp/WEB-INF/classes/config.properties
```

Two new properties must be added under the Application properties section ```service.name.postfix``` and ```service.path```. Let's assume that the Enpoint module is located in the ```/home/user/location-service/src/endpoint``` directory. In this case Application properties must have the following values:

```
# Application properties
service.name=endpoint
service.name.postfix=target/endpoint-x.x.x-RELEASE
service.path=/home/user/location-service/src/
service.webPath=http://localhost:8080/
service.version=x.x.x
```

```service.path``` is the absolute path of the project root. ```service.name.postfix``` is the relative path of the directory containing the compiled files. 

The absolute path of compiled files is built according to the following logic:

```
${service.path}${service.name}/{service.name.postfix}
```

In this case the path results in:

```
/home/user/location-service/src/endpoint/target/endpoint-x.x.x-RELEASE
```

#### Admin settings

Update config.properties configuration file. The following properties must be updated: ```service.webPath```, ```db.user```, ```db.password```, ```db.jdbcUrl```, ```mail.host```, ```mail.port```, ```mail.user```, ```mail.password```.

**NB!** If you're using the default database users (loc_ser_login, loc_ser_admin, loc_ser) created by the ```create_db_users.sql```script, there's no need to update ```db.user``` and ```db.password``` properties.

```
src/admin/src/main/webapp/WEB-INF/classes/config.properties
```

Four new properties must be added under the Application properties section ```service.name.postfix```, ```service.path```, ```admin.name.postfix``` and ```admin.path```. Let's assume that the Enpoint module is located in the ```/home/user/location-service/src/endpoint``` directory and the Admin module in the ```/home/user/location-service/src/admin``` directory. In this case Application properties must have the following values:


```
# Application properties
admin.name=admin
admin.name.postfix=target/admin-x.x.x-RELEASE
admin.path=/home/user/location-service/src/
service.name=endpoint
service.name.postfix=target/endpoint-x.x.x-RELEASE
service.path=/home/user/location-service/src/
service.webPath=http://localhost:8080/
```

```service.path``` and ```admin.path``` are the absolute path of the project root. ```service.name.postfix``` and ```admin.name.postfix``` are the relative paths of the directories containing the compiled files. 

The absolute paths of compiled files are built according to the following logic:

```
# Endpoint
${service.path}${service.name}/{service.name.postfix}

# Admin
${admin.path}${admin.name}/{admin.name.postfix}
```

In this case the paths result in:

```
# Endpoint
/home/user/location-service/src/endpoint/target/endpoint-x.x.x-RELEASE

# Admin
/home/user/location-service/src/admin/target/admin-x.x.x-RELEASE
```

Update src/admin/src/main/webapp/META-INF/context.xml configuration file. ```jdbc/mysql``` resource's ```username```, ```password``` and ```url``` attributes must be updated. They should contain username, password and connection url for the database connection.

```
<Resource name="jdbc/mysql" 
  auth="Container" 
  type="javax.sql.DataSource" 
  maxActive="20" 
  maxIdle="10" 
  maxWait="10000"
  driverClassName="com.mysql.jdbc.Driver" 
  url="jdbc:mysql://localhost/location_service"  
  username="[username]"
  password="[password]"
/>
```

Copy the database driver MySQL/PostgreSQL from webapps/admin/WEB-INF/lib to Tomcat's lib directory (tomcat.home/lib).

```
mysql-connector-java-5.1.6.jar
postgresql-9.1-901.jdbc4.jar
```

#### Mail settings

If you want to use your GMail account for sending email, use the following configuration.

**NB!** Configuring email account is not mandatory, you can run the applications without it. 

```
mail.host=smtp.gmail.com
mail.port=587
mail.user=[username]
mail.password=[password]
```

#### Netbeans

Opening the project in Netbeans.

* File -> Open Project -> path of the src folder -> Click Open Project button

Adding a new Tomcat server.

* Tools -> Servers -> Add Server

When starting Tomcat from Neatbeans JVM memory settings can be set as follows:

1. Open the Services window and expand Servers
2. Right-click the Tomcat server and select Properties to open the Servers
dialog
2. Click the Platform tab and set the VM options 

### Running the application

Before starting the application ensure the JAVA_OPTS has the following memory settings:

```
-Xms512m -Xmx768m -XX:PermSize=512m -XX:MaxPermSize=512m
```

Below there are the default URLs of the applications. The default username for the Admin application is "admin" and password "ChangeMe". It's strongly recommended to change the password immediately.

* Solr
  * [http://localhost:8080/solr/](http://localhost:8080/solr/)
* Location Service Endpoint
  * [http://localhost:8080/endpoint](http://localhost:8080/endpoint)
* Location Service Admin
  * [http://localhost:8080/admin](http://localhost:8080/admin)
  
Applications' log files are located in Tomcat's log folder (tomcat.home/logs) and they are named solr.log, location-service.log and location-service-admin.log.