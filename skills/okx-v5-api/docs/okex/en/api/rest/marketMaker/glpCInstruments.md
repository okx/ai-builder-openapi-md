---
site: okex
lang: en
method: GET
path: /api/v5/users/glp-c/instruments
module: users
rest: https://www.okx.com
ws: wss://ws.okx.com
supported: true
---

<a id="overview-market-maker-program-get-glp-c-eligible-instruments"></a>

#### Get GLP-C eligible instruments

Retrieve GLP-C instruments eligible for the current account, with registration counts and qualification requirements.

##### Rate Limit: 5 requests per second
##### Rate limit rule: User ID
##### Permission: Read

##### HTTP Request

`GET /api/v5/users/glp-c/instruments`

> Request Example

```shell
GET /api/v5/users/glp-c/instruments?instType=SPOT&page=1&pageSize=10&filterType=1
```

##### Request Parameters

| **Parameter** | **Type** | **Required** | **Description** |
| :------------ | :------- | :----------- | :-------------- |
| instType | String | Yes | Instrument type<br>`SPOT`: Spot<br>`PERP`: Perpetual |
| page | Integer | Yes | Page number, starting from `1` |
| pageSize | Integer | Yes | Number of results per page. The maximum is `100` |
| filterType | Integer | Yes | `1`: All eligible instruments<br>`2`: Registered<br>`3`: Open for registration |
| instId | String | No | Instrument ID, e.g. `BTC-USDT` |

> Response Example

```json
{
    "code": "0",
    "msg": "",
    "data": {
        "page": 1,
        "pageSize": 10,
        "total": 1,
        "startIndex": 0,
        "hasNextPage": false,
        "rows": [
            {
                "instType": "SPOT",
                "instId": "BTC-USDT",
                "instGroup": "G1",
                "registeredClientCount": 0,
                "dailyAvgPlatTv7d": "0",
                "b3PriceLevel": "5",
                "b3PriceQuoteSize": "25",
                "requiredMarketShare": "0.05",
                "requiredUptime": "0.7"
            }
        ]
    }
}
```

##### Response Parameters

| **Parameter** | **Type** | **Description** |
| :------------ | :------- | :-------------- |
| page | Integer | Current page number |
| pageSize | Integer | Number of results per page |
| total | Integer | Total number of results before pagination |
| startIndex | Integer | Zero-based offset of the current page: (page − 1) × pageSize |
| hasNextPage | Boolean | Whether there is a next page |
| rows | Array of objects | Instrument list. `[]` if there are no results |
| > instType | String | Instrument type |
| > instId | String | Instrument ID |
| > instGroup | String | Instrument group<br>`G1`<br>`G2`<br>`G3` |
| > registeredClientCount | Integer | Number of clients registered for the instrument |
| > dailyAvgPlatTv7d | String | 7-day daily average platform trading volume |
| > b3PriceLevel | String | Average spread between the third-best ask and bid over the past 7 days, calculated as (ask₃ − bid₃) ÷ their midpoint × 10,000, in bp. Lower values indicate a tighter order book. |
| > b3PriceQuoteSize | String | Average combined bid and ask quote size across order book levels 1–3 over the past 7 days, in USD. For example, `25` means 25 USD. |
| > requiredMarketShare | String | Required minute market share. e.g. `0.05` means 5%. |
| > requiredUptime | String | Required hourly uptime. e.g. `0.7` means 70% |

<aside class="note">
Only instruments tradable by the current account are returned.
</aside>
