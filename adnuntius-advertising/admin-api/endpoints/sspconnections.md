# /sspconnections

An external demand source connects your network to demand from outside Adnuntius, such as Prebid.js header bidding. `EXTERNAL` [creatives](creatives.md#external-creatives) and external ad units point to an external demand source, and you can get header bidding [stats](stats.md#object-selectors) for one with `externalDemandSourceId`.

```http
GET https://api.adnuntius.com/api/v1/externaldemandsources?context=<networkId>
```

Requests are authenticated as described in [API Requests](../api-requests.md).

{% hint style="warning" %}
SSP connections have been renamed to external demand sources, and the endpoint has moved to `/api/v1/externaldemandsources`. The old path `/api/v1/sspconnections` is deprecated and no longer returns any objects. Use the new path in your integration.

Two fields have new names: `ssp` is now `externalPartner`, and `ssp_icon` is now `externalPartner_icon`.
{% endhint %}

## Calls

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/v1/externaldemandsources` | List external demand sources |
| `GET` | `/api/v1/externaldemandsources/{id}` | Get one external demand source |
| `HEAD` | `/api/v1/externaldemandsources/{id}` | Check that an external demand source exists. Returns `200` or `404`. |
| `POST` | `/api/v1/externaldemandsources/{id}` | Create or update one external demand source |
| `POST` | `/api/v1/externaldemandsources` | Create or update several external demand sources, sent as a JSON array |

External demand sources can't be deleted. Set `objectState` to `HIDDEN` instead, as described in [Object State](../api-requests.md#object-state).

## Get and list

```http
GET https://api.adnuntius.com/api/v1/externaldemandsources/prebid_1?context=<networkId>
```

| Parameter | Value | Description |
| --- | --- | --- |
| `id` | IDs separated by `;` | Only return these external demand sources. See [Vectorized Parameters](../api-requests.md#vectorized-parameters). |
| `includeHidden` | Boolean | Also list external demand sources whose `objectState` is `HIDDEN`. Defaults to `false`. |

Lists are paged as described in [Paging](../api-requests.md#paging). For sorting and filtering, see [API Filters](../api-filters.md).

```json
{
  "results": [
    {
      "id": "prebid_1",
      "network": { "id": "<networkId>" },
      "name": "Prebid.js header bidding",
      "description": "Header bidding on the news sites",
      "externalPartner": "PREBID_JS",
      "currency": "USD",
      "revenueShare": 85.0,
      "bidLevels": [],
      "revenueShareByBidder": {},
      "objectState": "ACTIVE",
      "validationWarnings": [],
      "createUser": { "id": "user_1" },
      "createTime": "2026-03-02T10:15:00Z",
      "updateUser": { "id": "user_1" },
      "updateTime": "2026-03-02T10:15:00Z",
      "url": "/api/v1/externaldemandsources/prebid_1",
      "externalPartner_icon": "<logo URL>"
    }
  ],
  "totalCount": 1
}
```

## Create and update

Creating and updating external demand sources requires a role with the **Manage System** permission.

`POST` to `/api/v1/externaldemandsources/{id}` creates the external demand source if none has that ID, and updates it otherwise. The ID is whatever you put in the path, for example `prebid_1`.

```http
POST https://api.adnuntius.com/api/v1/externaldemandsources/prebid_1?context=<networkId>
```

```json
{
  "externalPartner": "PREBID_JS",
  "name": "Prebid.js header bidding",
  "description": "Header bidding on the news sites",
  "revenueShare": 85
}
```

To create or update several external demand sources at once, post an array to `/api/v1/externaldemandsources`. Each object must then include its `id`. All of them are saved, or none are if one fails validation. If the array has more than one object, the saved objects are returned in `results`; an array with a single object returns that object on its own.

Fields you leave out are not changed (see [Updating fields](../api-requests.md#updating-fields)).

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | String | Yes | Your identifier for the external demand source. Set it in the path, or in each object when you post an array. |
| `externalPartner` | `PREBID_JS` | Yes, on create | Where the demand comes from. Prebid.js is the only partner. |
| `name` | String | No | Name of the external demand source. If you leave it out, the partner's name (`Prebid.js`) is used. |
| `description` | String | No | Free-text description |
| `currency` | `USD` | No | Currency of the bids from the partner. Defaults to `USD`, which is the only currency accepted. |
| `revenueShare` | Number | No | The publisher's share of external bids, in percent from `0` to `100`. If it isn't set, `100` is used. See [Revenue share](#revenue-share). |
| `objectState` | `ACTIVE`, `INACTIVE`, `HIDDEN` | No | Defaults to `ACTIVE`. See [Object State](../api-requests.md#object-state). |

A request is rejected with a validation error when `externalPartner` is missing on create, when `currency` is anything other than `USD`, or when `revenueShare` or a value in `revenueShareByBidder` is outside `0` to `100`.

### Revenue share

`revenueShare` is the part of each external bid that the publisher keeps. The ad server takes it into account in the auction:

* With a share below `100`, the price an external bid has to beat is divided by the share, so the publisher's part of a winning bid still covers it. For example, with `revenueShare` set to `80`, an external bid has to be 25% higher to win.
* With `revenueShare` set to `0`, the external demand source takes no part in the auction.

### Other fields

These fields are carried over from earlier SSP connections. You can read and set them, but the ad server doesn't use them for Prebid.js.

| Field | Type | Description |
| --- | --- | --- |
| `publisherId` | String | Your publisher ID with the partner |
| `apiKey` | String | API key for the partner |
| `bidLevels` | Array of Number | Bid levels in `currency`. Sending the field replaces the whole list. |
| `revenueShareByBidder` | Object | Revenue share in percent, from `0` to `100`, per Prebid.js bidder. Keys are bidder values such as `APPNEXUS`, `CRITEO` or `IX`. Sending the field replaces the whole object; send `{}` to clear it. |

### Read-only fields

| Field | Type | Description |
| --- | --- | --- |
| `network` | Reference | The network the external demand source belongs to |
| `externalPartner_icon` | String | URL of a logo for the external partner |
| `validationWarnings` | Array of Object | See [Validation Warnings](../api-requests.md#validation-warnings) |
| `createUser`, `updateUser` | Reference | Who created and last updated the external demand source |
| `createTime`, `updateTime` | Date (ISO-8601) | When it was created and last updated |
| `url` | String | API path of the external demand source |

## Response

The response is the saved external demand source, in the same format as a [`GET`](#get-and-list), with the read-only fields added.
