# Steps taken for upgrading jBilling version

1. Switch JAVA_HOME to JDK1.8
2. Switch GRAILS_HOME to Grails 2.4.3
3. Upgrade database using jBilling DB Upgrade Scripts:  
   `grails upgrade-db -user=jbilling -db=databaseName -dbVersion=3.2 -url="jdbc:postgresql://localhost:5432/databaseName"`  
   `grails upgrade-db -user=jbilling -db=databaseName -dbVersion=3.3 -url="jdbc:postgresql://localhost:5432/databaseName"`   
   `grails upgrade-db -user=jbilling -db=databaseName -dbVersion=3.4 -url="jdbc:postgresql://localhost:5432/databaseName"`   
   `grails upgrade-db -user=jbilling -db=databaseName -dbVersion=4.0 -url="jdbc:postgresql://localhost:5432/databaseName"`   
   `grails upgrade-db -user=jbilling -db=databaseName -dbVersion=4.1 -url="jdbc:postgresql://localhost:5432/databaseName"`  
4. Resolve problems on the way.
5. Replace their existing resources/design with new resources/design - jBilling Invoice design files
6. Replace their existing resources/reports with new resources/reports - jBilling Report design files
7. Upgrade the jbilling.war using `grails war`

Thank you!

From: [Web Data Technologies LLP](www.webdatatechnologies.in).
For World Class jBilling Support contact us: [jBilling Support](mailto: support@webdatatechnologies)