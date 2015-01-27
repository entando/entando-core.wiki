## Windows Server

### Hardware Requirements

Installation of an Entando portal does not require heavy requirements of CPU and memory, however, depending on the project configuration, the development environment could need heavy CPU and memory usage.

The following hardware configuration has been used in many projects:

* 4 GB di RAM (evaluate depending of the traffic and users)
* Intel(R) Xeon(R) CPU E5-2680 v2 @ 2.80GHz
* 1 Gb of free disk space

The disk space is used for the most part for the _Maven_ dependencies while the installation phase, when in production the occupied space depends of the loaded resources (documents, images, files, etc)



### Software Requirements

Prepare a server where installare Microsoft 2000 Server or Microsoft 2012 Server.

**Application Server**:

In order to complete the installation of Entando, a basic knowledge of _Maven_ is required.
The following software requirements are needed to instantiate a new Entando application and make it run with _Jetty_ (default):

* JDK Oracle 1.7+ ([Oracle website](-))
* Maven 3+ ([Maven website](-))
* Ant 1.8.x + ([Ant website](-))
* Apache Tomcat 6.x + _or_ 7.x+ ([Tomcat website]())
* JDBC Driver for Tomcat


**Web Server**:

* Apache 2.2 ([Apache website](-))


**Database**, one of these:

* PostgreSQL 8.4+ ([PostgreSQL website](-))
* MySQL Community Server 5.6+ ([Community download page](-))

----

## Entando in Production: How to prepare a server with Windows

**1) Install Tomcat**

Get the download link from the [Tomcat homepage](http://tomcat.apache.org/download-70.cgi) i.e. :

<http://apache.fastbull.org/tomcat/tomcat-7/v7.0.57/bin/apache-tomcat-7.0.57.zip>


**2) Download the JDBC driver and copy it into the  ```<TOMCAT_HOME>\libs``` folder:**

i.e. if your project is based on PostgreSQL, download <http://jdbc.postgresql.org/download/postgresql-9.3-1102.jdbc3.jar> copy it into the Tomcat ```lib`` folder

**3) Download Apache2 httpd for the webserver installation**

<http://archive.apache.org/dist/httpd/binaries/win32/apache_2.2.9-win32-x86-openssl-0.9.8h-r2.msi>


**4) Install mod-jk**

<http://www.apache.org/dist/tomcat/tomcat-connectors/jk/binaries/windows/tomcat-connectors-1.2.40-windows-x86_64-httpd-2.4.x.zip>

**5) Copy the mod-jk file into ```apachedir\modules\``` folder**

**6) Create the file ```workers.properties```**

Put the workers.properties file into ```apachedir\conf\``` folder, it must contains the following sets:

```ini
worker.list=ajp13
worker.myworker.type=ajp13
worker.myworker.host=localhost
worker.myworker.port=8009
```


**7) Adapt the following _VirtualHost_ configuration to your system**

```xml
<VirtualHost FQDN:80>
  ServerName FQDN
  DocumentRoot /var/www/FQDN

  ErrorLog /var/log/apache2/FQDN_error.log
  LogLevel warn
  CustomLog /var/log/apache2/FQDN_access.log combined

  # Use SetEnvIf to st no-jk when /home/ is encountered
  SetEnvIf Request_URI "/APPNAME/resources/cms/*" no-jk
  SetEnvIf Request_URI "/APPNAME/resources/plugins/*" no-jk

  Alias /APPNAME/resources/cms /var/lib/tomcat6/webapps/APPNAME/resources/cms
  Alias /APPNAME/resources/plugins /var/lib/tomcat6/webapps/APPNAME/resources/plugins

  <Directory "/var/lib/tomcat6/webapps/APPNAME/resources/cms">
          Options -Indexes
          AllowOverride None
          Order allow,deny
          Allow from all
  </Directory>

  <Directory "/var/lib/tomcat6/webapps/APPNAME/resources/plugins">
          Options -Indexes
          AllowOverride None
          Order allow,deny
          Allow from all
  </Directory>

  JkMount /APPNAME/* ajp13_worker
  RedirectMatch ^/$ /APPNAME/
</VirtualHost>
``
