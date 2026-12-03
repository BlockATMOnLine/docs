# 签名验证

BlockATM Webhook 使用与 Open API 相同的 HMAC-SHA256 规则校验请求真实性。

## 请求头

| Header | 说明 |
|--------|------|
| BlockATM-Signature-V2 | HMAC-SHA256 签名（小写十六进制） |
| BlockATM-Request-Time | 请求时间戳（毫秒） |
| BlockATM-Event | 事件类型，见下表 |

事件类型从 **请求头** `BlockATM-Event` 读取，不在 JSON body 里。

| BlockATM-Event | 说明 |
|----------------|------|
| Payment | 收币 |
| Qr-Payment | 扫码收币 |
| Payout | 付币 |
| Qr-Payout | 扫码付币 |
| Redeem | 赎回 |

## 验签步骤

**不要**对原始 JSON 字符串直接做 HMAC。平台签名时先把 body 对象按字段排序，再拼时间戳。

1. 解析 JSON body。跳过 `null` 字段。
2. 按 key 的 ASCII 升序拼接为 `key=value`，用 `&` 连接。不要 URL 编码。
3. 末尾拼接 `&time=` + `BlockATM-Request-Time`。
4. 使用 Webhook Secret 计算 HMAC-SHA256，结果为小写 hex。
5. 与 `BlockATM-Signature-V2` 做恒定时间比较。

算法与 [Open API 签名认证](../open-api/authentication.md) 一致。

商户侧可自行校验时间窗（例如 5 分钟），用于防重放。

## 完整示例

{% tabs %}
{% tab title="Python" %}
```python
import hmac
import hashlib
import json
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
不要使用 `payload + "&time=" + timestamp` 对原始 body 验签，也不要使用 `urlencode` / `http_build_query`。
{% endhint %}

## 安全建议

### 1. 始终验证签名

使用恒定时间比较（如 `hmac.compare_digest`），避免时序攻击。

### 2. 使用 HTTPS

生产环境 Webhook URL 必须是 HTTPS。

### 3. 幂等处理

同一订单可能因重试收到多次通知。用 `orderNo`（收币）或 `bizOrderNo`（付币）做幂等。

### 4. 重试机制

投递失败（非 HTTP 200）后，通知会进入重试队列，由定时任务再次发送，默认最多 **6** 次。请保证处理逻辑幂等。不要依赖固定的 1 分钟 / 5 分钟间隔。

### 5. 快速响应

验签通过后尽快返回 HTTP 200，业务逻辑放到异步任务中，避免处理过久导致重复投递。

签名验证失败返回 401；若业务上确定无需再投递（例如订单已处理），返回 200，不要返回 4xx/5xx 以免持续重试。
