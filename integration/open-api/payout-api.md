# Payout API

Payout API documentation. The contract is identified by the API Key; do not send a contract ID in the request body.

## Create Payout Order

Create a new payout order.

### Request

```
POST /order/api/v2/payout/order
```

{% hint style="warning" %}
**Signature Required**: This API requires signature authentication. The contract ID is determined by the payout contract bound to the API Key. Do not send `contractId` in the request body.
{% endhint %}

### Request Parameters

| Parameter | Type | Required | Description |
|------|------|------|------|
| custNo | String | Yes | Customer ID, max 100 |
| bizOrderNo | String | Yes | Business order number, max 100, unique per contract |
| toAddress | String | Yes | Recipient address, max 100 |
| symbol | String | Yes | Token symbol, e.g. USDT, USDC |
| amount | Number | Yes | Payout amount |
| remark | String | No | Remark, max 100 |
| authorizerAddress | String | No | Authorizer wallet address (allowance payout), max 100 |

### Request Example

```json
{
  "custNo": "CUST_001",
  "bizOrderNo": "BIZ_20250401_001",
  "toAddress": "TR7NHqjeK692FJNHQpJd7cY8x",
  "symbol": "USDT",
  "amount": 100.50,
  "remark": "User withdrawal"
}
```

For allowance payout, also pass `authorizerAddress`:

```json
{
  "custNo": "CUST_001",
  "bizOrderNo": "BIZ_20250401_002",
  "toAddress": "TR7NHqjeK692FJNHQpJd7cY8x",
  "symbol": "USDT",
  "amount": 100.50,
  "authorizerAddress": "TXYZabcdefghijklmnopqrstuvwxyz1234"
}
```

### Response Example

On success, `data` is empty. Use `code` `"200"` to determine the result.

```json
{
  "code": "200",
  "message": "请求成功",
  "trace": "",
  "data": null
}
```

## Query Payout Order Details

Query payout order details by business order number.

### Request

```
GET /order/api/v2/payout/detail
```

{% hint style="warning" %}
**Signature Required**: This API requires HMAC signature. Sign the query string, for example `bizOrderNo=BIZ_20250401_001&time={timestamp}`. You can only query orders under the contract bound to the current API Key.
{% endhint %}

### Request Parameters

Query parameter:

| Parameter | Type | Required | Description |
|------|------|------|------|
| bizOrderNo | String | Yes | Business order number |

### Request Example

```
GET /order/api/v2/payout/detail?bizOrderNo=BIZ_20250401_001
```

### Response Parameters

`data` fields:

| Parameter | Type | Description |
|------|------|------|
| bizOrderNo | String | Business order number |
| contractId | Number | Contract ID |
| custNo | String | Customer ID |
| toAddress | String | Recipient address |
| network | String | Network |
| symbol | String | Token symbol |
| amount | Number | Order amount |
| fee | Number | Fee |
| gasAmount | Number | Network fee |
| status | String | Order status, see table below |
| blockTime | Number | On-chain block time (timestamp) |
| txId | String | Blockchain transaction hash |
| platOrderNo | String | Platform order number |
| collateralOrder | Boolean | Whether this is a collateral order |
| authorizerAddress | String | Authorizer wallet address |

### Response Example

```json
{
  "code": "200",
  "message": "请求成功",
  "trace": "",
  "data": {
    "bizOrderNo": "BIZ_20250401_001",
    "contractId": 200910,
    "custNo": "CUST_001",
    "toAddress": "TR7NHqjeK692FJNHQpJd7cY8x",
    "network": "TRON",
    "symbol": "USDT",
    "amount": 100.50,
    "fee": 1,
    "gasAmount": 0,
    "status": "SUCCESS",
    "blockTime": 1742725435000,
    "txId": "abc123...",
    "platOrderNo": "PO20250401001",
    "collateralOrder": false,
    "authorizerAddress": null
  }
}
```

### Order Status

| Status | Description |
|--------|------|
| WAIT_AUDIT | Pending review |
| WAIT_VERIFY | Pending verification |
| WAIT_PAY | Pending payment / pending confirmation |
| WAIT_EXCUTE | Pending execution |
| SUCCESS | Payout successful |
| REFUSE | Refused / review failed / finance rejected |
| CANCELED | Canceled |
| VERIFY_FAIL | Verification failed |
| FAIL | Payment failed |
