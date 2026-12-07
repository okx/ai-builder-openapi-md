---
site: okex
lang: zh
name: 获取自动赚币信息
method: GET
path: /api/v5/account/auto-earn-info
module: account
rest: https://www.okx.com
ws: wss://ws.okx.com
supported: true
---

### 获取自动赚币信息 [trading-account-rest-api-get-auto-earn-info]

获取支持自动赚币的币种，以及各币种当前的自动赚币年化收益率和自动赚币额度。无论该币种是否已开启自动赚币，都会返回年化收益率。

#### 限速：5次/2s

#### 限速规则：User ID

#### HTTP请求

`GET /api/v5/account/auto-earn-info`

> 请求示例

```shell
GET /api/v5/account/auto-earn-info?ccy=USDT
```

#### 请求参数

| **参数名** | **类型** | **是否必须** | **描述** |
| --- | --- | --- | --- |
| ccy | String | 否 | 币种，如 `BTC`<br>不填写时，返回所有支持自动赚币的币种 |
| earnType | String | 否 | 自动赚币类型<br>`0`: 自动赚币 (自动出借、自动质押) <br>`1`: 自动赚币（USDG 赚币）<br> 默认值为 `0` |

> 返回结果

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

#### 返回参数

| **参数名** | **类型** | **描述** |
| --- | --- | --- |
| ccy | String | 币种，如 `BTC` |
| earnType | String | 自动赚币类型<br>`0`: 自动赚币 (自动出借、自动质押) <br>`1`: 自动赚币（USDG 赚币）|
| earnApr | String | 当前自动赚币年化收益率，如 `0.0315` 代表 `3.15%` |
| earnQuota | String | 母账户的自动赚币额度，单位为 `ccy`<br>母账户与子账户共享同一额度。<br>无上限时返回 `""` |

<aside class="notice">
如果指定的 <code>ccy</code> 不支持指定的 <code>earnType</code>，返回空数组。
</aside>
