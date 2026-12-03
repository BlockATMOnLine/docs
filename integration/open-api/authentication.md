# 签名认证

BlockATM Open API 使用 API Key 识别调用方。部分接口还需要 HMAC-SHA256 请求签名。

## 认证参数

| Header | 说明 | 必填 |
|--------|------|------|
| BlockATM-API-Key | API 密钥 | 需要认证的接口必填 |
| BlockATM-Request-Time | 请求时间戳（Unix 毫秒） | 签名接口必填 |
| BlockATM-Signature-V2 | HMAC-SHA256 签名（小写十六进制） | 签名接口必填 |
| BlockATM-Rec_Window | 请求有效时间窗口（毫秒） | 否 |

{% hint style="info" %}
**获取密钥**：

- 收款、收银台相关接口：管理后台「收银台」→「集成」
- 付币接口：管理后台「付币合约」→「集成」。付币合约由该 API Key 识别，请求里不要再传合约 ID
{% endhint %}

## 哪些接口需要签名

| 接口 | 认证方式 |
|------|----------|
| `GET /admin/api/v2/pub/allNetworks` | 公开，无需 API Key |
| `GET /admin/api/v2/pub/symbolList` | 公开，无需 API Key |
| `GET /admin/api/v2/pub/cashier/info` | 只需 API Key |
| `GET /order/api/v2/payorder/detail` | 只需 API Key |
| `POST /order/api/v2/payout/order` | API Key + HMAC 签名 |
| `GET /order/api/v2/payout/detail` | API Key + HMAC 签名 |

签名接口必须同时传 `BlockATM-Request-Time` 和 `BlockATM-Signature-V2`。

## 签名算法

对待签名字符串做 HMAC-SHA256，结果为 **小写十六进制**。不要对参数值做 URL 编码。

### POST 请求（JSON Body）

1. 解析 JSON。`null` 字段跳过。
2. 按 key 的 ASCII 升序拼接为 `key=value`，用 `&` 连接。当前 Open API 请求体都是一层字段。
3. 末尾拼接 `&time=` + `BlockATM-Request-Time`。若没有任何参数，则签名串为 `time={timestamp}`。

**示例请求体：**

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

**待签名字符串（`remark` 为 null，跳过）：**

```
amount=100.5&bizOrderNo=BIZ_20250401_001&custNo=CUST_001&symbol=USDT&toAddress=TR7NHqjeK692FJNHQpJd7cY8x&time=1742723373000
```

### GET 请求（Query）

使用 query 的 `key=value` 拼接，再追加 `&time=`。

`GET /order/api/v2/payout/detail?bizOrderNo=BIZ_20250401_001` 的待签名字符串：

```
bizOrderNo=BIZ_20250401_001&time=1742723373000
```

### 计算 HMAC-SHA256

```
HMAC-SHA256(secretKey, payload) → 小写 hex
```

## 时间窗

| 要求 | 说明 |
|------|------|
| 时间戳格式 | Unix 毫秒 |
| 默认有效期 | **5000 毫秒** |
| Rec_Window | 仅当值 **大于 5000** 时才会扩大窗口，小于等于 5000 仍按 5000 |

过期时返回 `API_000001`。

## 多语言示例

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
不要使用 `urllib.parse.urlencode` 或 `http_build_query`。它们会对 `=`、`&`、空格等做 URL 编码，导致签名校验失败。
{% endhint %}

## 签名失败常见原因

- 参数未按 ASCII 升序拼接
- 对 value 做了 URL 编码
- 把 `null` 字段拼进去了
- 时间戳不是毫秒，或超出 5000ms 默认窗口且未传更大的 `BlockATM-Rec_Window`
- Secret Key 不正确，或用了收银台 Key 去签付币接口
- GET 查询付币时未把 `bizOrderNo` 作为签名参数
