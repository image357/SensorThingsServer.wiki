New PersistanceManager **PGUserString** created as clone of **PGString**


# Diff
PGLong and PGString differ in:
* Filename postfix for files in **SensorThingsServer.SQL.PGString/src/main/resources/liquibase/**
* Filename **tablesString.xml** is used in
    1. **SensorThingsServer.SQL.PGString/pom.xml**
    2. **SensorThingsServer.SQL.PGString/src/main/java/de/fraunhofer/iosb/ilt/sta/persistence/postgres/stringid/PostgresPersistenceManagerString.java**
    3. **SensorThingsServer.SQL.PGString/src/main/resources/liquibase/tablesUserString.xml**
* Filename **postgresTriggersString.sql** is used in
    1. **SensorThingsServer.SQL.PGString/src/main/resources/liquibase/tablesUserString.xml**
* Foldername **stringid** in **SensorThingsServer.SQL.PGString/src/main/java/de/fraunhofer/iosb/ilt/sta/persistence/postgres/**


# Additional Notes
* Interface class in: **/SensorThingsServer.SQL/src/main/java/de/fraunhofer/iosb/ilt/sta/persistence/postgres/PostgresPersistenceManager.java**
* Id, LongId and StringId classes in **SensorThingsServer/SensorThingsServer.Core/src/main/java/de/fraunhofer/iosb/ilt/sta/model/id/**





