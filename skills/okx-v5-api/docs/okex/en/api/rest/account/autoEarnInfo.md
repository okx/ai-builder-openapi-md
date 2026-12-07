---
site: okex
lang: en
name: Get auto earn info
method: GET
path: /api/v5/account/auto-earn-info
module: account
rest: https://www.okx.com
ws: wss://ws.okx.com
supported: true
---

### Get auto earn info

Retrieve the currencies that support auto earn, with the current auto earn APR and the auto earn quota of each currency. The APR is returned whether or not auto earn is turned on for the currency.

#### Rate limit: 5 requests per 2 seconds

#### Rate limit rule: User ID

#### HTTP Request

`GET /api/v5/account/auto-earn-info`

> Request example

```shell
GET /api/v5/account/auto-earn-info?ccy=USDT
```

#### Request parameters

| **Parameter** | **Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| ccy | String | No | Currency, e.g. `BTC`<br>Returns all currencies that support auto earn if not specified |
| earnType | String | No | Auto earn type<br>`0`: auto earn (auto lend, auto staking) <br>`1`: auto earn (USDG earn)<br> The default value is `0` |

> Response example

```json
{
   "code":"0",
   "msg":"",
   "data":[
      {
         "ccy":"USDT",
         "earnType":"0",
         "earnApr":"0.0227",
         "earnQuota":"5000000"
      }
   ]
}

```

#### Response parameters

| **Parameter** | **Type** | **Description** |
| --- | --- | --- |
| ccy | String | Currency, e.g. `BTC` |
| earnType | String | Auto earn type<br>`0`: auto earn (auto lend, auto staking) <br>`1`: auto earn (USDG earn) |
| earnApr | String | Current auto earn APR, e.g. `0.0315` represents `3.15%` |
| earnQuota | String | Auto earn quota of the master account, in `ccy`<br>The master account and sub-accounts share the same quota.<br>`""` if no upper limit |

<aside class="notice">
If the specified <code>ccy</code> does not support the specified <code>earnType</code>, an empty array is returned.
</aside>
