---
site: my
lang: zh
name: 查询 TVB 邀请关系
method: GET
path: /api/v5/affiliate/tvb/invitee/relation
module: affiliate
rest: https://eea.okx.com
ws: wss://wseea.okx.com
supported: true
---

### 查询 TVB 邀请关系 [affiliate-rest-api-get-tvb-invitee-relation]

实时查询某 UID 当前是否为您的直接被邀请人。仅校验当前有效的直接邀请关系，不返回 TVB 指标数据。

#### 限速：3次/s
#### 限速规则：User ID
#### HTTP请求

`GET /api/v5/affiliate/tvb/invitee/relation`

> 请求示例

```shell
GET /api/v5/affiliate/tvb/invitee/relation?uid=855082962927686909
```

#### 请求参数

| **参数名** | **类型** | **是否必须** | **描述** |
| :-------- | :------- | :---------- | :------- |
| uid       | String   | 是          | 待查询的公开 UID。每次请求仅支持一个 UID。 |

`uid` 为空、格式不合法或不对应任何用户时，返回 `isInvitedByMe` 为 `false`，不会作为参数错误被拒绝。这与 [获取 TVB 被邀请人详情](/docs-v5/zh/#affiliate-rest-api-get-tvb-invitee-detail) 拒绝不合法 `uid` 的行为不同。<br>
UID 或邀请关系查询失败时返回错误；查询失败不会被表示为 `isInvitedByMe` = `false`。<br>
若您的账户未开通本接口，将返回权限错误。<br>
邀请关系本身与激励模式无关；本接口与 [查询 CPS 邀请关系](/docs-v5/zh/#affiliate-rest-api-get-invitee-relation) 返回相同的邀请关系。<br>
本接口不适用其他节点接口的参数白名单与激励模式校验。

> 返回结果

```json
{
    "code": "0",
    "msg": "",
    "data": [
        {
            "isInvitedByMe": true
        }
    ]
}
```

#### 返回参数

| **参数名**      | **类型** | **描述** |
| :------------- | :------- | :------- |
| isInvitedByMe  | Boolean  | 该 UID 当前是否与您存在有效的直接邀请关系。<br>`true`<br>`false` |
