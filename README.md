## Application Details
|               |Testing with cherry pick 
| ------------- |
|**Generation Date and Time**<br>Thu May 14 2026 13:33:57 GMT+0000 (Coordinated Universal Time)|
|**App Generator**<br>SAP Fiori Application Generator|
|**App Generator Version**<br>1.24.0|
|**Generation Platform**<br>SAP Business Application Studio|
|**Template Used**<br>Basic|
|**Service Type**<br>None|
|**Service URL**<br>N/A|
|**Module Name**<br>orderbrowser|
|**Application Title**<br> Browse Orders|
|**Namespace**<br>sap.ui.demo|
|**UI5 Theme**<br>sap_horizon|
|**UI5 Version**<br>1.148.0|
|**Enable TypeScript**<br>False|
|**Add Eslint configuration**<br>True, see https://www.npmjs.com/package/@sap-ux/eslint-plugin-fiori-tools#rules for the eslint rules.|
Testing browse order
## orderbrowser

Master-detail app for browsing orders.

### Starting the generated app

-   This app has been generated using the SAP Fiori tools - App Generator, as part of the SAP Fiori tools suite.  To launch the generated application, run the following from the generated application root folder:

```
    npm start
```

#### Pre-requisites:

1. Active NodeJS LTS (Long Term Support) version and associated supported NPM version.  (See https://nodejs.org)

### Formatters

The app uses a small set of formatters in `webapp/model/formatter.js` to prepare
values for display:

-   `currencyValue` - rounds a currency amount to two digits.
-   `calculateItemTotal` - multiplies quantity by price and formats the result.
-   `deliveryText` / `deliveryState` - derive the delivery status and its semantic
    colour from the required and shipped dates.
-   `quantityState` - marks an ordered quantity below 50 as `Warning`.
-   `orderLabel` - combines the order id and customer name into a single label.


