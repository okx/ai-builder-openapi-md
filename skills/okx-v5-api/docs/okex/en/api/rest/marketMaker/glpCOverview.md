---
site: okex
lang: en
name: GLP-C API
type: guide
---

<a id="overview-market-maker-program-glp-c-api-beta"></a>

#### GLP-C API

GLP-C (Global Liquidity Program - C) APIs let eligible market makers discover and enroll instruments, and query their quote assessment results.

| **Category** | **Endpoint** |
| :----------- | :----------- |
| Enrollment | Get eligible instruments · Enroll instruments · Get enrollment statistics |
| Quote assessment | Get minute assessment · Get hourly instrument assessment · Get hourly assessment summary |

**Program rules**

Instruments are grouped into G1 / G2 / G3 with required bilateral weighted quoting share of 5% / 10% / 15%. Top 3 price levels are weighted 2 / 1 / 0.5. An instrument qualifies for an hour when it qualifies in at least 70% of minutes. Spot and Perpetuals are assessed separately. The tier is based directly on the number of qualified instruments, without a multiplier: Tier 1 ≥ 40 → VIP 9 Maker; Tier 2 30–39 → VIP 8; Tier 3 20–29 → VIP 7; Tier 4 10–19 → VIP 6. Taker fees follow the organic VIP tier.

During the public beta (24 Nov – 1 Dec 2026), the hourly uptime requirement is 50%, and `requiredUptime` / `requiredHourlyUptime` return `"0.5"`. From 1 Dec 2026, the requirement is 70% (`"0.7"`).

**General notes**

- In requests, use `PERP` for perpetuals (including X-Perp). The hourly assessment summary returns `SWAP` for the same category.

- Only accounts whitelisted for GLP-C can call these endpoints. Results are returned for the participant of the authenticated account. No user ID parameter is accepted.
- An instrument is identified by `instType` + `instId`. The same `instId` can exist under different `instType`.
- Timestamps use Unix timestamp format in milliseconds (UTC), e.g. `1795154400000`. Query ranges are inclusive. Assessment data is available for the last 72 hours.
- Quote assessment endpoints return all values as strings. Unavailable values are returned as `""`. Empty results are returned as `[]`.

##### Assessment reason codes

| **Reason code** | **Description** |
| :-------------- | :-------------- |
| QUALIFIED | The minute meets the qualification requirements |
| BELOW_THRESHOLD | Share is below the threshold |
| NO_CUSTOMER_QUOTE | No quotes from the account in this minute |
| MARKET_DENOMINATOR_ZERO | No market quotes in this minute |
| SOURCE_DATA_MISSING | Market snapshot is missing |
| SOURCE_DATA_INVALID | Market snapshot is unusable |
