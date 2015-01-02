### Table of contents

* [Before the migration](Migration-from-3.0.0-to-3.1.0#before-the-migration)
  * [Endpoint](Migration-from-3.0.0-to-3.1.0#endpoint)
  * [Admin](Migration-from-3.0.0-to-3.1.0#admin)
* [Migration](Migration-from-3.0.0-to-3.1.0#migration)
  * [Endpoint](Migration-from-3.0.0-to-3.1.0#migrating-endpoint)
  * [Admin](Migration-from-3.0.0-to-3.1.0#migrating-admin)
* [Migration](Migration-from-3.0.0-to-3.1.0#after-migration)

Migration from Location Service 3.0.0 to 3.1.0 is straightforward as only endpoint and admin web applications need to be updated. No database or index changes are required.

### Before the migration

During the migration all the configuration files and user directories will be emptied and replaced with default values. This means that all the user specific content will be lost and configurations are set to default. To avoid this, it's very important to take copies of certain files and directories prior to the migration, so that they can be restored afterwards.

Before starting the migration, copy the files and folders mentioned below to another folder. You need them for restoring your configurations after the migration.

#### Endpoint

```
tomcat.home/webapps/endpoint/owners/
tomcat.home/webapps/endpoint/WEB-INF/classes/config.properties
tomcat.home/webapps/endpoint/META-INF/context.xml
```

If properties in ```tomcat.home/webapps/endpoint/WEB-INF/applicationContext.xml``` have been modified, all the modified property values must be manually set again after the migration. The whole file cannot be coped and restored as the contents of the file will change in the upgrade, and the old file is not compatible with the new version. 

#### Admin

```
tomcat.home/webapps/admin/owners/
tomcat.home/webapps/admin/WEB-INF/classes/config.properties
tomcat.home/webapps/admin/META-INF/context.xml
```

If properties in ```tomcat.home/webapps/admin/WEB-INF/applicationContext.xml``` have been modified, all the modified property values must be manually set again after the migration. The whole file cannot be coped and restored as the contents of the file will change in the upgrade, and the old file is not compatible with the new version. 

### Migration

During the migration Tomcat service must be stopped. Tomcat can be restarted as soon as the migration has been completed.

#### Migrating Endpoint

* Backup files and folders listed in the Before the Migration section.

* Download the endpoint-3.1.0-RELEASE.war file.

* Rename the file to endpoint.war.

* Remove the existing "enpoint" folder that's located under Tomcat's webapp folder (tomcat.home/webapps).

* Create a new "endpoint" folder under Tomcat's webapps folder (goes under the tomcat.home/webapps) and extract endpoint.war there.

```
mkdir tomcat.home/webapps/endpoint
cp endpoint.war tomcat.home/webapps/endpoint
cd tomcat.home/webapps/endpoint
jar xvf endpoint.war
rm endpoint.war
```

* Restore the files and folders that were copied in another directory before starting the migration.

```
owners/ -> tomcat.home/webapps/endpoint/owners/
WEB-INF/classes/config.properties -> tomcat.home/webapps/endpoint/WEB-INF/classes/config.properties
META-INF/context.xml -> tomcat.home/webapps/endpoint/META-INF/context.xml
```

* Manually restore all the modified property values to ```tomcat.home/webapps/endpoint/WEB-INF/applicationContext.cml``` configuration file.

* Give the following rights to the tomcat user in ```tomcat.home/webapps/endpoint/owners``` directory.

```
chgrp -R tomcat tomcat.home/webapps/endpoint/owners/
chmod -R 770 tomcat.home/webapps/endpoint/owners/
```

#### Migrating Admin

* Backup files and folders listed in the Before the Migration section.

* Download the admin-3.1.0-RELEASE.war file.

* Rename the file to admin.war.

* Remove the existing "admin" folder that's located under Tomcat's webapp folder (tomcat.home/webapps).

* Create a new "admin" folder under Tomcat's webapps folder (goes under the tomcat.home/webapps) and extract admin.war there.

```
mkdir tomcat.home/webapps/admin
cp admin.war tomcat.home/webapps/admin
cd tomcat.home/webapps/admin
jar xvf admin.war
rm admin.war
```

* Restore the files and folders that were copied in another directory before starting the migration.

```
owners/ -> tomcat.home/webapps/admin/owners/
WEB-INF/classes/config.properties -> tomcat.home/webapps/admin/WEB-INF/classes/config.properties
META-INF/context.xml -> tomcat.home/webapps/admin/META-INF/context.xml
```

* Manually restore all the modified property values to ```tomcat.home/webapps/endpoint/WEB-INF/applicationContext.cml``` configuration file.

* Give the following rights to the tomcat user in ```tomcat.home/webapps/admin/owners``` directory.

```
chgrp -R tomcat tomcat.home/webapps/endpoint/owners/
chmod -R 770 tomcat.home/webapps/endpoint/owners/
```

### After Migration

Start Tomcat service. Below there are the default URLs of the applications.

* Solr
  * [http://localhost:8080/solr/](http://localhost:8080/solr/)
* Location Service Endpoint
  * [http://localhost:8080/endpoint](http://localhost:8080/endpoint)
* Location Service Admin
  * [http://localhost:8080/admin](http://localhost:8080/admin)