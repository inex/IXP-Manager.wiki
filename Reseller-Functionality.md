Reseller functionality was added jointly by [INEX](https://www.inex.ie/) and [LONAP](http://www.lonap.net/) in June 2013. 

Reseller mode must be explicitly enabled with an `application.ini` option:

    reseller.enabled = true

## Features

- A customer / member can now also be a reseller. If you have a non-customer reseller, create them as an associate or internal member as appropriate. This is a boolean switch available in the add / edit customer page.
- Any customer can be marked as a *resold customer of a named reseller*. This is set in the add / edit customer page.
- If a customer is a reseller or a resold customer, this is clearly visible in the customer overview page.
- A reseller cannot be *demoted* from reseller status while there are resold customers assigned to it.
- In the reseller overview page, there is a new tab listing all the customers they have resold to the IXP.


## Options

    reseller.enabled = true

To enable reseller functionality.

    reseller.no_billing_for_resold_customers = false

If your resold customers are billed directly by the reseller and not the IXP, set this to true to remove billing details from their admin and member areas.

## Coding Hints

Reseller mode must be explicitly enabled with an `application.ini` option:

    reseller.enabled = true

In the controllers, you can execute reseller code via:

    if( $this->resellerMode() )
    {
        // your reseller specific code here
    }

And in Smarty templates, you can add reseller only content via:

    {if $resellerMode}
        <!-- Your reseller content -->
    {/if}