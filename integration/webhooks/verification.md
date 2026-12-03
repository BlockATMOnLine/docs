# Signature Verification

BlockATM webhooks use the same HMAC-SHA256 rules as the Open API.

## Request Headers

| Header | Description |
|--------|------|
| BlockATM-Signature-V2 | HMAC-SHA256 signature (lowercase hex) |
| BlockATM-Request-Time | Request timestamp (milliseconds) |
| BlockATM-Event | Event type, see table below |

Read the event from the **`BlockATM-Event` header**, not from the JSON body.

| BlockATM-Event | Description |
|----------------|------|
| Payment | Collection |
| Qr-Payment | QR collection |
| Payout | Payout |
| Qr-Payout | QR payout |
| Redeem | Redeem |

## Verification Steps

Do **not** HMAC the raw JSON string. The platform sorts body fields, then appends the timestamp.

1. Parse the JSON body. Skip `null` fields.
2. Sort keys by ASCII and join as `key=value` with `&`. Do not URL-encode.
3. Append `&time=` + `BlockATM-Request-Time`.
4. HMAC-SHA256 with the webhook secret; output lowercase hex.
5. Compare with `BlockATM-Signature-V2` using a constant-time compare.

This matches [Open API signature authentication](../open-api/authentication.md).

You may also reject old timestamps (for example a 5-minute window) to reduce replay risk.

## Complete Example

{% tabs %}
{% tab title="Python" %}
```python
import hmac
import hashlib
import time

WEBHOOK_SECRET = "your_webhook_secret"

def canonical_string(data: dict) -> str:
    parts = []
    for key in sorted(data.keys()):
        value = data[key]
        if value is None:
            continue
        if isinstance(value, bool):
            parts.append(f"{key}={str(value).lower()}")
        else:
            parts.append(f"{key}={value}")
    return "&".join(parts)

def verify_webhook(request):
    signature = request.headers.get("BlockATM-Signature-V2")
    timestamp = request.headers.get("BlockATM-Request-Time")
    event = request.headers.get("BlockATM-Event")

    current_time = int(time.time() * 1000)
    if abs(current_time - int(timestamp)) > 300000:
        return False, "Timestamp expired"

    data = request.get_json(force=True)
    payload = canonical_string(data)
    message = f"{payload}&time={timestamp}" if payload else f"time={timestamp}"
    expected_sig = hmac.new(
        WEBHOOK_SECRET.encode("utf-8"),
        message.encode("utf-8"),
        hashlib.sha256,
    ).hexdigest()

    if not hmac.compare_digest(expected_sig, signature):
        return False, "Invalid signature"
    return True, event
```
{% endtab %}

{% tab title="Java" %}
```java
import javax.crypto.Mac;
import javax.crypto.spec.SecretKeySpec;
import java.nio.charset.StandardCharsets;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.TreeMap;

public class WebhookVerifier {

    public static String canonicalString(Map<String, Object> data) {
        Map<String, Object> sorted = new TreeMap<>();
        if (data != null) {
            for (Map.Entry<String, Object> e : data.entrySet()) {
                if (e.getValue() != null) {
                    sorted.put(e.getKey(), e.getValue());
                }
            }
        }
        List<String> parts = new ArrayList<>();
        for (Map.Entry<String, Object> e : sorted.entrySet()) {
            parts.add(e.getKey() + "=" + e.getValue());
        }
        return String.join("&", parts);
    }

    public static boolean verify(Map<String, Object> body, String timestamp, String signature, String secret)
            throws Exception {
        String payload = canonicalString(body);
        String message = payload.isEmpty() ? "time=" + timestamp : payload + "&time=" + timestamp;
        Mac mac = Mac.getInstance("HmacSHA256");
        mac.init(new SecretKeySpec(secret.getBytes(StandardCharsets.UTF_8), "HmacSHA256"));
        byte[] hash = mac.doFinal(message.getBytes(StandardCharsets.UTF_8));
        StringBuilder expected = new StringBuilder();
        for (byte b : hash) {
            expected.append(String.format("%02x", b));
        }
        return expected.toString().equals(signature);
    }
}
```
{% endtab %}
{% endtabs %}

{% hint style="danger" %}
Do not verify with `payload + "&time=" + timestamp` on the raw body. Do not use `urlencode` or `http_build_query`.
{% endhint %}

## Security Notes

### 1. Always verify the signature

Use a constant-time compare such as `hmac.compare_digest`.

### 2. Use HTTPS

Production webhook URLs must be HTTPS.

### 3. Idempotent handling

The same order may be delivered more than once. Use `orderNo` (collection) or `bizOrderNo` (payout) as the idempotency key.

### 4. Retry

Failed deliveries (non-HTTP 200) go to a retry queue and are sent again by a scheduled job, up to **6** times by default. Keep handlers idempotent. Do not assume a fixed 1-minute / 5-minute interval.

### 5. Respond quickly

Return HTTP 200 soon after verification and process business logic asynchronously.

Return 401 when signature verification fails. If the event should not be retried (already processed), return 200 instead of 4xx/5xx.
