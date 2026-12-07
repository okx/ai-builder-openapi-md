---
site: okex
lang: en
method: GET
path: /api/v5/users/glp-c/quote-assessment/minute
module: users
rest: https://www.okx.com
ws: wss://ws.okx.com
supported: true
---

<a id="overview-market-maker-program-get-glp-c-minute-assessment"></a>

#### Get GLP-C minute assessment

Retrieve minute-level assessment results of one instrument, including the share against the threshold and quote sizes by price level.

##### Rate Limit: 5 requests per second
##### Rate limit rule: User ID
##### Permission: Read

##### HTTP Request

`GET /api/v5/users/glp-c/quote-assessment/minute`

> Request Example

```shell
GET /api/v5/users/glp-c/quote-assessment/minute?instType=PERP&instIdCode=10459&beginTs=1795154460000&endTs=1795154519999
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

##### Response Parameters

| **Parameter** | **Type** | **Description** |
| :------------ | :------- | :-------------- |
| instIdCode | String | Instrument ID code |
| instType | String | Instrument type |
| instId | String | Instrument ID |
| minuteTs | String | Start of the minute, Unix timestamp in milliseconds |
| bilateralWeightedShare | String | Bilateral weighted share, 10 decimal places. e.g. `0.0600000000` means 6% |
| threshold | String | Share threshold for this minute |
| minuteStatus | String | `QUALIFIED`<br>`NOT_QUALIFIED` |
| reasonCode | String | Assessment reason. See Assessment reason codes in [GLP-C API](#overview-global-liquidity-program-glp-c-glp-c-api) |
| participantBidOriginalQuoteSizeUsd | String | Total bid quote size, in USD |
| participantAskOriginalQuoteSizeUsd | String | Total ask quote size, in USD |
| participantBidWeightedQuoteSizeUsd | String | Total weighted bid quote size, in USD |
| participantAskWeightedQuoteSizeUsd | String | Total weighted ask quote size, in USD |
| levels | Array of objects | Details by price level. `[]` if there are no details |
| > level | String | Price level, starting from `1` |
| > multiplier | String | Weight of the price level |
| > bidQuoteSizeUsd | String | Bid quote size, in USD |
| > askQuoteSizeUsd | String | Ask quote size, in USD |
| > bidMultipliedSizeUsd | String | bidQuoteSizeUsd × multiplier, in USD |
| > askMultipliedSizeUsd | String | askQuoteSizeUsd × multiplier, in USD |

<aside class="note">
Results are sorted by <code>minuteTs</code> in ascending order. Minutes without results are not filled in.
</aside>
