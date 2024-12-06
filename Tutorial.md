# Wallee Paydroid VSD Deep Link Implementation Tutorial

This guide provides step-by-step instructions for implementing Wallee Paydroid VSD deep link requests in your Android application. It supports transaction types like `PURCHASE`, `CREDIT`, `RESERVATION`, and more.

---

## Prerequisites

Before starting, ensure you have:

- Access to your Android project.
- Familiarity with Android [IntentFilter](https://developer.android.com/guide/components/intents-filters) and Manifest configuration.
- A basic understanding of URL encoding and scheme-host structures.
- A base understanding of android [Deep Links](https://developer.android.com/training/app-links/deep-linking)

## Step 1: Kiosk mode

For merchants who want to limit device access to their application only, there is a possibility to configure device to such setting. 
The merchant application would require to define additional parameters in the `AndroidManifest.xml` file.
Action is:
```XML
<action android:name="com.wallee.android.DEEP_LINK_APPLICATION" />
```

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

## Step 2: Set Scheme and Host to receiving transaction response from Wallee Paydroid VSD

Define the scheme and host in the AndroidManifest.xml file for the activity that expects the transaction result (OK/NOK). For Wallee Paydroid VSD, configure the following intent filter in the corresponding activity:

```XML
<activity
    android:name=".DeepLinkResponse"
    android:exported="true">
    <intent-filter android:label="WalleeDeepLink">
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        
        <!--callback values--> 
        <data
            android:host="v1" 
            android:scheme="link" 
            android:pathPattern="/response"/>
    </intent-filter>
</activity>
```


## Step 3: Create a Wallee Deep Link Request

A Wallee deep link request consists of four components:  Scheme, Host, [transaction request parameters](README.md#transaction-request) and [callback](README.md#callback).  

1 - <strong>Scheme:</strong> `wallee` <br/>
2 - <strong>Host for Transaction:</strong> `v1/transaction` <br/>
3 - <strong>Transaction Request Parameters:</strong> These are URL-encoded parameters that define the transaction details. You will include details like currency, merchant reference, items in the transaction etc...<br/>`?currencyCode=CHF&transactionTypeDeepLink=PURCHASE&merchantReference=Merchant123.....` <br/>
4 - <strong>Callback:</strong> URL-encoded base the on the host, scheme and pathPattern defined in your manifest the response will be sent to a specified callback. Append additional arguments to the path as needed.<br/> `&callback=link://v1/response?extra_arg1=Keyboard&extra_arg2=Printers`.<br/>


### Here are examples of how the Request Components should look like:


#### PURCHASE 

Decoded version:

`wallee://v1/transaction?currencyCode=CHF&transactionTypeDeepLink=PURCHASE&merchantReference=Merchant123&invoiceMerchantReference=Invoice123&lineItems[0]
.name=Terminal&lineItems[0].type=PRODUCT&lineItems[0].quantity=1.0&lineItems[0].totalAmountIncludingTax=10.00&callback=link://v1/response?extra_arg1=Keyboard&extra_arg2=Printers`

Encoded version:

`wallee://v1/transaction?Y3VycmVuY3lDb2RlPUNIRiZ0cmFuc2FjdGlvblR5cGVEZWVwTGluaz1QVVJDSEFTRSZtZXJjaGFudFJlZmVyZW5jZT1NZXJjaGFudDEyMyZpbnZvaWNlTWVyY2hhbnRSZWZlcmVuY2U9SW52b2ljZTEyMyZsaW5lSXRlbXNbMF0ubmFtZT1UZXJtaW5hbCZsaW5lSXRlbXNbMF0udHlwZT1QUk9EVUNUJmxpbmVJdGVtc1swXS5xdWFudGl0eT0xLjAmbGluZUl0ZW1zWzBdLnRvdGFsQW1vdW50SW5jbHVkaW5nVGF4PTEwLjAwJmNhbGxiYWNrPWxpbms6Ly92MS9yZXNwb25zZT9leHRyYV9hcmcxPUtleWJvYXJkJmV4dHJhX2FyZzI9UHJpbnRlcnM=`


#### CREDIT

Decoded version:

`wallee://v1/transaction?currencyCode=CHF&transactionTypeDeepLink=CREDIT&merchantReference=Merchant123&invoiceMerchantReference=Invoice123&lineItems[0]
.name=Terminal&lineItems[0].type=PRODUCT&lineItems[0].quantity=1.0&lineItems[0].totalAmountIncludingTax=10.00&lineItems[1].name=Terminal&lineItems[1]
.type=PRODUCT&lineItems[1].quantity=1.0&lineItems[1].totalAmountIncludingTax=5.00&callback=link://v1/response?extra_arg1=Keyboard&extra_arg2=Printers`

Encoded version:

`wallee://v1/transaction?Y3VycmVuY3lDb2RlPUNIRiZ0cmFuc2FjdGlvblR5cGVEZWVwTGluaz1DUkVESVQmbWVyY2hhbnRSZWZlcmVuY2U9TWVyY2hhbnQxMjMmaW52b2ljZU1lcmNoYW50UmVmZXJlbmNlPUludm9pY2UxMjMmbGluZUl0ZW1zWzBdLm5hbWU9VGVybWluYWwmbGluZUl0ZW1zWzBdLnR5cGU9UFJPRFVDVCZsaW5lSXRlbXNbMF0ucXVhbnRpdHk9MS4wJmxpbmVJdGVtc1swXS50b3RhbEFtb3VudEluY2x1ZGluZ1RheD0xMC4wMCZsaW5lSXRlbXNbMV0ubmFtZT1UZXJtaW5hbCZsaW5lSXRlbXNbMV0udHlwZT1QUk9EVUNUJmxpbmVJdGVtc1sxXS5xdWFudGl0eT0xLjAmbGluZUl0ZW1zWzFdLnRvdGFsQW1vdW50SW5jbHVkaW5nVGF4PTUuMDAmY2FsbGJhY2s9bGluazovL3YxL3Jlc3BvbnNlP2V4dHJhX2FyZzE9S2V5Ym9hcmQmZXh0cmFfYXJnMj1QcmludGVycw==`


#### RESERVATION

Decoded version:

`wallee://v1/transaction?currencyCode=CHF&transactionTypeDeepLink=RESERVATION&merchantReference=Merchant123&invoiceMerchantReference=Invoice123&lineItems[0].
name=Terminal&lineItems[0].type=PRODUCT&lineItems[0].quantity=1.0&lineItems[0].totalAmountIncludingTax=10.00&callback=link://v1/response?extra_arg1=Keyboard&extra_arg2=Printers`

Encoded version:

`wallee://v1/transaction?Y3VycmVuY3lDb2RlPUNIRiZ0cmFuc2FjdGlvblR5cGVEZWVwTGluaz1SRVNFUlZBVElPTiZtZXJjaGFudFJlZmVyZW5jZT1NZXJjaGFudDEyMyZpbnZvaWNlTWVyY2hhbnRSZWZlcmVuY2U9SW52b2ljZTEyMyZsaW5lSXRlbXNbMF0ubmFtZT1UZXJtaW5hbCZsaW5lSXRlbXNbMF0udHlwZT1QUk9EVUNUJmxpbmVJdGVtc1swXS5xdWFudGl0eT0xLjAmbGluZUl0ZW1zWzBdLnRvdGFsQW1vdW50SW5jbHVkaW5nVGF4PTEwLjAwJmNhbGxiYWNrPWxpbms6Ly92MS9yZXNwb25zZT9leHRyYV9hcmcxPUtleWJv`


#### RESERVATION_ADJ

Decoded version:

`wallee://v1/transaction?currencyCode=CHF&transactionTypeDeepLink=RESERVATION_ADJ&reserveReference=654389&merchantReference=Merchant123
&invoiceMerchantReference=Invoice123&lineItems[0].name=Terminal&lineItems[0].type=PRODUCT&lineItems[0].quantity=1.0&lineItems[0].totalAmountIncludingTax=10.00
&callback=link://v1/response?extra_arg1=Keyboard&extra_arg2=Printers`

Encoded version:

`wallee://v1/transaction?Y3VycmVuY3lDb2RlPUNIRiZ0cmFuc2FjdGlvblR5cGVEZWVwTGluaz1SRVNFUlZBVElPTl9BREomcmVzZXJ2ZVJlZmVyZW5jZT02NTQzODkmbWVyY2hhbnRSZWZlcmVuY2U9TWVyY2hhbnQxMjMmaW52b2ljZU1lcmNoYW50UmVmZXJlbmNlPUludm9pY2UxMjMmbGluZUl0ZW1zWzBdLm5hbWU9VGVybWluYWwmbGluZUl0ZW1zWzBdLnR5cGU9UFJPRFVDVCZsaW5lSXRlbXNbMF0ucXVhbnRpdHk9MS4wJmxpbmVJdGVtc1swXS50b3RhbEFtb3VudEluY2x1ZGluZ1RheD0xMC4wMCZjYWxsYmFjaz1saW5rOi8vdjEvcmVzcG9uc2U/ZXh0cmFfYXJnMT1LZXlib2FyZCZleHRyYV9hcmcyPVByaW50ZXJz`


#### PURCHASE_RESERVATION

Decoded version:

`wallee://v1/transaction?currencyCode=CHF&transactionTypeDeepLink=PURCHASE_RESERVATION&reserveReference=877654&lineItems[0].name=Terminal&lineItems[0].type=PRODUCT
&lineItems[0].quantity=1.0&lineItems[0].totalAmountIncludingTax=10.00&callback=link://v1/response?extra_arg1=Keyboard&extra_arg2=Printers`

Encoded version:

`wallee://v1/transaction?Y3VycmVuY3lDb2RlPUNIRiZ0cmFuc2FjdGlvblR5cGVEZWVwTGluaz1QVVJDSEFTRV9SRVNFUlZBVElPTiZyZXNlcnZlUmVmZXJlbmNlPTg3NzY1NCZsaW5lSXRlbXNbMF0ubmFtZT1UZXJtaW5hbCZsaW5lSXRlbXNbMF0udHlwZT1QUk9EVUNUJmxpbmVJdGVtc1swXS5xdWFudGl0eT0xLjAmbGluZUl0ZW1zWzBdLnRvdGFsQW1vdW50SW5jbHVkaW5nVGF4PTEwLjAwJmNhbGxiYWNrPWxpbms6Ly92MS9yZXNwb25zZT9leHRyYV9hcmcxPUtleWJvYXJkJmV4dHJhX2FyZzI9UHJpbnRlcnM=`


#### CANCEL_RESERVATION

Decoded version:

`wallee://v1/transaction?transactionTypeDeepLink=CANCEL_RESERVATION&acquirerId=99999999998&reserveReference=987654&callback=link://v1/response?extra_arg1=Keyboard&extra_arg2=Printers`

Encoded version:

`wallee://v1/transaction?dHJhbnNhY3Rpb25UeXBlRGVlcExpbms9Q0FOQ0VMX1JFU0VSVkFUSU9OJmFjcXVpcmVySWQ9OTk5OTk5OTk5OTgmcmVzZXJ2ZVJlZmVyZW5jZT05ODc2NTQmY2FsbGJhY2s9bGluazovL3YxL3Jlc3BvbnNlP2V4dHJhX2FyZzE9S2V5Ym9hcmQmZXh0cmFfYXJnMj1QcmludGVycw==`


### REQUEST IMPLEMENTATION


#### Code Implementation in Kotlin

Here’s an example of how to construct the deep link URL and start the [Intent](https://developer.android.com/reference/android/content/Intent) perform a transaction request:

```kotlin
val deepLinkUrl = buildString {
    append("wallee://v1/transaction?")
    append("Y3VycmVuY3lDb2RlPUNIRiZ0cmFuc2FjdGlvblR5cGVEZWVwTGluaz1QVVJDSEFTRS")
    append("ZtZXJjaGFudFJlZmVyZW5jZT1NZXJjaGFudDEyMyZpbnZvaWNlTWVyY2hhbnRSZWZlcmVuY2U9SW52b2ljZTEyMy")
    append("ZsaW5lSXRlbXNbMF0ubmFtZT1UZXJtaW5hbCZsaW5lSXRlbXNbMF0udHlwZT1QUk9EVUNUJmxpbmVJdGVtc1swXS5x")
    append("dWFudGl0eT0xLjAmbGluZUl0ZW1zWzBdLnRvdGFsQW1vdW50SW5jbHVkaW5nVGF4PTEwLjAwJmNhbGxiYWNrPWxpbms6")
    append("Ly92MS9yZXNwb25zZT9leHRyYV9hcmcxPUtleWJvYXJkJmV4dHJhX2FyZzI9UHJpbnRlcnM=")
}

val intent = Intent(Intent.ACTION_VIEW, Uri.parse(deepLinkUrl)).apply {
    flags = Intent.FLAG_ACTIVITY_SINGLE_TOP or Intent.FLAG_ACTIVITY_CLEAR_TOP
}
context.startActivity(intent)
```

#### ADB Request

Use [adb](https://developer.android.com/tools/adb) to test your deep link implementation. Run the following command:

```bat
adb shell am start -a android.intent.action.VIEW -d
```

Wallee Deep link request example:

```bat
adb shell am start -a android.intent.action.VIEW -d "wallee://v1/transaction?Y3VycmVuY3lDb2RlPUNIRiZ0cmFuc2FjdGlvblR5cGVEZWVwTGluaz1QVVJDSEFTRSZtZXJjaGFudFJlZmVyZW5jZT1NZXJjaGFudDEyMyZpbnZvaWNlTWVyY2hhbnRSZWZlcmVuY2U9SW52b2ljZTEyMyZsaW5lSXRlbXNbMF0ubmFtZT1UZXJtaW5hbCZsaW5lSXRlbXNbMF0udHlwZT1QUk9EVUNUJmxpbmVJdGVtc1swXS5xdWFudGl0eT0xLjAmbGluZUl0ZW1zWzBdLnRvdGFsQW1vdW50SW5jbHVkaW5nVGF4PTEwLjAwJmNhbGxiYWNrPWxpbms6Ly92MS9yZXNwb25zZT9leHRyYV9hcmcxPUtleWJvYXJkJmV4dHJhX2FyZzI9UHJpbnRlcnM="
```


## Step 4: Handle Deep Link responses 

The deep link responses are sent as Base64-encoded strings to the [callback](#step-2-set-scheme-and-host-to-receiving-transaction-response-from-wallee-paydroid-vsd) activity. Use the following Kotlin example to handle and decode these responses:

Example:

```kotlin

import android.net.Uri
import android.os.Bundle
import android.util.Base64
import android.util.Log
import android.widget.TextView
import androidx.appcompat.app.AppCompatActivity

class DeepLinkResponse : AppCompatActivity() {
    companion object {
        private const val TAG = "DeepLinkResponse"
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_deep_link_response)

        val textViewResult: TextView = findViewById(R.id.textViewResult)

        intent.data?.let { uri ->
            val decodedText = decodeFromBase64(uri.toString())
            textViewResult.text = decodedText?.let { splitParameters(it) } ?: getString(R.string.error_decoding)
        }
    }

    private fun decodeFromBase64(encoded: String): String? {
        return try {
            val uri = Uri.parse(encoded)
            val decodedBytes = Base64.decode(uri.query, Base64.DEFAULT)
            String(decodedBytes)
        } catch (e: IllegalArgumentException) {
            Log.e(TAG, "Invalid Base64 string", e)
            null
        } catch (e: Exception) {
            Log.e(TAG, "Unexpected error while decoding Base64", e)
            null
        }
    }

    private fun splitParameters(input: String): String =
        input.split("&").joinToString(separator = "\n")

}
```



