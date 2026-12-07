---
site: my
lang: zh
name: 获取风险保证金余额
method: GET
path: /api/v5/public/insurance-fund
module: public
rest: https://eea.okx.com
ws: wss://wseea.okx.com
supported: true
---

### 获取风险保证金余额 [public-data-rest-api-get-insurance-fund]

通过该接口获取系统风险保证金余额信息，返回最近30天的记录。

#### 限速：10次/2s
#### 限速规则：IP

#### HTTP请求

`GET /api/v5/public/insurance-fund`

> 请求示例

```shell
GET /api/v5/public/insurance-fund?instType=SWAP&instFamily=BTC-USD
```

```python
import okx.PublicData as PublicData

flag = "0"  # 实盘:0 , 模拟盘：1

publicDataAPI = PublicData.PublicAPI(flag=flag)

# 获取风险保证金余额
result = publicDataAPI.get_insurance_fund(
    instType="SWAP",
    instFamily="BTC-USD"
)
print(result)
```

#### 请求参数

| 参数名            | 类型   | 是否必须 | 描述                                                                                                            |
|:---------------| :----- |:-----|:--------------------------------------------------------------------------------------------------------------|
| instType       | String | 是    | 产品类型<br>`MARGIN`：币币杠杆<br>`SWAP`：永续合约<br>`FUTURES`：交割合约<br>`OPTION`：期权                                    |
| type           | String   | 否    | 风险保证金类型<br>`liquidation_balance_deposit`：强平注入 <br>`bankruptcy_loss`：穿仓亏损 <br>`rebalance`：资金调整 <br>默认返回全部类型 |
| instFamily     | String | 可选   | 交易品种<br>`交割`/`永续`/`期权`情况下，`instFamily`必传                                           |
| ccy            | String | 可选   | 币种， 仅适用`币币杠杆`，且必填写                                                                                            |
| before         | String | 否    | 请求此时间戳之后（更新的数据）的分页内容，传的值为对应接口的`ts`                                                                            |
| after          | String | 否    | 请求此时间戳之前（更旧的数据）的分页内容，传的值为对应接口的`ts`                                                                            |
| limit          | String | 否    | 分页返回的结果集数量，最大为100，不填默认返回100条                                                                                  |

> 返回结果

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

#### 返回参数

| **参数名** | **类型**           | **描述**                                    |
| :--------- |:-----------------|:------------------------------------------|
| total        | String           | 平台风险保证金总计，单位为USD                          |
| instFamily        | String           | 交易品种<br>适用于`交割`/`永续`/`期权`                     |
| instType | String | 产品类型 |
| details        | Array of objects | 风险保证金详情                                   |
| > balance     | String           | 风险保证金总量                                   |
| > amt       | String           | 风险保证金更新数量<br>type为`rebalance`时，为当日划转净额，保留正负号 |
| > ccy     | String           | 风险保证金总量对应的币种                              |
| > type     | String           | 风险保证金类型<br>`liquidation_balance_deposit`：强平注入<br>`bankruptcy_loss`：穿仓亏损<br>`rebalance`：资金调整，风险保证金与平台其他账户之间的资金划转 |
| > ts        | String           | 风险保证金更新时间，Unix时间戳的毫秒数格式，如 `1597026383085` |

<aside class="notice">
数据保留最近30天。type 为 `liquidation_balance_deposit` 或 `bankruptcy_loss` 时，`amt` 数据一天产生一次，每天下午4点左右（UTC+8）更新。`rebalance` 记录按日汇总，当日净额为0时不返回。
</aside>
