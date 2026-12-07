---
site: okex
lang: zh
method: GET
path: /api/v5/users/glp-c/enroll/stats
module: users
rest: https://www.okx.com
ws: wss://ws.okx.com
supported: true
---

<a id="overview-market-maker-program-get-glp-c-enrollment-statistics"></a>

#### 获取 GLP-C 注册统计 [overview-global-liquidity-program-glp-c-get-glp-c-enrollment-statistics]

获取产品总数、已注册产品数及可注册产品数。

##### 限速：5次/s
##### 限速规则：User ID
##### 权限：读取

##### HTTP请求

`GET /api/v5/users/glp-c/enroll/stats`

> 请求示例

```shell
GET /api/v5/users/glp-c/enroll/stats?instType=SPOT
```

##### 请求参数

| **参数名** | **类型** | **是否必须** | **描述** |
| :--------- | :------- | :----------- | :------- |
| instType | String | 是 | 产品类型<br>`SPOT`<br>`PERP` |

> 返回示例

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

##### 返回参数

| **参数名** | **类型** | **描述** |
| :--------- | :------- | :------- |
| totalInstCount | Integer | 产品总数 |
| registeredInstCount | Integer | 已注册产品数 |
| availableInstCount | Integer | 可注册产品数 |

<aside class="note">
<code>availableInstCount</code> 不一定等于 <code>totalInstCount</code> − <code>registeredInstCount</code>。
</aside>
