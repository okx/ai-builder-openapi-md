---
site: okex
lang: zh
method: GET
path: /api/v5/users/glp-c/quote-assessment/minute
module: users
rest: https://www.okx.com
ws: wss://ws.okx.com
supported: true
---

<a id="overview-market-maker-program-get-glp-c-minute-assessment"></a>

#### 获取 GLP-C 分钟考核 [overview-global-liquidity-program-glp-c-get-glp-c-minute-assessment]

获取单个产品的分钟级考核结果，包括份额与门槛的对比及各价格档位的报价数量。

##### 限速：5次/s
##### 限速规则：User ID
##### 权限：读取

##### HTTP请求

`GET /api/v5/users/glp-c/quote-assessment/minute`

> 请求示例

```shell
GET /api/v5/users/glp-c/quote-assessment/minute?instType=PERP&instIdCode=10459&beginTs=1795154460000&endTs=1795154519999
```

##### 请求参数

| **参数名** | **类型** | **是否必须** | **描述** |
| :--------- | :------- | :----------- | :------- |
| instType | String | 否 | 产品类型<br>`SPOT`<br>`PERP`（含 X-Perp） |
| instId | String | 可选 | 产品 ID，如 `BTC-USDT-SWAP`。`instId` 和 `instIdCode` 必须传其一 |
| instIdCode | String | 可选 | 产品唯一标识代码，如 `10459`。若同时传入，以 `instIdCode` 为准 |
| beginTs | Integer | 是 | 开始时间，Unix 毫秒时间戳。须在最近 72 小时内 |
| endTs | Integer | 是 | 结束时间，Unix 毫秒时间戳。不晚于请求时间 |

> 返回示例

```json
{
    "code": "0",
    "msg": "",
    "data": [
        {
            "instIdCode": "10459",
            "instType": "PERP",
            "instId": "BTC-USDT-SWAP",
            "minuteTs": "1795154460000",
            "bilateralWeightedShare": "0.0600000000",
            "threshold": "0.05",
            "minuteStatus": "QUALIFIED",
            "reasonCode": "QUALIFIED",
            "participantBidOriginalQuoteSizeUsd": "2300",
            "participantAskOriginalQuoteSizeUsd": "2300",
            "participantBidWeightedQuoteSizeUsd": "3050",
            "participantAskWeightedQuoteSizeUsd": "3250",
            "levels": [
                {"level": "1", "multiplier": "2", "bidQuoteSizeUsd": "1000", "askQuoteSizeUsd": "1200", "bidMultipliedSizeUsd": "2000", "askMultipliedSizeUsd": "2400"},
                {"level": "2", "multiplier": "1", "bidQuoteSizeUsd": "800", "askQuoteSizeUsd": "600", "bidMultipliedSizeUsd": "800", "askMultipliedSizeUsd": "600"},
                {"level": "3", "multiplier": "0.5", "bidQuoteSizeUsd": "500", "askQuoteSizeUsd": "500", "bidMultipliedSizeUsd": "250", "askMultipliedSizeUsd": "250"}
            ]
        }
    ]
}
```

##### 返回参数

| **参数名** | **类型** | **描述** |
| :--------- | :------- | :------- |
| instIdCode | String | 产品唯一标识代码 |
| instType | String | 产品类型 |
| instId | String | 产品 ID |
| minuteTs | String | 该分钟的开始时间，Unix 毫秒时间戳 |
| bilateralWeightedShare | String | 双边加权份额，保留 10 位小数。如 `0.0600000000` 表示 6% |
| threshold | String | 该分钟的份额门槛 |
| minuteStatus | String | `QUALIFIED`<br>`NOT_QUALIFIED` |
| reasonCode | String | 考核原因。详见 [GLP-C API](#overview-global-liquidity-program-glp-c-glp-c-api)中的考核原因码 |
| participantBidOriginalQuoteSizeUsd | String | 买方报价总量，单位为 USD |
| participantAskOriginalQuoteSizeUsd | String | 卖方报价总量，单位为 USD |
| participantBidWeightedQuoteSizeUsd | String | 买方加权报价总量，单位为 USD |
| participantAskWeightedQuoteSizeUsd | String | 卖方加权报价总量，单位为 USD |
| levels | Array of objects | 各价格档位详情。无详情时返回 `[]` |
| > level | String | 价格档位，从 `1` 开始 |
| > multiplier | String | 该价格档位的权重 |
| > bidQuoteSizeUsd | String | 买方报价数量，单位为 USD |
| > askQuoteSizeUsd | String | 卖方报价数量，单位为 USD |
| > bidMultipliedSizeUsd | String | bidQuoteSizeUsd × multiplier，单位为 USD |
| > askMultipliedSizeUsd | String | askQuoteSizeUsd × multiplier，单位为 USD |

<aside class="note">
结果按 <code>minuteTs</code> 升序排列。无结果的分钟不补齐。
</aside>
