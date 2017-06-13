# OBP API Install Guide - Bare Metal
## Assumption
* Instructions assume Debian Jessie server

## Run OBP API in mapped mode using built in H2 database
* Install git, maven, java 8, Jetty 9
* Clone the OBP-API source code from the repositoty
      
      git clone https://github.com/OpenBankProject/OBP-API.git
* Change the working directory to `OBP-API` and copy the configuration file

      cd OBP-API
      cp src/main/resources/props/sample.props.template src/main/resources/props/default.props
* Edit the configuration file `src/main/resources/props/default.props` and uncomment the following lines

      connector=mapped
      db.driver=org.h2.Driver
      db.url=jdbc:h2:./lift_proto.db;DB_CLOSE_ON_EXIT=FALSE
      hostname=http://127.0.0.1:8080

* Comment out the following lines in the configuration file

      #db.driver=org.postgresql.Driver
      #db.url=jdbc:postgresql://localhost:5432/dbname?user=dbusername&password=thepassword

* Build the `WAR` package for the OBP-API

      mvn package

Note that the packaging take a few minutes to finish.

* When the packaging is completed, you will find the `OBP-API-1.0.war` file under the directory `OBP-API/target/`

* To run the application on Jetty, copy the `OBP-API-1.0.war` file to the `/var/lib/jetty9/webapps` directory and rename it as `ROOT.war`

* You can now point your browser to `http://localhost:8080`
      
## 