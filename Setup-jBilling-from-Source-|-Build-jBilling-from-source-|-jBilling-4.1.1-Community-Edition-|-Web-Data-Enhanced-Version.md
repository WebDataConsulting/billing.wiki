## Links

### jBilling Community Edition 4.1.1

[Sourceforge (src)](https://sourceforge.net/projects/jbilling/files/jbilling%20Latest%20Stable/jbilling-4.1.1/jbilling-community-4.1.1-src.zip/download)

### jBilling Community Edition Enhanced + Bug Fixes 

[From WebDataTechnologies.in](https://github.com/WebDataConsulting/billing/zipball/master)

## Requirements
### Java Version 1.8 or JDK 8
### Grails Version [grails.org](https://github.com/grails/grails-core/releases/download/v2.4.3/grails-2.4.3.zip)
### Postgres SQL Database verion 9.x

## Steps

### Setup JAVA_HOME

1. Download and extract JDK8 from oracle site and set a global Environment variable named JAVA_HOME to point to the JDK installation directory
1. Add $JAVA_HOME/bin or %JAVA_HOME%/bin, as the case may be, to your OS Environment variable Path/PATH

### Setup GRAILS_HOME, similar to the previous setp

1. Download and extract Grails 2.4.3 from the above link
1. ADD a new Environment Variable named GRAILS_HOME and point it to the grails-2.4.3 directory where ever extracted
1. Add $GRAILS_HOME/bin or %GRAILS_HOME%/bin as the case may be to your OS Environment variable Path/PATH as the case may be

### Postgres Database

When building from source, jBilling defaults to PostgresSQL database, a very robust database, which some of our clients even prefer over MySQL. Setting up postgres is very standard and there are lot of guides available to do so, but do note some specific configuration steps [here](https://github.com/WebDataConsulting/billing/blob/master/README.md) to have a comfortable postgres development environment

### Setup jBilling from Source

1. Download and extract jBilling from the links shared previously. 
1. The jBilling extraction directory will be named as jbilling-community-4.1 or similar
1. Change to the above directory and run `grails clean`. This should take sometime because it will download all the dependencies
1. Follow the above, once completed, with a command: `grails compile`
1. This will complete the compilation

### Setup Database
1. if you followed the Postgres Specific configuration steps in the link [here](https://github.com/WebDataConsulting/billing/blob/master/README.md), you should be ready to run db initialization scripts
1. At the jBilling installation directory, run the command: `grails prepare-test`. This should initialize the POstgres Database `jbilling_test` with a set of Test Data and 3 Test Companies. If you wanted a blank jBilling without any test companies, run `grails prepare-test -init` instead.

