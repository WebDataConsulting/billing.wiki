# Web Data Billing - ReST Capabilities ([API Documentation](https://simplebilling.in:8443/apidocs/index.html))

## Overview

Supported ReST URL Combinations of type:

## HTTP Method GET

GET is used to retrieve records, for e.g. the below API returns with full details for customer record ID = 2

/customer/2 

## HTTP Method PUT

PUT is used to update a record. For e.g. the below API will update the Customer having ID = 2

/customer/2/edit 

## HTTP Method POST

POST method is used to create a new record. The below call will always be used to create a new Customer with the supplied payload.

/customer/edit

## HTTP Method DELETE

DELETE is used to delete an existing record.

/customer/2

The above capabilities are supported for following resources:

1. Customer
1. Partner/Agent
1. Product
1. Discount
1. Order
1. Payment
1. Invoice
1. Account Type
1. Meta Fields/Groups
1. Order Status
1. Payment Method
1. Order Period
1. Order Change
1. Users