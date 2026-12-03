# Config Query API

Use these APIs to get network lists, token lists, and cashier configuration.

## API List

| API | Method | Description | Auth |
|------|------|------|------|
| `/admin/api/v2/pub/allNetworks` | GET | Supported network list | Public |
| `/admin/api/v2/pub/symbolList` | GET | Supported token list | Public |
| `/admin/api/v2/pub/cashier/info` | GET | Cashier config for the current API Key | API Key |

## Environment

| Environment | Base URL |
|------|----------|
| Production | `https://open.blockatm.net` |
| Test | `https://test-open.blockatm.net` |

---

## Query Network List

### Request

```http
GET /admin/api/v2/pub/allNetworks
```

No API Key required.

### Response Parameters

`data` is an array. Item fields:

| Field | Type | Description |
|------|------|------|
| chainId | String | Chain ID |
| name | String | Network name |
| network | String | Network code |
| testNet | Boolean | Whether this is a testnet |
| addressType | String | Address format |
| explorer | String | Block explorer URL |
| confirm | Integer | Required confirmations |

### Response Example

```json
{
  "code": "200",
  "message": "请求成功",
  "trace": "",
  "data": [
    {
      "chainId": "1",
      "name": "Ethereum",
      "network": "ETH",
      "testNet": false,
      "addressType": "ETH",
      "explorer": "https://etherscan.io",
      "confirm": 12
    }
  ]
}
```

---

## Query Token List

### Request

```http
GET /admin/api/v2/pub/symbolList
```

Optional query parameters:

| Parameter | Type | Required | Description |
|------|------|------|------|
| chainId | String | No | Filter by chain |
| symbol | String | No | Filter by token, e.g. USDT |

No API Key required. Only enabled tokens are returned.

### Response Parameters

`data` is an array. Item fields:

| Field | Type | Description |
|------|------|------|
| chainId | String | Chain ID |
| tokenAddress | String | Token contract address |
| symbol | String | Token code |
| decimals | Integer | Decimals |
| network | String | Network code |
| networkName | String | Network name |
| stableCoin | Boolean | Whether this is a stablecoin |
| sort | Integer | Sort order, smaller first |

### Response Example

```json
{
  "code": "200",
  "message": "请求成功",
  "trace": "",
  "data": [
    {
      "chainId": "1",
      "tokenAddress": "0xdac17f958d2ee523a2206206994597c13d831ec7",
      "symbol": "USDT",
      "decimals": 6,
      "network": "ETH",
      "networkName": "Ethereum",
      "stableCoin": true,
      "sort": 1
    }
  ]
}
```

---

## Query Cashier Configuration

Returns the cashier bound to the current API Key. Do not send `cashierId`.

### Request

```http
GET /admin/api/v2/pub/cashier/info
BlockATM-API-Key: your_api_key
```

{% hint style="info" %}
API Key only. HMAC signature is not required.
{% endhint %}

### Response Parameters

`data` fields:

| Field | Type | Description |
|------|------|------|
| merchantId | Number | Merchant ID |
| name | String | Cashier name |
| logo | String | Business logo |
| payWallet | Integer | Wallet-connect payment enabled, 1 = on |
| payQr | Integer | QR payment enabled, 1 = on |
| networkDetail | Object | Collection networks, keyed by chainId |
| networkDetail[].network | String | Network |
| networkDetail[].currency | String | Token |
| networkDetail[].chainId | String | Chain ID |

### Response Example

```json
{
  "code": "200",
  "message": "请求成功",
  "trace": "",
  "data": {
    "merchantId": 10001,
    "name": "Example cashier",
    "logo": "https://example.com/logo.png",
    "payWallet": 1,
    "payQr": 1,
    "networkDetail": {
      "1": [
        {
          "network": "ETH",
          "currency": "USDT",
          "chainId": "1"
        }
      ]
    }
  }
}
```

### cURL

```bash
# Network list (public)
curl -X GET "https://open.blockatm.net/admin/api/v2/pub/allNetworks"

# Token list (public)
curl -X GET "https://open.blockatm.net/admin/api/v2/pub/symbolList?chainId=1"

# Cashier config (API Key required)
curl -X GET "https://open.blockatm.net/admin/api/v2/pub/cashier/info" \
  -H "BlockATM-API-Key: your_api_key"
```

## Next Steps

- [Collection API →](payment-api.md)
- [Payout API →](payout-api.md)
- [Signature authentication →](authentication.md)
