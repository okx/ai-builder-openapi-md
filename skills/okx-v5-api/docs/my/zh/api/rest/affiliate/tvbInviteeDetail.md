---
site: my
lang: zh
name: 获取 TVB 被邀请人详情
method: GET
path: /api/v5/affiliate/tvb/invitee/detail
module: affiliate
rest: https://eea.okx.com
ws: wss://wseea.okx.com
supported: true
---

### 获取 TVB 被邀请人详情 [affiliate-rest-api-get-tvb-invitee-detail]

本节数据适用于采用 TVB 激励模式的节点账户。在 TVB（交易量返佣，Trading Volume Bonus）模式下，奖励根据来自适用司法辖区的被邀请人所产生的符合条件的交易量计算。本接口返回特定被邀请人的 TVB 业绩详情。

#### 限速：3次/s
#### 限速规则：User ID
#### HTTP请求

`GET /api/v5/affiliate/tvb/invitee/detail`

> 请求示例

```shell
GET /api/v5/affiliate/tvb/invitee/detail?uid=855082962927686909
```

#### 请求参数

| **参数名** | **类型** | **是否必须** | **描述** |
| :-------- | :------- | :---------- | :------- |
| uid       | String   | 是          | 被邀请人的 UID。必须为单个正整数 UID。 |

通过 `uid` 查询单个被邀请人；无时间窗口参数。<br>
不返回单个被邀请人的返佣；返佣仅在节点总额与分档层级呈现。<br>
对无入金查看权限的调用方，`validDepAmt` 会被掩码为 `""`。<br>
未传 `uid`，或传入值不是单个正整数 UID 时，将作为参数错误被拒绝。<br>
格式合法但无法解析、或不是您有权查看的被邀请人的 `uid`，返回 HTTP 200，业务码非零且 `data` 为空——不会透露该 UID 是否存在。<br>
调用方不可见的指标字段返回 `""`；可见的零值仍返回零值字符串。<br>
传入 `uid` 以外的请求参数将作为参数错误被拒绝。

> 返回结果

```json
{
    "code": "0",
    "msg": "",
    "data": [
        {
            "uid": "855082962927686909",
            "inviterUid": "853364004059009741",
            "joinTime": "1782129625000",
            "country": "NL",
            "kycStatus": "verified",
            "kycTime": "1782129625324",
            "affiliateCode": "54022003",
            "note": "VIP client from IG",
            "firstTradeTime": "",
            "level": "Regular User",
            "validVol": "12500.00",
            "eligibleVol": "9800.00",
            "validDepAmt": "1420.11",
            "inviteeSiteDC": "2",
            "firstDepositTime": "1782302425000",
            "wdAmt": "",
            "assetRangeLower": "",
            "assetRangeUpper": "",
            "feeTierLevel": "0",
            "channelNote": "Instagram campaign"
        }
    ]
}
```

#### 返回参数

| **参数名**      | **类型** | **描述** | **数据范围** |
| :------------- | :------- | :------- | :------------- |
| uid            | String   | 被邀请人的 UID。 |
| inviterUid     | String   | 被邀请人直接邀请人（邀请该被邀请人的账户）的公开 UID。直接被邀请人时等于节点本身；在 MLRS 下为子节点的 UID。无法解析邀请人时返回 `""`。 |
| joinTime       | String   | 与该节点建立邀请关系的时间，Unix时间戳的毫秒数格式。 |
| country        | String   | 被邀请人的国家 / 地区。 |
| kycStatus      | String   | KYC 状态。<br>`unknown`<br>`unverified`<br>`verified`<br>`video_verified`<br>合规信息不可用时返回 `""`。 |
| kycTime        | String   | KYC 认证时间，Unix时间戳的毫秒数格式。未认证时返回 `""`。 |
| affiliateCode  | String   | 被邀请人归属邀请渠道的名称。渠道名称不可用时回退为渠道 ID；被邀请人无归属渠道时返回 `""`。并非固定邀请码，也不是节点备注。 |
| note           | String   | 节点对该被邀请人的私有备注。无备注时返回 `""`。 |
| firstTradeTime | String   | 建立关系后被邀请人的首次交易时间，Unix时间戳的毫秒数格式。未交易或调用方不可见时返回 `""`。 |
| level          | String   | 被邀请人的交易手续费等级展示名称，例如 `Regular User`、`VIP 1`–`VIP 9`。与被邀请人列表行的 `level` 采用相同规则，基于被邀请人的累计（`total`）TVB 数据确定；无该被邀请人的 TVB 数据时返回 `Regular User`。 |
| validVol       | String   | 被邀请人的总交易量，单位为 `USDC`。 | TVB only |
| eligibleVol    | String   | 符合条件的交易量——产生返佣的子集，单位为 `USDC`。 | TVB only |
| validDepAmt    | String   | 被邀请人的总入金额，单位为 `USDC`。对无入金查看权限的调用方返回 `""`（掩码）。 | CPS+TVB both |
| inviteeSiteDC  | String   | 被邀请人账户所属区域。<br>`1`：HK<br>`2`：EU<br>`3`：US |
| firstDepositTime | String | 首次入金时间，Unix时间戳的毫秒数格式。无入金或调用方不可见时返回 `""`。 |
| wdAmt          | String   | 被邀请人的总提现金额，单位为 `USDC`。仅当调用方同时具备提现查看与资产查看权限时返回，否则返回 `""`。 |
| assetRangeLower | String  | 被邀请人资产区间的下界，单位为 `USDC`。为区间分档，并非精确余额。无资产查看权限时返回 `""`。 |
| assetRangeUpper | String  | 被邀请人资产区间的上界，单位为 `USDC`。为区间分档，并非精确余额。`-1` 表示最高档无上界，此时 `assetRangeLower` 为 `1000000`。无资产查看权限时返回 `""`。 |
| feeTierLevel   | String   | 与 `level` 成对的手续费等级代码。<br>`0`：Regular<br>`10`–`18`：VIP 1–VIP 9 |
| channelNote    | String   | 被邀请人归属邀请渠道自身的备注。与 `note` 不同；无归属渠道或渠道无备注时返回 `""`。 |
