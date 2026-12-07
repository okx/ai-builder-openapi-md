---
site: okex
lang: en
method: GET
path: /api/v5/users/glp-c/quote-assessment/hour/summary
module: users
rest: https://www.okx.com
ws: wss://ws.okx.com
supported: true
---

<a id="overview-market-maker-program-get-glp-c-hourly-assessment-summary"></a>

#### Get GLP-C hourly assessment summary

Retrieve hourly qualified instrument counts and the calculated GLP-C tier.

##### Rate Limit: 5 requests per second
##### Rate limit rule: User ID
##### Permission: Read

##### HTTP Request

`GET /api/v5/users/glp-c/quote-assessment/hour/summary`

> Request Example

```shell
GET /api/v5/users/glp-c/quote-assessment/hour/summary?instType=PERP&beginTs=1795150800000&endTs=1795158000000
```

##### Request Parameters

| **Parameter** | **Type** | **Required** | **Description** |
| :------------ | :------- | :----------- | :-------------- |
| instType | String | No | Instrument type<br>`SPOT`<br>`PERP` (including X-Perp)<br>If not passed, both are returned |
| beginTs | Integer | Yes | Start time, Unix timestamp in milliseconds. Within the last 72 hours |
| endTs | Integer | Yes | End time, Unix timestamp in milliseconds. Not later than the request time. The current hour can be included |

> Response Example

```json
{
    "code": "0",
    "msg": "",
    "data": [
        {
            "assessmentHour": "1795150800000",
            "instType": "SWAP",
            "state": "finalized",
            "registeredInstCount": "47",
            "qualifiedInstCount": "23",
            "qualifiedInstRatio": "0.4893617021",
            "tier": "3",
            "intendedEffectiveHour": "1795154400000"
        },
        {
            "assessmentHour": "1795158000000",
            "instType": "SWAP",
            "state": "in_progress",
            "registeredInstCount": "47",
            "qualifiedInstCount": "0",
            "qualifiedInstRatio": "0.0000000000",
            "tier": "",
            "intendedEffectiveHour": "1795161600000"
        }
    ]
}
```

##### Response Parameters

| **Parameter** | **Type** | **Description** |
| :------------ | :------- | :-------------- |
| assessmentHour | String | Start of the assessment hour, Unix timestamp in milliseconds |
| instType | String | Instrument type<br>`SPOT`<br>`SWAP` (including X-Perp) |
| state | String | `in_progress`: current hour, provisional<br>`finalized`<br>`delayed`: ended but not finalized |
| registeredInstCount | String | Number of registered instruments assessed in this hour |
| qualifiedInstCount | String | Number of qualified instruments |
| qualifiedInstRatio | String | qualifiedInstCount ÷ registeredInstCount, 10 decimal places |
| tier | String | Calculated GLP-C tier, based directly on the number of qualified instruments in the hour. `1`: ≥ 40 (VIP 9 Maker); `2`: 30–39 (VIP 8); `3`: 20–29 (VIP 7); `4`: 10–19 (VIP 6). `""` if fewer than 10 or unknown. For the current hour, this is the estimated tier for the next hour. |
| intendedEffectiveHour | String | Hour in which the result is intended to take effect, Unix timestamp in milliseconds |

<aside class="note">
Results are sorted by <code>assessmentHour</code> in ascending order, with <code>SPOT</code> before <code>SWAP</code> in the same hour. <code>tier</code> and <code>intendedEffectiveHour</code> do not confirm the fee tier actually applied.
</aside>
