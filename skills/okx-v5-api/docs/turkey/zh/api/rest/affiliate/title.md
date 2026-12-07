---
site: turkey
lang: zh
name: 节点
type: guide
---

# 节点 [affiliate]

节点API为节点用户提供灵活的直客查询功能，输入您直客的UID即可获得其相关信息，赋能您的节点业务增长和直客日常管理。
如需更多节点相关功能，或数据支持，请联系您的商务，我们会通过您的商务与您取得联系，提供更加完善的API支持。

## 请求校验与激励模式校验 [affiliate-request-validation-and-incentive-model-check]

以下接口仅接受各自请求参数表中列出的请求参数；传入任何其他请求参数将作为参数错误被拒绝，而不是被忽略：

- `GET /api/v5/affiliate/performance/summary`
- `GET /api/v5/affiliate/invitee/detail`
- `GET /api/v5/affiliate/invitee/list`
- `GET /api/v5/affiliate/link/list`

对于上述接口，节点的激励模式按所查询数据窗口的结束时点校验，而不是仅按账户当前的激励模式。若账户在该时点未采用该接口对应的激励模式（CPS 或 TVB），或无法确定该时点的激励模式，请求将被拒绝。

以下时间参数规则仅适用于请求参数表中包含 `begin` 和 `end` 的接口：两者只能在 `periodType=custom` 或省略 `periodType` 时使用，且必须成对传入。省略 `periodType` 时，同时传入两者按 `custom` 处理，两者都不传按 `total` 处理；仅传入一个将作为参数错误被拒绝。显式传入其他 `periodType` 时若同时传入 `begin` 或 `end`，也将作为参数错误被拒绝。

预设窗口的自然日边界按 UTC+8 计算。`last_7d` 与 `last_30d` 截至前一日结束，`last_month` 截至上一自然月结束。没有时间窗口参数的接口按当前时点校验激励模式。

邀请关系查询接口不适用上述参数白名单与激励模式校验。

## REST API [affiliate-rest-api]
