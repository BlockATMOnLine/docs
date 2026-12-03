# Payout Events (payout)

When payout order status changes, BlockATM sends notifications via Webhook. For example, when payout is successful or refused, corresponding event notifications will be triggered.

## Event Status

| Status | Description | Trigger Scenario |
|--------|------|----------|
| **SUCCESS** | Payout successful | Blockchain confirmed, funds arrived at target address |
| **REFUSE** | Payout refused | Review not passed or risk control intercepted |

## Event Payload Example

```json
{
  "bizOrderNo": "B202505220012",
  "contractId": 200910,
  "custNo": "CustNo_2022140101",
  "toAddress": "0xa9e358E33a57E67c9B84618a52f0194C345C8e35",
  "network": "Ethereum",
  "symbol": "USDT",
  "amount": 2000.00,
  "fee": 2,
  "gasAmount": 1,
  "status": "SUCCESS",
  "blockTime": 1693212861016,
  "txId": "0x7614a9840d9422feaef4671e0ee98dd7092ebcba6e41076285f99d0b2b0de5fe",
  "platOrderNo": "PO20250522001"
}
```

## Field Description

| Field | Type | Description | Example |
|--------|------|------|------|
| bizOrderNo | String | Merchant business order number | B202505220012 |
| contractId | Number | Payout contract ID | 200910 |
| custNo | String | Customer ID | 860021 |
| toAddress | String | Recipient address | 0xa9e358E33a57E67c9B84618a52f0194C345C8e35 |
| network | String | Network name | Ethereum |
| symbol | String | Token symbol | USDT |
| amount | Number | Payout amount | 2000.00 |
| fee | Number | Platform fee | 2 |
| gasAmount | Number | Network fee | 1 |
| status | String | Order status, e.g. SUCCESS, REFUSE | SUCCESS |
| blockTime | Number | On-chain block time (ms) | 1693212861016 |
| txId | String | Blockchain transaction hash | 0x7614a984... |
| platOrderNo | String | Platform order number | PO20250522001 |

## Order Status Flow

```mermaid
stateDiagram-v2
    [*] --> PENDING: Merchant creates payout order
    PENDING --> SUCCESS: Review passed/auto execution successful
    PENDING --> REFUSE: Review rejected/risk control intercepted
    SUCCESS --> [*]
    REFUSE --> [*]
```

## Fee Description

Payout orders involve two types of fees:

1. **Service Fee (fee)**: Platform service fee charged by BlockATM, fixed 1 USDT/order
2. **Gas Fee (gasAmount)**: Actual fee consumed on blockchain network, may vary depending on network congestion

Both fees will be deducted from your contract balance, and will not affect the amount you pay to users.

## Handling Suggestions

{% hint style="info" %}
**Development Suggestions**:

1. **Status Judgment**: Recommend judging payout result by `status` field value, SUCCESS means success, REFUSE means failed
2. **Reconciliation**: Use `amount`, `fee`, `gasAmount` for reconciliation, ensure fee deduction matches expectation
3. **User Notification**: Use `custNo` to find corresponding user, timely send payment result notification
4. **Transaction Verification**: Can use `txId` to verify authenticity and details of transaction on blockchain explorer
5. **Failure Handling**: When receiving REFUSE status, should check contract balance or risk control rules, and can resubmit payout
{% endhint %}

## Next Steps

- [View collection events →](payment-webhook.md)
- [View signature verification →](verification.md)
