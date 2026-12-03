# Collection API

Collection API documentation. The cashier is identified by the API Key.

## Query Collection Order

Query collection order details.

### Request

```
GET /order/api/v2/payorder/detail
```

{% hint style="info" %}
Requires an API Key (`BlockATM-API-Key`). HMAC signature is **not** required. You can only query orders under the cashier bound to this key.
{% endhint %}

### Request Parameters

Query parameter:

| Parameter | Type | Required | Description |
|------|------|------|------|
| orderNo | String | Yes | Merchant order number |

### Request Example

```
GET /order/api/v2/payorder/detail?orderNo=ORDER_20250401_001
```

### Response Parameters

`data` fields (null fields may be omitted):

| Parameter | Type | Description |
|------|------|------|
| orderType | Integer | Payment method: 1 wallet connect, 2 QR |
| custNo | String | Customer ID |
| orderNo | String | Merchant order number |
| id | Number | Platform order ID |
| symbol | String | Token symbol |
| amount | String | Paid amount |
| certificateAmount | String | Collateral certificate amount, if any |
| createTime | Number | Order submit time (ms) |
| txId | String | Blockchain transaction hash |
| network | String | Network name |
| chainId | String | Chain ID |
| fromAddress | String | Payer wallet address |
| toAddress | String | Receiving address |
| cashierId | Number | Cashier ID |
| blockTime | Number | On-chain block time (ms) |
| status | String | Order status, see table below |

If the order is not found, `code` is still `"200"` and `data` is `null`.

### Response Example

```json
{
  "code": "200",
  "message": "请求成功",
  "trace": "",
  "data": {
    "orderType": 1,
    "custNo": "CUST_001",
    "orderNo": "ORDER_20250401_001",
    "id": 8210003616,
    "symbol": "USDT",
    "amount": "100.50",
    "txId": "0xabc123...",
    "network": "Ethereum",
    "chainId": "1",
    "fromAddress": "0xa9e358e33a57e67c9b84618a52f0194c345c8e35",
    "toAddress": "0xbBb...",
    "cashierId": 86100021,
    "blockTime": 1742725435000,
    "status": "SUCCESS"
  }
}
```

### Order Status

| Status | Description |
|--------|------|
| WAITING_PAYMENT | Waiting for payment |
| PENDING | Waiting for blockchain confirmation |
| SUCCESS | Paid |
| EXPIRED | Timed out or payment failed |
| CANCELLED | Cancelled |
