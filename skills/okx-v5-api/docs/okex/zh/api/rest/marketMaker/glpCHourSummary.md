---
site: okex
lang: zh
method: GET
path: /api/v5/users/glp-c/quote-assessment/hour/summary
module: users
rest: https://www.okx.com
ws: wss://ws.okx.com
supported: true
---

<a id="overview-market-maker-program-get-glp-c-hourly-assessment-summary"></a>

#### 获取 GLP-C 小时考核汇总 [overview-global-liquidity-program-glp-c-get-glp-c-hourly-assessment-summary]

获取每小时的达标产品数量及计算得出的 GLP-C 等级。

##### 限速：5次/s
##### 限速规则：User ID
##### 权限：读取

##### HTTP请求

`GET /api/v5/users/glp-c/quote-assessment/hour/summary`

> 请求示例

```shell
GET /api/v5/users/glp-c/quote-assessment/hour/summary?instType=PERP&beginTs=1795150800000&endTs=1795158000000
```

##### 请求参数

| **参数名** | **类型** | **是否必须** | **描述** |
| :--------- | :------- | :----------- | :------- |
| instType | String | 否 | 产品类型<br>`SPOT`<br>`PERP`（含 X-Perp）<br>不传时两者均返回 |
| beginTs | Integer | 是 | 开始时间，Unix 毫秒时间戳。须在最近 72 小时内 |
| endTs | Integer | 是 | 结束时间，Unix 毫秒时间戳。不晚于请求时间。可包含当前小时 |

> 返回示例

```json
{
    "code": "0",
    "msg": "",
    "data": [
        {
            "assessmentHour": "1795150800000",
            "instType": "SWAP",
            "state": "finalized",
            "registeredInstCount": "47",
            "qualifiedInstCount": "23",
            "qualifiedInstRatio": "0.4893617021",
            "tier": "3",
            "intendedEffectiveHour": "1795154400000"
        },
        {
            "assessmentHour": "1795158000000",
            "instType": "SWAP",
            "state": "in_progress",
            "registeredInstCount": "47",
            "qualifiedInstCount": "0",
            "qualifiedInstRatio": "0.0000000000",
            "tier": "",
            "intendedEffectiveHour": "1795161600000"
        }
    ]
}
```

##### 返回参数

| **参数名** | **类型** | **描述** |
| :--------- | :------- | :------- |
| assessmentHour | String | 考核小时的开始时间，Unix 毫秒时间戳 |
| instType | String | 产品类型<br>`SPOT`<br>`SWAP`（含 X-Perp） |
| state | String | `in_progress`：当前小时，结果为临时值<br>`finalized`<br>`delayed`：已结束但尚未最终确定 |
| registeredInstCount | String | 该小时参与考核的已注册产品数 |
| qualifiedInstCount | String | 达标产品数 |
| qualifiedInstRatio | String | qualifiedInstCount ÷ registeredInstCount，保留 10 位小数 |
| tier | String | GLP-C 等级，直接按该小时的达标产品数量计算。`1`：≥ 40（VIP 9 Maker）；`2`：30–39（VIP 8）；`3`：20–29（VIP 7）；`4`：10–19（VIP 6）。少于 10 个或未知时返回 `""`。对于当前小时，为下一小时的预估等级。 |
| intendedEffectiveHour | String | 该结果预计生效的小时，Unix 毫秒时间戳 |

<aside class="note">
结果按 <code>assessmentHour</code> 升序排列，同一小时内 <code>SPOT</code> 排在 <code>SWAP</code> 之前。<code>tier</code> 和 <code>intendedEffectiveHour</code> 不代表实际适用的费率等级。
</aside>
