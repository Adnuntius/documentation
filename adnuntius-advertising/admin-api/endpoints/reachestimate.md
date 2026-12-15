---
description: >-
  Estimate how many impressions a planned or saved line item can get in a
  period, and which other line items compete for the same traffic.
---

# /reachestimate

A reach estimate forecasts how much of your network's traffic matches a [line item](lineitems.md)'s targeting, sizes and price in a future period, and which other line items compete for that traffic. You can estimate for targeting you send (a line item you are planning) or for a line item that is already saved. This is the same analysis as [Reach Analysis](../../admin-ui/advertising/reach-analysis.md) in the user interface.

```http
POST https://api.adnuntius.com/api/v1/reachestimate?context=<networkId>
```

Requests are authenticated as described in [API Requests](../api-requests.md). You can also use an [API key](../../admin-ui/admin/api-keys.md) with the `REACH_QUERY` scope, which allows reach estimates but no changes.

Estimates are calculated from samples of your network's traffic, so two identical requests can return slightly different numbers.

## Calls

| Method | Path | Description |
| --- | --- | --- |
| `POST` | `/api/v1/reachestimate` | Estimate for the targeting, sizes and price you send |
| `POST` | `/api/v1/reachestimate/{lineItemId}` | Estimate for a saved line item, using its own targeting, creatives, tier and bid |

Both calls return the same [response](#response).

## Estimate for a planned line item

Users who can manage advertising or publishing or run reports, Marketplace advertisers and publishers, and self-service advertisers can request estimates. If you send `team`, your permissions on that team are checked. Self-service and Marketplace advertisers must send more fields and get a shorter response; see [Self-service and Marketplace advertisers](#self-service-and-marketplace-advertisers).

```http
POST https://api.adnuntius.com/api/v1/reachestimate?context=<networkId>
```

```json
{
  "startDate": "2026-12-01T00:00:00Z",
  "endDate": "2026-12-31T00:00:00Z",
  "team": { "id": "team_1" },
  "tier": { "id": "tier_1" },
  "cpm": { "currency": "NOK", "amount": 100 },
  "dimensions": [[980, 300], [580, 400]],
  "targeting": {
    "siteTarget": { "sites": [{ "id": "site_1" }] },
    "categoryTargets": [{ "categories": ["sport"] }]
  },
  "accuracy": 0.6
}
```

Only `startDate` and `endDate` are required. You can send references (`team`, `tier`, `product`, `axProduct`) as `{"id": "team_1"}` or as the plain id string `"team_1"`.

### Period

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `startDate` | Date | Yes | Start of the period to estimate. See [Estimate period](#estimate-period). |
| `endDate` | Date | Yes | End of the period to estimate |

### Inventory and competition

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `team` | Reference | Self-service and Marketplace advertisers | Only count ad units the [team](teams.md) has access to. Without it, all inventory on the network is counted. |
| `tier` | Reference | No | The [tier](tiers.md) the line item would run in. Line items in tiers that come after this tier in the network's tier order are not counted as competitors. |
| `cpm` | Money | No | Your CPM bid, in any currency. Ad units whose floor price is higher than the CPM are left out of the estimate. Without it, floor prices don't limit the estimate. |
| `excludeCompetitors` | Boolean | No | `true` skips the competition analysis, so the response has no `competitors` and fewer fields. Default `false`. |
| `deduplicate` | Boolean | No | `true` counts at most one impression per ad request, even when several ad units in the request match. Default `false`. |

### Targeting and creatives

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `targeting` | Object | No | A [targeting object](../targeting-object.md). Without it, all traffic is counted. Targets with no values are ignored. |
| `creativeTargeting` | Object | No | Targeting that a creative adds on top of `targeting`, as a [targeting object](../targeting-object.md). Only traffic that matches both is counted. |
| `dimensions` | Array of `[width, height]` pairs | No | Creative sizes. Only ad requests that accept at least one of the sizes are counted. Without sizes, all ad units are counted. |
| `width` | Integer | No | Creative width. Used together with `height` as a single size when you don't send `dimensions`. |
| `height` | Integer | No | Creative height. See `width`. |
| `isVideo` | Boolean | No | `true` counts only ad requests that accept video (VAST) ads |
| `isNative` | Boolean | No | `true` counts only ad requests that accept native ads. Ignored when `isVideo` is `true`. |

By default, only ad requests that accept standard ads are counted.

### Product

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `product` | Reference | Self-service advertisers | The self-service [product](../../admin-ui/design/products.md) the campaign is booked on. Ignored for other users. |
| `axProduct` | Reference | Marketplace advertisers | The [Marketplace Product](../../admin-ui/design/marketplace-products.md) the campaign is booked on. Ignored for other users. |

### Options

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `accuracy` | Number | No | How many traffic samples to use, from `0.1` to `1.0`. Values outside the range are set to the nearest limit. Lower values return faster but are less precise. Default `1.0`. |

{% hint style="warning" %}
Fields the API doesn't recognise are ignored, also inside `targeting`. A misspelled target name such as `adunitTarget` is left out, and the estimate then covers more traffic than you intended. Check the names against the [targeting object](../targeting-object.md).
{% endhint %}

### Self-service and Marketplace advertisers

These rules apply when your only access is as a self-service advertiser or as a Marketplace advertiser.

**Self-service advertisers** must send `team` and `product`.

* The product's targeting is used, and any `targeting` you send is ignored.
* `creativeTargeting` must stay within the product's creative targeting. Otherwise the request fails with `400` and `error.reach.invalid.targeting`.

**Marketplace advertisers** must send `team` and `axProduct`.

* The estimate uses the product's targeting. From your `targeting`, only the target types that the product allows as optional targeting are added. Other target types are ignored.
* `creativeTargeting` may only use target types that the product allows as optional targeting. Otherwise the request fails with `400` and `error.reach.invalid.targeting`.

For both, the competition is not analysed and the response leaves out the traffic totals. See [What is returned](#what-is-returned).

## Estimate for a saved line item

Send the line item's id in the path. The estimate uses the line item as it is saved:

* its targeting, [tier](tiers.md) and CPM bid
* the team of its [order](orders.md)
* its active, approved creatives, with each creative's targeting, size and layout type
* its `deduplicationLevel`: with `LINE_ITEM`, at most one impression per ad request is counted

The line item is not counted as a competitor to itself.

```http
POST https://api.adnuntius.com/api/v1/reachestimate/lineitem_1?context=<networkId>
```

| Parameter | Value | Description |
| --- | --- | --- |
| `creative` | Creative id | Optional. Estimate with only this creative instead of all the line item's approved creatives. |

The request body is optional. Send it to change the period or the options:

```json
{
  "startDate": "2026-12-01T00:00:00Z",
  "endDate": "2026-12-15T00:00:00Z",
  "accuracy": 0.6
}
```

| Field | Type | Description |
| --- | --- | --- |
| `startDate` | Date | Start of the period. Defaults to the line item's start date. |
| `endDate` | Date | End of the period. Defaults to the line item's end date. |
| `accuracy` | Number | As for [a planned line item](#options). Default `1.0`. |
| `excludeCompetitors` | Boolean | As for [a planned line item](#inventory-and-competition). Default `false`. |
| `isVideo` | Boolean | As for [a planned line item](#targeting-and-creatives) |
| `isNative` | Boolean | As for [a planned line item](#targeting-and-creatives) |

Other fields in the body are ignored. If the line item has no start or end date and you don't send one, the request fails with `400` and `error.reach.start.date` or `error.reach.end.date`.

Users who can manage advertising or publishing or run reports for the line item can use this call, and self-service advertisers for their own line items.

## Estimate period

Both calls estimate a future period, in whole hours:

* The start is rounded down to the hour. A start in the past, or less than five minutes from now, is moved to the first whole hour at least five minutes from now.
* The end is rounded up so that the period covers whole hours.
* The period must end after it starts, and no more than 200 days from now. Otherwise the request fails with `400` and `error.reach.duration`.

Dates are ISO-8601, as described in [API Requests](../api-requests.md#dates).

## Response

```json
{
  "numSamples": 52000,
  "matchedSamples": 9200,
  "totalTraffic": 18400000,
  "totalTeamTraffic": 12600000,
  "targetingScore": 8.27,
  "targetingPercent": 17.7,
  "reach": 2230000,
  "reachUpperBound": 2275000,
  "reachLowerBound": 2186000,
  "allocated": 400000,
  "uncontestedReach": 610000,
  "uncontestedReachUpperBound": 640000,
  "uncontestedReachLowerBound": 580000,
  "clickReach": 4100,
  "clickReachUpperBound": 4300,
  "clickReachLowerBound": 3900,
  "viewableReach": 1350000,
  "viewableReachUpperBound": 1380000,
  "viewableReachLowerBound": 1320000,
  "renderedReach": 2010000,
  "renderedReachUpperBound": 2050000,
  "renderedReachLowerBound": 1970000,
  "competitors": {
    "lineitem_2": {
      "name": "Winter campaign",
      "startDate": "2026-11-20T00:00:00Z",
      "endDate": "2026-12-20T00:00:00Z",
      "sameTargeting": false,
      "overlapPercent": 35,
      "totalReach": 3100000,
      "totalRenderedReach": 2800000.0,
      "overlapReach": 1085000,
      "matchingSimilarity": 48,
      "impressionObjective": 1500000,
      "impressionDelivery": 620000,
      "tier": "tier_1",
      "tierName": "Standard",
      "tierMinimum": 0,
      "tierMaximum": 100,
      "tierPriority": 1,
      "bidSpecification": {
        "cpm": { "currency": "NOK", "amount": 80 }
      },
      "dateOverlap": 65,
      "impressionAllocationEstimate": 400000,
      "renderedAllocationEstimate": 360000
    }
  },
  "allocationDates": ["2026-12-01", "2026-12-02", "2026-12-03"],
  "sponsorshipAllocation": [0, 0, 25],
  "auctionAllocation": [3, 4, 3]
}
```

The `…UpperBound` and `…LowerBound` fields give a 95% confidence range around each estimate.

### Reach

| Field | Type | Description |
| --- | --- | --- |
| `reach`, `reachUpperBound`, `reachLowerBound` | Integer | Impressions in the period that match the targeting, sizes and price |
| `renderedReach`, `renderedReachUpperBound`, `renderedReachLowerBound` | Integer | The same for rendered impressions |
| `clickReach`, `clickReachUpperBound`, `clickReachLowerBound` | Integer | The same for clicks |
| `viewableReach`, `viewableReachUpperBound`, `viewableReachLowerBound` | Integer | The same for viewable impressions |
| `uncontestedReach`, `uncontestedReachUpperBound`, `uncontestedReachLowerBound` | Integer | Matching impressions that no other line item competes for |

### Traffic and targeting

| Field | Type | Description |
| --- | --- | --- |
| `totalTraffic` | Integer | All ad unit requests on the network in the period, regardless of targeting |
| `totalTeamTraffic` | Integer | Ad unit requests on the inventory that `team` has access to and that the `cpm` can buy. The same as `totalTraffic` when you don't send `team`. |
| `targetingPercent` | Number | `reach` as a percentage of `totalTeamTraffic` |
| `targetingScore` | Number | How broad the targeting is, from 0 to 10 on a logarithmic scale. 10 matches all traffic, about 5 matches 1% and about 1 matches 0.01%. |
| `numSamples` | Integer | Number of traffic samples checked |
| `matchedSamples` | Integer | Number of samples that matched |

### Competition

| Field | Type | Description |
| --- | --- | --- |
| `competitors` | Object | The line items that compete for the matching traffic, keyed by line item id. See [Competitor fields](#competitor-fields). |
| `allocated` | Integer | Impressions from `reach` that the competing line items are expected to take, the sum of their `impressionAllocationEstimate`. `0` when the competition is not analysed. |
| `allocationDates` | Array of String | The days in the period, as `YYYY-MM-DD` |
| `sponsorshipAllocation` | Array of Integer | For each day in `allocationDates`, the average share (in percent) of the matching traffic that sponsorship line items already take. `null` for a day with no matching traffic. |
| `auctionAllocation` | Array of Integer | For each day in `allocationDates`, the average number of other auction line items competing for the matching traffic. `null` for a day with no matching traffic. |

Approved, paused and reserved line items are counted as competitors. Auction line items that bid less than your `cpm`, or less than the ad unit's floor price, are not.

### Competitor fields

Each entry in `competitors` can have these fields. Fields that don't apply to the line item are left out.

| Field | Type | Description |
| --- | --- | --- |
| `name` | String | The line item's name |
| `startDate`, `endDate` | Date | The line item's start and end dates |
| `sameTargeting` | Boolean | `true` if the line item has exactly the same targeting as the estimate |
| `totalReach` | Integer | Impressions the line item's own targeting matches in the period |
| `totalRenderedReach` | Number | Rendered impressions the line item's own targeting matches in the period |
| `overlapReach` | Integer | Impressions that both the line item and the estimate match |
| `overlapPercent` | Integer | `overlapReach` as a percentage of `totalReach` |
| `matchingSimilarity` | Integer | Percentage of the estimate's matching samples that the line item also competes for |
| `dateOverlap` | Integer | Percentage of the line item's flight that falls inside the estimate period |
| `impressionObjective`, `clickObjective`, `renderedObjective`, `viewableObjective`, `visibleObjective`, `conversionObjective` | Integer | The line item's objectives |
| `impressionDelivery`, `clickDelivery`, `renderedDelivery`, `viewableDelivery`, `visibleDelivery` | Integer | What the line item has delivered so far towards each objective |
| `sponsorshipPercentage` | Number | For sponsorship line items, the share of traffic the line item takes |
| `tier`, `tierName` | String | Id and name of the line item's tier |
| `tierPriority` | Integer | The tier's position in the network's tier order, starting at 1 |
| `tierMinimum`, `tierMaximum` | Integer | The tier's minimum and maximum share of traffic |
| `bidSpecification` | Object | The line item's bid, as on [/lineitems](lineitems.md) |
| `impressionAllocationEstimate` | Integer | Impressions from `reach` that the line item is expected to take to meet its remaining objectives. Only for line items with objectives and both dates. |
| `renderedAllocationEstimate` | Integer | The same for rendered impressions |

When no traffic matches the estimate, line items with exactly the same targeting are still listed as competitors, with their details but without the overlap fields.

For line items you don't have access to, only the overlap fields (`totalReach`, `totalRenderedReach`, `overlapReach`, `overlapPercent`, `matchingSimilarity`) are returned.

### What is returned

| Request | Traffic and targeting fields | Competition fields, `clickReach…`, `viewableReach…`, `uncontestedReach…` |
| --- | --- | --- |
| Most users | Returned | Returned, unless `excludeCompetitors` is `true` |
| Self-service or Marketplace advertiser, planned line item | Left out | Left out, `allocated` is `0` |
| Self-service advertiser, saved line item | Left out | Returned, but `competitors` is empty. `allocated` still counts them. |

`reach` and `renderedReach` with their bounds are always returned.

## Errors

| Status | Message | Cause |
| --- | --- | --- |
| `400` | `error.missing.query.parameters` | `startDate` or `endDate` is missing, or a self-service or Marketplace advertiser left out `team`, `product` or `axProduct` |
| `400` | `error.reach.duration` | The period doesn't end after it starts, or ends more than 200 days from now |
| `400` | `error.reach.start.date`, `error.reach.end.date` | The saved line item has no start or end date, and none was sent |
| `400` | `error.reach.invalid.targeting` | `creativeTargeting` goes beyond what the product allows |
| `400` | `error.referenced.object.not.found` | The line item in the path or the `creative` was not found |

See [API Requests](../api-requests.md#error-responses) for the error format.
