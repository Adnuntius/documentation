# /lineitems

A line item is a booking inside an [order](orders.md). It decides when and how much to deliver (dates, objectives and budgets), what to pay (the bid), where to deliver (targeting) and how it ranks against other line items (its [tier](tiers.md)). The ads themselves are the line item's [creatives](creatives.md). See [Line items](../../admin-ui/advertising/line-items.md) for how line items work in the user interface.

```http
GET https://api.adnuntius.com/api/v1/lineitems?context=<networkId>
```

Requests are authenticated as described in [API Requests](../api-requests.md). Creating, updating and copying line items needs a role that can manage advertising, a Marketplace advertiser role, or a self-service advertiser account. Not everyone can change every field. See [Marketplace and self-service line items](#marketplace-and-self-service-line-items).

## Calls

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/v1/lineitems` | List line items |
| `GET` | `/api/v1/lineitems/{id}` | Get one line item |
| `HEAD` | `/api/v1/lineitems/{id}` | Check whether a line item exists |
| `POST` | `/api/v1/lineitems/{id}` | Create or update one line item |
| `POST` | `/api/v1/lineitems` | Create or update several line items, sent as a JSON array |
| `POST` | `/api/v1/lineitems/{id}/copy` | Copy a line item. See [Copy a line item](#copy-a-line-item). |
| `GET` | `/api/v1/lineitems/bookings` | Booked delivery per day, week or month. See [Booking calendar](#booking-calendar). |
| `GET` | `/api/v1/lineitems/{id}/dimensionsCheck` | Compare creative sizes with the targeted inventory. See [Check creative sizes](#check-creative-sizes). |
| `GET` | `/api/v1/lineitems/review` | Line items waiting for review. See [Review](#review). |
| `GET` | `/api/v1/lineitems/review/{id}` | One line item with everything needed to review it |
| `POST` | `/api/v1/lineitems/{id}/approve` | Marketplace publisher approval of a submitted line item. See [Publisher approval](#publisher-approval). |
| `GET` | `/api/v1/lineitems/{id}/publisherapprovals` | Marketplace publishers' approval states for the line item |

Line items can't be deleted. To stop delivery, set `userState` to `STOPPED`. To hide a line item, set `objectState` to `HIDDEN` as described in [Object State](../api-requests.md#object-state).

## Get and list

```http
GET https://api.adnuntius.com/api/v1/lineitems?context=<networkId>&order=order_1&executionState=RUNNING
```

| Parameter | Value | Description |
| --- | --- | --- |
| `id` | IDs separated by `;` | Only these line items. See [Vectorized Parameters](../api-requests.md#vectorized-parameters). |
| `order` | Order ID | Only line items in this order |
| `advertiser` | Advertiser ID | Only line items in this advertiser's orders. For a self-service advertiser, also the line items its self-service user created. |
| `team` | Team ID | Only line items in orders that belong to this team |
| `teamCountry` | Country code | Only line items in orders whose team is in this country. `ZZ` matches teams without a country. |
| `axProduct` | Marketplace Product ID | Only line items on this Marketplace Product |
| `createUser` | User ID | Only line items created by this user |
| `rejected` | Boolean | `true`: only line items with at least one rejected creative. `false`: only line items with at least one creative that isn't rejected, or with no creatives. |
| `executionState` | `NOT_READY`, `READY`, `RUNNING`, `ENDED` | Only line items in this execution state |
| `targeting` | A targeting type, for example `SITE`, `AD_UNIT`, `NAMED_LOCATION`, `USER_SEGMENT`, `KEYWORD` | Only line items that use this type of targeting, directly or through their targeting package |
| `network` | Network IDs separated by `;` | Also return line items from these networks, at most 20. The results from all networks are sorted and paged together. Only used when none of the filters from `order` to `rejected` above is sent. |
| `concise` | Boolean | Return a shortened `targeting` object in each line item |
| `includeHidden` | Boolean | Also list line items whose `objectState` is `HIDDEN`. Defaults to `false`. |
| `orderBy`, `orderByDirection` | Field name; `ASCENDING` or `DESCENDING` | Sort order. The direction defaults to `ASCENDING`. |

Combining `id`, `order`, `advertiser`, `team` or `axProduct` gives `400 Bad Request`. `rejected` and `createUser` are not combined with the other filters: `rejected` replaces all of them, and `createUser` replaces `order`, `advertiser`, `team`, `teamCountry` and `axProduct`. `executionState`, `targeting` and the filters in [API Filters](../api-filters.md) work together with all of them.

Lists are paged as described in [Paging](../api-requests.md#paging).

When you get a single line item, you can also send `showBudgetSpend=true` to add the spend to each entry in `budget`. See [Budgets](#budgets).

```http
GET https://api.adnuntius.com/api/v1/lineitems/lineitem_1?context=<networkId>&showBudgetSpend=true
```

## Create and update

`POST` to `/api/v1/lineitems/{id}` creates the line item if no line item has that ID, and updates it otherwise. Fields you leave out are not changed. `labels`, `notes`, `objectives`, `budget`, `rateLimits`, `exclusionLabels`, `requiredConsent`, `enabledThirdPartyProviders` and `targeting` are replaced as a whole. See [Updating fields](../api-requests.md#updating-fields).

```http
POST https://api.adnuntius.com/api/v1/lineitems/lineitem_1?context=<networkId>
```

```json
{
  "name": "Autumn sale - display",
  "order": { "id": "order_1" },
  "tier": { "id": "tier_1" },
  "userState": "APPROVED",
  "type": "AUCTION",
  "startDate": "2026-09-01T06:00:00Z",
  "endDate": "2026-09-30T20:00:00Z",
  "bidSpecification": {
    "cpm": { "currency": "NOK", "amount": 45.0 }
  },
  "objectives": {
    "IMPRESSION": 500000
  },
  "deliveryCurve": "EVEN",
  "rateLimits": [
    {
      "scope": "PER_USER",
      "type": "IMPRESSION",
      "amount": 3,
      "periodType": "DAYS",
      "periodAmount": 1
    }
  ],
  "targeting": {
    "siteTarget": {
      "sites": [{ "id": "site_1" }]
    }
  },
  "labels": ["autumn-2026"]
}
```

Only `name` and `startDate` are required for the line item to be saved. A line item also needs an order, a tier, `userState` `APPROVED` and at least one valid creative before it can deliver. Missing pieces give validation warnings. See [Validation](#validation).

These query parameters change how a `POST` is handled:

| Parameter | Value | Description |
| --- | --- | --- |
| `updateOnlyTheseTargetTypes` | A targeting type, such as `SITE` or `NAMED_LOCATION`. Repeat the parameter for several. | Only replace these types of targeting with what you send in `targeting`. The rest of the line item's targeting is kept. An unknown type gives `400 Bad Request`. |
| `skipTeamBasedTargeting` | Boolean | New line items only. When the order's team has default targeting, it is added to new line items. Send `true` to skip that. |
| `skipTeamBasedTargetingType` | A targeting type. Repeat the parameter for several. | New line items only. Skip the team's default targeting of these types. |
| `ignoreProduct` | Boolean | Users who manage advertising only. Don't apply the Marketplace Product's rules (see [Marketplace and self-service line items](#marketplace-and-self-service-line-items)) in this update. |

### General

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | String | Yes | Name of the line item. Can't be empty. |
| `order` | Reference | No | The [order](orders.md) the line item belongs to. Can't be changed after the line item has started delivering. |
| `tier` | Reference | No | The [tier](tiers.md), which sets the line item's priority. Defaults to the network's default tier. |
| `userState` | `PROPOSED`, `SUBMITTED`, `RESERVED`, `APPROVED`, `PAUSED`, `STOPPED`, `COMPLETED` | No | Your decision about the line item. Defaults to `PROPOSED`. Only `APPROVED` line items deliver. See [States](#states). |
| `type` | `AUCTION`, `SPONSORSHIP`, `SECOND_PRICE_AUCTION`, `CREATIVE_TAG` | No | How the line item competes. Defaults to `AUCTION`. See [Line item types](#line-item-types). |
| `objectState` | `ACTIVE`, `INACTIVE`, `HIDDEN` | No | Defaults to `ACTIVE`. A line item that is not `ACTIVE` doesn't deliver. |
| `labels` | Array of String | No | Labels for searching, filtering and reporting |
| `notes` | Array of Reference | No | Notes attached to the line item |
| `externalReference` | String | No | Your own reference, for example the ID in your booking system |

### Dates, objectives and budget

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `startDate` | Date | Yes | When delivery starts |
| `endDate` | Date | No | When delivery ends. Leave it out for no end date. |
| `objectives` | Object | No | Delivery targets, keyed by objective type, for example `{"IMPRESSION": 500000}`. See [Objectives](#objectives). |
| `budget` | Array of Object | No | Budgets for consecutive periods. See [Budgets](#budgets). |
| `budgetRollover` | Boolean | No | Whether money not spent in one budget period is added to the next. Treated as `true` when not set. |
| `rateLimits` | Array of Object | No | Frequency caps and other limits per period. See [Rate limits](#rate-limits). |

### Bidding

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `bidSpecification` | Object | No | The bid: CPM, CPC or CPA, the bid strategy and fees. See [Bid specification](#bid-specification). |
| `conversionTracking` | Boolean | No | Track conversions for the line item. Defaults to `false`. Set to `true` automatically when the line item has a CPA bid; you can only change it when there is no CPA bid. |
| `optimiseCreativesFor` | `CLICK` | No | Set to `CLICK` to optimise which of the line item's creatives are shown for clicks. Other values are rejected. |

### Delivery

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `deliveryCurve` | `EVEN`, `FRONT_LOADED`, `FAST_AS_POSSIBLE`, `CAPPED`, `GREEDY`, `CATCH_UP`, `DEFER_TO_ORDER` | No | How delivery is paced over the flight. See [Delivery curves](#delivery-curves). |
| `smoothed` | Boolean | No | Defaults to `true`. `false` is the same as `deliveryCurve` `FAST_AS_POSSIBLE`. See [Delivery curves](#delivery-curves). |
| `sponsorshipPercentage` | Number | No | Share of voice for `SPONSORSHIP` line items, greater than 0 and at most 100 |
| `deduplicationLevel` | `NONE`, `CREATIVE`, `LINE_ITEM` | No | Defaults to `CREATIVE`. `CREATIVE`: the same creative is shown at most once per ad request, but other creatives from the line item can fill other ad units. `LINE_ITEM`: at most one creative from the line item per ad request. `NONE`: no deduplication. |
| `companionAds` | `NONE`, `ANY`, `MULTIPLE`, `ALL` | No | Whether the line item's creatives are shown together as companions. Defaults to `NONE`, where each creative is delivered on its own. `ANY`: one or more of the companion creatives can be shown. `MULTIPLE`: at least two must be shown. `ALL`: all of them must be shown. For backward compatibility, `true` is accepted as `ALL` and `false` as `NONE`. |
| `exclusionLabels` | Array of String | No | Competitor exclusion. Once a line item with one of these labels has won an ad unit in a request, other line items with the same label are left out of the rest of that request. |
| `requiredConsent` | Array of `TCF_PURPOSE_1` … `TCF_PURPOSE_10`, `TCF_SPECIAL_PURPOSE_1` … `TCF_SPECIAL_PURPOSE_3`, `TCF_CUSTOM_PURPOSE_1` … `TCF_CUSTOM_PURPOSE_10` | No | Consent the user must have given for the line item to be shown. Intended for third-party creatives. |

Companions, deduplication and exclusion labels apply to the ad units the page requests together. See [Line items](../../admin-ui/advertising/line-items.md) for how to request ad units for this.

### Targeting

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `targeting` | Object | No | Where and to whom the line item delivers. See [Targeting object](../targeting-object.md). |
| `targetingPackage` | Reference | No | A saved targeting package to use instead of `targeting`. You can't use both. |
| `enabledThirdPartyProviders` | Array of `NORDIC_DATA_RESOURCES`, `LC_MEDIA` | No | Third-party audience data providers used by the line item. Adding a provider adds the network's fee for that provider to `bidSpecification.audienceFees`. Can't be changed after the line item has started delivering. |
| `dealId` | String | No | Deal ID for the line item. Only users who manage advertising can set it. Can't be combined with first-party audience targeting. |
| `iabCategory` | String | No | IAB category of the advertising, for example `IAB_1` (Automotive). Self-service advertisers can't set it. |

When you update `targeting`, site, ad unit and publisher targets that point to objects you can't see are kept.

### Marketplace, self-service and creative tag fields

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `axProduct` | Reference | No | The Marketplace Product the line item is booked on. The product's rules are applied to the line item. See [Marketplace and self-service line items](#marketplace-and-self-service-line-items). |
| `product` | Reference | No | The self-service product the line item is booked on |
| `selfServiceBudget` | Money | No | The self-service advertiser's budget. Can't be negative, and the currency must be one the network supports. A budget outside the product's minimum and maximum gives a validation warning. |
| `billingCurrency` | String (currency code) | No | Currency the line item is billed in. Used by `CREATIVE_TAG` line items, where it must be one of the team's creative tag fee currencies. If the team has only one such currency, it is used automatically. |

### Political advertising

On networks with political advertising, these fields connect the line item to an election. See [Political advertising](../../../political-ads/political-advertising.md).

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `election` | Reference | No | The election or other political purpose. A line item on a political Marketplace Product, or for a political advertiser, gets a validation warning without it. Can't be changed after the line item has started delivering. |
| `politicalCampaignTopic` | String | No | The topic of the political message |

### Read-only fields

| Field | Type | Description |
| --- | --- | --- |
| `id` | String | The line item ID |
| `network` | Reference | The network the line item belongs to |
| `source` | `DIRECT`, `MARKETPLACE`, `SELF_SERVICE` | Taken from the order |
| `readOnlyAdvertiser` | Reference | The advertiser of the line item's order |
| `executionState` | `NOT_READY`, `READY`, `RUNNING`, `ENDED` | What the system is doing with the line item. See [States](#states). |
| `executionStateEndedReason` | `OBJECTIVE_REACHED`, `END_DATE_PASSED`, `USER_STATE_CHANGE`, `ORDER_OBJECTIVE_REACHED`, `ORDER_END_DATE_PASSED` | Why the line item ended. Only present when `executionState` is `ENDED`. |
| `startedRunningDate` | Date | When the line item first delivered |
| `politicalCampaign` | Reference | Political ads: the political campaign, assigned automatically and fixed once delivery starts |
| `bidSpecification.cpmTechFee`, `bidSpecification.audienceFees` | Object, Array of Object | Fees added by the system from the team's and network's settings. See [Bid specification](#bid-specification). |
| `validationWarnings` | Array of Object | Problems with the line item. See [Validation](#validation). |
| `createUser`, `updateUser` | Reference | Who created and last updated the line item |
| `createTime`, `updateTime` | Date | When the line item was created and last updated |
| `url` | String | API path of the line item |

**Delivery figures.** These are updated by the system while the line item delivers. Use [/stats](stats.md) for exact or detailed figures.

| Field | Type | Description |
| --- | --- | --- |
| `impressionDelivery`, `renderedDelivery`, `viewableDelivery`, `clickDelivery` | Integer | Impressions, rendered impressions, viewable impressions and clicks so far |
| `ctr`, `viewability` | Number | Click-through rate and viewability, as fractions |
| `spendDelivery` | Money | Spend so far |
| `objectiveDelivery` | Object | Delivery against each entry in `objectives`, keyed the same way |
| `deliveryPercentage` | Integer | Delivery as a percentage of the objectives |
| `deliveryPercentageToday`, `deliveryPercentageYesterday` | Integer | The same, for today and yesterday |
| `elapsedTimePercentage`, `elapsedTimePercentageToday` | Integer | How much of the flight, and of today, has passed |
| `velocity` | Number | Pace compared with the target: `-1` is too slow, `0` on pace, `1` too fast |
| `budgetSpendPercentage` | Integer | Spend as a percentage of the budget |
| `orderDeliveryPercentage`, `orderElapsedTimePercentage`, `orderVelocity` | Integer, Integer, Number | The same figures for the order |
| `axProductIsHighImpact` | Boolean | Marketplace networks: `true` when the line item's Marketplace Product only allows high-impact layouts. Returned when you get or save a single line item. |

### Saving several line items

`POST` a JSON array to `/api/v1/lineitems` to create or update several line items at once. Every object needs an `id`. All line items are saved in one transaction: if one fails, none are saved. If the array holds one line item, the response is that line item. Otherwise the saved line items are returned in `results`.

## Bid specification

```json
{
  "bidSpecification": {
    "cpm": { "currency": "NOK", "amount": 45.0 },
    "cpc": { "currency": "NOK", "amount": 8.0 },
    "cpmCostModel": "PER_RENDERED",
    "bidStrategy": "IMPRESSION",
    "cpmFees": [
      { "type": "PERCENTAGE", "name": "Agency fee", "percentage": 10.0 }
    ]
  }
}
```

| Field | Type | Description |
| --- | --- | --- |
| `cpm` | Money | Bid per thousand impressions. With a dynamic `bidStrategy`, this is the maximum bid. |
| `cpc` | Money | Bid per click |
| `cpa` | Object | Bid per conversion. See the table below. |
| `cpmCostModel` | `PER_IMPRESSION`, `PER_RENDERED` | Whether CPM costs are counted per impression or per rendered impression. Defaults to the network's setting. |
| `bidStrategy` | `IMPRESSION`, `VIEWABLE`, `DYNAMIC`, `FLOOR` | How the CPM bid is used. See the table below. |
| `optimiseFor` | Object | For `DYNAMIC` bidding: the event to optimise for, as `eventType` (for example `CLICK` or `VIEWABLE`), or a custom event as `customEventType` (Reference) |
| `cpmFees` | Array of Fee | Fees on the CPM. Can't be changed after the line item has started delivering. `advertiserFees` is accepted as another name. |
| `supplementaryFees` | Array of Fee | Extra fees. The team's supplementary fees are added automatically; only users who manage advertising can add their own. |
| `cpmTechFee` | Fee | Read-only. The tech fee, taken from the order's team. |
| `audienceFees` | Array of Fee | Read-only. Fees for targeting types and third-party audience providers. |

The bids can't be negative, very large bids are rejected, and the currencies must be ones the network supports. `cpm` and the `cpa` amounts must use the same currency, and fees in a single currency must match the bid currency.

| `bidStrategy` | Meaning |
| --- | --- |
| `IMPRESSION` | A fixed CPM bid. Used when `bidStrategy` is not set. |
| `VIEWABLE` | The bid is adjusted so that the line item spends, on average, `cpm` per thousand viewable impressions |
| `DYNAMIC` | The system adjusts the bid, up to `cpm`, to spend the budget. Use `optimiseFor` to optimise for an event. |
| `FLOOR` | Bids just above the floor price of the ad unit, never more than `cpm` |

`DYNAMIC` and `FLOOR` are only available on Marketplace networks. They need a positive `cpm` and a budget (a `BUDGET` objective or `budget` entries), and `DYNAMIC` also needs an `endDate`. Without them the line item gets a validation warning.

**CPA bids**

```json
{
  "cpa": {
    "cost": { "currency": "NOK", "amount": 150.0 },
    "initialECpm": { "currency": "NOK", "amount": 20.0 },
    "lookBackHours": 72,
    "customEventType": { "id": "customeventtype_1" }
  }
}
```

| Field | Type | Description |
| --- | --- | --- |
| `cost` | Money | Required. What you pay per conversion. |
| `initialECpm` | Money | Required. The CPM to bid with before there is conversion data |
| `lookBackHours` | Integer | Required, greater than 0. How long after an impression or click a conversion is counted. |
| `customEventType` | Reference | The [custom event type](customeventtypes.md) that counts as a conversion |

**Fees**

| Field | Type | Description |
| --- | --- | --- |
| `type` | `MONETARY`, `PERCENTAGE`, `MULTI_CURRENCY_MONETARY` | Required. How the fee is given. |
| `name` | String | Name of the fee |
| `monetary` | Money | The fee per thousand impressions, for `MONETARY`. Can't be negative. |
| `percentage` | Number | The fee as a percentage from 0 to 100, for `PERCENTAGE` |
| `multiCurrencyMonetaryAmounts` | Array of Money | One amount per currency, for `MULTI_CURRENCY_MONETARY`. Each currency can appear only once. |

## Objectives

`objectives` is an object with one entry per objective type. Counts are integers; `BUDGET` is Money.

```json
{
  "objectives": {
    "IMPRESSION": 500000,
    "CLICK": 1000,
    "BUDGET": { "currency": "NOK", "amount": 25000 }
  }
}
```

| Key | Counts |
| --- | --- |
| `IMPRESSION` | Impressions |
| `RENDERED_IMPRESSION` | Rendered impressions |
| `VIEWABLE_IMPRESSION` | Viewable impressions |
| `VISIBLE_IMPRESSION` | Visible impressions |
| `CLICK` | Clicks |
| `CONVERSION` | Conversions |
| `BUDGET` | Spend. Must be greater than 0. |

Counts can't be negative. When the line item reaches its objectives, it ends with `executionStateEndedReason` `OBJECTIVE_REACHED`. Smoothing paces delivery towards the objectives over the flight. If you raise an objective of a line item that ended this way, it can start again.

## Budgets

Instead of a single `BUDGET` objective, you can split the budget into consecutive periods with `budget`. You can't use both.

```json
{
  "startDate": "2026-09-01T06:00:00Z",
  "endDate": "2026-09-30T20:00:00Z",
  "budget": [
    {
      "startDay": "2026-09-01",
      "endDay": "2026-09-15",
      "amount": { "currency": "NOK", "amount": 20000 },
      "description": "First half"
    },
    {
      "startDay": "2026-09-16",
      "endDay": "2026-09-30",
      "amount": { "currency": "NOK", "amount": 15000 }
    }
  ],
  "budgetRollover": true
}
```

| Field | Type | Description |
| --- | --- | --- |
| `startDay` | String (`YYYY-MM-DD`) | Required. First day of the period, in the network's time zone |
| `endDay` | String (`YYYY-MM-DD`) | Required. Last day of the period, included |
| `amount` | Money | Required. Budget for the period. Can't be negative. |
| `description` | String | Free-text description |
| `spend` | Money | Read-only. Spend in the period. Only with `showBudgetSpend=true`. |
| `adjustedAmount` | Money | Read-only. `amount` plus what was left over from earlier periods, when `budgetRollover` is on. Only with `showBudgetSpend=true`. |

Budgets are checked when you save:

* The periods must follow each other without gaps or overlaps.
* The line item's `startDate` must fall on the first `startDay`, and its `endDate` on the last `endDay`, in the network's time zone.
* At least one period needs a positive amount, and all amounts must use the same currency.
* A new period must end in the future, and periods that have already ended can't be changed.
* `budgetRollover` can't be changed once a period has ended.

With `showBudgetSpend=true`, `spend` and `adjustedAmount` are only calculated for periods that have started.

## Rate limits

Rate limits cap delivery per period, either for the whole line item or per user (frequency capping).

| Field | Type | Description |
| --- | --- | --- |
| `scope` | `GLOBAL`, `PER_USER` | Required. `GLOBAL` limits the line item as a whole, `PER_USER` limits each user. |
| `type` | `IMPRESSION`, `RENDERED_IMPRESSION`, `VIEWABLE_IMPRESSION`, `VISIBLE_IMPRESSION`, `CLICK`, `CONVERSION`, `BUDGET` | Required. What is counted. |
| `amount` | Integer, or Money for `BUDGET` | Required, greater than 0. At most 32767 for `PER_USER` limits. |
| `periodType` | `HOURS`, `DAYS`, `WEEKS`, `MONTHS`, `ALL_TIME` | Required. `MONTHS` means 30 days. |
| `periodAmount` | Integer | Number of periods, from 1 to 100. Defaults to 1. |
| `smoothed` | Boolean | Defaults to `false` |

A `BUDGET` rate limit is a daily budget cap: it must have `scope` `GLOBAL`, `periodType` `DAYS` and `smoothed` `false`.

```json
{
  "rateLimits": [
    { "scope": "PER_USER", "type": "IMPRESSION", "amount": 3, "periodType": "DAYS", "periodAmount": 1 },
    { "scope": "GLOBAL", "type": "BUDGET", "amount": { "currency": "NOK", "amount": 1000 }, "periodType": "DAYS", "periodAmount": 1 }
  ]
}
```

## Delivery curves

| `deliveryCurve` | Delivery |
| --- | --- |
| `EVEN` | Evenly over the flight |
| `FRONT_LOADED` | Ahead of the even rate early in the flight |
| `FAST_AS_POSSIBLE` | Unsmoothed: as fast as possible until the objectives are reached |
| `CAPPED` | Like `EVEN`, but delivery pauses whenever it gets about 5% ahead of the even rate. Called Strict Cap in the UI. |
| `CATCH_UP` | Like `EVEN`, but as fast as possible whenever delivery is behind |
| `GREEDY` | As fast as possible until delivery is about 10% ahead of the even rate. Called Opportunistic in the UI. |
| `DEFER_TO_ORDER` | Paced by the order's objectives or budget |

`smoothed` and `deliveryCurve` are kept in step:

* Sending `deliveryCurve` sets `smoothed` to `false` for `FAST_AS_POSSIBLE` and to `true` for the others.
* Sending `smoothed: false` sets `deliveryCurve` to `FAST_AS_POSSIBLE`.
* Sending `smoothed: true` sets `deliveryCurve` to the curve you send in the same request, or to `EVEN` if you send none or `FAST_AS_POSSIBLE`.

See [Smoothing](../../admin-ui/advertising/smoothing.md) for more about the curves.

## Line item types

| `type` | Meaning |
| --- | --- |
| `AUCTION` | Competes on price with the other line items in its tier |
| `SPONSORSHIP` | Gets the share of voice in `sponsorshipPercentage` of the traffic it targets. Needs site, ad unit or ad unit matching label targeting. |
| `SECOND_PRICE_AUCTION` | Competes in a second-price auction |
| `CREATIVE_TAG` | Delivered as a third-party creative tag in another ad server, and billed in `billingCurrency` |

On a Marketplace Product, `type` is set by the product: `CREATIVE_TAG` for creative tag products, `SPONSORSHIP` for sponsorship products and `AUCTION` otherwise.

## States

`userState` is set by you. `executionState` is set by the system from `userState`, the dates and the validation warnings.

| `userState` | Meaning |
| --- | --- |
| `PROPOSED` | Entered, but not delivering. The default. |
| `SUBMITTED` | Sent for approval, for example by a self-service or Marketplace advertiser |
| `RESERVED` | Booked but not delivering. Counted in reach analysis and the [booking calendar](#booking-calendar). |
| `APPROVED` | Ready to deliver |
| `PAUSED` | Approved, but not delivering for now. Counted in reach analysis. |
| `STOPPED` | Stopped. The line item ends. |
| `COMPLETED` | Same as `STOPPED` |

| `executionState` | Meaning |
| --- | --- |
| `NOT_READY` | Can't deliver: `userState` is not `APPROVED`, or there are validation warnings that stop delivery |
| `READY` | Approved and valid, waiting to deliver |
| `RUNNING` | Delivering |
| `ENDED` | Finished. `executionStateEndedReason` says why. |

An ended line item becomes `READY` again when you set `userState` back to `APPROVED` after stopping it, move `endDate` into the future after the end date passed, or raise an objective, budget or all-time global rate limit after the objective was reached.

## Validation

Some problems are rejected with a validation error, and the line item is not saved. See [Validation Errors](../api-requests.md#validation-errors). You get an error when:

* `name` is empty, or `startDate` is missing.
* Both `targeting` and `targetingPackage` are set.
* `dealId` is set together with first-party audience targeting.
* A bid, fee, budget, objective or rate limit breaks the rules in the sections above.
* `optimiseCreativesFor` is something other than `CLICK`.
* `order`, `election`, `enabledThirdPartyProviders` or `bidSpecification.cpmFees` is changed after the line item has started delivering.
* `order` is changed while the line item is `READY` and one of its creatives uses the `{{orderId}}` macro in a URL.
* A changed `startDate` is before the order's objective start date, or a changed `endDate` is after the order's objective end date.
* An `APPROVED` or `PAUSED` line item has dates outside the order's budget dates.
* `startDate` is changed in a way that isn't allowed after delivery has started: it can't be moved earlier, can't be changed at all once the line item has ended, and can only be moved past the time delivery began within the first hour of delivery.

Changes that only stop the line item (`userState` `STOPPED`) are always accepted, even when other data is invalid.

Other problems are saved, but give the line item a validation warning. See [Validation Warnings](../api-requests.md#validation-warnings). Most of them stop the line item from delivering and keep it in `NOT_READY`. You get a warning when, for example:

* `userState` is not `APPROVED`.
* The line item has no creatives, or none of its creatives is valid.
* The line item has no order, the order is not active or has no team, or the tier is missing or not active.
* `endDate` is before `startDate`, or `endDate` has passed.
* A new or changed `startDate` is more than 24 hours in the past.
* A `SPONSORSHIP` line item has no `sponsorshipPercentage` or no site, ad unit or ad unit matching label targeting.
* `companionAds` is used together with `deduplicationLevel` `LINE_ITEM`, or together with external creatives.
* CPM fees are in a different currency than the CPM.
* The line item doesn't meet the rules of its Marketplace Product or self-service product, such as minimum CPM, minimum or maximum budget, required objectives or allowed bid strategies.
* On a Marketplace network, neither the line item nor its order has an objective or budget, or there is an objective without smoothing on the same level.

The warning about a passed end date is not returned for line items that have ended.

## Response

The response to a `GET` or `POST` is the line item. References come back as objects with `id`, `name` and `url`, and the read-only fields are added:

```json
{
  "id": "lineitem_1",
  "network": { "id": "<networkId>" },
  "name": "Autumn sale - display",
  "labels": ["autumn-2026"],
  "objectState": "ACTIVE",
  "userState": "APPROVED",
  "executionState": "RUNNING",
  "type": "AUCTION",
  "tier": { "id": "tier_1", "name": "Standard", "url": "/api/v1/tiers/tier_1" },
  "order": { "id": "order_1", "name": "Autumn campaign", "url": "/api/v1/orders/order_1" },
  "readOnlyAdvertiser": { "id": "advertiser_1", "name": "Example Advertiser", "url": "/api/v1/advertisers/advertiser_1" },
  "startDate": "2026-09-01T06:00:00Z",
  "endDate": "2026-09-30T20:00:00Z",
  "startedRunningDate": "2026-09-01T06:00:12Z",
  "objectives": { "IMPRESSION": 500000 },
  "objectiveDelivery": { "IMPRESSION": 212000 },
  "impressionDelivery": 212000,
  "renderedDelivery": 205000,
  "viewableDelivery": 150000,
  "clickDelivery": 410,
  "ctr": 0.0019,
  "viewability": 0.73,
  "spendDelivery": { "currency": "NOK", "amount": 9540.0 },
  "deliveryPercentage": 42,
  "elapsedTimePercentage": 40,
  "velocity": 0.05,
  "rateLimits": [
    { "scope": "PER_USER", "type": "IMPRESSION", "periodType": "DAYS", "periodAmount": 1, "smoothed": false, "amount": 3 }
  ],
  "bidSpecification": {
    "cpm": { "currency": "NOK", "amount": 45.0 },
    "cpmFees": [],
    "audienceFees": [],
    "supplementaryFees": []
  },
  "smoothed": true,
  "deliveryCurve": "EVEN",
  "deduplicationLevel": "CREATIVE",
  "companionAds": "NONE",
  "exclusionLabels": [],
  "requiredConsent": [],
  "notes": [],
  "source": "DIRECT",
  "conversionTracking": false,
  "validationWarnings": [],
  "createUser": { "id": "user_1", "name": "Example User", "url": "/api/v1/users/user_1" },
  "createTime": "2026-08-20T09:30:00Z",
  "updateTime": "2026-08-28T14:10:00Z",
  "url": "/api/v1/lineitems/lineitem_1"
}
```

`targeting` and fields without a value are left out of this example.

## Copy a line item

`POST /api/v1/lineitems/{id}/copy` creates a new line item from an existing one. The request has no body. All options are query parameters:

```http
POST https://api.adnuntius.com/api/v1/lineitems/lineitem_1/copy?context=<networkId>&orderId=order_2&lineItemId=lineitem_2&name=Winter%20sale
```

| Parameter | Value | Description |
| --- | --- | --- |
| `orderId` | Order ID | The order to put the copy in. Without it, the copy has no order. |
| `lineItemId` | String | ID of the copy. Defaults to a generated ID. |
| `name` | String | Name of the copy. Defaults to the original's name. |
| `userState` | See [States](#states) | `userState` of the copy |
| `objectState` | `ACTIVE`, `INACTIVE`, `HIDDEN` | `objectState` of the copy |
| `copyTargeting` | Boolean | Defaults to `true`. With `false`, the copy has no targeting and no audience fees. |
| `copyCreatives` | Boolean | Defaults to `true`. Copy the creatives, with new IDs. |
| `copyReportSchedules` | Boolean | Defaults to `true`. Copy the line item's report schedules. |
| `clearAdvertiser` | Boolean | Defaults to `false`. Remove the advertiser from the copied creatives. When the target order has an advertiser, the copied creatives get that advertiser instead. |
| `clearBudgets` | Boolean | Defaults to `false`. Leave out `budget`. |

The copy also gets copies of the line item's notes. Dates are adjusted:

* If the original's end date has passed, the copy's `userState` is `PROPOSED` (unless you send `userState`).
* Otherwise, if the original's start date has passed, the copy starts at the beginning of today in the network's time zone.
* Budget periods that have ended are left out, and the first period is moved to the copy's start date if needed.

The response is the new line item.

## Booking calendar

`GET /api/v1/lineitems/bookings` shows how much delivery is booked per day, week or month. It needs a role that can manage advertising or a Marketplace advertiser role. See [Booking calendar](../../admin-ui/advertising/booking-calendar.md) for the same view in the UI.

```http
GET https://api.adnuntius.com/api/v1/lineitems/bookings?context=<networkId>&startDate=2026-09-01&endDate=2026-10-01&chunkSize=WEEK
```

| Parameter | Value | Description |
| --- | --- | --- |
| `startDate` | Date (`YYYY-MM-DD`) | First day. Defaults to today. |
| `endDate` | Date (`YYYY-MM-DD`) | Day after the last day. Defaults to one week after `startDate`, or one month with `chunkSize=MONTH`. |
| `chunkSize` | `DAY`, `WEEK`, `MONTH` | Size of each period. Defaults to `DAY`. |

Dates are in your user's time zone, or UTC if you have none. The calendar includes active line items with `userState` `APPROVED` or `RESERVED` that have both a start and an end date and whose flight overlaps the window. Each line item's objectives are spread evenly over the hours of its flight, leaving out hours its date targeting excludes.

| Key | Description |
| --- | --- |
| `chunkRange` | The start date of each period |
| `chunks` | One entry per period, keyed by its start date. Each has `date`, the booked `impressions`, `rendered`, `viewables`, `visibles`, `clicks`, `conversions` and `budget` (Money), and `lineItems`. |
| `chunks.*.lineItems` | The line items booked in the period, largest first and at most 50. Each has `lineItem` (Reference) and `booked` with the same counts for that line item. |
| `total` | The counts for the whole window |
| `chunkSize` | The period size used |

## Check creative sizes

`GET /api/v1/lineitems/{id}/dimensionsCheck` compares the sizes of the line item's creatives with the sizes of the ad units the line item targets. It helps you find creatives that can't deliver anywhere.

```http
GET https://api.adnuntius.com/api/v1/lineitems/lineitem_1/dimensionsCheck?context=<networkId>&limitToRequestedInLastDay=true
```

| Parameter | Value | Description |
| --- | --- | --- |
| `limitToRequestedInLastDay` | Boolean | Only include ad units that were requested in the last day |

The line item must target ad units, sites or publishers (earnings accounts); otherwise you get `400 Bad Request`. Creatives with validation warnings that stop delivery, and full-page creatives, are not checked. If the line item has no creatives to check, all sizes of the targeted ad units are returned as unmatched.

| Key | Description |
| --- | --- |
| `checks` | One entry per targeted ad unit, or per site if the line item targets sites, or per publisher otherwise. Each has `adUnit`, `site` or `earningsAccount` (Reference), `matched` (Boolean), `matchedFixed` and `unmatchedFixed` (fixed sizes, each as `[width, height]`), and `matchedRanges` and `unmatchedRanges` (size ranges, each with `minimum` and `maximum`). |
| `unmatchedCreatives` | Creatives whose size doesn't match any targeted ad unit |

If none of the targeted ad units has size information, the response is empty.

## Review

`GET /api/v1/lineitems/review` lists the active line items with `userState` `SUBMITTED`, each together with what you need to review it. Filter with `id`, `order`, `advertiser` or `team`, as in [Get and list](#get-and-list). `GET /api/v1/lineitems/review/{id}` returns the same for one line item, whatever its state.

The list is returned in `results`. Each entry has:

| Key | Description |
| --- | --- |
| `lineItem` | The line item |
| `advertiser` | The advertiser of the line item's order |
| `product`, `axProduct` | The self-service product or Marketplace Product, if any |
| `creatives` | The line item's active creatives, each as an object with `creative`, `layout` and `assets` |
| `payments` | Payments made for the line item |

## Publisher approval

On Marketplace networks, a line item booked directly with a publisher (a direct deal) can wait for the publisher's approval with `userState` `SUBMITTED`. Users with a Marketplace publisher role, or a role that can manage advertising, answer with `POST /api/v1/lineitems/{id}/approve`:

```http
POST https://api.adnuntius.com/api/v1/lineitems/lineitem_1/approve?context=<networkId>
```

```json
{
  "userState": "APPROVED",
  "tier": { "id": "tier_1" }
}
```

| `userState` sent | Result |
| --- | --- |
| `APPROVED` | Approves the line item. Only `userState` and `tier` are taken from the body. |
| `SUBMITTED` | Keeps the line item waiting. Only `userState` and `tier` are taken from the body. |
| `PROPOSED` | Rejects the line item and sends it back to the advertiser. The rest of the body is applied as well. |

The call only works on line items with `userState` `SUBMITTED`, and only with the three values above. Otherwise you get `401 Unauthorized`. The response is the updated line item.

`GET /api/v1/lineitems/{id}/publisherapprovals` returns, in `results`, the approval state each Marketplace publisher has for the line item. Each entry has `publisher` (Reference to the publisher's earnings account), `approval` (`PENDING`, `BLOCKED` or `APPROVED`), `time`, and a reference to where the decision was made: `advertiser`, `team`, `order`, `lineItem` or `creative`. `PENDING` also covers creatives that are waiting in the publisher's review queue.

## Marketplace and self-service line items

**Marketplace Products.** When a line item has an `axProduct`, the product's rules are applied every time the line item is saved by a Marketplace advertiser, or by a user who manages advertising unless `ignoreProduct=true` is sent:

* `tier` is set to the product's default tier, if it has one, and `type` is set by the product (see [Line item types](#line-item-types)).
* On budget-only products, every objective except `BUDGET` is removed.
* If the product limits the smoothing choices, `deliveryCurve` is kept to one of them (or `DEFER_TO_ORDER`).
* The product's rate limits are added. You can't replace them with your own limits of the same type, scope and period.
* The product's deal ID is used when the line item has none.
* The product's targeting is applied. You can only set the targeting types the product leaves open.

**Self-service products.** For self-service advertisers, a line item with a `product` gets its targeting, default tier and deal ID from the product, and is placed in one of the product's orders (the `order` you send, if it is one of them). Self-service advertisers can't set targeting themselves.

**Restricted editing.** Self-service advertisers, and Marketplace advertisers on some Marketplace Products, can only change a line item while it is `PROPOSED`. After that they can only stop it, or switch it between `APPROVED` and `PAUSED`. They can set `userState` to `PROPOSED`, `SUBMITTED`, `PAUSED` or `STOPPED`. A line item they submit while it has validation warnings (other than not being approved) is saved as `PROPOSED`.

{% hint style="info" %}
* Users with a Marketplace advertiser or publisher role can't hide line items. An `objectState` of `HIDDEN` from them is ignored.
* Users on a Marketplace publisher team don't see buyers' line items in lists. When they get one by ID, the response is limited to `id`, `name`, `objectState`, `network`, `source`, `startDate`, `endDate`, `userState`, `executionState`, `smoothed`, `deliveryCurve`, `product`, `axProduct`, `rateLimits`, `optimiseCreativesFor`, `validationWarnings`, `createUser`, `createTime`, `updateUser` and `updateTime`, and includes `"permission": "AX_PUBLISHER"`. They can't use [Review](#review) on these line items.
{% endhint %}
