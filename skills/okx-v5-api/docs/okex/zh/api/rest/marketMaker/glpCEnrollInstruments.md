---
site: okex
lang: zh
method: POST
path: /api/v5/users/glp-c/enroll-instruments
module: users
rest: https://www.okx.com
ws: wss://ws.okx.com
supported: true
---

<a id="overview-market-maker-program-post-enroll-glp-c-instruments"></a>

#### POST / 注册 GLP-C 产品 [overview-global-liquidity-program-glp-c-post-enroll-glp-c-instruments]

为一个或多个产品注册 GLP-C。注册对整个 participant 生效，并从当前分钟起计入考核。

##### 限速：5次/s
##### 限速规则：User ID
##### 权限：交易

##### HTTP请求

`POST /api/v5/users/glp-c/enroll-instruments`

> 请求示例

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

##### 请求参数

| **参数名** | **类型** | **是否必须** | **描述** |
| :--------- | :------- | :----------- | :------- |
| instsToEnroll | Array of objects | 是 | 要注册的产品 |
| > instType | String | 是 | 产品类型<br>`SPOT`<br>`PERP` |
| > instId | String | 是 | 产品 ID，如 `BTC-USDT` |

> 返回示例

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

##### 返回参数

| **参数名** | **类型** | **描述** |
| :--------- | :------- | :------- |
| enrolledInsts | Array of objects | 注册成功的产品 |
| > instType | String | 产品类型 |
| > instId | String | 产品 ID |
| failedInsts | Array of objects | 注册失败的产品，原因为产品无效或当前账户不可参与 |
| > instType | String | 产品类型 |
| > instId | String | 产品 ID |

<aside class="note">
注册已注册的产品时，该产品会在 <code>enrolledInsts</code> 中返回。本期不支持退出注册。
</aside>
