---
site: my
lang: zh
name: 获取 Liquidity Booster 预算
method: GET
path: /api/v5/account/liquidity-booster-budget
module: account
rest: https://eea.okx.com
ws: wss://wseea.okx.com
supported: true
---

### 获取 Liquidity Booster 预算 [trading-account-rest-api-get-liquidity-booster-budget]

获取母账户已报名的各个 Liquidity Booster 子计划的本月预算。每个子计划有独立的预算池，由所有已报名账户共用；`budgetRemaining` 为预算池余额，不是为请求账户预留的额度。

仅返回报名已生效的子计划。账户无已生效报名时，返回空数组。仅支持母账户 API key。

#### 限速：10次/2s

#### 限速规则：User ID

#### HTTP请求

`GET /api/v5/account/liquidity-booster-budget`

> 请求示例

```shell
GET /api/v5/account/liquidity-booster-budget
```

#### 请求参数

无

> 返回结果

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

#### 返回参数

| **参数名** | **类型** | **描述** |
| --- | --- | --- |
| programId | String | 子计划 ID<br>`x_perps_spot`：X-Perps & Spot Booster<br>`tradfi`：TradFi Booster |
| programName | String | 子计划名称，仅用于展示。请使用 `programId` 识别子计划。 |
| month | String | 预算所属月份，格式为 `YYYY-MM`，以 UTC+8 为准 |
| ccy | String | 预算币种，如 `USDT` |
| budgetTotal | String | 该子计划当月预算总额 |
| budgetRemaining | String | 该子计划当月剩余预算，由所有已报名账户共用<br>`0` 表示预算已用完 |
| uTime | String | 预算数据的最近核算时间，Unix时间戳的毫秒数格式，如 `1597026383085` |

<aside class="notice">
预算数据每小时更新一次，可通过 <code>uTime</code> 查看最近核算时间。<br>使用子账户 API key 请求时，返回错误码 <code>50030</code>。
</aside>
