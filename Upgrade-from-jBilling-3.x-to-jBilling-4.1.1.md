# Steps taken for upgrading jBilling version

1. Switch JAVA_HOME to JDK1.8
2. Switch GRAILS_HOME to Grails 2.4.3
3. Upgrade database using jBilling DB Upgrade Scripts
4.`rthrthrth` grails upgrade-db -user=jbilling -dbVersion=3.2 -pass=jbilling -url
5. till
6. grails upgrade-db -user=jbilling -dbVersion=4.1 -pass=jbilling -url
7. Resolve problems on the way.
8. Replace their existing resources/design with new resources/design - Invoice design files
9. resources/reports - jBilling report design files