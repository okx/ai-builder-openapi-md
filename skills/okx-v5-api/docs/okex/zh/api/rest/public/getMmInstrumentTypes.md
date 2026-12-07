---
site: okex
lang: zh
method: GET
path: /api/v5/public/mm-instrument-types
module: public
rest: https://www.okx.com
ws: wss://ws.okx.com
supported: true
---

<a id="public-data-rest-api-get-mm-instrument-types"></a>

#### 获取 GLP 币对分类类型 [overview-global-liquidity-program-glp-a-glp-b-get-glp-instrument-types]

获取 SPOT 和 SWAP 产品的 GLP-A / GLP-B 分类，用于查询产品所属的考核计划及考核池。交割合约和 Nitro Spreads 不区分交易对类型，所有交易对一起考核。GLP-C 产品请参见[获取 GLP-C 可参与产品](#overview-global-liquidity-program-glp-c-get-glp-c-eligible-instruments)。分类及交易量权重仅供参考，以 OKX 官网和计划手册为准。

##### 限速：每2秒5次请求
##### 限速规则：IP

##### HTTP请求

`GET /api/v5/public/mm-instrument-types`

> 请求示例

```shell
GET /api/v5/public/mm-instrument-types?instType=SWAP
```

```python
import okx.PublicData as PublicData

flag = "0"  # 实盘:0 , 模拟盘：1

publicDataAPI = PublicData.PublicAPI(flag=flag)

# 获取 GLP 币对分类类型
result = publicDataAPI.get_mm_instrument_types(
    instType="SWAP"
)
print(result)
```

##### 请求参数

| 参数名    | 类型   | 是否必须 | 描述 |
|:---------|:-------|:---------|:-----|
| instType | String | 否       | 产品类型<br>`SPOT`<br>`SWAP`<br>未指定时返回全部类型 |
| instId   | String | 否       | 产品ID，如 `BTC-USDT`、`BTC-USDT-SWAP`<br>指定时返回至多一条记录 |

> 返回结果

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

##### 返回参数

| **参数名** | **类型** | **描述** |
|:----------|:-------|:------------|
| instId    | String | 产品ID，如 `BTC-USDT-SWAP` |
| instType  | String | 产品类型<br>`SPOT`<br>`SWAP` |
| pairType  | String | GLP-A / GLP-B 分类类型。<br>`A`：Type A 交易对，按 GLP-A 未加权份额考核<br>`B-Crypto`：Type B 加密交易对，按 GLP-B 考核，交易量权重 1×<br>`B-TradFi`：Type B 传统金融交易对（现货和永续合约），按 GLP-B 考核，交易量权重 2×<br>`Type Special`：GLP 特殊交易对，按 GLP-B 考核，交易量权重 4× |
