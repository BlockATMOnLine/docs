# Three-Step Integration

This guide helps you complete Widget SDK integration in 30 minutes.

## Overview

Widget SDK is the fastest way to integrate BlockATM. You can embed a cryptocurrency cashier in your website or application in just three steps:

1. Import SDK script
2. Add cashier container
3. Initialize SDK

## Integration Flowchart

The following diagram shows the complete integration process:

## Step 1: Import SDK

Import BlockATM SDK in your HTML page:

{% tabs %}
{% tab title="Production" %}
```html
<script
  src="https://pay.blockatm.net/libs/v2/BlockATM.2.0.1.umd.js?apiKey=YOUR_API_KEY"
  integrity="sha384-rw/J3AcCZVpJqLTpVmiqGndGhsU1GWF/V/9f1OW0wgNJMG/c/dwWuSr4D0x3+NfR"
  crossorigin="anonymous"
></script>
```
{% endtab %}

{% tab title="Test" %}
```html
<script
  src="https://test-pay.blockatm.net/libs/v2/BlockATM.2.0.1.umd.js?apiKey=YOUR_API_KEY"
  integrity="sha384-rw/J3AcCZVpJqLTpVmiqGndGhsU1GWF/V/9f1OW0wgNJMG/c/dwWuSr4D0x3+NfR"
  crossorigin="anonymous"
></script>
```
{% endtab %}
{% endtabs %}

{% hint style="info" %}
- `integrity` verifies that the SDK file has not been tampered with. If verification fails, the browser refuses to execute the script. Always use it together with `crossorigin="anonymous"`.
- `2.0.1` is a fixed version. After publish, the file content is not overwritten. When upgrading later, update both the SDK URL and the matching `integrity` value. Replacing `apiKey` does not affect integrity verification.
- The previous URL `/libs/v2/BlockATM.umd.js` remains available, but its content may change with upgrades. Do not configure a fixed `integrity` value for that URL.
{% endhint %}

## Step 2: Add Container

Add a container element on the page where the cashier will be displayed:

```html
<div id="blockatm-container"></div>
```

{% hint style="info" %}
**Container Style**: It is recommended to set appropriate height and width for the container to accommodate the cashier interface.
{% endhint %}

## Step 3: Initialize

Initialize SDK in your application code:

```javascript
window.BlockATM.init(
  document.getElementById('blockatm-container'),
  {
    cashierId: 'YOUR_CASHIER_ID',
    orderNo: 'ORDER_' + Date.now(),
    amount: '100',
    symbol: 'USDT',
    chainId: 'TRON',
    callback: function(result) {
      if (result.type === 'finish') {
        console.log('Payment successful!', result.data);
      }
    }
  }
);
```

## Get API Key

You can get API Key in BlockATM admin dashboard:

1. Login to BlockATM admin dashboard
2. Go to "Cashier" → "Integration"

{% hint style="info" %}
**Integration Info**: On the integration page, you can get cashier ID and API key.
{% endhint %}

## Complete Example

```html
<!DOCTYPE html>
<html>
<head>
  <title>BlockATM Integration Example</title>
  <style>
    #blockatm-container {
      min-height: 400px;
      width: 100%;
      max-width: 500px;
    }
  </style>
</head>
<body>
  <h1>Cryptocurrency Payment</h1>

  <div id="blockatm-container"></div>

  <script
    src="https://pay.blockatm.net/libs/v2/BlockATM.2.0.1.umd.js?apiKey=YOUR_API_KEY"
    integrity="sha384-rw/J3AcCZVpJqLTpVmiqGndGhsU1GWF/V/9f1OW0wgNJMG/c/dwWuSr4D0x3+NfR"
    crossorigin="anonymous"
  ></script>

  <script>
    window.BlockATM.init(
      document.getElementById('blockatm-container'),
      {
        cashierId: 'YOUR_CASHIER_ID',
        orderNo: 'ORDER_' + Date.now(),
        amount: '100',
        symbol: 'USDT',
        chainId: 'TRON',
        lang: 'en-US',
        callback: function(result) {
          if (result.type === 'finish') {
            console.log('Payment successful!', result.data);
          } else if (result.type === 'cancel') {
            console.log('User cancelled');
          }
        }
      }
    );
  </script>
</body>
</html>
```

## Next Steps

* [View complete parameter description →](parameters.md)
* [View API documentation →](../open-api/)
* [View Webhook configuration →](../webhooks/)
