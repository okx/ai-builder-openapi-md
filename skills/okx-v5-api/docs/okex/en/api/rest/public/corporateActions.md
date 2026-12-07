---
site: okex
lang: en
name: Get corporate actions
method: GET
path: /api/v5/public/corporate-actions
module: public
rest: https://www.okx.com
ws: wss://ws.okx.com
supported: true
---

### Get corporate actions

Retrieve corporate action events of underlying stocks, including planned execution time, processing status, and the trading status of related OKX instruments.

#### Rate Limit: 1 request per 2 seconds
#### Rate limit rule: IP

#### HTTP Request

`GET /api/v5/public/corporate-actions`

> Request Example

```shell
GET /api/v5/public/corporate-actions?ticker=ZM&limit=20
```

#### Request Parameters

| Parameter | Type | Required | Description |
|:----------|:-----|:---------|:------------|
| ticker | String | No | Underlying stock ticker, e.g. `AAPL`. Mutually exclusive with `instId`. |
| instId | String | No | Instrument ID, e.g. `AAPL-USDT-SWAP`. The system resolves the underlying stock of the instrument and returns its CA events, so `instruments` may include other related instruments. Mutually exclusive with `ticker`. |
| limit | String | No | Number of results per request. Maximum is `100`. Default is `20`. |
| after | String | No | Pagination of data to return records with `caEventId` earlier than the requested value, exclusive of the value. |
| before | String | No | Pagination of data to return records with `caEventId` newer than the requested value, exclusive of the value. |

> Response Example

```json
{
    "code": "0",
    "msg": "",
    "data": [
        {
            "dataStatus": "SUCCESS",
            "dataAsOf": "2026-12-02T04:14:46.984Z",
            "nextAfter": null,
            "events": [
                {
                    "caEventId": "7630bcb79336fdaba79261a25d0bb2e2",
                    "eventVersion": 1,
                    "underlying": "ZM",
                    "bbGlobalId": "BBG0042V6JM8",
                    "exchange": "XNGS",
                    "actionType": "CASH_DIVIDEND",
                    "caClass": "DIVIDEND",
                    "dividendSize": "SMALL",
                    "cashDividend": "USD 0.25 / share",
                    "status": "SCHEDULED",
                    "plannedCutoverAt": "2026-12-03T01:00:00Z",
                    "instruments": [
                        {
                            "instId": "ZM-USDT-SWAP",
                            "state": "live"
                        },
                        {
                            "instId": "XZM-USDT",
                            "state": "live"
                        }
                    ]
                }
            ]
        }
    ]
}
```

#### Response Parameters

| Parameter | Type | Description |
|:----------|:-----|:------------|
| dataStatus | String | Data status.<br>`SUCCESS`: Query succeeded.<br>`PARTIAL_DATA`: Some data is incomplete, or available stale cached data was used. |
| dataAsOf | String | Data collection reference time for this result, in UTC ISO 8601 format ending in `Z`, e.g. `2026-11-11T12:25:48.730Z`. The number of fractional-second digits may vary. |
| nextAfter | String | Pagination cursor for the next page. `null` indicates that there is no next page. |
| events | Array of objects | List of corporate action events |
| > caEventId | String | Corporate action event ID |
| > eventVersion | Integer | Event version number, e.g. `1`. Incremented when event details are updated. |
| > underlying | String | Underlying stock ticker, e.g. `AAPL` |
| > bbGlobalId | String | Bloomberg Global Identifier |
| > exchange | String | Exchange MIC code where the stock is listed, e.g. `XNAS` |
| > actionType | String | Corporate action type.<br>`CASH_DIVIDEND`: Cash dividend<br>`STOCK_SPLIT`: Stock split<br>`REVERSE_STOCK_SPLIT`: Reverse stock split<br>`STOCK_DIVIDEND`: Stock dividend<br>`SPINOFF`: Spinoff |
| > caClass | String | Corporate action classification.<br>`DIVIDEND`<br>`SPLIT`<br>`RENAME` |
| > dividendSize | String | Dividend size classification. Only applicable when `actionType` is `CASH_DIVIDEND`.<br>`PENDING`<br>`SMALL`<br>`LARGE` |
| > cashDividend | String | Cash dividend description, e.g. `USD 0.25 / share`. Only present when `actionType` is `CASH_DIVIDEND`. |
| > ratioFrom | String | Source ratio for stock splits. Only applicable when `actionType` involves splits. Empty string `""` otherwise. |
| > ratioTo | String | Target ratio for stock splits. Only applicable when `actionType` involves splits. Empty string `""` otherwise. |
| > status | String | Event processing status.<br>`UPCOMING`<br>`SCHEDULED`<br>`PREPARING`<br>`PRE_PAUSE`<br>`PROGRESSING`<br>`COMPLETED` |
| > plannedCutoverAt | String | Planned execution time in UTC ISO 8601 format, e.g. `2026-12-03T01:00:00Z`. |
| > instruments | Array of objects | Affected OKX instruments and their trading states |
| >> instId | String | Instrument ID, e.g. `AAPL-USDT-SWAP` |
| >> state | String | Instrument trading state.<br>`live`<br>`rebase`<br>`post_only`<br>`suspend` |
