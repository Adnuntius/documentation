# /adunits

An ad unit is a placement on a [site](sites.md) that requests and shows ads. Each ad unit belongs to one site, and the site belongs to a publisher ([earnings account](earningsaccounts.md)). The ad unit decides which creative sizes fit, its floor price and which line items may deliver to it. The tag you put on the page to request ads comes from [/adunittags](adunittags.md).

```http
GET https://api.adnuntius.com/api/v1/adunits?context=<networkId>
```

Requests are authenticated as described in [API Requests](../api-requests.md). Creating and updating ad units needs a role with the **Manage Publishing** permission, or Marketplace publisher access. See [Ad units](../../admin-ui/inventory/adunits-1.md) for how ad units work in the user interface.

## Calls

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/v1/adunits` | List ad units |
| `GET` | `/api/v1/adunits/{id}` | Get one ad unit. Add `isTagId=true` to look it up by its tag ID instead. |
| `HEAD` | `/api/v1/adunits/{id}` | Check whether an ad unit exists. Returns `200 OK` or `404 Not Found`. |
| `POST` | `/api/v1/adunits/{id}` | Create or update one ad unit |
| `POST` | `/api/v1/adunits` | Create or update several ad units, sent as a JSON array |
| `POST` | `/api/v1/adunits/dimensions` | Get the sizes used by a set of ad units. See [Sizes used by ad units](#sizes-used-by-ad-units). |
| `GET` | `/api/v1/adunits/diagnostic` | Run a diagnostic ad request for an ad unit. See [Diagnose delivery](#diagnose-delivery). |

Ad units can't be deleted. Set `objectState` to `HIDDEN` instead, as described in [Object State](../api-requests.md#object-state).

## Get and list

```http
GET https://api.adnuntius.com/api/v1/adunits/adunit_1?context=<networkId>
```

| Parameter | Value | Description |
| --- | --- | --- |
| `id` | IDs separated by `;` | Only return these ad units. See [Vectorized Parameters](../api-requests.md#vectorized-parameters). |
| `site` | Site ID | Only ad units on this site |
| `earningsAccount` | Earnings account ID | Only ad units on the sites of this publisher |
| `blocklist` | Blocklist ID | Only ad units that use this blocklist |
| `externalAdUnit` | External ad unit ID | Only ad units connected to this external ad unit |
| `ruleset` | Ruleset ID | Only ad units that use this ruleset, in `siteRuleset` or in any of the ruleset lists. `siteRuleset` is accepted as another name for this parameter. |
| `includeHidden` | Boolean | Also list ad units whose `objectState` is `HIDDEN`. Defaults to `false`. |

Use only one of `site`, `earningsAccount`, `blocklist`, `externalAdUnit` and `ruleset` per request, and don't combine them with `id`. A request with both `id` and `site` is rejected with `400 Bad Request`. If the site, publisher, blocklist, external ad unit or ruleset doesn't exist, you get an empty list.

Lists are paged as described in [Paging](../api-requests.md#paging). For sorting and filtering, see [API Filters](../api-filters.md).

To look up an ad unit by its tag ID (the `auId` used in ad requests) instead of its `id`, add `isTagId=true`:

```http
GET https://api.adnuntius.com/api/v1/adunits/1a2b3c?context=<networkId>&isTagId=true
```

{% hint style="info" %}
If you are on a Marketplace advertiser team as well as a publisher team, the list leaves out ad units that you can only see through the advertiser team. Getting a single ad unit by its ID is not affected.
{% endhint %}

## Create and update

`POST` to `/api/v1/adunits/{id}` creates the ad unit if no ad unit has that ID, and updates it otherwise. The ID is whatever you put in the path, for example `adunit_1`. Fields you leave out are not changed, and list fields such as `labels`, `matchingLabels` and the ruleset lists are replaced as a whole. See [Updating fields](../api-requests.md#updating-fields).

```http
POST https://api.adnuntius.com/api/v1/adunits/adunit_1?context=<networkId>
```

```json
{
  "name": "Front page - top banner",
  "description": "Top of the front page, desktop",
  "site": { "id": "site_1" },
  "width": 980,
  "height": 300,
  "minWidth": 728,
  "minHeight": 90,
  "pageSize": 1,
  "floorPrice": {
    "currency": "NOK",
    "amount": 25
  },
  "labels": ["frontpage"],
  "matchingLabels": ["top-banner"],
  "timeZone": "Europe/Oslo",
  "urlAsCategory": true,
  "siteRuleset": { "id": "ruleset_1" },
  "sizeRulesets": [
    { "id": "ruleset_2" }
  ]
}
```

Only `name` is required. An ad unit that has no `site`, or whose site has no teams, is saved with a validation warning. See [Validation](#validation).

To save several ad units in one call, `POST` a JSON array to `/api/v1/adunits`. Each ad unit in the array must have an `id`. The ad units are saved together: if one of them is rejected, none are saved. With a single ad unit in the array you get that ad unit back; with more, you get them in `results`.

References such as `site` and `siteRuleset` take an object with an `id`. Send `null` to remove a single reference, or an empty array to remove all entries from a list.

### General

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | String | Yes | Name of the ad unit |
| `description` | String | | Description of the ad unit |
| `objectState` | `ACTIVE`, `INACTIVE`, `HIDDEN` | | Defaults to `ACTIVE`. See [Object State](../api-requests.md#object-state). |
| `site` | Reference | | The [site](sites.md) the ad unit belongs to |
| `labels` | Array of String | | Labels for organising and reporting, for example with `pubObjectLabel` in [/stats](stats.md) |
| `matchingLabels` | Array of String | | Labels that line items and creatives can target. See [Ad unit matching label targets](../targeting-object.md#ad-unit-matching-label-targets). |
| `notes` | Array of Reference | | Notes attached to the ad unit |
| `timeZone` | String | | Time zone the ad server uses for this ad unit when it checks date and day-parting targeting, for example `Europe/Oslo`. If not set, the network's time zone is used. |
| `thumbnailUrl` | String | | URL of a thumbnail image for the ad unit |

### Size and layout

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `width` | Integer | | Maximum width in pixels of the creatives the ad unit accepts. Defaults to `0`. |
| `height` | Integer | | Maximum height in pixels. Defaults to `0`. |
| `minWidth` | Integer | | Minimum width in pixels. Can't be larger than `width`. Defaults to `0`. |
| `minHeight` | Integer | | Minimum height in pixels. Can't be larger than `height`. Defaults to `0`. |
| `dimensions` | Array of `[width, height]` | | Fixed sizes to accept instead of a range, for example `[[300, 250], [320, 320]]`. See [Sizes](#sizes). |
| `duration` | Integer | | Maximum length in seconds of video creatives. `0` or no value means no limit. |
| `pageSize` | Integer | | Maximum number of ads the ad unit shows per ad request. Must be greater than `0`. A new ad unit created without it gets `1`. With no value, the number of ads is limited only by the ad unit's size. See [Several ads in one ad unit](#several-ads-in-one-ad-unit). |
| `columns` | Integer | | Number of columns that ads are placed in, side by side. Defaults to `1`. |
| `isFullPage` | Boolean | | Makes the ad unit a full-page placement, which shows full-page creatives in the full-page sizes set on the publisher. Defaults to `false`. |
| `fullPageFormats` | Array of `UNSPECIFIED`, `TOP_SCROLL`, `MID_SCROLL`, `DOUBLE_FULLSCREEN` | | The full-page formats the ad unit accepts. Only used when `isFullPage` is `true`. |
| `renderOption` | `DIV`, `IFRAME`, `SANDBOXED_IFRAME` | | How ads are rendered on the page. A render option set on the creative or its layout takes precedence; the ad unit's takes precedence over the site's. |

### Floor price and rulesets

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `floorPrice` | Money | | Minimum CPM for ads in this ad unit. Must not be negative, and the currency must be one the network supports. See [Floor prices and rulesets](#floor-prices-and-rulesets). |
| `siteRuleset` | Reference | | The `INVENTORY` [ruleset](rulesets.md) for this ad unit |
| `targetingRulesets` | Array of Reference | | `TARGETING` rulesets for this ad unit |
| `sizeRulesets` | Array of Reference | | `SIZE` rulesets for this ad unit |
| `layoutRulesets` | Array of Reference | | `LAYOUT` rulesets for this ad unit |
| `blocklist` | Reference | | A [blocklist](../../admin-ui/inventory/blocklists.md) of advertising that must not show in this ad unit |

### Delivery and targeting

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `targetingControl` | `NONE`, `ONLY_TARGETING`, `ONLY_SELECTED_TARGETING` | | Which line items may deliver, based on their targeting. Defaults to `NONE`. See below. |
| `allowedTargetTypes` | Array of targeting types | | The targeting types used with `ONLY_SELECTED_TARGETING`. See below. |
| `urlAsCategory` | Boolean | | Use the path of the page URL as the category for [category targeting](../targeting-object.md#category-targets) when the ad request sends no categories. Defaults to `false`. |
| `qsAsKeyValues` | Boolean | | Add the query string parameters of the page URL as key-values for [key-value targeting](../targeting-object.md#key-value-targets). Defaults to `false`. |
| `cookieOption` | `ALL_COOKIES`, `NO_COOKIES_NO_LOCAL_STORAGE` | | With `NO_COOKIES_NO_LOCAL_STORAGE`, cookies are blocked for any ad request that includes this ad unit |
| `politicalAdvertising` | `ALLOWED`, `BLOCKED`, `REQUIRES_APPROVAL` | | Whether political ads can show in this ad unit. When the ad unit, its site and its publisher have different settings, the most restrictive one applies. |
| `externalAdUnits` | Array of Reference | | [External ad units](../../admin-ui/inventory/external-adunits.md) that connect this ad unit to SSPs for programmatic demand. Users who only have Marketplace publisher access to the site can't set this field. |

`targetingControl` values:

| Value | Line items that can deliver |
| --- | --- |
| `NONE` | Line items without targeting, and line items whose targeting matches |
| `ONLY_TARGETING` | Only line items that have targeting and match it. Line items without targeting are left out. |
| `ONLY_SELECTED_TARGETING` | Only line items that match at least one targeting type listed in `allowedTargetTypes` |

`allowedTargetTypes` takes these values, which correspond to the targets in the [targeting object](../targeting-object.md): `AD_UNIT`, `AD_UNIT_MATCHING_LABEL`, `ARTICLE`, `CATEGORY`, `DATE`, `DAY_PARTING`, `DEVICE_PROPERTY`, `DOMAIN_NAME`, `FIRST_PARTY_AUDIENCE`, `GEOSPATIAL`, `IP_ADDRESS`, `KEYWORD`, `KEY_VALUE`, `NAMED_LOCATION`, `ORGANISATION`, `PUBLISHER`, `RETARGETING`, `SEMANTIC_CATEGORY`, `SIMILAR_KEYWORD`, `SITE`, `SITE_COUNTRY`, `SITE_GROUP`, `THIRD_PARTY_AUDIENCE`, `USER_SEGMENT`, `WEATHER`.

For example, `"targetingControl": "ONLY_SELECTED_TARGETING"` with `"allowedTargetTypes": ["AD_UNIT"]` lets only line items that target this ad unit directly deliver to it.

### Sizes

An ad unit accepts creatives either within a size range or in a list of fixed sizes.

* **Range:** set `minWidth`, `minHeight`, `width` and `height`. A creative fits if its width is between `minWidth` and `width` and its height is between `minHeight` and `height`.
* **Fixed sizes:** set `dimensions` to the list of sizes, and leave `width`, `height`, `minWidth` and `minHeight` at `0`. A creative fits only if its size is exactly one of them.

```json
{
  "name": "Article - medium rectangle",
  "site": { "id": "site_1" },
  "dimensions": [[300, 250], [320, 320]]
}
```

`dimensions` is rejected if any of `width`, `height`, `minWidth` or `minHeight` is not `0`. To switch an existing ad unit from a range to fixed sizes, send those four fields as `0` in the same request.

If the ad request itself sends sizes, those are used instead of the ad unit's, and only one ad is returned.

### Several ads in one ad unit

`pageSize` sets how many ads an ad unit can show at once, and `columns` how many of them can sit side by side. Ads are placed in columns from left to right, and each column is filled from the top down until the ad unit's height is used up. The first ad in a column sets that column's width.

With the default single column, ads are stacked on top of each other, so the ad unit must be tall enough for all of them. For example, to show two 300x250 creatives above each other, set `width` to `300`, `height` to `500`, `minWidth` to `300`, `minHeight` to `250` and `pageSize` to `2`. A height of `250` would only fit one of them.

An ad request can set its own page size and number of columns, which then take precedence. See [Ad units](../../admin-ui/inventory/adunits-1.md) for examples.

### Floor prices and rulesets

Rulesets set floor prices across inventory. You create them at [/rulesets](rulesets.md) and apply them to an ad unit with `siteRuleset` (one `INVENTORY` ruleset) and the three ruleset lists (any number of `TARGETING`, `SIZE` and `LAYOUT` rulesets).

```bash
curl -X POST \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{ "siteRuleset": { "id": "ruleset_1" } }' \
  "https://api.adnuntius.com/api/v1/adunits/adunit_1?context=<networkId>"
```

The ruleset lists are replaced by whatever you post, so include every ruleset you want the ad unit to keep:

```bash
curl -X POST \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{ "sizeRulesets": [ { "id": "ruleset_2" }, { "id": "ruleset_3" } ] }' \
  "https://api.adnuntius.com/api/v1/adunits/adunit_1?context=<networkId>"
```

To remove a ruleset, post the list without it. Post an empty list to remove all of them, or `"siteRuleset": null` to remove the inventory ruleset:

```bash
curl -X POST \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{ "sizeRulesets": [], "siteRuleset": null }' \
  "https://api.adnuntius.com/api/v1/adunits/adunit_1?context=<networkId>"
```

How the ad unit's settings combine with those on its site and publisher:

* A `floorPrice` above `0` is the ad unit's base floor price, and replaces the floor price of any inventory ruleset.
* Without a `floorPrice`, the base floor price comes from the first inventory ruleset found on the ad unit, its site or its publisher, in that order. An inventory ruleset on the ad unit is used instead of the site's and the publisher's.
* Targeting, size and layout rulesets on the ad unit are combined with those on the site and the publisher.

See [/rulesets](rulesets.md) for the full rules.

### Validation

The ad unit is rejected and not saved if:

| Field | Reason |
| --- | --- |
| `name` | Missing or empty |
| `width`, `height`, `minWidth`, `minHeight`, `duration` | Negative |
| `minWidth` | Larger than `width` |
| `minHeight` | Larger than `height` |
| `pageSize` | `0` or negative |
| `floorPrice` | Negative, or in a currency the network doesn't support |
| `dimensions` | Set while `width`, `height`, `minWidth` or `minHeight` is not `0` |
| `externalAdUnits` | Set by a user who has Marketplace publisher access to the site's teams but not the Manage Publishing permission |

The ad unit is saved with a [validation warning](../api-requests.md#validation-warnings) if:

* `objectState` is not `ACTIVE`.
* It has no `site`, or its site has no teams.
* `isFullPage` is `true` and `fullPageFormats` is empty.
* `isFullPage` is `true` and the publisher has no full-page sizes.
* `targetingControl` is `ONLY_SELECTED_TARGETING` and `allowedTargetTypes` is empty.
* One of the `externalAdUnits` has warnings of its own that affect ad serving.

## Response

`GET` and `POST` return the ad unit with references expanded and the read-only fields added. Fields without a value are left out.

```json
{
  "id": "adunit_1",
  "createUser": {
    "id": "user_1",
    "name": "Jane Doe",
    "objectState": "ACTIVE",
    "url": "/api/v1/users/user_1"
  },
  "createTime": "2026-03-02T09:15:00Z",
  "updateUser": {
    "id": "user_1",
    "name": "Jane Doe",
    "objectState": "ACTIVE",
    "url": "/api/v1/users/user_1"
  },
  "updateTime": "2026-03-02T09:15:00Z",
  "objectState": "ACTIVE",
  "validationWarnings": [],
  "network": {
    "id": "<networkId>",
    "name": "My Network",
    "objectState": "ACTIVE",
    "url": "/api/v1/networks/<networkId>"
  },
  "name": "Front page - top banner",
  "description": "Top of the front page, desktop",
  "site": {
    "id": "site_1",
    "name": "example.com",
    "objectState": "ACTIVE",
    "url": "/api/v1/sites/site_1"
  },
  "siteRuleset": {
    "id": "ruleset_1",
    "name": "Base floor",
    "objectState": "ACTIVE",
    "url": "/api/v1/rulesets/ruleset_1"
  },
  "targetingRulesets": [],
  "sizeRulesets": [
    {
      "id": "ruleset_2",
      "name": "Large sizes",
      "objectState": "ACTIVE",
      "url": "/api/v1/rulesets/ruleset_2"
    }
  ],
  "layoutRulesets": [],
  "labels": ["frontpage"],
  "matchingLabels": ["top-banner"],
  "width": 980,
  "height": 300,
  "dimensions": [],
  "isFullPage": false,
  "fullPageFormats": [],
  "notes": [],
  "minWidth": 728,
  "minHeight": 90,
  "pageSize": 1,
  "timeZone": "Europe/Oslo",
  "urlAsCategory": true,
  "qsAsKeyValues": false,
  "sspConfigurations": [],
  "externalAdUnits": [],
  "floorPrice": {
    "currency": "NOK",
    "amount": 25
  },
  "targetingControl": "NONE",
  "allowedTargetTypes": [],
  "requestedInLastDay": true,
  "country": "NO",
  "url": "/api/v1/adunits/adunit_1",
  "tagId": "1a2b3c"
}
```

### Read-only fields

| Field | Type | Description |
| --- | --- | --- |
| `id` | String | The ad unit's ID. You choose it when you create the ad unit. |
| `tagId` | String | The ad unit's tag ID, generated by Adnuntius. This is the `auId` you use in ad requests and in [/adunittags](adunittags.md). It is not the same as `id`. |
| `url` | String | API path of the ad unit |
| `network` | Reference | The network the ad unit belongs to |
| `country` | String | Two-letter ISO country code of the ad unit's site, if the site has one |
| `requestedInLastDay` | Boolean | Whether the ad unit received ad requests during the last day. Updated periodically. |
| `validationWarnings` | Array of Object | See [Validation Warnings](../api-requests.md#validation-warnings) |
| `createUser`, `updateUser` | Reference | Who created and last updated the ad unit |
| `createTime`, `updateTime` | Date | When the ad unit was created and last updated |
| `sspConfigurations` | Array of Object | Deprecated. Values you post are ignored. Use `externalAdUnits` to connect the ad unit to SSPs. |

## Sizes used by ad units

`POST /api/v1/adunits/dimensions` returns the sizes used by a set of active ad units that belong to a site. Select the ad units by ID, by site or by publisher. If you post an empty object (`{}`), all such ad units you can see are included.

```http
POST https://api.adnuntius.com/api/v1/adunits/dimensions?context=<networkId>
```

```json
{
  "adUnits": [],
  "sites": [{ "id": "site_1" }],
  "earningsAccounts": []
}
```

| Field | Type | Description |
| --- | --- | --- |
| `adUnits` | Array of Reference | Only these ad units |
| `sites` | Array of Reference | Only ad units on these sites |
| `earningsAccounts` | Array of Reference | Only ad units on the sites of these publishers |

```json
{
  "fixed": [[300, 250], [728, 90], [980, 300]],
  "ranges": [
    {
      "minimum": [728, 90],
      "maximum": [980, 300]
    }
  ]
}
```

| Key | Description |
| --- | --- |
| `fixed` | Every fixed size in the `dimensions` of the selected ad units, plus the minimum and maximum size of each range whose minimum width and height are both above `0` |
| `ranges` | Each size range used by the selected ad units, as `minimum` and `maximum` sizes |

Sizes are `[width, height]` arrays.

## Diagnose delivery

`GET /api/v1/adunits/diagnostic` runs a test ad request for one ad unit and returns the ad server's diagnosis: which line items took part, which targeting matched, and why ads won or lost. No stats are recorded for the request.

```http
GET https://api.adnuntius.com/api/v1/adunits/diagnostic?context=<networkId>&auId=1a2b3c&c=sport&ctx=https%3A%2F%2Fexample.com%2Fsport
```

| Parameter | Value | Description |
| --- | --- | --- |
| `auId` | Tag ID | Required. The ad unit's `tagId`. You must be able to see the ad unit. |
| `format` | `dx`, `dxMx`, `dxMn` | `dx` (the default) runs a normal diagnosis. `dxMx` ignores targeting mismatches, so every line item that could deliver to the ad unit takes part. `dxMn` leaves out line items that are not eligible. |
| `dxLineItemId` | Line item ID | Only include this line item in the response. The auction still runs with all line items. |
| `c` | Category | Category for the request. Can be repeated. |
| `kv` | JSON | Key-values for the request |
| `keywords` | String | Keywords for the request |
| `segments` | String | User segments for the request |
| `ctx` | URL | URL of the page the request is for |
| `ip` | IP address | Use this IP address instead of yours |
| `locationName` | String | Use this location instead of the one from the IP address, as postcode or city, region and country separated by commas, for example `Brunswick, Victoria, Australia` |
| `latitude`, `longitude` | Number | Position of the user |
| `tt` | Tag type | Tag type of the request, for example `vast4` or `native` |
| `ps` | Integer | Page size for the request |
| `tzo` | Integer | Time zone offset from UTC in minutes |
| `gdpr` | String | GDPR flag for the request |

The values work as in a normal ad request. See [HTTP](../../requesting-ads/http-api.md). Other parameters are ignored. The request is sent with your user agent and, unless you give `ip`, your IP address, so device and location targeting are checked for the client that calls the API.

The response is the ad server's diagnostic output for the ad unit. Its main part is `lineItemParticipants`, with one entry per line item: the stage it reached (`reachedStage`), the targeting that matched and didn't match, and `lossReasons`.

| Status | Reason |
| --- | --- |
| `400 Bad Request` | `auId` is missing, or `format` is not `dx`, `dxMx` or `dxMn` |
| `404 Not Found` | No ad unit with that tag ID, or you can't see it |
| `503 Service Unavailable` | The ad server could not be reached |
