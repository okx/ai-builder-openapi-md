---
site: okex
lang: en
method: GET
path: /api/v5/users/glp-c/enroll/stats
module: users
rest: https://www.okx.com
ws: wss://ws.okx.com
supported: true
---

<a id="overview-market-maker-program-get-glp-c-enrollment-statistics"></a>

#### Get GLP-C enrollment statistics

Retrieve the total, registered and open-for-registration instrument counts.

##### Rate Limit: 5 requests per second
##### Rate limit rule: User ID
##### Permission: Read

##### HTTP Request

`GET /api/v5/users/glp-c/enroll/stats`

> Request Example

```shell
GET /api/v5/users/glp-c/enroll/stats?instType=SPOT
```

##### Request Parameters

| **Parameter** | **Type** | **Required** | **Description** |
| :------------ | :------- | :----------- | :-------------- |
| instType | String | Yes | Instrument type<br>`SPOT`<br>`PERP` |

> Response Example

```json
{
    "code": "0",
    "msg": "",
    "data": {
        "totalInstCount": 500,
        "registeredInstCount": 40,
        "availableInstCount": 460
    }
}
```

##### Response Parameters

| **Parameter** | **Type** | **Description** |
| :------------ | :------- | :-------------- |
| totalInstCount | Integer | Total number of instruments |
| registeredInstCount | Integer | Number of registered instruments |
| availableInstCount | Integer | Number of instruments open for registration |

<aside class="note">
<code>availableInstCount</code> is not necessarily equal to <code>totalInstCount</code> − <code>registeredInstCount</code>.
</aside>
