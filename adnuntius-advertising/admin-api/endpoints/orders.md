# /orders

An order groups line items for one advertiser. It belongs to a team, and it can set delivery objectives, budget periods and per-user frequency caps that apply across all of its line items. Each line item points to its order in its `order` field. See [Orders](../../admin-ui/advertising/orders.md) for how orders work in the user interface.

```http
GET https://api.adnuntius.com/api/v1/orders?context=<networkId>
```

Requests are authenticated as described in [API Requests](../api-requests.md). To create, update or copy orders, you need a role that can manage advertising, or Marketplace advertiser access.

## Calls

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/v1/orders` | List orders |
| `GET` | `/api/v1/orders/{id}` | Get one order |
| `HEAD` | `/api/v1/orders/{id}` | Check whether an order exists. Returns `200 OK` or `404 Not Found`. |
| `POST` | `/api/v1/orders/{id}` | Create or update one order |
| `POST` | `/api/v1/orders` | Create or update several orders, sent as a JSON array |
| `POST` | `/api/v1/orders/{id}/copy` | Copy an order, with or without its line items. See [Copy](#copy). |

Orders can't be deleted. Set `objectState` to `HIDDEN` instead, as described in [Object State](../api-requests.md#object-state).

## Get and list

```http
GET https://api.adnuntius.com/api/v1/orders/order_1?context=<networkId>
```

| Parameter | Value | Description |
| --- | --- | --- |
| `id` | IDs separated by `;` | Only return these orders. See [Vectorized Parameters](../api-requests.md#vectorized-parameters). |
| `advertiser` | Advertiser ID | Only return orders for this advertiser. If the advertiser doesn't exist, the list is empty. |
| `network` | Network IDs separated by `;` | Also return orders from these networks, on top of the one in `context`. At most 20. You only get orders you have access to in each network, and an unknown network ID returns `404 Not Found`. Sorting and paging apply to the combined list. Ignored when you use `advertiser`. |
| `includeHidden` | Boolean | Also list orders whose `objectState` is `HIDDEN`. Defaults to `false`. |
| `showBudgetSpend` | Boolean | Only for `GET /api/v1/orders/{id}`. Adds the spend to each budget period. See [Budget spend](#budget-spend). Defaults to `false`. |

Sending both `id` and `advertiser` returns `400 Bad Request`. To list the line items in an order, use `GET /api/v1/lineitems?order=order_1`.

Lists are paged as described in [Paging](../api-requests.md#paging). For sorting and filtering, see [API Filters](../api-filters.md).

{% hint style="info" %}
On Marketplace networks, orders you can only see through Marketplace publisher access are not included when you list orders. If you fetch such an order by ID, it contains only `id`, `name`, `objectState`, `network`, `advertiser`, `source`, `validationWarnings`, `url` and the create and update fields.
{% endhint %}

### Budget spend

```http
GET https://api.adnuntius.com/api/v1/orders/order_1?context=<networkId>&showBudgetSpend=true
```

With `showBudgetSpend=true`, each entry in `budget` that has started gets these extra fields:

| Field | Type | Description |
| --- | --- | --- |
| `spend` | Money | Spend in the period, including fees. The first period also includes any spend from before it started. |
| `priorSpend` | Money | First period only: the part of `spend` that happened before the period started. Left out when there is none. |
| `adjustedAmount` | Money | Only when `budgetRollover` is `true`: the period's `amount` plus what was left unspent in earlier periods |

```json
{
  "budget": [
    {
      "startDay": "2026-11-16",
      "endDay": "2026-11-30",
      "amount": { "currency": "NOK", "amount": 50000 },
      "spend": { "currency": "NOK", "amount": 48210.5 },
      "adjustedAmount": { "currency": "NOK", "amount": 50000 }
    },
    {
      "startDay": "2026-12-01",
      "endDay": "2026-12-31",
      "amount": { "currency": "NOK", "amount": 50000 },
      "spend": { "currency": "NOK", "amount": 1250 },
      "adjustedAmount": { "currency": "NOK", "amount": 51789.5 }
    }
  ]
}
```

Periods that have not started yet get no extra fields.

## Create and update

`POST` to `/api/v1/orders/{id}` creates the order if no order has that ID, and updates it otherwise. The ID is whatever you put in the path, for example `order_1`. Fields you leave out are not changed, and collections such as `labels`, `notes`, `budget` and `rateLimits` are replaced as a whole. See [Updating fields](../api-requests.md#updating-fields).

```http
POST https://api.adnuntius.com/api/v1/orders/order_1?context=<networkId>
```

```json
{
  "name": "Winter campaign 2026",
  "advertiser": { "id": "advertiser_1" },
  "team": { "id": "team_1" },
  "externalReference": "PO-2026-0412",
  "labels": ["winter"],
  "salespersonUser": { "id": "user_1" },
  "adOpsUser": { "id": "user_2" },
  "budget": [
    {
      "startDay": "2026-11-16",
      "endDay": "2026-11-30",
      "amount": { "currency": "NOK", "amount": 50000 },
      "description": "November"
    },
    {
      "startDay": "2026-12-01",
      "endDay": "2026-12-31",
      "amount": { "currency": "NOK", "amount": 50000 },
      "description": "December"
    }
  ],
  "budgetRollover": true,
  "rateLimits": [
    { "scope": "PER_USER", "type": "IMPRESSION", "amount": 5, "periodType": "DAYS", "periodAmount": 1 }
  ]
}
```

To save several orders in one call, `POST` a JSON array to `/api/v1/orders`. Each order in the array must have an `id`. The orders are saved together: if one of them is rejected, none are saved. With a single order in the array you get that order back; with more, you get them in `results`.

References such as `advertiser` and `team` can be sent as an object with an `id`, as in the example, or as a plain ID string. Send `null` to remove a reference.

### General

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | String | Yes | The order ID. Taken from the path when you post to `/api/v1/orders/{id}`; needed in each object when you post an array. |
| `name` | String | Yes | Name of the order. Can't be empty. |
| `advertiser` | Reference | No | The advertiser the order is for. On Marketplace networks, and on networks that require an advertiser on every order, the order can't serve without one, and once set it can't be changed or removed (self-service orders excepted). |
| `team` | Reference | No | The team the order belongs to. The order can't serve without an active team. If you set `advertiser` and neither the request nor the existing order has a team, the advertiser's owner team is used. |
| `externalReference` | String | No | The order's ID in another system, such as a purchase order number |
| `labels` | Array of String | No | Labels for searching, filtering and reporting |
| `notes` | Array of Reference | No | Notes attached to the order |
| `salespersonUser` | Reference | No | The user responsible for selling the order |
| `adOpsUser` | Reference | No | The user responsible for trafficking the order |
| `timeZone` | String | No | An IANA time zone ID, such as `Europe/Oslo`. Send `null` to remove it. Can't be changed while a line item in the order is ready, running or ended. |
| `objectState` | `ACTIVE`, `INACTIVE`, `HIDDEN` | No | Defaults to `ACTIVE`. Only an `ACTIVE` order serves. If you have Marketplace advertiser or publisher access, `HIDDEN` is ignored. |

### Objectives and smoothing

Objectives limit what all the order's line items deliver together. See [How an order stops its line items](#how-an-order-stops-its-line-items).

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `objectives` | Object | No | Total delivery for the order. Each key is `IMPRESSION`, `RENDERED_IMPRESSION`, `VIEWABLE_IMPRESSION`, `VISIBLE_IMPRESSION` or `CLICK` with a whole number, or `BUDGET` with a Money value. Send `{}` to remove all objectives. |
| `smoothed` | Boolean | No | Defaults to `false`. `true` spreads delivery of the objectives evenly from `objectiveStartDate` to `objectiveEndDate`, and spreads spending evenly over each budget period. |
| `objectiveStartDate` | Date (ISO-8601) | When `smoothed` is `true` and there are objectives | When objective delivery starts counting. Orders without it count from when the order was created. Can't be set to more than one day in the past. |
| `objectiveEndDate` | Date (ISO-8601) | When `smoothed` is `true` and there are objectives | When the objectives end. Must be after `objectiveStartDate`. |

```json
{
  "objectives": { "IMPRESSION": 500000 },
  "smoothed": true,
  "objectiveStartDate": "2026-11-16T00:00:00Z",
  "objectiveEndDate": "2026-12-31T23:00:00Z"
}
```

If `smoothed` is `false`, `objectiveStartDate` and `objectiveEndDate` are removed when you save. `CONVERSION` is not accepted as an order objective, and objective values can't be negative. A `BUDGET` objective must be greater than zero, in a currency your network supports.

### Budget

Budget periods give the order an amount of money to spend per period. Use either `budget` or a `BUDGET` objective, not both.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `budget` | Array of Object | No | The budget periods, see below. Send `[]` to remove them. |
| `budgetRollover` | Boolean | No | Defaults to `true`, which adds money left unspent in one period to the next. With `false`, each period has only its own `amount`. Can't be changed once a budget period has ended. |

Each entry in `budget`:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `startDay` | Date, e.g. `2026-11-16` | Yes | First day of the period, in the network's time zone |
| `endDay` | Date, e.g. `2026-11-30` | Yes | Last day of the period, included in the period |
| `amount` | Money | Yes | Budget for the period. Can't be negative, and the currency must be one your network supports. |
| `description` | String | No | Free-text description of the period |

These rules apply when you save:

* The periods must follow each other with no gaps or overlaps: each `startDay` is the day after the previous period's `endDay`.
* All periods use the same currency, and at least one `amount` is greater than zero.
* A new period must end in the future.
* Periods that have already ended can't be changed or removed.
* Together, the periods must cover the run dates and budget periods of the order's active line items that have no validation warnings.

With `smoothed` set to `true` or with `optimiseFor` set, spending is spread evenly over each period.

### Frequency caps

`rateLimits` caps how often one user can get ads from the order's line items, counted across all of them.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `rateLimits` | Array of Object | No | The caps, see below. Send `[]` to remove them. If there are several caps for the same `type`, the strictest one applies. |

Each entry in `rateLimits`:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `scope` | `PER_USER` | Yes | Order caps are always per user |
| `type` | `IMPRESSION`, `RENDERED_IMPRESSION`, `VIEWABLE_IMPRESSION`, `VISIBLE_IMPRESSION`, `CLICK` | Yes | What is counted |
| `amount` | Integer | Yes | The most a user can get in the period. From 1 to 32767. |
| `periodType` | `HOURS`, `DAYS`, `WEEKS`, `MONTHS`, `ALL_TIME` | Yes | Length of the period. `MONTHS` is 30 days. |
| `periodAmount` | Integer | No | Number of `periodType` units in the period, from 1 to 100. Defaults to `1`. For example, `periodType` `DAYS` with `periodAmount` `7` caps per seven days. |
| `smoothed` | Boolean | No | Not used for order caps. Defaults to `false`. |

### Optimisation

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `optimiseFor` | Object | No | Shifts the order's spending toward the line items with the lowest cost per event. Send `null` to turn it off. The order needs budget periods or a `BUDGET` objective; without one it gets a validation warning and is not optimised. |

`optimiseFor` has either an `eventType` or a `customEventType`:

| Field | Type | Description |
| --- | --- | --- |
| `eventType` | `IMPRESSION`, `CLICK`, `VIEWABLE`, `VISIBLE` | The event to optimise for. `IMPRESSION` counts rendered impressions. |
| `customEventType` | Reference | A custom event type to optimise for, see [/customeventtypes](customeventtypes.md). `eventType` is then returned as `CUSTOM`. |

```json
{
  "optimiseFor": { "eventType": "CLICK" }
}
```

### Read-only fields

| Field | Type | Description |
| --- | --- | --- |
| `network` | Reference | The network the order belongs to |
| `executionState` | `NOT_READY`, `PAUSED_OR_RESERVED`, `READY`, `RUNNING`, `ENDED` | Whether the order is serving, worked out from its line items. See [Execution state](#execution-state). |
| `source` | `DIRECT`, `MARKETPLACE`, `SELF_SERVICE` | Where the order comes from. Set from the type of the order's team each time the order is saved. |
| `validationWarnings` | Array of Object | Problems with the order. See [When an order serves](#when-an-order-serves). |
| `impressionDelivery`, `renderedDelivery`, `viewableDelivery`, `clickDelivery` | Integer | Impressions, rendered impressions, viewable impressions and clicks for all the order's line items |
| `spendDelivery` | Money | Total spend including fees, in the currency of the order's budget periods when it has any |
| `ctr` | Number | Click-through rate, as a fraction, for example `0.0016` |
| `viewability` | Number | Share of measured impressions that were viewable, as a fraction |
| `objectiveDelivery` | Object | Delivery so far for each objective in `objectives` |
| `deliveryPercentage` | Integer | Progress toward the objectives and budget, in percent. With several, the highest is shown. Left out when the order has neither. |
| `budgetSpendPercentage` | Integer | `spendDelivery` as a percentage of the `BUDGET` objective or of the total of the budget periods. Left out when the order has no budget. |
| `elapsedTimePercentage` | Integer | How much of the order's time has passed, in percent: across the budget periods if there are any, otherwise from `objectiveStartDate` to `objectiveEndDate` |
| `agentBooking` | Boolean | `true` if the order was created in an AI agent booking session. Left out otherwise. |
| `createUser`, `updateUser` | Reference | Who created and last updated the order |
| `createTime`, `updateTime` | Date | When the order was created and last updated |
| `systemUpdateTime` | Date | When the system, rather than a user, last updated the order |
| `url` | String | API path of the order |

The delivery fields are updated periodically, not in real time, and are left out until the order has delivery. For exact numbers over a date range, use [/stats](stats.md).

### Execution state

| `executionState` | Meaning |
| --- | --- |
| `NOT_READY` | The order has a validation warning that stops it from serving, or none of its line items can serve. New orders start here. |
| `PAUSED_OR_RESERVED` | No line item is ready or running, but some are paused or reserved and could otherwise serve |
| `READY` | At least one line item is ready to serve, and none is running |
| `RUNNING` | At least one line item is running |
| `ENDED` | All its active line items have ended |

## Response

The response is the saved order, with references returned as objects and the read-only fields added. A new order has no delivery fields yet. Shortened example:

```json
{
  "id": "order_1",
  "objectState": "ACTIVE",
  "validationWarnings": [],
  "network": { "id": "<networkId>", "objectState": "ACTIVE", "url": "/api/v1/networks/<networkId>" },
  "name": "Winter campaign 2026",
  "team": { "id": "team_1", "name": "Sales", "objectState": "ACTIVE", "url": "/api/v1/teams/team_1" },
  "advertiser": { "id": "advertiser_1", "name": "Example Motors", "objectState": "ACTIVE", "url": "/api/v1/advertisers/advertiser_1" },
  "externalReference": "PO-2026-0412",
  "labels": ["winter"],
  "notes": [],
  "salespersonUser": { "id": "user_1", "name": "Kari Nordmann", "objectState": "ACTIVE", "url": "/api/v1/users/user_1" },
  "objectives": {},
  "smoothed": false,
  "rateLimits": [
    { "scope": "PER_USER", "type": "IMPRESSION", "periodType": "DAYS", "periodAmount": 1, "smoothed": false, "amount": 5 }
  ],
  "budget": [
    {
      "startDay": "2026-11-16",
      "endDay": "2026-11-30",
      "amount": { "currency": "NOK", "amount": 50000 },
      "description": "November"
    }
  ],
  "budgetRollover": true,
  "objectiveDelivery": {},
  "executionState": "NOT_READY",
  "source": "DIRECT",
  "createUser": { "id": "user_1", "name": "Kari Nordmann", "objectState": "ACTIVE", "url": "/api/v1/users/user_1" },
  "createTime": "2026-11-04T09:30:00Z",
  "url": "/api/v1/orders/order_1"
}
```

## When an order serves

These problems are rejected with a validation error, and the order is not saved:

* `name` is empty.
* An objective, budget period or frequency cap breaks the rules above.
* On Marketplace networks, and on networks that require an advertiser on every order: `advertiser` is changed or removed after it has been set. Self-service orders are exempt.
* `timeZone` is changed while a line item in the order is ready, running or ended.

Other problems are saved, but give the order a [validation warning](../api-requests.md#validation-warnings). You get a warning that stops the order from serving when:

* `objectState` is not `ACTIVE`.
* The order has no `team`, or the team is not active.
* On Marketplace networks, and on networks that require an advertiser on every order:
  * `advertiser` is missing, is not active, or has warnings that stop it from serving. Self-service orders are exempt.
  * The order's team is neither the advertiser's owner team nor one of the advertiser's teams.

You also get a warning, which does not stop serving, when:

* Active creatives in the order have a different advertiser than the order.
* `optimiseFor` is set but the order has no budget.

## How an order stops its line items

Line items that are stopped by their order get `executionState` `ENDED`, with the reason in their `executionStateEndedReason` field:

* `ORDER_OBJECTIVE_REACHED`: an objective in `objectives` was reached, or the money available in the last budget period was spent. This ends all the order's line items.
* `ORDER_END_DATE_PASSED`: `objectiveEndDate` passed on an order with objectives, or the last budget period ended. This also ends all the order's line items.

If you then raise or remove an objective, or add to the budget, line items that were ended with `ORDER_OBJECTIVE_REACHED` and are still `APPROVED` are set back to `READY`, and so is the order.

## Copy

```http
POST https://api.adnuntius.com/api/v1/orders/order_1/copy?context=<networkId>&orderId=order_2&name=Spring%20campaign%202027
```

Creates a new order from an existing one. The request has no body. The response is the new order. If the order to copy doesn't exist, you get `400 Bad Request`.

| Parameter | Value | Description |
| --- | --- | --- |
| `orderId` | String | ID of the copy. A random ID is generated if you leave it out. The ID must not already be in use. |
| `name` | String | Name of the copy. Defaults to the name of the original. |
| `copyLineItems` | Boolean | Also copy the line items. Defaults to `true`. |
| `copyTargeting` | Boolean | Copy the targeting of the line items. Defaults to `true`. |
| `copyCreatives` | Boolean | Copy the creatives of the line items. Defaults to `true`. |
| `copyReportSchedules` | Boolean | Copy the report schedules of the order and its line items. Defaults to `true`. |
| `advertiserId` | Advertiser ID | Advertiser for the copy. Defaults to the advertiser of the original. |
| `clearAdvertiser` | Boolean | `true` gives the copy no advertiser, unless you also send `advertiserId`. Defaults to `false`. |
| `clearBudgets` | Boolean | `true` leaves out the budget periods, on the order and on the copied line items. Defaults to `false`. |
| `lineItemUserState` | Line item user state, e.g. `PAUSED` | User state for the copied line items. Overrides the rules below. |

The copy has the same fields as the original, with these exceptions:

* Delivery fields and `executionState` start fresh.
* Budget periods that have already ended are left out.

Copied line items, creatives and report schedules get new random IDs. For each copied line item:

* If its end date has passed, it gets user state `PROPOSED`.
* Otherwise, if its start date has passed, its start date is set to the start of the current day in the network's time zone.
* Its creatives get the copy's advertiser, if the copy has one.

## Stats

To get stats for orders, use [/stats](stats.md) with `orderId`, or `aggregateTo=ORDER` / `groupBy=ORDER`.
