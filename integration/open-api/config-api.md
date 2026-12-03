# 配置查询 API

用于获取网络列表、代币列表和收银台配置。

## 接口列表

| 接口 | 方法 | 说明 | 认证 |
|------|------|------|------|
| `/admin/api/v2/pub/allNetworks` | GET | 查询支持的网络列表 | 公开 |
| `/admin/api/v2/pub/symbolList` | GET | 查询支持的代币列表 | 公开 |
| `/admin/api/v2/pub/cashier/info` | GET | 查询当前 API Key 对应的收银台配置 | API Key |

## 环境

| 环境 | Base URL |
|------|----------|
| 生产环境 | `https://open.blockatm.net` |
| 测试环境 | `https://test-open.blockatm.net` |

---

## 查询网络列表

### 请求

```http
GET /admin/api/v2/pub/allNetworks
```

无需 API Key。

### 响应参数

`data` 为数组，元素字段：

| 字段 | 类型 | 说明 |
|------|------|------|
| chainId | String | 链 ID |
| name | String | 网络名称 |
| network | String | 网络 code |
| testNet | Boolean | 是否测试网 |
| addressType | String | 地址格式 |
| explorer | String | 区块浏览器地址 |
| confirm | Integer | 区块确认次数 |

### 响应示例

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

## 查询代币列表

### 请求

```http
GET /admin/api/v2/pub/symbolList
```

可选 Query：

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| chainId | String | 否 | 按链过滤 |
| symbol | String | 否 | 按币种过滤，如 USDT |

无需 API Key。只返回已启用的币种。

### 响应参数

`data` 为数组，元素字段：

| 字段 | 类型 | 说明 |
|------|------|------|
| chainId | String | 链 ID |
| tokenAddress | String | 代币合约地址 |
| symbol | String | 币种 code |
| decimals | Integer | 小数位 |
| network | String | 网络 code |
| networkName | String | 网络名称 |
| stableCoin | Boolean | 是否稳定币 |
| sort | Integer | 排序，越小越靠前 |

### 响应示例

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

## 查询收银台配置

返回当前 API Key 绑定收银台的配置。不要传 `cashierId`。

### 请求

```http
GET /admin/api/v2/pub/cashier/info
BlockATM-API-Key: your_api_key
```

{% hint style="info" %}
只需 API Key，不需要 HMAC 签名。
{% endhint %}

### 响应参数

`data` 字段：

| 字段 | 类型 | 说明 |
|------|------|------|
| merchantId | Number | 商户 ID |
| name | String | 收银台名称 |
| logo | String | 业务 logo |
| payWallet | Integer | 是否开启连接钱包支付，1 开启 |
| payQr | Integer | 是否开启扫码转账支付，1 开启 |
| networkDetail | Object | 收币网络，key 为 chainId |
| networkDetail[].network | String | 网络 |
| networkDetail[].currency | String | 币种 |
| networkDetail[].chainId | String | 链 ID |

### 响应示例

```json
{
  "code": "200",
  "message": "请求成功",
  "trace": "",
  "data": {
    "merchantId": 10001,
    "name": "示例收银台",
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
# 网络列表（公开）
curl -X GET "https://open.blockatm.net/admin/api/v2/pub/allNetworks"

# 代币列表（公开）
curl -X GET "https://open.blockatm.net/admin/api/v2/pub/symbolList?chainId=1"

# 收银台配置（需要 API Key）
curl -X GET "https://open.blockatm.net/admin/api/v2/pub/cashier/info" \
  -H "BlockATM-API-Key: your_api_key"
```

## 下一步

- [收币 API →](payment-api.md)
- [付币 API →](payout-api.md)
- [签名认证 →](authentication.md)
