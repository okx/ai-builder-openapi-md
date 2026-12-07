---
site: okex
lang: en
method: POST
path: /api/v5/users/glp-c/enroll-instruments
module: users
rest: https://www.okx.com
ws: wss://ws.okx.com
supported: true
---

<a id="overview-market-maker-program-post-enroll-glp-c-instruments"></a>

#### POST / Enroll GLP-C instruments

Enroll one or more instruments in GLP-C. Enrollment applies to the whole participant and is assessed from the current minute.

##### Rate Limit: 5 requests per second
##### Rate limit rule: User ID
##### Permission: Trade

##### HTTP Request

`POST /api/v5/users/glp-c/enroll-instruments`

> Request Example

```shell
POST /api/v5/users/glp-c/enroll-instruments
body
{
    "instsToEnroll": [
        {"instType": "SPOT", "instId": "BTC-USDT"},
        {"instType": "PERP", "instId": "BTC-USDT"}
    ]
}
```

##### Request Parameters

| **Parameter** | **Type** | **Required** | **Description** |
| :------------ | :------- | :----------- | :-------------- |
| instsToEnroll | Array of objects | Yes | Instruments to enroll |
| > instType | String | Yes | Instrument type<br>`SPOT`<br>`PERP` |
| > instId | String | Yes | Instrument ID, e.g. `BTC-USDT` |

> Response Example

```json
{
    "code": "0",
    "msg": "",
    "data": {
        "enrolledInsts": [
            {"instType": "SPOT", "instId": "BTC-USDT"}
        ],
        "failedInsts": [
            {"instType": "PERP", "instId": "BTC-USDT"}
        ]
    }
}
```

##### Response Parameters

| **Parameter** | **Type** | **Description** |
| :------------ | :------- | :-------------- |
| enrolledInsts | Array of objects | Instruments enrolled successfully |
| > instType | String | Instrument type |
| > instId | String | Instrument ID |
| failedInsts | Array of objects | Instruments that failed to enroll, because they are invalid or not eligible for the account |
| > instType | String | Instrument type |
| > instId | String | Instrument ID |

<aside class="note">
Enrolling an instrument that is already enrolled returns it in <code>enrolledInsts</code>. Withdrawal is not supported in this phase.
</aside>
