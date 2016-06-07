# Compile / Build / Setup / Run jBilling 4.1.x from Source | jBilling 4.1.1 Community Edition | Web Data Enhanced Version

## Links

### Binary jBilling Community Edition Enhanced + Bug Fixes 

[From WebDataTechnologies.in](https://github.com/WebDataConsulting/billing/tree/master/build/jbilling-community-4.1.2.zip)

### Binary jBilling Community Edition 4.1.1 from Sourceforge.net

[Sourceforge (src)](https://sourceforge.net/projects/jbilling/files/jbilling%20Latest%20Stable/jbilling-4.1.1/jbilling-community-4.1.1.zip/download)

## Requirements
### Java Version 1.8 or JDK 8
### Postgres SQL Database verion 9.x (OPTIONAL)

## Steps

### Setup JAVA_HOME

1. Download and extract JDK8 from oracle site and set a global Environment variable named JAVA_HOME to point to the JDK installation directory
1. Add $JAVA_HOME/bin or %JAVA_HOME%/bin, as the case may be, to your OS Environment variable Path/PATH

### Postgres Database

When building from source, jBilling defaults to PostgresSQL database, a very robust database, which some of our clients even prefer over MySQL. Setting up postgres is very standard and there are lot of guides available to do so, but do note some specific configuration steps [here](https://github.com/WebDataConsulting/billing/blob/master/README.md) to have a comfortable postgres development environment

### Setup jBilling from Binary

1. Download and extract jBilling .zip file downloaded from the links shared above
1. The jBilling extraction directory will be named as jbilling-community-4.1 or similar
1. Change to the above directory's 'bin' directory
1. Run jBilling from ./startup.sh or ./startup.bat file as the case may be

### Setup Database
1. if you followed the Postgres Specific configuration steps in the link [here](https://github.com/WebDataConsulting/billing/blob/master/README.md), you should be ready to run db initialization scripts
1. At the jBilling installation directory, run the command: `grails prepare-test`. This should initialize the POstgres Database `jbilling_test` with a set of Test Data and 3 Test Companies. If you wanted a blank jBilling without any test companies, run `grails prepare-test -init` instead.
1. For postgres, using the scripts at https://github.com/WebDataConsulting/billing/tree/master/build/jbilling-4.1.1-db-scripts-postgres.zip
1. Initialize a blank postgres Database from the scripts here in the sequence as follows:
    2. jbilling-init_data
    2. jbilling-schema-base
    2. jbilling-schema-FKs
    2. jbilling-upgrade-3.2
    2. jbilling-upgrade-3.3
    2. jbilling-upgrade-3.4
    2. jbilling-upgrade-4.0
    2. jbilling-upgrade-4.1
1. Edit the file jbilling-community-4.1.x/jbilling/DataSource.groovy and use postgres specific dataSource properties

### Run jBilling

1. Change directory to jbilling-community-4.1.x/bin/
1. Run jBilling from ./startup.sh or ./startup.bat file as the case may be
1. You should be able to login on your local machine at http://localhost:8080/jbilling

### Signup a company

1. Go to http://localhost:8080/jbilling/signup
1. Enter all the details
1. The password is emailed to the email id provided if your local machine is capable of sending emails. If not you can locate the reset password url in a text file located at `jBilling-community-4.1.x/resources/emails_sent.txt`

### Please leave a comment by creating an issue [here](https://github.com/WebDataConsulting/billing/issues/new). THANK YOU !.