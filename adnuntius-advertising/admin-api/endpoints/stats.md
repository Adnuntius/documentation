# /stats

The stats endpoint returns delivery statistics for both advertising objects (creatives, line items, orders, advertisers …) and publishing objects (ad units, sites, earnings accounts). One endpoint covers totals, breakdowns per object, time series and cross-references.

```
GET https://api.adnuntius.com/api/v1/stats
    ?context=<networkId>
    &auth_token=<token>
    &lineItemId=<id>
    &startDate=2026-10-01T00:00:00Z
    &endDate=2026-11-01T00:00:00Z
    &groupBy=DAILY
```

{% hint style="info" %}
On Marketplace networks, what you can query depends on whether you are a buyer or a publisher. See [Access on Marketplace networks](#access-on-marketplace-networks).
{% endhint %}

## How a query is built

A stats query has three parts:

1. **Object selectors** choose which objects the stats are added up from (`lineItemId`, `siteId`, `advertiserId` …). Several IDs of the same type are separated with `;`. See [Object selectors](#object-selectors).
2. **`aggregateTo`** decides which object type each row in the response represents. Without it, everything selected is added into a single total.
3. **`groupBy`** splits the stats further, either by time (`DAILY`, `HOURLY` …) or by another object type (cross-referencing).

Every response also includes an overall `totals` object, so you don't need a second call to get the sum.

Whether you get advertising or publishing stats depends on what you select. See [Response](#response).

## Parameters

### Required

| Parameter | Value | Description |
| --- | --- | --- |
| `context` | String | Network ID |
| `auth_token` | String | Access token or API key |

### Object selectors

All selectors take one or more external IDs separated by `;`.

**Advertising**

| Parameter | Selects |
| --- | --- |
| `creativeId` | Creatives |
| `lineItemId` | Line items |
| `creativeSetId` | Creative sets |
| `folioId` | Folios |
| `orderId` | Orders |
| `advertiserId` | Advertisers |
| `tierId` | Tiers |
| `teamId` | Teams |
| `segmentTargets` | Line items targeting these segments |

**Publishing**

| Parameter | Selects |
| --- | --- |
| `adUnitId` | Ad units |
| `siteId` | Sites |
| `earningsAccountId` | Earnings accounts (publishers) |
| `externalAdUnitId` | External ad units |
| `externalDemandSourceId` | External demand sources (header bidding) |

**Other**

| Parameter | Selects |
| --- | --- |
| `folderId` | Folders |
| `segmentId` | Segments |
| `all` | Every object of one type, e.g. `all=lineItem`, `all=order`, `all=creative`, `all=advertiser`, `all=adUnit`, `all=site` |

### Filters

| Parameter | Value | Description |
| --- | --- | --- |
| `advObjectLabel` | String(s) | Only orders and line items with this label. Selects all matching objects if no other selector is given. |
| `pubObjectLabel` | String(s) | Only ad units and sites with this label. Selects all matching objects if no other selector is given. |
| `bidCurrency` | Currency code | Only line items bidding in this currency |
| `political` | Boolean | `true` = only political line items, `false` = exclude them. Omit for no filtering. |
| `source` | `DIRECT`, `MARKETPLACE`, `SELF_SERVICE` | Only line items from this source. Applies when objects are selected with `all`. |

### Time and currency

| Parameter | Value | Description |
| --- | --- | --- |
| `startDate` | ISO-8601, e.g. `2026-10-01T00:00:00Z` | Optional. Defaults to the beginning of time. |
| `endDate` | ISO-8601 | Optional. Defaults to now. |
| `timeZone` | e.g. `Europe/Oslo` | Time zone for time buckets. Defaults to the network time zone. |
| `currency` | e.g. `NOK` | Currency to convert to. Defaults to the network currency. |
| `dataUnit` | `B`, `KB`, `MB` … | Unit for data volumes. Defaults to bytes. |

{% hint style="info" %}
If you select exactly one line item, order, creative or creative set and leave out the dates, the window is taken from that object's own start and end dates.
{% endhint %}

{% hint style="warning" %}
`timeZone` and `currency` make queries noticeably slower, because costs are converted at the spot rate for when they occurred. Only send them when you need to.
{% endhint %}

### Output

| Parameter | Value | Description |
| --- | --- | --- |
| `aggregateTo` | See [Grouping values](#grouping-values) | The object type (or time bucket) each row in the response represents |
| `groupBy` | See [Grouping values](#grouping-values) | Extra breakdown, by time or by another object type |
| `includeAll` | Boolean | Include selected objects that have zero impressions |
| `includeChunkRange` | Boolean | Return `chunkRange`, a list of every bucket start in the window, including empty ones |
| `topN` | Integer | Return only the N largest rows. The rest are added together into one "others" row. |
| `showFilteredBidReasons` | Boolean | Adds `frequencyCapped`, `rateLimited`, `belowFloor` and `losingBids`, showing why bids did not become impressions. Advertising stats only. |
| `bypassUniques` | Boolean | Skip unique-user counting. Faster, but `uniqueUsers` is then not measured. |

### Grouping values

These values work for both `groupBy` and `aggregateTo`, except `AUTO_SCALE`, which is `groupBy` only.

| Type | Values |
| --- | --- |
| Time | `HALF_HOURLY`, `HOURLY`, `DAILY`, `WEEKLY` (weeks start on Monday), `MONTHLY` |
| Time, automatic | `AUTO_SCALE` |
| Advertising | `CREATIVE`, `LINE_ITEM`, `CREATIVE_SET`, `ORDER`, `ADVERTISER`, `FOLIO`, `TIER`, `TEAM`, `MARKETPLACE_PRODUCT` |
| Publishing | `AD_UNIT`, `SITE`, `EARNINGS_ACCOUNT` |

If you give only `aggregateTo` and no `groupBy`, the result is the same as using that value as `groupBy`.

`AUTO_SCALE` picks the bucket size from the length of the window:

| Window | Bucket |
| --- | --- |
| Up to 1 day | `HALF_HOURLY` |
| Up to 7 days | `HOURLY` |
| Up to 31 days | `DAILY` |
| Up to 62 days | `WEEKLY` |
| Longer | `MONTHLY` |

Windows that start more than 30 days ago never get `HALF_HOURLY` or `HOURLY`.

{% hint style="info" %}
Half-hourly data is only kept for a few weeks; older stats are stored per day. An `HOURLY` or `HALF_HOURLY` query further back in time therefore returns one row per day.
{% endhint %}

## Examples

| Goal | Query |
| --- | --- |
| Total for one line item | `?lineItemId=li1` |
| Per creative in a line item | `?lineItemId=li1&aggregateTo=CREATIVE` |
| A line item per site | `?lineItemId=li1&groupBy=SITE` |
| Several line items, one row each | `?lineItemId=li1;li2;li3&aggregateTo=LINE_ITEM` |
| A line item per day | `?lineItemId=li1&groupBy=DAILY&startDate=…&endDate=…` |
| Line items grouped by order | `?lineItemId=li1;li2&aggregateTo=LINE_ITEM&groupBy=ORDER` |
| All line items for an advertiser, per ad unit | `?advertiserId=adv1&aggregateTo=LINE_ITEM&groupBy=AD_UNIT` |
| Only Marketplace line items | `?all=lineItem&source=MARKETPLACE&groupBy=LINE_ITEM` |
| An ad unit per day | `?adUnitId=au1&groupBy=DAILY` |
| All ad units on a site | `?siteId=s1&aggregateTo=AD_UNIT` |
| Ad units on a site, per line item | `?siteId=s1&aggregateTo=AD_UNIT&groupBy=LINE_ITEM` |
| A publisher's revenue per Marketplace Product | `?earningsAccountId=pub1&groupBy=MARKETPLACE_PRODUCT` |

## Response

```json
{
  "chunks": [
    {
      "lineItem": { "id": "…", "name": "…", "source": "DIRECT", "url": "/api/v1/lineitems/…" },
      "impressions": 1200,
      "rendered": 1150,
      "clicks": 14,
      "ctr": 0.0117,
      "viewables": 800,
      "cost": { "currency": "NOK", "amount": 51.0 },
      "eCpm": { "currency": "NOK", "amount": 42.5 },
      "uniqueUsers": 900
    }
  ],
  "totals": { "impressions": 1200, "clicks": 14 },
  "chunkRange": ["2026-10-01T00:00:00+02:00", "…"],
  "totalCount": 1
}
```

| Key | Description |
| --- | --- |
| `chunks` | One row per object or time bucket |
| `totals` | Totals for the whole selection |
| `chunkRange` | Every bucket start in the window (only with `includeChunkRange=true`) |
| `totalCount` | Number of rows before any `topN` cut |
| `chunkStart` | Start of the time bucket (on rows grouped by time) |
| `<objectType>` | The object for the row, e.g. `lineItem`, `site`, `adUnit`, `axProduct` |

With both `aggregateTo` and `groupBy`, each outer row contains its own `chunks` (the inner breakdown) and a `totals` object for that group.

### Fields per stats type

You get **advertising stats** when you select advertising objects, or when you select publishing objects and group by an advertising object. Cross-references always return advertising stats. You get **publishing stats** when you select only publishing objects and group by time or by a publishing object.

Money fields are objects with `currency` and `amount`.

{% tabs %}
{% tab title="Advertising stats" %}
| Key | Description |
| --- | --- |
| `bids`, `impressions`, `rendered`, `renderedRate`, `clicks`, `ctr` | Delivery |
| `viewables`, `fullyViewables`, `viewability` | Viewability |
| `visibles`, `visibility` | Non-Marketplace networks only |
| `averageRelativeSize` | Average size of the ad relative to the screen |
| `cost`, `eCpm`, `vCpm`, `cpc` | Cost for the advertiser, before fees |
| `totalCost`, `grossECpm`, `grossVCpm`, `grossCpc` | Cost including fees |
| `fee`, `techFee`, `creativeFormatFee`, `creativeTagFee`, `dataFee`, `supplementaryFee` | Fees. Only included when there are fees. |
| `feeBreakdown` | The fee split into its named parts, where the line item has a fee breakdown |
| `conversions`, `conversionsTotalAmount` | Conversions, and the total value of monetary conversion events |
| `averageAuctionRank` | Average position when an ad unit holds more than one ad |
| `deviceStorageAllowed` | Impressions where device storage was allowed |
| `uniqueUsers`, `impressionsPerUniqueUser` | Reach (not measured with `bypassUniques=true`) |
| `frequencyCapped`, `rateLimited`, `belowFloor`, `losingBids` | Only with `showFilteredBidReasons=true` |

Depending on your permissions, `totalCost` and the gross fields may also be left out.
{% endtab %}

{% tab title="Publishing stats" %}
| Key | Description |
| --- | --- |
| `impressionRequests`, `positiveImpressionRequests`, `matchRate` | Requests and fill rate |
| `impressions`, `rendered`, `clicks`, `ctr` | Delivery |
| `viewables`, `fullyViewables`, `viewability` | Viewability |
| `eCpm`, `vCpm`, `cost`, `revenueShare` | Revenue. `eCpm` is net. |
| `internalBidsRejected` | Bids rejected internally |
| `deviceStorageAllowed` | Requests where device storage was allowed |
| `uniqueUsers`, `impressionsPerUniqueUser` | Reach (not measured with `bypassUniques=true`) |
| `averageAdDensity` | Marketplace networks only |
| `visibles`, `visibility` | Non-Marketplace networks only |
{% endtab %}
{% endtabs %}

Custom events appear as their own keys, named after the event, each with `id`, `count` and `averageValue`. In advertising stats they also have `totalValue`.

## Marketplace Products

Stats can be broken down per Marketplace Product with `groupBy=MARKETPLACE_PRODUCT`. This works together with the usual selectors, for example `earningsAccountId` (publisher view), `teamId` (buyer view), `adUnitId`, `lineItemId` or `creativeId`.

```
GET /api/v1/stats?context=<networkId>&earningsAccountId=<publisher>
    &groupBy=MARKETPLACE_PRODUCT&startDate=…&endDate=…
```

Each row has an `axProduct` object, where `axProduct.id` is the product's ID.

{% hint style="warning" %}
There is no selector for Marketplace Product, so you can't request "only product X" or "everything except product X" directly. Use one of these approaches instead:

* **Group and pick the rows:** use `groupBy=MARKETPLACE_PRODUCT` and keep or drop rows in your own code. Note that `totals` still includes every product, so sum the rows you keep yourself.
* **Select via line items:** fetch the line items on the product with `GET /api/v1/lineitems?axProduct=<productId>` and pass them as `lineItemId=a;b;c`. This gives correct totals.
{% endhint %}

## Access on Marketplace networks

What a user can query depends on their team permissions.

**Buyers** (teams with Marketplace advertiser access only) must always query through their own advertising objects. A query that selects only publishing objects, such as `siteId` or `earningsAccountId` with no line item, order or advertiser, is rejected with `403 Forbidden`.

Buyers can still break their own campaigns down by publishing objects:

```
/stats?lineItemId=<id>&groupBy=SITE
/stats?orderId=<id>&groupBy=AD_UNIT
```

If a buyer selects ad units and groups by an advertising object (`adUnitId=…&groupBy=LINE_ITEM`), only the buyer's own line items are included.

{% hint style="info" %}
For users on a Marketplace advertiser team, `cost`, `revenueShare`, `eCpm` and `vCpm` are removed from [publishing stats](#fields-per-stats-type).
{% endhint %}

**Publishers** (teams with Marketplace publisher access) can query their own ad units, sites and earnings accounts, and can group them by `MARKETPLACE_PRODUCT` to see revenue per product. See [Marketplace Products](#marketplace-products).

## Asynchronous queries

For large queries, use the async endpoint. It takes the same parameters as `/stats`.

| Call | Description |
| --- | --- |
| `GET /api/v1/stats/async?…` | Queues the query and returns a status object with an `id`. If an identical query is already queued, running or recently completed, you get that one back instead of a new one. |
| `GET /api/v1/stats/async/{id}` | While the query runs: the status object. When it is done: the result, in the same format as `/stats`. If it failed: `400 Bad Request` with the error. |
| `POST /api/v1/stats/async/{id}/cancel` | Cancels a query that is still queued |

Only the user who started an async query can fetch its result. Send `Accept-Encoding: gzip` to get the result compressed.

{% hint style="info" %}
Stats queries are rate-limited per user. If you are blocked, wait and retry, or switch to the async endpoint.
{% endhint %}
