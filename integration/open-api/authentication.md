# Signature Authentication

BlockATM Open API identifies the caller with an API Key. Some endpoints also require an HMAC-SHA256 request signature.

## Authentication Parameters

| Header | Description | Required |
|--------|------|------|
| BlockATM-API-Key | API Key | Required for authenticated APIs |
| BlockATM-Request-Time | Request timestamp (Unix milliseconds) | Required for signed APIs |
| BlockATM-Signature-V2 | HMAC-SHA256 signature (lowercase hex) | Required for signed APIs |
| BlockATM-Rec_Window | Request validity window (milliseconds) | No |

{% hint style="info" %}
**Get Keys**:

- Collection and cashier APIs: admin dashboard **Cashier → Integration**
- Payout APIs: admin dashboard **Payout Contract → Integration**. The payout contract is identified by this API Key; do not send a contract ID in the request
{% endhint %}

## Which APIs Require Signature

| API | Auth |
|------|----------|
| `GET /admin/api/v2/pub/allNetworks` | Public, no API Key |
| `GET /admin/api/v2/pub/symbolList` | Public, no API Key |
| `GET /admin/api/v2/pub/cashier/info` | API Key only |
| `GET /order/api/v2/payorder/detail` | API Key only |
| `POST /order/api/v2/payout/order` | API Key + HMAC |
| `GET /order/api/v2/payout/detail` | API Key + HMAC |

Signed APIs must send both `BlockATM-Request-Time` and `BlockATM-Signature-V2`.

## Signature Algorithm

HMAC-SHA256 over the canonical string. Output is **lowercase hex**. Do **not** URL-encode parameter values.

### POST (JSON Body)

1. Parse JSON. Skip `null` fields.
2. Sort keys by ASCII and join as `key=value` with `&`. Current Open API bodies are flat.
3. Append `&time=` + `BlockATM-Request-Time`. If there are no params, the string is `time={timestamp}`.

**Example body:**

```json
{
  "custNo": "CUST_001",
  "bizOrderNo": "BIZ_20250401_001",
  "toAddress": "TR7NHqjeK692FJNHQpJd7cY8x",
  "symbol": "USDT",
  "amount": 100.5,
  "remark": null
}
```

**String to sign (`remark` skipped):**

```
amount=100.5&bizOrderNo=BIZ_20250401_001&custNo=CUST_001&symbol=USDT&toAddress=TR7NHqjeK692FJNHQpJd7cY8x&time=1742723373000
```

### GET (Query)

Use query `key=value` pairs, then append `&time=`.

For `GET /order/api/v2/payout/detail?bizOrderNo=BIZ_20250401_001`:

```
bizOrderNo=BIZ_20250401_001&time=1742723373000
```

### HMAC-SHA256

```
HMAC-SHA256(secretKey, payload) → lowercase hex
```

## Time Window

| Requirement | Description |
|------|------|
| Timestamp format | Unix milliseconds |
| Default validity | **5000 ms** |
| Rec_Window | Applied only when the value is **greater than 5000**; otherwise 5000 is used |

Expired requests return `API_000001`.

## Multi-language Examples

{% tabs %}
{% tab title="Java" %}
```java
import javax.crypto.Mac;
import javax.crypto.spec.SecretKeySpec;
import java.nio.charset.StandardCharsets;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.TreeMap;

public class BlockATMSigner {

    public static String generateSignature(Map<String, String> params, long timestamp, String secretKey)
            throws Exception {
        Map<String, String> sorted = new TreeMap<>();
        if (params != null) {
            for (Map.Entry<String, String> e : params.entrySet()) {
                if (e.getValue() != null && !e.getValue().isEmpty() && !"null".equals(e.getValue())) {
                    sorted.put(e.getKey(), e.getValue());
                }
            }
        }
        List<String> parts = new ArrayList<>();
        for (Map.Entry<String, String> e : sorted.entrySet()) {
            parts.add(e.getKey() + "=" + e.getValue());
        }
        String payload = parts.isEmpty()
                ? "time=" + timestamp
                : String.join("&", parts) + "&time=" + timestamp;

        Mac mac = Mac.getInstance("HmacSHA256");
        mac.init(new SecretKeySpec(secretKey.getBytes(StandardCharsets.UTF_8), "HmacSHA256"));
        byte[] hash = mac.doFinal(payload.getBytes(StandardCharsets.UTF_8));
        StringBuilder hex = new StringBuilder();
        for (byte b : hash) {
            hex.append(String.format("%02x", b));
        }
        return hex.toString();
    }
}
```
{% endtab %}

{% tab title="Python" %}
```python
import hmac
import hashlib

def generate_signature(params: dict, timestamp: int, secret_key: str) -> str:
    items = []
    for key in sorted(params.keys()):
        value = params[key]
        if value is None or value == "" or value == "null":
            continue
        items.append(f"{key}={value}")
    payload = "&".join(items)
    payload = f"{payload}&time={timestamp}" if payload else f"time={timestamp}"
    return hmac.new(
        secret_key.encode("utf-8"),
        payload.encode("utf-8"),
        hashlib.sha256,
    ).hexdigest()
```
{% endtab %}

{% tab title="Go" %}
```go
package main

import (
    "crypto/hmac"
    "crypto/sha256"
    "encoding/hex"
    "fmt"
    "sort"
    "strings"
)

func generateSignature(params map[string]string, timestamp int64, secretKey string) string {
    keys := make([]string, 0, len(params))
    for k, v := range params {
        if v == "" || v == "null" {
            continue
        }
        keys = append(keys, k)
    }
    sort.Strings(keys)

    var parts []string
    for _, k := range keys {
        parts = append(parts, fmt.Sprintf("%s=%s", k, params[k]))
    }
    payload := strings.Join(parts, "&")
    if payload == "" {
        payload = fmt.Sprintf("time=%d", timestamp)
    } else {
        payload = fmt.Sprintf("%s&time=%d", payload, timestamp)
    }

    h := hmac.New(sha256.New, []byte(secretKey))
    h.Write([]byte(payload))
    return hex.EncodeToString(h.Sum(nil))
}
```
{% endtab %}

{% tab title="PHP" %}
```php
function generateSignature(array $params, int $timestamp, string $secretKey): string {
    ksort($params);
    $parts = [];
    foreach ($params as $key => $value) {
        if ($value === null || $value === '' || $value === 'null') {
            continue;
        }
        $parts[] = $key . '=' . $value;
    }
    $payload = implode('&', $parts);
    $payload = $payload === '' ? 'time=' . $timestamp : $payload . '&time=' . $timestamp;
    return hash_hmac('sha256', $payload, $secretKey);
}
```
{% endtab %}
{% endtabs %}

{% hint style="danger" %}
Do not use `urllib.parse.urlencode` or `http_build_query`. They URL-encode values and the signature will not match.
{% endhint %}

## Common Signature Failures

- Keys not sorted by ASCII
- Values were URL-encoded
- `null` fields were included
- Timestamp is not milliseconds, or it exceeded the 5000 ms window without a larger `BlockATM-Rec_Window`
- Wrong Secret Key, or a cashier key was used to sign a payout API
- GET payout detail did not include `bizOrderNo` in the signed string
