---
site: my
lang: en
name: Get Liquidity Booster budget
method: GET
path: /api/v5/account/liquidity-booster-budget
module: account
rest: https://eea.okx.com
ws: wss://wseea.okx.com
supported: true
---

### Get Liquidity Booster budget

Retrieve the budget of the current month for each Liquidity Booster program the master account is enrolled in. Each program has its own budget pool shared by all enrolled accounts; `budgetRemaining` is the pool balance, not an amount reserved for the requesting account.

Only programs whose enrollment has taken effect are returned. If the account has no effective enrollment, an empty array is returned. Only master account API keys are supported.

#### Rate limit: 10 requests per 2 seconds

#### Rate limit rule: User ID

#### HTTP Request

`GET /api/v5/account/liquidity-booster-budget`

> Request example

```shell
GET /api/v5/account/liquidity-booster-budget
```

#### Request parameters

None

> Response example

```json
{
    "code": "0",
    "msg": "",
    "data": [
        {
            "programId": "x_perps_spot",
            "programName": "X-Perps & Spot Booster",
            "month": "2026-12",
            "ccy": "USDT",
            "budgetTotal": "500000",
            "budgetRemaining": "300000",
            "uTime": "1796054400000"
        },
        {
            "programId": "tradfi",
            "programName": "TradFi Booster",
            "month": "2026-12",
            "ccy": "USDT",
            "budgetTotal": "500000",
            "budgetRemaining": "450000",
            "uTime": "1796054400000"
        }
    ]
}
```

#### Response parameters

| **Parameter** | **Type** | **Description** |
| --- | --- | --- |
| programId | String | Program ID<br>`x_perps_spot`: X-Perps & Spot Booster<br>`tradfi`: TradFi Booster |
| programName | String | Program name, for display only. Use `programId` to identify the program. |
| month | String | The month the budget applies to, in `YYYY-MM` format, UTC+8 |
| ccy | String | Budget currency, e.g. `USDT` |
| budgetTotal | String | Total budget of the program for the month |
| budgetRemaining | String | Remaining budget of the program for the month, shared by all enrolled accounts<br>`0` means the budget is used up |
| uTime | String | The time the budget data was last calculated, Unix timestamp format in milliseconds, e.g. `1597026383085` |

<aside class="notice">
The budget data is updated hourly. Use <code>uTime</code> to check when it was last calculated.<br>Sub-account API keys return error code <code>50030</code>.
</aside>
