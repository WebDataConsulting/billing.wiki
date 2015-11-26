# Steps taken for upgrading jBilling version

1. Switch JAVA_HOME to JDK1.8
2. Switch GRAILS_HOME to Grails 2.4.3
3. Upgrade database using jBilling DB Upgrade Scripts:  
   3.1 `grails upgrade-db -user=jbilling -db=databaseName -dbVersion=3.2 -url="jdbc:postgresql://localhost:5432/databaseName"`  
   3.2 `grails upgrade-db -user=jbilling -db=databaseName -dbVersion=3.3 -url="jdbc:postgresql://localhost:5432/databaseName"`   
   3.3 `grails upgrade-db -user=jbilling -db=databaseName -dbVersion=3.4 -url="jdbc:postgresql://localhost:5432/databaseName"`   
   3.4 `grails upgrade-db -user=jbilling -db=databaseName -dbVersion=4.0 -url="jdbc:postgresql://localhost:5432/databaseName"`   
   3.5 `grails upgrade-db -user=jbilling -db=databaseName -dbVersion=4.1 -url="jdbc:postgresql://localhost:5432/databaseName"`  
7. Resolve problems on the way.
8. Replace their existing resources/design with new resources/design - Invoice design files
9. resources/reports - jBilling report design files