###1. Afterpay is not showing up on the checkout
Please check the following settings:
* Currency: Must be set to AUD
* Store Location: Must be within Australia

###2. After placing an order, Afterpay returns "Token is NULL" error message.
The possible causes are:
* Unsupported checkout extension being used on the checkout page (Afterpay are tested against OneStepCheckout, MageStore Checkout, Idev OneStepCheckout, FireCheckout, GoMage Checkout. Other checkouts might work with Afterpay, but we are not specifically testing against them)
* Conflict with other payment gateway extension (last known conflict is with eWay Rapid 1.3.1)
* AJAX failures in resolving the Afterpay servers (usually DNS or connectivity problems).

###3. After placing an order, Afterpay returns "Token xxx is not found" error message.
* Please perform "Clear Cache Storage" on the Magento Cache Management. 
That is caused by Magento failing to update the cached DB fields and as a result missing the Afterpay Token field from the SQl install scripts.  