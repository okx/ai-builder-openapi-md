---
site: okex
lang: zh
name: WS / 策略委托订单频道
type: guide
---

### WS / 策略委托订单频道 [order-book-trading-algo-trading-ws-algo-orders-channel]

获取策略委托订单，首次订阅不推送，只有当下单、撤单等事件触发时，推送数据

**推送限制：** 对于计划委托（`ordType=trigger`），触发后因余额不足导致委托失败（`failCode=51008`）时，本频道目前不会推送相应的 `order_failed` 状态更新。请通过 REST API 查询策略委托单状态及失败原因。

#### 服务地址

/ws/v5/business (需要登录)

> 请求示例：单个

```shell
{
  	"id": "1512",
	"op": "subscribe",
	"args": [{
		"channel": "orders-algo",
		"instType": "FUTURES",
		"instFamily": "BTC-USD",
		"instId": "BTC-USD-200329"
	}]
}
```

```python
import asyncio

from okx.websocket.WsPrivateAsync import WsPrivateAsync

def callbackFunc(message):
    print(message)

async def main():

    ws = WsPrivateAsync(
        apiKey = "YOUR_API_KEY",
        passphrase = "YOUR_PASSPHRASE",
        secretKey = "YOUR_SECRET_KEY",
        url = "wss://ws.okx.com/ws/v5/business",
        useServerTime=False
    )
    await ws.start()
    args = [{
		"channel": "orders-algo",
		"instType": "FUTURES",
		"instFamily": "BTC-USD",
		"instId": "BTC-USD-200329"
	}]

    await ws.subscribe(args, callback=callbackFunc)
    await asyncio.sleep(10)

    await ws.unsubscribe(args, callback=callbackFunc)
    await asyncio.sleep(10)

asyncio.run(main())

```

> 请求示例

```shell
{
  	"id": "1512",
	"op": "subscribe",
	"args": [{
		"channel": "orders-algo",
		"instType": "FUTURES",
		"instFamily": "BTC-USD"
	}]
}
```

```python
import asyncio

from okx.websocket.WsPrivateAsync import WsPrivateAsync

def callbackFunc(message):
    print(message)

async def main():

    ws = WsPrivateAsync(
        apiKey = "YOUR_API_KEY",
        passphrase = "YOUR_PASSPHRASE",
        secretKey = "YOUR_SECRET_KEY",
        url = "wss://ws.okx.com/ws/v5/business",
        useServerTime=False
    )
    await ws.start()
    args = [{
		"channel": "orders-algo",
		"instType": "FUTURES",
		"instFamily": "BTC-USD"
	}]

    await ws.subscribe(args, callback=callbackFunc)
    await asyncio.sleep(10)

    await ws.unsubscribe(args, callback=callbackFunc)
    await asyncio.sleep(10)

asyncio.run(main())

```

#### 请求参数

| 参数               | 类型     | 是否必须 | 描述                                                                                              |
|:-----------------|:-------|------|:------------------------------------------------------------------------------------------------|
| id     | String | 否       | 消息的唯一标识。<br>用户提供，返回参数中会返回以便于找到相应的请求。<br>字母（区分大小写）与数字的组合，可以是纯字母、纯数字且长度必须要在1-32位之间。 |
| op               | String | 是    | 操作<br>`subscribe`<br>`unsubscribe`                                                               |
| args             | Array of objects  | 是    | 请求订阅的频道列表                                                                                       |
| > channel        | String | 是    | 频道名<br>`orders-algo`                                                                               |
| > instType       | String | 是    | 产品类型<br>`SPOT`：币币<br>`MARGIN`：币币杠杆<br>`SWAP`：永续合约<br>`FUTURES`：交割合约<br>`ANY`：全部 |
| > instFamily     | String | 否    | 交易品种<br>适用于`交割`/`永续`/`期权`                                                                                        |
| > instId         | String | 否    | 产品ID                                                                                            |

> 成功返回示例：单个

```json
{
  	"id": "1512",
	"event": "subscribe",
	"arg": {
		"channel": "orders-algo",
		"instType": "FUTURES",
		"instFamily": "BTC-USD",
		"instId": "BTC-USD-200329"
	},
	"connId": "a4d3ae55"
}
```

> 成功返回示例

```json
{
  	"id": "1512",
	"event": "subscribe",
	"arg": {
		"channel": "orders-algo",
		"instType": "FUTURES",
		"instFamily": "BTC-USD"
	},
	"connId": "a4d3ae55"
}
```

> 失败返回示例

```json
{
  "id": "1512",
	"event": "error",
	"code": "60012",
	"msg": "Invalid request: {\"op\": \"subscribe\", \"argss\":[{ \"channel\" : \"orders-algo\", \"instType\" : \"FUTURES\"}]}",
	"connId": "a4d3ae55"
}
```
#### 返回参数

| 参数               | 类型     | 是否必须 | 描述                                                                                              |
|:-----------------|:-------|------|:------------------------------------------------------------------------------------------------|
| id     | String | 否       | 消息的唯一标识 |
| event            | String | 是    | 事件<br>`subscribe`<br>`unsubscribe`<br>`error`                                                    |
| arg              | Object | 否    | 订阅的频道                                                                                           |
| > channel        | String | 是    | 频道名                                                                                             |
| > instType       | String | 是    | 产品类型<br>`SPOT`：币币<br>`MARGIN`：币币杠杆<br>`SWAP`：永续合约<br>`FUTURES`：交割合约<br>`ANY`：全部 |
| > instFamily     | String | 否    | 交易品种<br>适用于`交割`/`永续`/`期权`                                                                                            |
| > instId         | String | 否    | 产品ID                                                                                            |
| code             | String | 否    | 错误码                                                                                             |
| msg              | String | 否    | 错误消息                                                                                            |
| connId   | String   | 是  | WebSocket连接ID |
> 推送示例：单个

```json
{
	"arg": {
		"channel": "orders-algo",
        "uid": "77982378738415879",
		"instType": "FUTURES",
		"instId": "BTC-USD-200329"
	},
	"data": [{
		"actualPx": "0",
		"actualSide": "",
		"actualSz": "0",
		"algoClOrdId": "",
		"algoId": "581878926302093312",
        "attachAlgoOrds": [],
		"amendResult": "",
		"cTime": "1685002746818",
        "uTime": "1708679675245",
		"ccy": "",
		"clOrdId": "",
		"closeFraction": "",
		"failCode": "",
		"instId": "BTC-USDC",
		"instType": "SPOT",
		"last": "26174.8",
		"lever": "0",
		"notionalUsd": "11.0",
		"ordId": "",
		"ordIdList": [],
		"ordPx": "",
		"ordType": "conditional",
		"posSide": "",
		"quickMgnType": "",
		"reduceOnly": "false",
		"reqId": "",
		"side": "buy",
		"slOrdPx": "",
		"slTriggerPx": "",
		"slTriggerPxType": "",
		"state": "live",
		"sz": "11",
		"tag": "",
		"tdMode": "cross",
		"tgtCcy": "quote_ccy",
		"tpOrdPx": "-1",
		"tpTriggerPx": "1",
		"tpTriggerPxType": "last",
		"triggerPx": "",
		"triggerTime": "",
		"tradeQuoteCcy": "USDC",
		"amendPxOnTriggerType": "0",
        "linkedOrd":{
            "ordId":"98192973880283"
        },
		"isTradeBorrowMode": ""
	}]
}
```

#### 推送数据参数

| **参数名**                | **类型**          | **描述**                                                                                                        |
|:-----------------------|:----------------|:--------------------------------------------------------------------------------------------------------------|
| arg                    | Object          | 订阅成功的频道                                                                                                       |
| > channel              | String          | 频道名                                                                                                           |
| > uid                  | String          | 用户标识                                                                                                          |
| > instType             | String          | 产品类型                                                                                                          |
| > instFamily           | String          | 交易品种<br>适用于`交割`/`永续`/`期权`                                                                                         |
| > instId               | String          | 产品ID                                                                                                          |
| data                   | Array of objects           | 订阅的数据                                                                                                         |
| > instType             | String          | 产品类型                                                                                                          |
| > instId               | String          | 产品ID                                                                                                          |
| > ccy                    | String          | 保证金币种，适用于`逐仓杠杆`及`合约模式`下的`全仓杠杆`订单以及交割、永续和期权合约订单。                                                                                                                                                                                                                                                   |
| > ordId                | String          | 最新一笔订单ID，与策略委托订单关联的订单ID，即将废弃。                                                                                 |
| > ordIdList            | Array of strings          | 订单ID列表，当止盈止损存在市价拆单时，会有多个。 对于追逐委托（trigger+chase），该字段为空——参见 `subAlgoIdList`。                                                                                     |
| > subAlgoIdList        | Array of strings          | 计划委托触发时生成的策略委托单 `algoId`。当 `advanceOrdType` 为 `chase` 时，在触发后存放生成的追逐委托 `algoId`，触发前为空。与 `ordIdList` 对应，后者记录生成的普通订单。 |
| > algoId               | String          | 策略委托单ID                                                                                                       |
| > clOrdId              | String          | 客户自定义订单ID                                                                                                     |
| > sz                   | String          | 委托数量，`币币/币币杠杆` 以币为单位；`交割`/`永续`/`期权` 以张为单位                                                                         |
| > ordType              | String          | 订单类型<br>`conditional`：单向止盈止损 <br>`oco`：双向止盈止损<br>`trigger`：计划委托 <br>`chase`：追逐限价委托                                              |
| > side                 | String          | 订单方向，`buy`  `sell`                                                                                            |
| > posSide              | String          | 持仓方向 <br>`long`：开平仓模式开多<br>`short`：开平仓模式开空<br>`net`：买卖模式                                                      |
| > tdMode               | String          | 交易模式<br>保证金模式      `cross`：全仓  `isolated`：逐仓 <br>非保证金模式  `cash`：现金                                            |
| > tgtCcy               | String          | 币币市价单委托数量`sz`的单位<br>`base_ccy`：交易货币<br>`quote_ccy`：计价货币<br>仅适用于`币币`市价订单<br>默认买单为`quote_ccy`，卖单为`base_ccy`     |
| > lever                | String          | 杠杆倍数，0.01到125之间的数值，仅适用于 `币币杠杆/交割/永续`                                                                          |
| > state                | String          | 订单状态 <br>`live`：待生效<br>`effective`：已生效<br>`canceled`：已撤销<br>`order_failed`：委托失败<br>`partially_failed`：部分委托失败<br>`partially_effective`: 部分生效<br>注意：计划委托触发后因余额不足（`failCode=51008`）导致的 `order_failed` 状态更新目前不推送，详见本频道的推送限制说明。 |
| > tpTriggerPx          | String          | 止盈触发价                                                                                                         |
| > tpTriggerPxType      | String          | 止盈触发价类型<br>`last`：最新价格<br>`index`：指数价格<br>`mark`：标记价格                                                         |
| > tpOrdPx              | String          | 止盈委托价，委托价格为`-1`时，执行市价止盈                                                                                       |
| > slTriggerPx          | String          | 止损触发价                                                                                                         |
| > slTriggerPxType      | String          | 止损触发价类型<br>`last`：最新价格<br>`index`：指数价格<br>`mark`：标记价格                                                         |
| > slOrdPx              | String          | 止损委托价委托价格为`-1`时，执行市价止损                                                                                        |
| > triggerPx            | String          | 计划委托单的触发价格                                                                                                    |
| > triggerPxType        | String          | 计划委托单的触发价类型<br>`last`：最新价格<br>`index`：指数价格<br>`mark`：标记价格                                                     |
| > ordPx                | String          | 计划委托单的委托价格                                                                                                    |
| > advanceOrdType       | String          | 计划委托的子订单类型。<br>`fok`：全部成交或立即取消<br>`ioc`：立即成交并取消剩余<br>`chase`：追逐限价委托<br>默认为空。                                         |
| > advChaseParams       | Array of objects | 追逐参数。当 `advanceOrdType` 为 `chase` 时返回。 |
| >> chaseType           | String | 追逐距离单位。`distance` 或 `ratio`。 |
| >> chaseVal            | String | 追逐值。`0` 表示直接跟随买一价/卖一价；大于 `0` 表示距离。 |
| >> maxChaseType        | String | 最大追逐距离单位。`distance` 或 `ratio`。 |
| >> maxChaseVal         | String | 最大追逐距离值。 |
| > last                 | String          | 下单时的最新成交价                                                                                                     |
| > actualSz             | String          | 实际委托量                                                                                                         |
| > actualPx             | String          | 实际委价                                                                                                          |
| > tag                  | String          | 订单标签                                                                                                          |
| > notionalUsd          | String          | 委托单预估美元价值                                                                                                     |
| > actualSide           | String          | 实际触发方向<br>`sl`：止损<br>`tp`：止盈<br/>仅适用于`单向止盈止损委托`和`双向止盈止损委托`                                                    |
| > triggerTime          | String          | 策略委托触发时间，Unix时间戳的毫秒数格式，如 `1597026383085`                                                                      |
| > reduceOnly           | String          | 是否只减仓，`true` 或 `false`                                                                                        |
| > failCode             | String          | 策略触发失败的原因码。对于本频道推送的数据，已撤销和已生效时为空字符串，委托失败时有值。<br>仅适用于单向止盈止损委托、双向止盈止损委托、移动止盈止损委托、计划委托。<br>注意：计划委托触发后因余额不足（`failCode=51008`）导致委托失败时，本频道目前不推送该事件，请通过 REST API 查询。 |
| > algoClOrdId          | String          | 客户自定义策略订单ID                                                                                                   |
| > reqId                | String          | 修改订单时使用的request ID，如果没有修改，该字段为""                                                                              |
| > amendResult          | String          | 修改订单的结果<br>`-1`：失败<br>`0`：成功																		                                                                |
| > amendPxOnTriggerType | String            | 是否启用开仓价止损，仅适用于分批止盈的止损订单<br>`0`：不开启，默认值 <br>`1`：开启                                                             |
| > attachAlgoOrds       | Array of objects | 附带止盈止损或移动止盈止损订单信息<br>适用于`合约模式/跨币种保证金模式/组合保证金模式`                                                                     |
| >> attachAlgoClOrdId   | String          | 下单附带止盈止损或移动止盈止损时，客户自定义的策略订单ID，字母（区分大小写）与数字的组合，可以是纯字母、纯数字且长度要在1-32位之间。<br>订单完全成交，下附带策略委托单时，该值会传给algoClOrdId。          |
| >> tpTriggerPx         | String          | 止盈触发价，如果填写此参数，必须填写`止盈委托价`                                                                                     |
| >> tpTriggerRatio      | String          | 止盈触发比例，0.3 代表 30% <br> 仅适用于`交割`/`永续`合约                                                                            |
| >> tpTriggerPxType     | String          | 止盈触发价类型<br>`last`：最新价格<br>`index`：指数价格<br>`mark`：标记价格                                                         |
| >> tpOrdPx             | String          | 止盈委托价，如果填写此参数，必须填写`止盈触发价`<br>委托价格为`-1`时，执行市价止盈                                                                |
| >> slTriggerPx         | String          | 止损触发价，如果填写此参数，必须填写`止损委托价`                                                                                     |
| >> slTriggerRatio      | String          | 止损触发比例，0.3 代表 30% <br> 仅适用于`交割`/`永续`合约                                                                            |
| >> slTriggerPxType     | String          | 止损触发价类型<br>`last`：最新价格<br>`index`：指数价格<br>`mark`：标记价格                                                         |
| >> slOrdPx             | String          | 止损委托价，如果填写此参数，必须填写`止损触发价`<br>委托价格为`-1`时，执行市价止损                                                                |
| >> callbackRatio       | String | 回调幅度的比例，如 `0.05` 代表 5% |
| >> callbackSpread      | String | 回调幅度的价距 |
| >> activePx            | String | 激活价格 |
| > linkedOrd            | Object            | 止盈订单信息，仅适用于止损单，且该止损订单来自包含限价止盈单的双向止盈止损订单                                                                                      |
| >> ordId               | String            | 订单 ID                                                                                                         |
| > cTime                | String            | 订单创建时间，Unix时间戳的毫秒数格式，如 `1597026383085`                                                                        |
| > uTime                | String            | 订单更新时间，Unix时间戳的毫秒数格式，如 1597026383085                                                                          |
| > isTradeBorrowMode            | String            | 是否自动借币<br> true：自动借币<br> false：不自动借币<br>仅适用于计划委托、移动止盈止损和 时间加权策略                                                                                  |
| > chaseType            | String | 追逐类型。仅适用于`追逐限价委托`。 |
| > chaseVal             | String | 追逐值。仅适用于`追逐限价委托`。               |
| > maxChaseType         | String | 最大追逐值的类型。仅适用于`追逐限价委托`。          |
| > maxChaseVal          | String | 最大追逐值。仅适用于`追逐限价委托`。             |
| > tradeQuoteCcy | String	 | 用于交易的计价币种。 |
