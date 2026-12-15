# /customeventtypes

A custom event type defines an event that the ad server counts in addition to impressions and clicks, such as a purchase, a sign-up or the time someone spends on an ad. Layouts and conversion tags send events tagged with the custom event type's `id`, line items can use a custom event type as the action in a CPA bid (see [/lineitems](lineitems.md)), and the results appear in [stats](stats.md).

```http
GET https://api.adnuntius.com/api/v1/customeventtypes?context=<networkId>
```

Requests are authenticated as described in [API Requests](../api-requests.md).

## Calls

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/v1/customeventtypes` | List custom event types |
| `GET` | `/api/v1/customeventtypes/{id}` | Get one custom event type |
| `HEAD` | `/api/v1/customeventtypes/{id}` | Check that a custom event type exists. Returns `200` or `404`. |
| `POST` | `/api/v1/customeventtypes/{id}` | Create or update one custom event type |
| `POST` | `/api/v1/customeventtypes` | Create or update several custom event types in one request |

## Get and list

```http
GET https://api.adnuntius.com/api/v1/customeventtypes?context=<networkId>&id=purchase;signup
```

| Parameter | Value | Description |
| --- | --- | --- |
| `id` | IDs separated by `;` | Only return these custom event types |

The list is paged and leaves out `HIDDEN` custom event types unless you send `includeHidden=true`. See [API Requests](../api-requests.md) for paging and the other common parameters, and [API Filters](../api-filters.md) for filtering.

## Create and update

Creating and updating custom event types requires a role with the **Manage System** permission.

The `id` in the path is the identifier you choose for the custom event type. It is the value that tags send to identify the event: `customType` in [layouts](../../requesting-ads/intro/adn-layout.md) and `eventType` in [conversion tags](../../requesting-ads/conversion.md). IDs are stored in lower case, and the ad server matches them exactly, so send the lower-case form from your tags. Use letters, digits, `-` and `_`; whitespace and characters such as `& ? / \ [ ] { } $` are rejected.

```http
POST https://api.adnuntius.com/api/v1/customeventtypes/purchase?context=<networkId>
```

```json
{
  "name": "Purchase",
  "description": "Completed checkout on the advertiser's site",
  "valueType": "money",
  "conversionType": "CLICK_ONE_WEEK",
  "priority": 1
}
```

To create or update several custom event types at once, post an array to `/api/v1/customeventtypes`. Each object must then include its `id`. All of them are saved, or none are if one fails validation.

```json
[
  {
    "id": "purchase",
    "name": "Purchase",
    "valueType": "money"
  },
  {
    "id": "signup",
    "name": "Sign-up",
    "valueType": "number"
  }
]
```

Fields you leave out are not changed (see [API Requests](../api-requests.md)).

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | String | Yes | Your identifier for the custom event type. Set it in the path, or in each object when you post an array. |
| `name` | String | Yes, on create | Label for the event, up to 1000 characters. Must be unique within the network, ignoring case. Stats responses use the name as the key for the event, so renaming a custom event type changes that key. See [Custom events in stats](#custom-events-in-stats). |
| `description` | String | No | Free-text description, up to 1000 characters |
| `valueType` | `number`, `milliseconds`, `seconds`, `money` | No | The kind of value recorded with each event. See [Value types](#value-types). |
| `conversionType` | See [Conversion types](#conversion-types) | No | Makes this custom event type the one used for a certain kind of conversion. Each conversion type can be set on only one custom event type in the network. Send `null` to remove it. |
| `priority` | Integer | No | Sort order of the event in reports. Lower numbers come first. `0`, the default, places the event after all events that have a priority. Events with the same priority are sorted by name. |
| `type` | `COUNT`, `SUM` | No | How reports should summarise the event: as a count of events or as a sum of their values. Defaults to `SUM`. It does not change what the stats endpoint returns. |
| `objectState` | `ACTIVE`, `INACTIVE`, `HIDDEN` | No | Defaults to `ACTIVE`. See [API Requests](../api-requests.md#object-state). |

A request is rejected with a validation error when `name` is empty, when another custom event type in the network already has the same `name` (ignoring case) or the same `conversionType`, or when the `id` contains a character that is not allowed.

{% hint style="info" %}
The ad server only knows about custom event types that are `ACTIVE`. Events and conversion tags that name an inactive or hidden custom event type are not recorded, and only active custom event types are used when a conversion is matched by `conversionType`. Events recorded earlier still appear in stats.
{% endhint %}

### Value types

| Value | Description |
| --- | --- |
| `number` | A whole number, such as a count or a score |
| `milliseconds` | A duration in milliseconds |
| `seconds` | A duration in seconds |
| `money` | A monetary amount, such as the value of a purchase. In advertising stats, the values are returned as money objects with `currency` and `amount`. |

You can send `valueType` in any case. It is returned in lower case.

### Conversion types

`conversionType` decides which custom event type a conversion is recorded against when the conversion tag does not name one with `eventType`:

1. If the line item that gets the conversion has a CPA bid with a custom event type (`bidSpecification.cpa.customEventType`, see [/lineitems](lineitems.md)), that custom event type is used.
2. Otherwise, the ad server looks at how long ago the user clicked or saw the ad. It checks the windows below from shortest to longest and uses the first one that an active custom event type in the network has.
3. If no window matches, the custom event type with `IMPRESSION` is used. If there is none, the conversion is not recorded.

| Value | Used for conversions |
| --- | --- |
| `CLICK_ONE_DAY` | Less than 1 day after a click |
| `CLICK_ONE_WEEK` | Less than 7 days after a click |
| `CLICK_TWO_WEEKS` | Less than 14 days after a click |
| `CLICK_THIRTY_DAYS` | Less than 30 days after a click |
| `CLICK` | Any time after a click |
| `IMPRESSION_ONE_DAY` | Less than 1 day after an impression that was not clicked |
| `IMPRESSION_ONE_WEEK` | Less than 7 days after an impression that was not clicked |
| `IMPRESSION_TWO_WEEKS` | Less than 14 days after an impression that was not clicked |
| `IMPRESSION_THIRTY_DAYS` | Less than 30 days after an impression that was not clicked |
| `IMPRESSION` | Any conversion that no other conversion type matches |

For example, if the network has custom event types for `CLICK_ONE_WEEK` and `IMPRESSION`, a conversion two hours after a click is recorded as `CLICK_ONE_WEEK`, and a conversion ten days after a click is recorded as `IMPRESSION`.

A conversion tag that sends `eventType` always uses that custom event type, whatever its `conversionType`.

### Read-only fields

| Field | Type | Description |
| --- | --- | --- |
| `network` | Reference | The network the custom event type belongs to |
| `validationWarnings` | Array of Object | Always empty for custom event types |
| `createUser`, `updateUser` | Reference | Who created and last updated the custom event type |
| `createTime`, `updateTime` | Date (ISO-8601) | When it was created and last updated |
| `url` | String | API path of the custom event type |

## Response

The response is the saved custom event type, with the read-only fields added. If you post an array with more than one object, the saved objects are returned in `results`; an array with a single object returns that object on its own.

```json
{
  "id": "purchase",
  "network": { "id": "<networkId>" },
  "name": "Purchase",
  "description": "Completed checkout on the advertiser's site",
  "valueType": "money",
  "type": "SUM",
  "priority": 1,
  "conversionType": "CLICK_ONE_WEEK",
  "objectState": "ACTIVE",
  "validationWarnings": [],
  "createUser": { "id": "user_1" },
  "createTime": "2026-03-02T10:15:00Z",
  "updateUser": { "id": "user_1" },
  "updateTime": "2026-03-02T10:15:00Z",
  "url": "/api/v1/customeventtypes/purchase"
}
```

## Custom events in stats

In [stats](stats.md#fields-per-stats-type), each custom event type that has events appears as its own key, named after the custom event type's `name`:

```json
{
  "impressions": 1200,
  "clicks": 14,
  "Purchase": {
    "id": "purchase",
    "count": 3,
    "averageValue": { "currency": "NOK", "amount": 450.0 },
    "totalValue": { "currency": "NOK", "amount": 1350.0 }
  },
  "conversionsTotalAmount": { "currency": "NOK", "amount": 1350.0 }
}
```

| Key | Description |
| --- | --- |
| `id` | The custom event type's `id` |
| `count` | Number of events |
| `averageValue` | Average value per event |
| `totalValue` | Sum of the values. Advertising stats only. |

For `money` custom event types in advertising stats, `averageValue` and `totalValue` are money objects. Advertising stats also include `conversionsTotalAmount`, the sum of `totalValue` for all `money` custom event types that have a `conversionType`.
