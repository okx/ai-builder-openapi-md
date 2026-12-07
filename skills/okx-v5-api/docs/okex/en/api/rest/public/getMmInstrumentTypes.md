---
site: okex
lang: en
method: GET
path: /api/v5/public/mm-instrument-types
module: public
rest: https://www.okx.com
ws: wss://ws.okx.com
supported: true
---

<a id="public-data-rest-api-get-mm-instrument-types"></a>

#### Get GLP instrument types

Retrieve the GLP-A / GLP-B classification of SPOT and SWAP instruments. Use this endpoint to check which program and pool an instrument is assessed under. Expiry Futures & Nitro Spreads are not classified by pair type; all pairs are assessed together. GLP-C instruments are listed by [Get GLP-C eligible instruments](#overview-global-liquidity-program-glp-c-get-glp-c-eligible-instruments). Classifications and volume weights are for reference only; the OKX website and the program brochure prevail.

##### Rate Limit: 5 requests per 2 seconds
##### Rate limit rule: IP

##### HTTP Request

`GET /api/v5/public/mm-instrument-types`

> Request Example

```shell
GET /api/v5/public/mm-instrument-types?instType=SWAP
```

```python
import okx.PublicData as PublicData

flag = "0"  # Production trading: 0, Demo trading: 1

publicDataAPI = PublicData.PublicAPI(flag=flag)

# Retrieve the list of GLP-A / GLP-B instrument classifications
result = publicDataAPI.get_mm_instrument_types(
    instType="SWAP"
)
print(result)
```

##### Request Parameters

| Parameter | Type   | Required | Description |
|:----------|:-------|:---------|:------------|
| instType  | String | No       | Instrument type.<br>`SPOT`<br>`SWAP`<br>When not specified, returns all types. |
| instId    | String | No       | Instrument ID, e.g. `BTC-USDT`, `BTC-USDT-SWAP`.<br>When specified, returns at most one record. |

> Response Example

```json
{
    "code": "0",
    "msg": "",
    "data": [
        {
            "instId": "BTC-USDT-SWAP",
            "instType": "SWAP",
            "pairType": "A"
        },
        {
            "instId": "ETH-USDT-SWAP",
            "instType": "SWAP",
            "pairType": "A"
        },
        {
            "instId": "XAU-USDT-SWAP",
            "instType": "SWAP",
            "pairType": "B-TradFi"
        }
    ]
}
```

##### Response Parameters

| **Parameter** | **Type** | **Description** |
|:----------|:-------|:------------|
| instId    | String | Instrument ID, e.g. `BTC-USDT-SWAP` |
| instType  | String | Instrument type.<br>`SPOT`<br>`SWAP` |
| pairType  | String | GLP-A / GLP-B classification.<br>`A`: Type A pair. Assessed under GLP-A (unadjusted share)<br>`B-Crypto`: Type B crypto pair. Assessed under GLP-B; volume weight 1×<br>`B-TradFi`: Type B TradFi pair (Spot and Perpetuals). Assessed under GLP-B; volume weight 2×<br>`Type Special`: GLP Special Pair. Assessed under GLP-B; volume weight 4× |
