---
site: my
lang: zh
name: 获取 TVB 被邀请人列表
method: GET
path: /api/v5/affiliate/tvb/invitee/list
module: affiliate
rest: https://eea.okx.com
ws: wss://wseea.okx.com
supported: true
---

### 获取 TVB 被邀请人列表 [affiliate-rest-api-get-tvb-invitee-list]

本节数据适用于采用 TVB 激励模式的节点账户。在 TVB（交易量返佣，Trading Volume Bonus）模式下，奖励根据来自适用司法辖区的被邀请人所产生的符合条件的交易量计算。本接口返回 TVB 模式下归属于节点账户的用户列表。

#### 限速：3次/s
#### 限速规则：User ID
#### HTTP请求

`GET /api/v5/affiliate/tvb/invitee/list`

> 请求示例

```shell
GET /api/v5/affiliate/tvb/invitee/list?periodType=last_30d&page=1&limit=100

# 查询 EU 区域的指定被邀请人
GET /api/v5/affiliate/tvb/invitee/list?periodType=last_30d&inviteeSiteDC=2&uids=855082962927686909,855082962927686910
```

#### 请求参数

| **参数名**   | **类型**          | **是否必须** | **描述** |
| :---------- | :---------------- | :---------- | :------- |
| periodType  | String            | 否          | 指标字段的统计窗口。<br>`last_7d`<br>`last_30d`<br>`this_month`<br>`last_month`<br>`this_week`<br>`today`<br>`total`<br>`custom`：自定义窗口，需配合 `begin` 与 `end` 使用。<br>默认为 `total`。<br>该窗口按活动时间对指标字段（`validVol` / `eligibleVol` / `validDepAmt` 及汇总聚合值）进行统计，也可能影响返回的被邀请人明细行：选定窗口内没有匹配数据的被邀请人可能不出现在列表中。明细行还受 `feeTier` / `keyword` / `uids` / `inviteeSiteDC` 筛选。查询当前直接邀请关系请使用邀请关系查询接口。汇总聚合值不随分页变化；其适用的过滤条件见表下说明。 |
| begin       | String            | 条件必填     | 自定义统计窗口起始时间，Unix时间戳的毫秒数格式。当 `periodType=custom` 时必填，需与 `end` 同时传入。包含端点。用于自定义窗口——`periodType=custom`，或省略 `periodType` 且同时传入 `begin` 与 `end`。 |
| end         | String            | 条件必填     | 自定义统计窗口结束时间，Unix时间戳的毫秒数格式。当 `periodType=custom` 时必填，需与 `begin` 同时传入。包含端点。用于自定义窗口——`periodType=custom`，或省略 `periodType` 且同时传入 `begin` 与 `end`。 |
| feeTier     | Array of strings  | 否          | 按被邀请人手续费等级代码过滤：`0` = Regular，`10`–`18` = VIP1–VIP9。仅接受数字。此请求过滤器与返回的 `level` 字段不同，后者返回展示名称——见返回参数说明。 |
| tradeType   | String            | 否          | 交易量指标的交易产品类型（用于选择读取哪类产品的金额，而非筛选被邀请人）。<br>`ALL`<br>`SPOT`<br>`DERIVATIVE`<br>`BSC`<br>默认为 `ALL`。 |
| keyword     | String            | 否          | 按单个正整数被邀请人 UID 精确匹配。不传、传空字符串或仅含空白字符时，不按 `keyword` 筛选。整个参数值的首尾空白会被忽略。逗号分隔的值仅在每一项均为同一个 UID 时接受：`123,123` 等价于 `123`，`123,456` 则被拒绝。空项、参数值内部的空格、非数字或非正数项均被拒绝。与 `uids` 同时生效时取交集。 |
| uids        | String            | 否          | 将被邀请人明细行限定为这些被邀请人 UID。多个正整数 UID 以英文逗号分隔，去重后最多 100 个，如 `855082962927686909,855082962927686910`。<br>不传时不按 UID 缩小明细范围。显式传入空值、空项、空格、非数字或非正数，或去重后超过 100 个 UID，将作为参数错误被拒绝。<br>不存在或当前不是您被邀请人的 UID 不会返回。与 `keyword` 及其他过滤条件求交集后若无剩余 UID，`invitees` 为空——不会改为返回全量列表。 |
| inviteeSiteDC | String          | 否          | 按被邀请人账户所属区域筛选明细。<br>`1`：HK<br>`2`：EU<br>`3`：US<br>传 `0` 或不传时按 `2` 处理。空字符串或其他取值将作为参数错误被拒绝。 |
| orderBy     | String            | 否          | 排序字段。<br>`joinTime`<br>`validDepAmt`<br>`validVol`<br>默认为 `joinTime`。<br>按 `validVol` 排序需具备交易量可见性，按 `validDepAmt` 排序需具备入金查看权限，否则请求将被拒绝。 |
| orderDir    | String            | 否          | 排序方向。<br>`asc`<br>`desc`<br>默认为 `desc`。 |
| page        | String            | 否          | 从 1 开始的页码。默认为 `1`。显式传入时必须为正整数，否则请求将被拒绝。 |
| limit       | String            | 否          | 每页数量。默认为 `100`，最大为 `1000`。显式传入时必须为不超过 `1000` 的正整数，否则请求将被拒绝。 |

自定义窗口规则与业绩概览接口一致：`periodType=custom` 需同时传 `begin` 和 `end`，缺少任一参数返回 `50014`。省略 `periodType` 时，同时传入两者按 `custom` 处理，两者都不传按 `total` 处理；仅传入一个返回 `50014`。`begin` 不得晚于 `end`，两者可以相等；跨度不得超过 90 天，且 `begin` 不得早于 180 天前。超过跨度或回溯限制时返回 `50076`。<br>
请求过滤器 `feeTier` 接受数字代码（`0`、`10`–`18`），而返回结果在 `level` 字段中返回本地化展示名称（`VIP 1`）。<br>
对无入金查看权限的调用方，`validDepAmt` 会被掩码为 `""`，与被邀请人详情接口的处理一致。<br>
`orderBy` / `orderDir` 按单次请求生效——翻页时每次调用都需带上，以保持跨页排序稳定。若在翻页过程中改变排序，跨页顺序行为未定义（可能出现重复或遗漏）。<br>
不暴露单个被邀请人的返佣。<br>
被邀请人明细按 `inviteeSiteDC` 指定的区域筛选，`totalPage` 为筛选后结果的总页数。仅返回当前存在有效邀请关系且您有权查看的被邀请人。<br>
汇总聚合值（`tradingVolBonus` … `eligibleTraderCnt`）按整个节点账户统计，随 `periodType` / `begin` / `end`、`tradeType` 与 `feeTier` 变化，不随 `inviteeSiteDC`、`uids`、`keyword` 或 `page` 缩小。<br>
调用方不可见的指标字段返回 `""`；可见的零值仍返回零值字符串。<br>
传入上表未列出的请求参数将作为参数错误被拒绝。<br>
查询失败时返回错误，不会表示为空列表。

> 返回结果

```json
{
    "code": "0",
    "msg": "",
    "totalPage": "1",
    "data": [
        {
            "tradingVolBonus": "18.75",
            "validVol": "60700.00",
            "eligibleVol": "47400.00",
            "validDepAmt": "2246.56",
            "validInviteeCnt": "3",
            "validFirstTraderCnt": "1",
            "validTraderCnt": "2",
            "eligibleTraderCnt": "1",
            "invitees": [
                {
                    "uid": "855082962927686909",
                    "joinTime": "1782129625000",
                    "country": "NL",
                    "kycTime": "1782129625324",
                    "affiliateCode": "54022003",
                    "firstTradeTime": "1782216025000",
                    "level": "Regular User",
                    "validVol": "12500.00",
                    "eligibleVol": "9800.00",
                    "validDepAmt": "106.56",
                    "note": "VIP client from IG",
                    "kycStatus": "verified",
                    "inviteeSiteDC": "2",
                    "firstDepositTime": "1782302425000",
                    "wdAmt": "",
                    "assetRangeLower": "",
                    "assetRangeUpper": "",
                    "feeTierLevel": "0",
                    "channelNote": "Instagram campaign"
                },
                {
                    "uid": "855082962927686910",
                    "joinTime": "1781784025000",
                    "country": "DE",
                    "kycTime": "1781870425000",
                    "affiliateCode": "54022003",
                    "firstTradeTime": "1781956825000",
                    "level": "VIP 1",
                    "validVol": "48200.00",
                    "eligibleVol": "37600.00",
                    "validDepAmt": "2140.00",
                    "note": "",
                    "kycStatus": "verified",
                    "inviteeSiteDC": "2",
                    "firstDepositTime": "1781956825000",
                    "wdAmt": "",
                    "assetRangeLower": "",
                    "assetRangeUpper": "",
                    "feeTierLevel": "10",
                    "channelNote": ""
                },
                {
                    "uid": "855082962927686911",
                    "joinTime": "1781525625000",
                    "country": "FR",
                    "kycTime": "",
                    "affiliateCode": "54022003",
                    "firstTradeTime": "",
                    "level": "Regular User",
                    "validVol": "0",
                    "eligibleVol": "0",
                    "validDepAmt": "0",
                    "note": "",
                    "kycStatus": "unverified",
                    "inviteeSiteDC": "2",
                    "firstDepositTime": "",
                    "wdAmt": "",
                    "assetRangeLower": "",
                    "assetRangeUpper": "",
                    "feeTierLevel": "0",
                    "channelNote": ""
                }
            ]
        }
    ]
}
```

#### 返回参数

| **参数名**           | **类型**          | **描述** | **数据范围** |
| :------------------ | :--------------- | :------- | :------------- |
| totalPage           | String           | 当前过滤条件与 `limit` 下的总页数。与响应中的 `data` 同级。 |
| tradingVolBonus     | String           | 选定窗口内累计的 TVB 返佣，单位为 `USDC`。为累计值——包含仍处于待发放/暂缓状态的金额。包含仍处于待发放或暂停状态的金额，可能与实际发放金额不一致。 | TVB only |
| validVol            | String           | 选定窗口内的有效交易量——来自有效被邀请人的交易量，单位为 `USDC`。 | TVB only |
| eligibleVol         | String           | 符合条件的交易量——有效交易量中产生返佣的子集（返佣计算基数），单位为 `USDC`。 | TVB only |
| validDepAmt         | String           | 选定窗口内有效被邀请人的入金额，单位为 `USDC`。 | CPS+TVB both |
| validInviteeCnt     | String           | 选定窗口内的去重有效被邀请人数。有效 = 与该节点存在有效邀请关系的用户。 | CPS+TVB both |
| validFirstTraderCnt | String           | 首次交易发生在选定窗口内的去重有效被邀请人数（FTT）。每人至多计一次。 | TVB only |
| validTraderCnt      | String           | 选定窗口内产生交易的去重有效被邀请人数。 | TVB only |
| eligibleTraderCnt   | String           | 已交易并产生返佣的去重交易者数（`validTraderCnt` 的子集）。 | TVB only |
| invitees            | Array of objects | 结果行。同一 `uid` 可能重复出现——窗口内每持有过一个手续费等级即一行，`level` 与各金额按该等级区间计。 |
| > uid               | String           | 被邀请人的 UID。 |
| > joinTime          | String           | 建立邀请关系的时间，Unix时间戳的毫秒数格式。 |
| > country           | String           | 被邀请人的国家 / 地区。 |
| > kycTime           | String           | KYC 认证时间，Unix时间戳的毫秒数格式。未认证时返回 `""`。 |
| > affiliateCode     | String           | 被邀请人归属邀请渠道的名称。渠道名称不可用时回退为渠道 ID；被邀请人无归属渠道时返回 `""`。并非固定邀请码，也不是节点备注。 |
| > firstTradeTime    | String           | 建立关系后的首次交易时间，Unix时间戳的毫秒数格式。未交易或调用方不可见时返回 `""`。 |
| > level             | String           | 被邀请人的交易手续费等级展示名称，例如 `Regular User`、`VIP 1`–`VIP 9`。这是本地化展示名称，并非请求 `feeTier` 过滤器所用的数字代码——请勿将其作为过滤值回传。 |
| > validVol          | String           | 窗口内的交易量，单位为 `USDC`。 | TVB only |
| > eligibleVol       | String           | 窗口内符合条件（可产生返佣）的交易量，单位为 `USDC`。 | TVB only |
| > validDepAmt       | String           | 被邀请人在窗口内的入金额，单位为 `USDC`。对无入金查看权限的调用方返回 `""`（掩码）。 | CPS+TVB both |
| > note              | String           | 节点对该被邀请人的私有备注。无备注时返回 `""`。 |
| > kycStatus         | String           | KYC 状态。<br>`unknown`<br>`unverified`<br>`verified`<br>`video_verified`<br>合规信息不可用时返回 `""`。 |
| > inviteeSiteDC     | String           | 被邀请人账户所属区域。<br>`1`：HK<br>`2`：EU<br>`3`：US |
| > firstDepositTime  | String           | 首次入金时间，Unix时间戳的毫秒数格式。无入金或调用方不可见时返回 `""`。 |
| > wdAmt             | String           | 被邀请人在窗口内的提现金额，单位为 `USDC`。仅当调用方同时具备提现查看与资产查看权限时返回，否则返回 `""`。 |
| > assetRangeLower   | String           | 被邀请人资产区间的下界，单位为 `USDC`。为区间分档，并非精确余额。无资产查看权限时返回 `""`。 |
| > assetRangeUpper   | String           | 被邀请人资产区间的上界，单位为 `USDC`。为区间分档，并非精确余额。`-1` 表示最高档无上界，此时 `assetRangeLower` 为 `1000000`。无资产查看权限时返回 `""`。 |
| > feeTierLevel      | String           | 与 `level` 成对的手续费等级代码，对应该行的手续费等级区间，代码与请求过滤器 `feeTier` 一致。<br>`0`：Regular<br>`10`–`18`：VIP 1–VIP 9 |
| > channelNote       | String           | 被邀请人归属邀请渠道自身的备注。与 `note` 不同；无归属渠道或渠道无备注时返回 `""`。 |
