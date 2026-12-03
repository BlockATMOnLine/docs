# 收款 API

收币相关接口说明。收银台由 API Key 识别。

## 查询收币订单

查询收币订单详情。

### 请求

```
GET /order/api/v2/payorder/detail
```

{% hint style="info" %}
需要 API Key（`BlockATM-API-Key`），**不需要** HMAC 签名。只能查询当前 Key 对应收银台下的订单。
{% endhint %}

### 请求参数

Query 参数：

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| orderNo | String | 是 | 商户订单号 |

### 请求示例

```
GET /order/api/v2/payorder/detail?orderNo=ORDER_20250401_001
```

### 响应参数

`data` 字段（空值字段可能不返回）：

| 参数 | 类型 | 说明 |
|------|------|------|
| orderType | Integer | 支付方式：1 连接钱包，2 扫码支付 |
| custNo | String | 客户编号 |
| orderNo | String | 商户订单号 |
| id | Number | 平台订单号 |
| symbol | String | 币种 |
| amount | String | 实付金额 |
| certificateAmount | String | 抵押凭证数量（如有） |
| createTime | Number | 订单提交时间（毫秒） |
| txId | String | 链上交易哈希 |
| network | String | 网络名称 |
| chainId | String | 链 ID |
| fromAddress | String | 付款钱包地址 |
| toAddress | String | 到账地址 |
| cashierId | Number | 收银台 ID |
| blockTime | Number | 链上区块时间（毫秒） |
| status | String | 订单状态，见下表 |

查不到订单时 `code` 仍为 `"200"`，`data` 为 `null`。

### 响应示例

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

### 订单状态

| 状态值 | 说明 |
|--------|------|
| WAITING_PAYMENT | 待支付 |
| PENDING | 待区块链确认 |
| SUCCESS | 支付成功 |
| EXPIRED | 超时或支付失败 |
| CANCELLED | 已取消 |
