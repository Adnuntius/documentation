# /tiers

A tier is a priority level for line items. Every [line item](lineitems.md) belongs to one tier, and the network's ordered list of tiers decides which line items get the first chance at each ad request. Each tier's traffic percentages decide how much of that traffic it gets before the tiers below it.

```http
GET https://api.adnuntius.com/api/v1/tiers?context=<networkId>
```

Requests are authenticated as described in [API Requests](../api-requests.md). For how to set up tiers in the user interface, see [Tiers](../../admin-ui/admin/tiers.md).

## Calls

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/v1/tiers` | List tiers |
| `GET` | `/api/v1/tiers/{id}` | Get one tier |
| `HEAD` | `/api/v1/tiers/{id}` | Check that a tier exists. Returns `200` or `404`. |
| `POST` | `/api/v1/tiers/{id}` | Create or update one tier |
| `POST` | `/api/v1/tiers` | Create or update several tiers in one request |

There is no `DELETE`. To remove a tier, set its `objectState` to `HIDDEN` (see [API Requests](../api-requests.md#object-state)).

## How tiers share traffic

The ad server handles each ad unit in a request by going through the network's tiers in order, starting with the first. At each tier it draws a random number from 0 to 99:

1. If the number is below the tier's `maximumTraffic`, the tier's line items enter the competition. If not, they sit out this request.
2. If the number is also below `minimumTraffic`, an auction is held right away between the line items that have entered so far: this tier's, plus any from higher tiers that are still waiting. Line items in lower tiers can't take part.
3. Otherwise, the line items that have entered wait, and compete together with the line items of the tiers below in the next auction.

The ad server stops as soon as the ad unit is filled. Each tier draws its own number, so the percentages apply to the traffic that reaches the tier, not to all traffic. The last tier in the order ignores its percentages: its line items always enter, and an auction is always held there.

How line items compete inside an auction depends on their `type`, for example share of voice for sponsorships and price for auction line items. See [Line item types](lineitems.md#line-item-types).

In the user interface, `minimumTraffic` is called **Exclusive traffic** and `maximumTraffic` is called **Maximum traffic**. Some examples:

| `minimumTraffic` / `maximumTraffic` | Effect on the traffic that reaches the tier |
| --- | --- |
| `100` / `100` | The tier's line items always compete without the lower tiers |
| `50` / `100` | Half the time without the lower tiers. The other half they compete together with the lower tiers. |
| `25` / `35` | 25 % without the lower tiers, 10 % together with the lower tiers, and 65 % not at all |

## Get and list

```http
GET https://api.adnuntius.com/api/v1/tiers?context=<networkId>&id=tier_1;tier_2
```

| Parameter | Value | Description |
| --- | --- | --- |
| `id` | IDs separated by `;` | Only return these tiers |

The list is paged and leaves out `HIDDEN` tiers unless you send `includeHidden=true`. See [API Requests](../api-requests.md) for paging and the other common parameters, and [API Filters](../api-filters.md) for filtering.

The list is not in priority order. The order is set on the network, see [Tier order and default tier](#tier-order-and-default-tier).

## Create and update

Creating and updating tiers requires a role with the **Manage System** permission.

The `id` in the path is the identifier you choose for the tier. IDs are stored in lower case, and the characters `[ ] { } $` are not allowed.

```http
POST https://api.adnuntius.com/api/v1/tiers/tier_1?context=<networkId>
```

```json
{
  "name": "Premium",
  "description": "Direct-sold campaigns that get the first look at traffic",
  "minimumTraffic": 50,
  "maximumTraffic": 100
}
```

To create or update several tiers at once, post an array to `/api/v1/tiers`. Each object must then include its `id`. All of them are saved, or none are if one fails validation.

Fields you leave out are not changed (see [API Requests](../api-requests.md)).

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | String | Yes | Your identifier for the tier. Set it in the path, or in each object when you post an array. |
| `name` | String | Yes, on create | Name of the tier, up to 1000 characters. Can't be empty. |
| `description` | String | No | Free-text description, up to 1000 characters |
| `minimumTraffic` | Integer | Yes, on create | Exclusive traffic: the percentage of the traffic reaching this tier where its line items compete without the lower tiers. From `1` to `100`, and not more than `maximumTraffic`. See [How tiers share traffic](#how-tiers-share-traffic). |
| `maximumTraffic` | Integer | No | The percentage of the traffic reaching this tier where its line items compete at all. From `1` to `100`, and at least `minimumTraffic`. Defaults to `100`. |
| `type` | `STANDARD`, `HOUSE_ADS` | No | Defaults to `STANDARD`. Line items in a `HOUSE_ADS` tier are not held to floor prices. |
| `objectState` | `ACTIVE`, `INACTIVE`, `HIDDEN` | No | Defaults to `ACTIVE`. Line items in a tier that is not active can't deliver. See [API Requests](../api-requests.md#object-state). |

A request is rejected with a [validation error](../api-requests.md#validation-errors) when:

* `name` is empty
* `minimumTraffic` or `maximumTraffic` is below `1` or above `100`, or `maximumTraffic` is lower than `minimumTraffic`
* you make a tier inactive or hidden, it is in the network's tier list, and no other tier in that list is active. A network must always have an active tier.

### Read-only fields

| Field | Type | Description |
| --- | --- | --- |
| `network` | Reference | The network the tier belongs to |
| `validationWarnings` | Array of Object | Problems that stop the tier's line items from delivering. See [Validation warnings](#validation-warnings). |
| `createUser`, `updateUser` | Reference | Who created and last updated the tier |
| `createTime`, `updateTime` | Date (ISO-8601) | When it was created and last updated |
| `url` | String | API path of the tier |

### Validation warnings

A tier can be saved with these warnings. Both stop the tier's line items from delivering.

| `code` | Meaning |
| --- | --- |
| `validation.warning.tier.not.assigned.to.network` | The tier is not in the network's tier list. A new tier always starts with this warning until you add it. See [Tier order and default tier](#tier-order-and-default-tier). |
| `validation.warning.tier.not.active` | The tier's `objectState` is not `ACTIVE` |

Line items in such a tier get a warning of their own. See [/lineitems](lineitems.md#validation).

## Response

The response is the saved tier, with the read-only fields added. If you post an array with more than one object, the saved objects are returned in `results`; an array with a single object returns that object on its own.

```json
{
  "id": "tier_1",
  "network": { "id": "<networkId>" },
  "name": "Premium",
  "description": "Direct-sold campaigns that get the first look at traffic",
  "type": "STANDARD",
  "minimumTraffic": 50,
  "maximumTraffic": 100,
  "objectState": "ACTIVE",
  "validationWarnings": [
    {
      "type": "ValidationWarningMessage",
      "code": "validation.warning.tier.not.assigned.to.network",
      "text": "The tier is not in the networks list of active tiers",
      "preventsAdServing": true
    }
  ],
  "createUser": { "id": "user_1" },
  "createTime": "2026-03-02T10:15:00Z",
  "updateUser": { "id": "user_1" },
  "updateTime": "2026-03-02T10:15:00Z",
  "url": "/api/v1/tiers/tier_1"
}
```

## Tier order and default tier

The order of the tiers is not stored on the tiers. It is the `tiers` list on the network, where the first tier gets the first chance at traffic. A new tier is not added to the list for you, so after you create one, add it where it belongs by updating the network:

```http
POST https://api.adnuntius.com/api/v1/networks/<networkId>?context=<networkId>
```

```json
{
  "tiers": [
    { "id": "tier_1" },
    { "id": "tier_2" },
    { "id": "tier_3" }
  ],
  "defaultTier": { "id": "tier_2" }
}
```

| Field | Type | Description |
| --- | --- | --- |
| `tiers` | Array of Reference | The tiers in priority order, highest first. The list you send replaces the whole list, so include every tier you want to keep. Once the network has tiers, the list can't be emptied. |
| `defaultTier` | Reference | The tier a line item gets when it is saved without one |

Updating the network also requires the **Manage System** permission. To read the current order, use `GET /api/v1/networks/<networkId>`. When the list changes, the warnings on the network's tiers are updated to match.

{% hint style="info" %}
A tier that is not in the list is never used, even if it is active, and none of its line items can deliver.
{% endhint %}

## Tiers in stats and reach estimates

* [Stats](stats.md) can be selected by tier with `tierId`, and broken down per tier with `groupBy=TIER` or `aggregateTo=TIER`.
* A [reach estimate](reachestimate.md) takes the tier of the planned line item into account, and lists each competitor's tier, its position in the tier order and its traffic percentages.
