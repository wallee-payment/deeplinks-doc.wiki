# Wallee Deep Link



## Getting started
This documentation describes how Deep Links can trigger the wallee payment application. To invoke the payment application you invoke a URI with parameters. The parameters are expected to be UTF-8 encoded and the parameter themselves have to be [URL encoded](https://en.wikipedia.org/wiki/URL_encoding).


## Action in IntentFilter (Manifest file of your project)
The first thing to do before starting to implement other things for this deep method, you must add the action inside your Manifest file of your project.
It could be added to other places too, but the example shown below is expecting it to be an Activity.
This will allow Wallee Paydroid VSD to allow your application to be on foreground.

Action is:
```XML
<action android:name="com.wallee.android.DEEP_LINK_APPLICATION" />
```

Code example:
```XML
<activity
    android:name=".MainActivity">
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <action android:name="com.wallee.android.DEEP_LINK_APPLICATION" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.LAUNCHER" />
    </intent-filter>
</activity>
```

## Scheme and Host for sending the deep link request to Wallee Paydroid VSD
This scheme and host are used to generate the deep link for sending the request to Paydroid VSD.
Every deep link must start with the combination of those two, otherwise it will not be understood by our system, thus transaction can not be performed. <br/>

Scheme: `wallee` <br/>
Host for Transaction: `v1/transaction` <br/>

Please note that host is set to the name `v1` which also indicates the version of the API (in this case is 1). If in the future there is some new version of the API, this is subject of change on your side but if you keep using `v1` everything should continue working properly except the new features implemented for newer versions.

Important note: When generating the Deep Link to send to Wallee Paydroid VSD, you must include the callback which is described below in this document. <br/>
Example: `wallee://v1/transaction?arg1=sample1&arg2=sample2&callback=your_custom_scheme_name_and_host`

## Scheme and Host for receiving the response from Wallee Paydroid VSD
This scheme and host should be configured on your Manifest file of your Activity expecting the result back once transaction is complete (OK/NOK).
For the Wallee Paydroid VSD this is the destination where to send the result and it consists one callback which actually is send within the request as parameter.

Example of the scheme and host inside your intent filter of your Activity:
```XML
<activity
    android:name=".DeepLinkResponseActivity">
        <intent-filter>
            <action android:name="android.intent.action.MAIN" />
            <category android:name="android.intent.category.DEFAULT" />
            <category android:name="android.intent.category.LAUNCHER" />
        <data
            android:scheme="your_custom_scheme_name"
            android:host="your_custom_host_name"
            android:pathPattern="/your_path_pattern" />
    </intent-filter>
</activity>
```

Example: If you set the Scheme to `myAppScheme` and host to `myAppHost` then the value of your full Callback would be: <br/>
Callback: `myAppScheme://myAppHost` <br/>
So, when you pass the `callback` argument in the request you would put `...callback=myAppScheme://myAppHost...`

## Transaction Request

A transaction requests consists of the parameters specified below: <br/>

### Transaction Parameters (Required for Transaction Types `PURCHASE`, `CREDIT`, `RESERVATION`, `RESERVATION_ADJ`)
| Parameter                  | Type                       | Length           | Required  | Description                                                                                                                                                                                                                                                                                                                                                                                         |
|:---------------------------|:---------------------------|:-----------------|:----------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `lineItems`                | `LineItems`                | -                | * **Yes** | LineItems for products                                                                                                                                                                                                                                                                                                                                                                              |
| `currencyCode`             | `String`                   | Exactly 3 chars  | * **Yes** | Set currency code for the transaction request. Example (`CHF`, `EUR`, `USD` etc). <br/> Please note that Currency Code is must be sent based on [ISO_4217 Standards](https://en.wikipedia.org/wiki/ISO_4217)                                                                                                                                                                                        |
| `callback`                 | `String`                   | 150 chars max    | * **Yes** | Set callback for the Response. (Ex: `your_custom_scheme_name://your_custom_host_name?arg1=My%20argument&arg2=Your%20argument`) <br/> Every value of the argument has to be UTF-8 encoded.                                                                                                                                                                                                           |
| `transactionTypeDeepLink`  | `String`                   | 20 chars max     | * **Yes** | Sets the transaction type, with possible values from `transactionType` (e.g., `PURCHASE`, `CREDIT`, `RESERVATION`). [Transaction Type](#transaction-type)                                                                                                                                                                                                                                           |                                                                          |
| `merchantReference`        | `String`                   | 50 chars max     | * **Yes** | Merchant Reference set when starting transaction, which will be then received back with the response. This has no role for Wallee System but only for Merchant. <br/> [ASCII printable characters](https://www.ascii-code.com/characters/printable-characters#:~:text=ASCII%20printable%20characters%20are%20the,text%20and%20other%20visual%20content.) encoding must be used.                     |
| `invoiceMerchantReference` | `String`                   | 50 chars max     | * **Yes** | Invoice Merchant Reference set when starting transaction which will be then received back with the response. This has no role for Wallee System but only for Merchant. <br/> [ASCII printable characters](https://www.ascii-code.com/characters/printable-characters#:~:text=ASCII%20printable%20characters%20are%20the,text%20and%20other%20visual%20content.) encoding must be used.              |
| `reserveReference`         | `String`                   | 30 chars max     | * No      | Reference for reservation transactions. This is used to track the specific reservation associated with the transaction. Only required for `RESERVATION_ADJ`                                                                                                                                                                                                                                         |


### Required Transaction Parameters for Transaction Types `PURCHASE_RESERVATION`

| Parameter                  | Type                       | Length           | Required  | Description                                                                                                                                                                                                                                               |
|----------------------------|----------------------------|------------------|-----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `lineItems`                | `LineItems`                | -                | * **Yes** | LineItems for products                                                                                                                                                                                                                                                                                                                                                             |
| `currencyCode`             | `String`                   | Exactly 3 chars  | * **Yes** | Set currency code for the transaction request. Example (`CHF`, `EUR`, `USD` etc). <br/> Please note that Currency Code is must be sent based on [ISO_4217 Standards](https://en.wikipedia.org/wiki/ISO_4217)                                                                                                                                                                       |
| `callback`                 | `String`                   | 150 chars max    | * **Yes** | Set callback for the Response. (Ex: `your_custom_scheme_name://your_custom_host_name?arg1=My%20argument&arg2=Your%20argument`) <br/> Every value of the argument has to be UTF-8 encoded.                                                                                                                                                                                          |
| `transactionTypeDeepLink`  | `String`                   | 20 chars max     | * **Yes** | Sets the transaction type, with value from `transactionType` (e.g., `PURCHASE_RESERVATION`). [Transaction Type](#transaction-type)                                                                                                                                                                                                                             |                                                                          |
| `reserveReference`         | `String`                   | 30 chars max     | * **Yes** | Reference for reservation transactions. This is used to track the specific reservation associated with the transaction.                                                                                                                                                                      | |



### Required Parameters for Transaction Type `CANCEL_RESERVATION`

| Parameter                  | Type                       | Length           | Required  | Description                                                                                                                                                                              |
|----------------------------|----------------------------|------------------|-----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `transactionTypeDeepLink`  | `String`                   | 20 chars max     | * **Yes** | Set the transaction type, with value from `transactionType` (e.g. `CANCEL_RESERVATION`. [Transaction Type](#transaction-type)                                                    |
| `callback`                 | `String`                   | 150 chars max    | * **Yes** | Set callback for the Response. (Ex: `your_custom_scheme_name://your_custom_host_name?arg1=My%20argument&arg2=Your%20argument`) <br/> Every value of the argument has to be UTF-8 encoded. |
| `reserveReference`         | `String`                   | 30 chars max     | * **Yes** | Sets reference for reservation transactions. Used to track specific reservations.                                                                                                        |
| `acquirerID`               | `String`                   | 30 chars max     | * **Yes** | Identifier for the acquiring payment service provider handling the transaction.                                                                                                          | 

## Transaction Type

| Transaction Type           | Description                                                                                          |
|:---------------------------|:-----------------------------------------------------------------------------------------------------|
| `PURCHASE`                 | Represents a standard purchase transaction for goods or services.                                   |
| `CREDIT`                   | Represents a transaction that processes a credit back to the customer, for refunds.            |
| `RESERVATION`              | Used to hold or reserve a transaction amount without completing a payment immediately.               |
| `PURCHASE_RESERVATION`     | Allows the user to complete a reserve transaction. |
| `CANCEL_RESERVATION`      | Used to cancel a previously made reservations.                |
| `RESERVATION_ADJ`         | Allows adjustments to an existing reservation, such as modifying the amount. |


## LineItems
Line Item (`lineItems`) is a mandatory parameter within each transaction request which actually holds all the other items specified in the table below: <br/>

| Parameter                 | Type       | Length       | Required  | Description                                                                                        |
|:--------------------------|:-----------|:-------------|:----------|:---------------------------------------------------------------------------------------------------|
| `type`                    | `String` | 30 chars max | * **Yes** | Type of the product the merchant is selling. See table [Type](#type)                               |
| `name`                    | `String` | 30 chars max | * **Yes** | Name of the product the merchant is selling. Only printable UTF-8 chars are allowed.               |
| `quantity`                | `BigDecimal` | -            | * **Yes** | Quantity of the products the merchant is selling. <br/> Example (`2.00`, `5.00`, `10.00`)          |
| `totalAmountIncludingTax` | `BigDecimal`   | -            | * **Yes** | Total amount of the product that the merchant is selling. <br/> Example (`20.40`, `87.00`, `5.99`) |

- #### Type
Name (`type`) is a mandatory parameter within each `lineItems` which specifies the type of the product.
| Possible values for parameter `type` | Type         | Description   |
|:------------------------------|:-------------|:--------------------------------|
| `PRODUCT`                  | `String`     | Type of line item is Product. |
| `TIP`                  | `String`     | Type of line item is Tip. |

- #### Name
Name (`name`) is a mandatory parameter within each `lineItems` which specifies the name of the product.

- #### Quantity
Quantity (`quantity`) is a mandatory parameter within each `lineItems` which specifies the quantity of the products.

- #### Total Amount Including Tax
Total Amount Including Tax (`totalAmountIncludingTax`) is a mandatory parameter within each `lineItems` which specifies the total amount including tax of the products.

## Currency Code
Currency Code (`currencyCode`) is a parameter it must be sent within the deep link when making the request for the payment. <br/>
It consists of exactly 3 chars which specifies the currency code you are requesting the transaction to be performed on.

## Callback
Callback (`callback`) is a parameter it must be sent within the deep link when making the request for the payment. <br/>
Callback is used as destination where to send the Transaction Response after the Transaction is finished. <br/>
Using the callback you can also send additional parameters with the request and receive the very same parameters and values back on response. <br/>
Please note that every argument and value of the argument within the deep link has to be UTF-8 Encoded. <br/>
Within the callback value, you can add additional parameters if you want and those parameters will be received back with the response (keys and values can be anything based on your need).
Example: You want to send two extra arguments param1 and param2 with values My argument and Your argument respectively, then the link will look like this: <br/>
`your_custom_scheme_name://your_custom_host_name/your_path_pattern?arg1=My%20argument&arg2=Your%20argument`

## Merchant Reference
Merchant Reference (`merchantReference`) is an mandatory parameter which is send within the request for processing the transaction and it is used only by the initiator. <br/>
The same value will be returned back to the initiator within the transaction response.

## Invoice Merchant Reference
Invoice Reference (`invoiceMerchantReference`) is an mandatory parameter which is send within the request for processing the transaction and it is used only by the initiator. <br/>
The same value will be returned back to the initiator within the transaction response.

## Request Example (including multiple lineItems)
The following example consists of 2 LineItems (UTF-8 encoding is missing just to have it more clear what is it when reading):
`"wallee://v1/transaction?currencyCode=CHF&reserveReference=920514&transactionTypeDeepLink=PURCHASE&acquirerId=99999999998&lineItems[0].name=Keyboard&lineItems[0].type=PRODUCT&lineItems[0].quantity=1&lineItems[0].totalAmountIncludingTax=10.00&lineItems[1].name=Mouse&lineItems[1].type=PRODUCT&lineItems[1].quantity=2.0&lineItems[1].totalAmountIncludingTax=20.00&merchantReference=Ref123&invoiceMerchantReference=Inv123&callback=myAppHost://version?extra_arg1=19-02-2024&extra_arg2=Printers"` <br/>
Note: Extra arguments within callback are just appended on the end of the response as they were received within request.

LineItems 0 is a Keyboard with quantity 1 and total amount including tax is 79.90 <br/>
LineItems 1 is a Mouse with quantity 2 and total amount including tax is 65.50 <br/>
In this way, you are able to send multiple LineItems for the request and then our system will find the sum of all products to start the transaction process. <br/>

### Transaction Response parameters ( For `PURCHASE`, `CREDIT`, `RESERVATION`, `RESERVATION_ADJ`)
The parameters below are included on the response. Note that if some parameter is NULL it will not be passed back.
| Parameter                     | Type         | Length       | Description                                           |
|:------------------------------|:-------------|:-------------|:------------------------------------------------------|
| `state`                  | `String`     | 30 chars max | Transaction State from Wallee System. See table [State](#state)        |
| `resultCode`                  | `String`     | 30 chars max | Result code from Wallee System (Ex: `TRM.PT.002`, `0`, )     |
| `resultCodeDescription`       | `String`     | 200 chars max | Description for the transaction result code.          |
| `amount`                      | `BigDecimal` | -            | Total amount for all products.                        |
| `terminalId`                  | `String`     | 30 chars max | Terminal ID you are using.                            |
| `globalId`               | `String`     | 100 chars max | Format of generated globalId: terminalId-sequenceCount-transactionTime-acquirerId-reserveReference `TransactionTime Format: yyyyMMddHHmmss` |
| `transactionTime`             | `String`     | 30 chars max | Time when transaction was processed. Format for Date & Time in UTC based on ISO 8601: `yyyy-MM-dd'T'HH:mm:ss'Z'` <br/> Example: `2023-08-05T11:52:27Z` |
| `acquirerId`                  | `String`     | 30 chars max | Acquirer ID used for the Transaction.                   | |
| `cardNumber`                  | `String`     | 30 chars max | Card Number (Masked: Only last 4 digits visible) (Ex: `XXXXXXXXXXXX7368)`  |
| `cardIssuingCountry`                  | `String`     | 30 chars max | Country code of the card issuer (Ex: `CH`, `DE`, etc) |
| `brand`                  | `String`     | 30 chars max | Optional: Card App Label (Ex: `Mastercard`, `Visa`, `AMEX`, `Diners`, `UnionPay`)  |
| `merchantReference`                  | `String`     | 30 chars max | Merchant Reference propagated back based on request. <br/> [ASCII printable characters](https://lti.docs.wallee.com/lti_2.48/index.html#errorcodes) encoding must be used.  |
| `invoiceMerchantReference`                  | `String`     | 30 chars max | Invoice Merchant Reference propagated back based on request. <br/> [ASCII printable characters](https://www.ascii-code.com/characters/printable-characters#:~:text=ASCII%20printable%20characters%20are%20the,text%20and%20other%20visual%20content.) encoding must be used.  |
| `reserveReference`                  | `String`     | 30 chars max | Reference number for the transaction. Used as a reference for follow-up transactions like Reservation Adjustment and Purchase Reservation.   |
| `sequenceCount`                  | `String`     | 30 chars max | Transaction sequence number according to EP2 specification.  |
| `cardAppId`                  | `String`     | 30 chars max | The identifier of the used application (AID). It’s not provided for Reservation Adjustment.  |
| `paymentEntryMethod`                  | `String`     | 30 chars max | The payment method used (Options: `MAGSTRIPE`, `ICC`, `CTLS`, `QR`, `MANUAL`)
| `receipts`                     | `Receipts`    | 30 chars max | List of receipts



### Transaction Response parameters for `PURCHASE_RESERVATION`
The parameters below are included on the response. Note that if some parameter is NULL it will not be passed back.
| Parameter                     | Type         | Length       | Description                                           |
|:------------------------------|:-------------|:-------------|:------------------------------------------------------|
| `state`                  | `String`     | 30 chars max | Transaction State from Wallee System. See table [State](#state)          |
| `resultCode`                  | `String`     | 30 chars max | Result code from Wallee System (Ex: `TRM.PT.002`, `0`, [ERROR_CODES](https://lti.docs.wallee.com/lti_2.48/index.html#errorcodes))     |
| `resultCodeDescription`       | `String`     | 200 chars max | Description for the transaction result code.          |
| `amount`                      | `BigDecimal` | -            | Total amount for all products.                        |
| `terminalId`                  | `String`     | 30 chars max | Terminal ID you are using.                            |
| `globalId`               | `String`     | 100 chars max | Format of generated globalId: terminalId-sequenceCount-transactionTime-reserveReference `TransactionTime Format: yyyyMMddHHmmss` |
| `transactionTime`             | `String`     | 30 chars max | Time when transaction was processed. Format for Date & Time in UTC based on ISO 8601: `yyyy-MM-dd'T'HH:mm:ss'Z'` <br/> Example: `2023-08-05T11:52:27Z` |
| `reserveReference`                  | `String`     | 30 chars max | Reference number for the transaction. Used as a reference for follow-up transactions like Reservation Adjustment and Purchase Reservation.   |
| `sequenceCount`                  | `String`     | 30 chars max | Transaction sequence number according to EP2 specification.  |
| `receipts`                     | `Receipts`    | - | List of receipts


### Transaction Response parameters for `CANCEL_RESERVATION`
The parameters below are included on the response. Note that if some parameter is NULL it will not be passed back.
| Parameter                     | Type         | Length       | Description                                           |
|:------------------------------|:-------------|:-------------|:------------------------------------------------------|
| `state`                  | `String`     | 30 chars max | Transaction State from Wallee System. See table [State](#state)        |
| `resultCode`                  | `String`     | 30 chars max | Result code from Wallee System (Ex: `TRM.PT.002`, `0`, [ERROR_CODES](https://lti.docs.wallee.com/lti_2.48/index.html#errorcodes))     |
| `resultCodeDescription`       | `String`     | 200 chars max | Description for the transaction result code.          |
| `terminalId`                  | `String`     | 30 chars max | Terminal ID you are using.                            |
| `globalId`               | `String`     | 100 chars max | Format of generated globalId: terminalId-sequenceCount-transactionTime`TransactionTime Format: yyyyMMddHHmmss` |
| `transactionTime`             | `String`     | 30 chars max | Time when transaction was processed. Format for Date & Time in UTC based on ISO 8601: `yyyy-MM-dd'T'HH:mm:ss'Z'` <br/> Example: `2023-08-05T11:52:27Z` |
| `sequenceCount`                  | `String`     | 30 chars max | Transaction sequence number according to EP2 specification.  |
| `receipts`                     | `Receipts`    | 30 chars max | List of receipts


- ### State
State (`state`) is an argument on the Response Deep Link which specifies the State of the Transaction and can have the following values.
| Possible values for parameter `state` | Type         | Description   |
|:------------------------------|:-------------|:--------------------------------|
| `FAILED`                  | `String`     | Failed Transaction |
| `SUCCESSFUL`                  | `String`     | Successful Transaction |



- ### Receipts
Receipts (`receipts`) is a optional parameter within each Transaction Response which actually holds all receipts in the format specified in the table below: <br/>

| Parameter  | Type     | Length         | Required  | Description                                                |
|:-----------|:---------|:---------------|:--------|:-----------------------------------------------------------|
| `content` | `String` | 3000 chars max |No| Content of the receipt encoded in Base64 without padding and [URL encoded](https://datatracker.ietf.org/doc/html/rfc4648#section-5).                  |
| `type`   | `Type`   | 8 chars max    |No| Type of the receipt receipt. [Receipt Type](#receipt-type) <br/> Default Receipt Format is `TEXT`|
| `format`   | `Format` | 4 chars max    |No| Format of the receipt. [Receipt Format](#receipt-format)   |

Example:
`OtherParams...&receipts.MERCHANT.content=contentHere_in_Base64_Encoding&receipts.MERCHANT.format=TEXT&receipts.CLIENT.content=contentHere_in_Base64_Encoding&receipts.CLIENT.format=TEXT&...OtherParams`
Note: All content for the Receipt is sent `Base64` encoded.

- #### Receipt Type
| Parameter  | Type        | Required  | Description        |
|:-----------|:-----|:--------|:--------------------|
| `MERCHANT` |`String`   |No| Merchant receipt.|
| `CLIENT`   |`String`   |No| Client receipt.|

- #### Receipt Format
| Parameter | Type        | Required  | Description                   |
|:----------|:-----|:--------|:------------------------------|
| `TEXT`    |`String`   |No| Text Format.                  |

## Transaction Response Example

### Successful
Note: UTF-8 encoding is missing just to have it more clear what is it when reading <br/>
`myAppScheme://myAppHost/myPathPattern?state=SUCCESSFUL&resultCode=0&resultCodeDescription=Transaction approved&amount=15.00&terminalId=3000000&globalId=30000000-3946-20241121155710-99999999998-672900&transactionTime=2024-09-21T14:57:10Z&acquirerId=99999999998&cardNumber=XXXXXXXXXXXX0000&brand=VisaElecCtless&merchantReference=Merchant123&invoiceReference=Invoice123&reserveReference=622900&sequenceCount=3946&cardAppId=A0000000052010&paymentEntryMethod=CTLS&receipts.MERCHANT.receiptType=MERCHANT&receipts.MERCHANT.receiptFormat=TEXT&receipts.MERCHANT.content=contentHere_in_Base64_Encoding&receipts.CLIENT.receiptType=CLIENT&receipts.CLIENT.receiptFormat=TEXT&receipts.CLIENT.contentcontentHere_in_Base64_Encoding&extra_arg1=Keyboard&extra_arg2=Printer`

### Failed
Note: UTF-8 encoding is missing just to have it more clear what is it when reading <br/>
`myAppScheme://myAppHost/myPathPattern?state=FAILED&resultCode=TRM.PT.0002&resultCodeDescription=Abort&amount=145.40&terminalId=31901296&merchantReference=Merchant123&invoiceReference=Invoice123&extra_arg1=My extra argument&extra_arg2=Your extra argument`
### Other Transaction Response Errors
Note: UTF-8 encoding is missing just to have it more clear what is it when reading <br/>
`myAppScheme://myAppHost?state=FAILED&resultCode=DL.REQUEST_ERROR.0001&resultCodeDescription=Missing or invalid transaction type`


##### Error code examples

| Error Code               | Description                                                        |
|:-------------------------|:-------------------------------------------------------------------|
| `DL.REQUEST_ERROR.0001`  | Invalid total amount for line item at index                        |
| `TRM.PT.0002 `           | Abort.                                                             |
| `VCS.ERR.0038`           | Amount to commit is higher than the authorized amount of original. |


This link provides more error codes possibilities [ERROR_CODES](https://lti.docs.wallee.com/lti_2.48/index.html#errorcodes)


## Important Note
The payment application validates the input parameters according to the content (length, chars etc.) and will fail the transaction when the input does not correspond to this specification. 

### Deep link tutorial 
[STEP BY STEP TUTORIAL](WALLEE_DEEP_LINK_TUTORIAL.md)
