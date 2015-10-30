**Steps taken to set up jbilling-community-3.0.2.zip from binary:**

Download the binary zip.
Note: Requires Java6, configure it in a standard way according to your operating system, i.e. windows, linux, mac.

//Extract the zip contents
unzip -q jbilling-community-3.0.2.zip

cd jbilling-community-3.0.2/bin/

chmod +x *.sh

./startup.sh && tail -f ../logs/catalina.out

**Steps taken to set up jbilling-community-3.0.2-src.zip source zip:**

Download the zip.
Note: 

 1. Requires Java6, configure it in a standard way according to your operating system, i.e. windows, linux, mac.
 2. Requires Postgres Version 8.x or higher installed on your local

//Extract the zip contents
unzip -q jbilling-community-3.0.2-src.zip

cd jbilling-community-3.0.2/

 1. grails clean
 2. grails compile
 3. grails compile
 4. dropdb -U jbilling jbilling_test 
 5. createdb -U jbilling jbilling_test
 6. grails prepare-test --verbose
 7. grails run-app

**Database Setup**

In order to use a different database, check *grails-app/conf/DataSource.groovy* file to setup the dataSource property for an alternate Database. By default, the extracted src zip of jBilling connects to *jbilling_test* using the user *jbilling*
