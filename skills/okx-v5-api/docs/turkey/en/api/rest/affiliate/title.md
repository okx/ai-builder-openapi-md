---
site: turkey
lang: en
name: Affiliate
type: guide
---

# Affiliate 

The Affiliate API offers affiliate users a flexible function to query the invitee information. Simply enter the UID of your direct invitee to access their relevant information, empowering your affiliate business growth and day-to-day business operation.
If you have additional data requirements regarding the Affiliate API, please don't hesitate to contact your BD. We will reach out to you through your BD to provide more comprehensive API support.

## Request validation and incentive model check

The following endpoints accept only the query parameters listed in their request parameter tables; any other query parameter is rejected as a parameter error instead of being ignored:

- `GET /api/v5/affiliate/performance/summary`
- `GET /api/v5/affiliate/invitee/detail`
- `GET /api/v5/affiliate/invitee/list`
- `GET /api/v5/affiliate/link/list`

For these endpoints, the affiliate's incentive model is checked against the end of the queried data window rather than only the account's current model. A request is rejected when the account did not use the endpoint's incentive model (CPS or TVB) at that time, or when the model for that time cannot be determined.

The following time-parameter rules apply only to endpoints whose request parameter tables include `begin` and `end`: these parameters must be supplied together and can only be used with `periodType=custom` or when `periodType` is omitted. When `periodType` is omitted, supplying both selects `custom`, and omitting both selects `total`. Supplying only one is rejected as a parameter error. Passing `begin` or `end` together with any other explicit `periodType` is also rejected as a parameter error.

Calendar-day boundaries for preset windows use UTC+8. `last_7d` and `last_30d` end at the end of the previous day, and `last_month` ends at the end of the previous calendar month. Endpoints without time-window parameters check the incentive model at the current time.

The invitee relation endpoint is not subject to the parameter allowlist or the incentive model check described above.

## REST API
