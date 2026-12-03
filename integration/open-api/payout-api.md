# 付币 API

付币相关接口说明。合约由 API Key 识别，请求体中无需传入合约 ID。

## 创建付币订单

创建一个新的付币订单。

### 请求

```
POST /order/api/v2/payout/order
```

{% hint style="warning" %}
**签名要求**：此接口需要签名认证。合约 ID 由 API Key 对应的付币合约确定，不要在请求体中传 `contractId`。
{% endhint %}

### 请求参数

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| custNo | String | 是 | 客户 ID，最长 100 |
| bizOrderNo | String | 是 | 业务订单号，最长 100，同一合约下需唯一 |
| toAddress | String | 是 | 收款地址，最长 100 |
| symbol | String | 是 | 币种，如 USDT、USDC |
| amount | Number | 是 | 付币金额 |
| remark | String | 否 | 备注，最长 100 |
| authorizerAddress | String | 否 | 授权钱包地址（授权付币时指定），最长 100 |

### 请求示例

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

授权付币时额外传入 `authorizerAddress`：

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

### 响应示例

创建成功时 `data` 为空，以 `code` 是否为 `"200"` 判断结果。

```json
{
  "code": "200",
  "message": "请求成功",
  "trace": "",
  "data": null
}
```

## 查询付币订单详情

根据业务订单号查询付币订单详情。

### 请求

```
GET /order/api/v2/payout/detail
```

{% hint style="warning" %}
**签名要求**：此接口需要 HMAC 签名。签名串为 query 参数，例如 `bizOrderNo=BIZ_20250401_001&time={timestamp}`。仅能查询当前 API Key 对应合约下的订单。
{% endhint %}

### 请求参数

Query 参数：

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| bizOrderNo | String | 是 | 业务订单号 |

### 请求示例

```
GET /order/api/v2/payout/detail?bizOrderNo=BIZ_20250401_001
```

### 响应参数

`data` 字段：

| 参数 | 类型 | 说明 |
|------|------|------|
| bizOrderNo | String | 业务订单号 |
| contractId | Number | 合约 ID |
| custNo | String | 客户 ID |
| toAddress | String | 收款地址 |
| network | String | 网络 |
| symbol | String | 币种 |
| amount | Number | 订单金额 |
| fee | Number | 手续费 |
| gasAmount | Number | 网络费 |
| status | String | 订单状态，见下表 |
| blockTime | Number | 链上区块时间（时间戳） |
| txId | String | 链上交易哈希 |
| platOrderNo | String | 平台订单号 |
| collateralOrder | Boolean | 是否抵押订单 |
| authorizerAddress | String | 授权钱包地址 |

### 响应示例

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

### 订单状态

| 状态值 | 说明 |
|--------|------|
| WAIT_AUDIT | 待审核 |
| WAIT_VERIFY | 待验证 |
| WAIT_PAY | 待支付 / 待确认 |
| WAIT_EXCUTE | 待执行 |
| SUCCESS | 付币成功 |
| REFUSE | 已拒绝 / 审核失败 / 财务拒付 |
| CANCELED | 已取消 |
| VERIFY_FAIL | 验证失败 |
| FAIL | 支付失败 |
