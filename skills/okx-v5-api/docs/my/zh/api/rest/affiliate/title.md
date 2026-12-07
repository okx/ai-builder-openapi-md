---
site: my
lang: zh
name: 节点
type: guide
---

# 节点 [affiliate]

节点计划在欧洲支持两种激励模式，具体取决于司法辖区是否适用：基于佣金的模式（CPS，按销售付费）和基于交易量的模式（TVB）。

在 CPS 模式下，奖励根据来自适用司法辖区的被邀请人所产生的符合条件的交易手续费计算。在 TVB 模式下，奖励根据来自适用司法辖区的符合条件的交易量计算。TVB 模式不适用于西班牙、荷兰或马耳他。

在使用 Affiliate API 前，节点应确认其账户适用的激励模式。CPS 和 TVB 模式下的数据独立计算，不应合并统计。

## 各激励模式的字段范围 [affiliate-field-coverage-by-incentive-model]

Affiliate API 返回的字段分为两类：

- 模式专属字段仅表示在一种模式下累计的奖励。
  commission、totalCommission、commission24h、totalFee 和 accFee 在 CPS 模式下返回。
  tradingVolBonus、validVol、eligibleVol、bonusRate 和 multiplier 在 TVB 模式下返回。

- 共享字段描述被邀请人的活动——被邀请人人数、入金、交易人数和交易量——并按照所调用接口的定义反映这些活动。

由于共享字段可能描述同一批被邀请人，因此不得将 CPS 接口和 TVB 接口返回的值相加。每个接口都应视为相应激励模式下节点账户的独立完整视图。

CPS 接口使用 `/api/v5/affiliate/…` 路径；TVB 接口使用 `/api/v5/affiliate/tvb/…` 前缀。

| API 名称 | 路径 | 激励模式 |
| --- | --- | --- |
| 获取 CPS 节点业绩概览 | `/api/v5/affiliate/performance/summary` | CPS |
| 获取 CPS 被邀请人返佣信息 | `/api/v5/affiliate/invitee/detail` | CPS |
| 获取 CPS 直客列表 | `/api/v5/affiliate/invitee/list` | CPS |
| 获取 CPS 邀请链接列表 | `/api/v5/affiliate/link/list` | CPS |
| 查询 CPS 邀请关系 | `/api/v5/affiliate/invitee/relation` | CPS |
| 获取 TVB 业绩汇总 | `/api/v5/affiliate/tvb/performance/summary` | TVB |
| 获取 TVB 分档返佣明细 | `/api/v5/affiliate/tvb/tier-breakdown` | TVB |
| 获取 TVB 被邀请人列表 | `/api/v5/affiliate/tvb/invitee/list` | TVB |
| 获取 TVB 被邀请人详情 | `/api/v5/affiliate/tvb/invitee/detail` | TVB |
| 获取 TVB 邀请链接列表 | `/api/v5/affiliate/tvb/link/list` | TVB |
| 查询 TVB 邀请关系 | `/api/v5/affiliate/tvb/invitee/relation` | TVB |

CPS 与 TVB 被邀请人列表对无效分页值的处理不同。CPS 将非正数 `page`、`limit` 按 `1` 处理；空值或非数字值分别回退为 `page=1`、`limit=100`。TVB 会拒绝显式传入的空值、非数字值或非正数值。两个接口都会拒绝数值大于 `1000` 的 `limit`。

## 请求校验与激励模式校验 [affiliate-request-validation-and-incentive-model-check]

以下接口仅接受各自请求参数表中列出的请求参数；传入任何其他请求参数将作为参数错误被拒绝，而不是被忽略：

- `GET /api/v5/affiliate/performance/summary`
- `GET /api/v5/affiliate/invitee/detail`
- `GET /api/v5/affiliate/invitee/list`
- `GET /api/v5/affiliate/link/list`
- `GET /api/v5/affiliate/tvb/performance/summary`
- `GET /api/v5/affiliate/tvb/tier-breakdown`
- `GET /api/v5/affiliate/tvb/invitee/list`
- `GET /api/v5/affiliate/tvb/invitee/detail`
- `GET /api/v5/affiliate/tvb/link/list`

对于上述接口，节点的激励模式按所查询数据窗口的结束时点校验，而不是仅按账户当前的激励模式。若账户在该时点未采用该接口对应的激励模式（CPS 或 TVB），或无法确定该时点的激励模式，请求将被拒绝。

以下时间参数规则仅适用于请求参数表中包含 `begin` 和 `end` 的接口：两者只能在 `periodType=custom` 或省略 `periodType` 时使用，且必须成对传入。省略 `periodType` 时，同时传入两者按 `custom` 处理，两者都不传按 `total` 处理；仅传入一个将作为参数错误被拒绝。显式传入其他 `periodType` 时若同时传入 `begin` 或 `end`，也将作为参数错误被拒绝。

预设窗口的自然日边界按 UTC+8 计算。`last_7d` 与 `last_30d` 截至前一日结束，`last_month` 截至上一自然月结束。没有时间窗口参数的接口按当前时点校验激励模式。

邀请关系查询接口（CPS 与 TVB）不适用上述参数白名单与激励模式校验。

## REST API [affiliate-rest-api]
