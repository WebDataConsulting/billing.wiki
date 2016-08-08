# GST Plugin

## What does it do

GST Plugin is a re-useable component, that can be configured as a Plugin to apply GST Rate on orders at real time. It multiplies the item quantity with price and applies a gst item to an order.

GST Plugin is applied at order processing level because the customer would like to know the proforma order total. Ideally, this tax is best applied or calculated at the Invoice level because orders may be recurring and the vat rate may vary with time.

## Setup

1. Checkout the Web Data [master](https://github.com/WebDataConsulting/billing/tree/master/) branch of jBilling CE 4.1.1. 
1. Run setup : grails clean ; grails compile ; grails prepare-test-db -hard; grails run-app
1. Login to jBilling instance, it should already have some test data, therefore, no signup required
1. Login into the company Prancing Pony. Credentials admin/123qwe
1. Configure the Plugin GSTTaxTask: **Configuration > Plugins > Order Processing > Add New > GSTTaxTask** 
1. Provide a Tax Rate say: 23%, Description: "GST". This description will show on the GST Tax Lien on the order

The setup is complete.

## Show example 

1. Create a new Customer
1. Create an Order for the customer
1. Add any non-tax product to the order
1. Update the order line
1. Notice that the gst rate is automatically calculated and an appropriate amount is applied to the Order
1. Save the order. The order is saved with appropriate GST rate pre-applied to the order
1. Any changes to the order will have the gst recalculated and applied

## Add Screenshots

