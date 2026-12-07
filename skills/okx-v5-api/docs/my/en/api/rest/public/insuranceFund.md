---
site: my
lang: en
name: Get security fund
method: GET
path: /api/v5/public/insurance-fund
module: public
rest: https://eea.okx.com
ws: wss://wseea.okx.com
supported: true
---

### Get security fund

Get security fund balance information. Returns records from the last 30 days.

#### Rate Limit: 10 requests per 2 seconds
#### Rate limit rule: IP

#### HTTP Request

`GET /api/v5/public/insurance-fund`

> Request Example

```shell
GET /api/v5/public/insurance-fund?instType=SWAP&instFamily=BTC-USD
```

```python
import okx.PublicData as PublicData

flag = "0"  # Production trading: 0, Demo trading: 1

publicDataAPI = PublicData.PublicAPI(flag=flag)

# Get security fund balance information
result = publicDataAPI.get_insurance_fund(
    instType="SWAP",
    instFamily="BTC-USD"
)
print(result)
```

#### Request Parameters

| Parameter      | Type    | Required        | Description                                                                                                                                        |
|:---------------|:--------|:----------------|:---------------------------------------------------------------------------------------------------------------------------------------------------|
| instType       | String  | Yes             | Instrument type<br>`MARGIN`<br>`SWAP`<br>`FUTURES`<br>`OPTION`                                                                           |
| type           | String  | No              | Type<br>`liquidation_balance_deposit`<br>`bankruptcy_loss`<br>`rebalance`<br>Returns all types if not specified |
| instFamily     | String  | Conditional        | Instrument family<br>Required for `FUTURES`/`SWAP`/`OPTION` |
| ccy            | String  | Conditional        | Currency, only applicable to `MARGIN`                                                                                                              |
| before         | String  | No              | Pagination of data to return records newer than the requested `ts`                                                                                 |
| after          | String  | No              | Pagination of data to return records earlier than the requested `ts`                                                                               |
| limit          | String  | No              | Number of results per request. The maximum is `100`; The default is `100`                                                                          |

> Response Example

```json
{
    "code": "0",
    "data": [
        {
            "details": [
                {
                    "amt": "1343.1308",
                    "balance": "1369179138.7489",
                    "ccy": "ETH",
                    "ts": "1704883083000",
                    "type": "liquidation_balance_deposit"
                }
            ],
            "instFamily": "ETH-USD",
            "instType": "OPTION",
            "total": "1369179138.7489"
        }
    ],
    "msg": ""
}
```

#### Response Parameters

| Parameter          | Type             | Description                                                                                         |
|:-------------------|:-----------------|:----------------------------------------------------------------------------------------------------|
| total              | String           | The total balance of security fund, in `USD`                                                         |
| instFamily         | String           | Instrument family<br>Applicable to `FUTURES`/`SWAP`/`OPTION`                                                                               |
| instType |	String |	Instrument type |
| details            | Array of objects | security fund data                                                                                 |
| > balance          | String           | The balance of security fund                                                                       |
| > amt              | String           | The change in the balance of security fund<br>For `rebalance`, the net transfer amount of the day, with its sign |
| > ccy              | String           | The currency of security fund                                                                      |
| > type             | String           | The type of security fund<br>`liquidation_balance_deposit`<br>`bankruptcy_loss`<br>`rebalance`: fund transfers between the security fund and other platform accounts |
| > ts               | String           | The update timestamp of security fund. Unix timestamp format in milliseconds, e.g. `1597026383085` |

<aside class="notice">
Data is retained for the last 30 days. The `amt` of `liquidation_balance_deposit` and `bankruptcy_loss` records is generated once per day around 08:00 am (UTC). `rebalance` records are aggregated per day; days with a zero net amount are not returned.
</aside>
