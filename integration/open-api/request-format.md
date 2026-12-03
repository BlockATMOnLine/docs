# 请求格式

BlockATM Open API 的请求和响应格式说明。

## 请求格式

### Base URL

| 环境 | URL |
|------|-----|
| 生产环境 | `https://open.blockatm.net` |
| 测试环境 | `https://test-open.blockatm.net` |

### Headers

| Header | 说明 | 示例 |
|--------|------|------|
| Content-Type | JSON 请求体时需要 | application/json |
| BlockATM-API-Key | API 密钥 | 管理后台获取 |
| BlockATM-Request-Time | 请求时间戳（毫秒） | 1742725435000 |
| BlockATM-Signature-V2 | HMAC-SHA256 签名 | abc123... |
| BlockATM-Rec_Window | 有效时间窗口（毫秒） | 30000 |

不是所有接口都需要签名头。公开配置接口不需要 API Key；收款查询和收银台配置只需 API Key；付币创建和付币详情需要签名。详见 [签名认证](authentication.md)。

`BlockATM-Rec_Window` 默认按 **5000ms** 校验，只有传入值大于 5000 时才会扩大窗口。

### 请求体

POST 使用 JSON。付币创建示例：

```json
{
  "custNo": "CUST_001",
  "bizOrderNo": "BIZ_20250401_001",
  "toAddress": "TR7NHqjeK692FJNHQpJd7cY8x",
  "symbol": "USDT",
  "amount": 100.50
}
```

GET 接口使用 Query 参数，例如：

```
GET /order/api/v2/payorder/detail?orderNo=ORDER_20250401_001
GET /order/api/v2/payout/detail?bizOrderNo=BIZ_20250401_001
```

## 响应格式

### 成功响应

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

### 失败响应

```json
{
  "code": "000101",
  "message": "系统异常",
  "trace": "",
  "data": null
}
```

签名相关失败会返回 `API_000001`（请求过期）、`API_000005`（API Key 不存在）、`API_000006`（签名错误）等。

## 响应参数

| 参数 | 类型 | 说明 |
|------|------|------|
| code | String | 状态码，`200` 表示成功 |
| message | String | 提示信息 |
| data | Object | 业务数据，可能为 `null` |
| trace | String | 链路追踪 ID |

## 常见状态码

| code | 说明 |
|------|------|
| 200 | 成功 |
| 000101 | 系统异常 |
| 000102 | 非法的参数类型 |
| 000103 | 请求参数不全 |
| 000105 | 非法请求 |
| 000106 | 重复提交 |
| 000112 | API Key 不能为空 |
| 000201 | 数据已存在 |
| 000202 | 数据不存在 |
| 000204 | 状态错误 |
| API_000001 | 请求已经过期 |
| API_000006 | 签名错误 |

[查看完整错误码 →](error-codes.md)
