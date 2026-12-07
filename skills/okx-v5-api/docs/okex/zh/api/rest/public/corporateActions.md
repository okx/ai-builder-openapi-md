---
site: okex
lang: zh
name: 获取公司行动
method: GET
path: /api/v5/public/corporate-actions
module: public
rest: https://www.okx.com
ws: wss://ws.okx.com
supported: true
---

### 获取公司行动 [public-data-rest-api-get-corporate-actions]

查询底层股票的公司行动事件、计划执行时间、处理状态及关联产品的交易状态。

#### 限速：1次/2s
#### 限速规则：IP

#### HTTP请求

`GET /api/v5/public/corporate-actions`

> 请求示例

```shell
GET /api/v5/public/corporate-actions?ticker=ZM&limit=20
```

#### 请求参数

| 参数名 | 类型 | 是否必须 | 描述 |
|:------|:-----|:--------|:----|
| ticker | String | 否 | 底层股票代码，如 `AAPL`。与 `instId` 互斥。 |
| instId | String | 否 | 产品 ID，如 `AAPL-USDT-SWAP`。系统会先解析其对应的底层股票，再返回该股票的 CA 事件，因此 `instruments` 中可能包含其他关联产品。与 `ticker` 互斥。 |
| limit | String | 否 | 每次请求返回的结果数。最大 `100`，默认 `20`。 |
| after | String | 否 | 请求此 `caEventId` 之前（更旧）的数据，不包含该值。 |
| before | String | 否 | 请求此 `caEventId` 之后（更新）的数据，不包含该值。 |

> 返回示例

```json
{
    "code": "0",
    "msg": "",
    "data": [
        {
            "dataStatus": "SUCCESS",
            "dataAsOf": "2026-12-02T04:14:46.984Z",
            "nextAfter": null,
            "events": [
                {
                    "caEventId": "7630bcb79336fdaba79261a25d0bb2e2",
                    "eventVersion": 1,
                    "underlying": "ZM",
                    "bbGlobalId": "BBG0042V6JM8",
                    "exchange": "XNGS",
                    "actionType": "CASH_DIVIDEND",
                    "caClass": "DIVIDEND",
                    "dividendSize": "SMALL",
                    "cashDividend": "USD 0.25 / share",
                    "status": "SCHEDULED",
                    "plannedCutoverAt": "2026-12-03T01:00:00Z",
                    "instruments": [
                        {
                            "instId": "ZM-USDT-SWAP",
                            "state": "live"
                        },
                        {
                            "instId": "XZM-USDT",
                            "state": "live"
                        }
                    ]
                }
            ]
        }
    ]
}
```

#### 返回参数

| 参数名 | 类型 | 描述 |
|:------|:-----|:----|
| dataStatus | String | 数据状态。<br>`SUCCESS`：查询成功<br>`PARTIAL_DATA`：部分数据不完整，或使用了可用的旧缓存。 |
| dataAsOf | String | 本次结果的采集基准时间，UTC ISO 8601 格式，以 `Z` 结尾，如 `2026-11-11T12:25:48.730Z`。小数秒位数不固定。 |
| nextAfter | String | 下一页的分页游标。`null` 表示没有下一页。 |
| events | Array of objects | 公司行动事件列表 |
| > caEventId | String | 公司行动事件 ID |
| > eventVersion | Integer | 事件版本号，如 `1`。当事件详情更新时递增。 |
| > underlying | String | 底层股票代码，如 `AAPL` |
| > bbGlobalId | String | Bloomberg 全球标识符 |
| > exchange | String | 股票上市交易所的 MIC 代码，如 `XNAS` |
| > actionType | String | 公司行动类型。<br>`CASH_DIVIDEND`：现金分红<br>`STOCK_SPLIT`：股票拆分<br>`REVERSE_STOCK_SPLIT`：反向股票拆分<br>`STOCK_DIVIDEND`：股票分红<br>`SPINOFF`：分拆上市 |
| > caClass | String | 公司行动分类。<br>`DIVIDEND`：分红<br>`SPLIT`：拆股<br>`RENAME`：更名 |
| > dividendSize | String | 分红规模分类。仅当 `actionType` 为 `CASH_DIVIDEND` 时适用。<br>`PENDING`：待定<br>`SMALL`：小额<br>`LARGE`：大额 |
| > cashDividend | String | 现金分红描述，如 `USD 0.25 / share`。仅当 `actionType` 为 `CASH_DIVIDEND` 时返回。 |
| > ratioFrom | String | 股票拆分源比例。仅当 `actionType` 涉及拆分时适用。否则返回空字符串 `""`。 |
| > ratioTo | String | 股票拆分目标比例。仅当 `actionType` 涉及拆分时适用。否则返回空字符串 `""`。 |
| > status | String | 事件处理状态。<br>`UPCOMING`：即将发生<br>`SCHEDULED`：已计划<br>`PREPARING`：准备中<br>`PRE_PAUSE`：暂停前<br>`PROGRESSING`：进行中<br>`COMPLETED`：已完成 |
| > plannedCutoverAt | String | 计划执行时间，UTC ISO 8601 格式，如 `2026-12-03T01:00:00Z`。 |
| > instruments | Array of objects | 受影响的 OKX 产品及其交易状态 |
| >> instId | String | 产品 ID，如 `AAPL-USDT-SWAP` |
| >> state | String | 产品交易状态。<br>`live`：交易中<br>`rebase`：重新定基<br>`post_only`：只可挂单<br>`suspend`：暂停交易 |
