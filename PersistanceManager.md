New PersistanceManager **PGUserString** created as clone of **PGString**


# Diff - SensorThingsServer.SQL.PGString only
PGLong and PGString differ in:
* Filename postfix for files in **/src/main/resources/liquibase/**
* Filename **tablesString.xml** is used in
    1. **/pom.xml**
    2. **/src/main/java/de/fraunhofer/iosb/ilt/sta/persistence/postgres/stringid/PostgresPersistenceManagerString.java**
    3. **/src/main/resources/liquibase/tablesString.xml**
* Filename **postgresTriggersString.sql** is used in
    1. **/src/main/resources/liquibase/tablesString.xml**
* Foldername **stringid** in **/src/main/java/de/fraunhofer/iosb/ilt/sta/persistence/postgres/**
* Filename postfix of files **PathSqlBuilderString.java** and **PostgresPersistenceManagerString.java** (class name / package used in several files)


# Diff - global
* **stringid** also in **SensorThingsServer/src/main/webapp/WEB-INF/web.xml** and **SensorThingsServer/src/main/webapp/META-INF/context.xml** as comments for PersistenceManager options
* **PostgresPersistenceManagerString** also in **SensorThingsServer/src/main/webapp/WEB-INF/web.xml** and **SensorThingsServer/src/main/webapp/META-INF/context.xml** as comments for PersistenceManager options
* **PGString** in **SensorThingsServer/pom.xml**, defines dependency for build


# Additional Notes
* Postgres interface class in: **/SensorThingsServer.SQL/src/main/java/de/fraunhofer/iosb/ilt/sta/persistence/postgres/PostgresPersistenceManager.java**
* Interface class in: **/SensorThingsServer.Core/src/main/java/de/fraunhofer/iosb/ilt/sta/persistence/PersistenceManger.java**
* Parent in: **/SensorThingsServer.Core/src/main/java/de/fraunhofer/iosb/ilt/sta/persistence/AbstractPersistenceManager.java**
* Id, LongId and StringId classes in **SensorThingsServer/SensorThingsServer.Core/src/main/java/de/fraunhofer/iosb/ilt/sta/model/id/**





