---
site: okex
lang: en
name: Get invitee relation
method: GET
path: /api/v5/affiliate/invitee/relation
module: affiliate
rest: https://www.okx.com
ws: wss://ws.okx.com
supported: true
---

### Get invitee relation

Checks in real time whether a UID is currently your direct invitee. Only the current, valid direct invite relationship is checked; no invitee metrics are returned.

#### Rate Limit: 3 requests per second
#### Rate limit rule: User ID
#### HTTP Request

`GET /api/v5/affiliate/invitee/relation`

> Request Example

```shell
GET /api/v5/affiliate/invitee/relation?uid=855082962927686909
```

#### Request Parameters

| **Parameter** | **Type** | **Required** | **Description** |
| :------------ | :------- | :----------- | :-------------- |
| uid           | String   | Yes          | The public UID to check. One UID per request. |

A `uid` that is empty, malformed or does not belong to any user returns `isInvitedByMe` as `false`; it is not rejected as a parameter error.<br>
If the UID or relation lookup fails, an error is returned; a lookup failure is never reported as `isInvitedByMe` = `false`.<br>
If this endpoint is not enabled for your account, a permission error is returned.<br>
This endpoint is not subject to the parameter allowlist or the incentive model check of the other Affiliate endpoints.

> Response Example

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

#### Response Parameters

| **Parameter** | **Type** | **Description** |
| :------------ | :------- | :-------------- |
| isInvitedByMe | Boolean  | Whether the UID currently has a valid direct invite relationship with you.<br>`true`<br>`false` |
