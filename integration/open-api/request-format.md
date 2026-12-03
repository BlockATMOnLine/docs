# Request Format

BlockATM Open API request and response format.

## Request Format

### Base URL

| Environment | URL |
|------|-----|
| Production | `https://open.blockatm.net` |
| Test | `https://test-open.blockatm.net` |

### Headers

| Header | Description | Example |
|--------|------|------|
| Content-Type | Required for JSON bodies | application/json |
| BlockATM-API-Key | API Key | From admin dashboard |
| BlockATM-Request-Time | Request timestamp (ms) | 1742725435000 |
| BlockATM-Signature-V2 | HMAC-SHA256 signature | abc123... |
| BlockATM-Rec_Window | Validity window (ms) | 30000 |

Not every API needs signature headers. Public config APIs need no API Key; collection query and cashier info need API Key only; payout create and payout detail require HMAC. See [Signature Authentication](authentication.md).

`BlockATM-Rec_Window` is checked against a **5000 ms** default. The header enlarges the window only when its value is greater than 5000.

### Request Body

POST uses JSON. Create-payout example:

```json
{
  "custNo": "CUST_001",
  "bizOrderNo": "BIZ_20250401_001",
  "toAddress": "TR7NHqjeK692FJNHQpJd7cY8x",
  "symbol": "USDT",
  "amount": 100.50
}
```

GET APIs use query parameters, for example:

```
GET /order/api/v2/payorder/detail?orderNo=ORDER_20250401_001
GET /order/api/v2/payout/detail?bizOrderNo=BIZ_20250401_001
```

## Response Format

### Success Response

```json
{
  "code": "200",
  "message": "请求成功",
  "trace": "",
  "data": {
    "bizOrderNo": "BIZ_20250401_001",
    "status": "SUCCESS"
  }
}
```

### Failure Response

```json
{
  "code": "000101",
  "message": "系统异常",
  "trace": "",
  "data": null
}
```

Signature failures return codes such as `API_000001` (expired), `API_000005` (API Key not found), and `API_000006` (bad signature).

## Response Parameters

| Parameter | Type | Description |
|------|------|------|
| code | String | Status code, `200` means success |
| message | String | Message |
| data | Object | Business data, may be `null` |
| trace | String | Trace ID |

## Common Status Codes

| code | Description |
|------|------|
| 200 | Success |
| 000101 | System error |
| 000102 | Invalid parameter type |
| 000103 | Missing required parameter |
| 000105 | Invalid request |
| 000106 | Duplicate request |
| 000112 | API Key required |
| 000201 | Data already exists |
| 000202 | Data does not exist |
| 000204 | Invalid status |
| API_000001 | Request expired |
| API_000006 | Signature error |

[View complete error codes →](error-codes.md)
