---
site: okex
lang: en
method: GET
path: /api/v5/users/glp-c/quote-assessment/hour/instrument
module: users
rest: https://www.okx.com
ws: wss://ws.okx.com
supported: true
---

<a id="overview-market-maker-program-get-glp-c-hourly-instrument-assessment"></a>

#### Get GLP-C hourly instrument assessment

Retrieve hourly qualification results of one instrument for ended hours.

##### Rate Limit: 5 requests per second
##### Rate limit rule: User ID
##### Permission: Read

##### HTTP Request

`GET /api/v5/users/glp-c/quote-assessment/hour/instrument`

> Request Example

```shell
GET /api/v5/users/glp-c/quote-assessment/hour/instrument?instType=PERP&instIdCode=10459&beginTs=1795154400000&endTs=1795157999999
```

##### Request Parameters

| **Parameter** | **Type** | **Required** | **Description** |
| :------------ | :------- | :----------- | :-------------- |
| instType | String | No | Instrument type<br>`SPOT`<br>`PERP` (including X-Perp) |
| instId | String | Conditional | Instrument ID, e.g. `BTC-USDT-SWAP`. Either `instId` or `instIdCode` is required |
| instIdCode | String | Conditional | Instrument ID code, e.g. `10459`. If both are passed, `instIdCode` is used |
| beginTs | Integer | Yes | Start time, Unix timestamp in milliseconds. Within the last 72 hours |
| endTs | Integer | Yes | End time, Unix timestamp in milliseconds. Not later than the request time |

> Response Example

```json
{
    "code": "0",
    "msg": "",
    "data": [
        {
            "instIdCode": "10459",
            "instType": "PERP",
            "instId": "BTC-USDT-SWAP",
            "assessmentHour": "1795154400000",
            "instGroup": "G1",
            "threshold": "0.05",
            "requiredHourlyUptime": "0.7",
            "qualifiedMinutes": "1",
            "notQualifiedMinutes": "1",
            "hourlyUptime": "0.0166666667",
            "hourStatus": "DELAYED",
            "intendedEffectiveHour": "1795158000000",
            "finalizedAt": "",
            "minuteStatusDetail": [
                {"minuteTs": "1795154400000", "minuteStatus": "NOT_QUALIFIED", "reasonCode": "BELOW_THRESHOLD"},
                {"minuteTs": "1795154460000", "minuteStatus": "QUALIFIED", "reasonCode": "QUALIFIED"}
            ]
        }
    ]
}
```

##### Response Parameters

| **Parameter** | **Type** | **Description** |
| :------------ | :------- | :-------------- |
| instIdCode | String | Instrument ID code |
| instType | String | Instrument type |
| instId | String | Instrument ID |
| assessmentHour | String | Start of the assessment hour, Unix timestamp in milliseconds |
| instGroup | String | Instrument group for this hour |
| threshold | String | Minute share threshold for this hour |
| requiredHourlyUptime | String | Required hourly uptime. e.g. `0.7` means 70% |
| qualifiedMinutes | String | Number of qualified minutes |
| notQualifiedMinutes | String | Number of not-qualified minutes |
| hourlyUptime | String | qualifiedMinutes ÷ 60, 10 decimal places |
| hourStatus | String | `QUALIFIED`<br>`NOT_QUALIFIED`<br>`DELAYED`: the hour has ended but is not finalized |
| intendedEffectiveHour | String | Hour in which the result is intended to take effect, Unix timestamp in milliseconds |
| finalizedAt | String | Finalization time, Unix timestamp in milliseconds. `""` if `DELAYED` |
| minuteStatusDetail | Array of objects | Result of each minute |
| > minuteTs | String | Start of the minute, Unix timestamp in milliseconds |
| > minuteStatus | String | `QUALIFIED`<br>`NOT_QUALIFIED` |
| > reasonCode | String | Assessment reason |

<aside class="note">
An hour is qualified when <code>qualifiedMinutes</code> ≥ ceil(<code>requiredHourlyUptime</code> × 60). For example, 70% requires at least 42 qualified minutes. The current hour is not returned.
</aside>
