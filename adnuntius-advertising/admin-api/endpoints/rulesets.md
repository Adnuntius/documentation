# /rulesets

A ruleset sets a floor price (a minimum CPM) that applies across inventory, rather than on a single ad unit. You create the ruleset here, then apply it to an earnings account (publisher), a site or an ad unit. Until it is applied, a ruleset has no effect. See [Site Rulesets](../../admin-ui/inventory/site-rulesets.md) for the same feature in the Admin UI.

```http
GET https://api.adnuntius.com/api/v1/rulesets?context=<networkId>
```

Requests are authenticated as described in [API Requests](../api-requests.md). To create or update rulesets, you need a role that can manage publishing, or Marketplace publisher access.

## Calls

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/v1/rulesets` | List rulesets |
| `GET` | `/api/v1/rulesets/{id}` | Get one ruleset |
| `HEAD` | `/api/v1/rulesets/{id}` | Check whether a ruleset exists. Returns `200 OK` or `404 Not Found`. |
| `POST` | `/api/v1/rulesets/{id}` | Create or update one ruleset |
| `POST` | `/api/v1/rulesets` | Create or update several rulesets, sent as a JSON array |

Rulesets can't be deleted. Set `objectState` to `INACTIVE` or `HIDDEN` instead, as described in [Object State](../api-requests.md#object-state).

## Get and list

```http
GET https://api.adnuntius.com/api/v1/rulesets/ruleset_1?context=<networkId>
```

| Parameter | Value | Description |
| --- | --- | --- |
| `team` | Team ID | Only return rulesets that belong to this team. If the team doesn't exist, the list is empty. |
| `id` | IDs separated by `;` | Only return these rulesets. Ignored when you send `team`. See [Vectorized Parameters](../api-requests.md#vectorized-parameters). |
| `includeHidden` | Boolean | Also list rulesets whose `objectState` is `HIDDEN`. Defaults to `false`. |

Lists are paged as described in [Paging](../api-requests.md#paging). For sorting and filtering, see [API Filters](../api-filters.md).

The `teams` field only lists the teams you can see, so a ruleset can belong to more teams than the response shows.

## Create and update

`POST` to `/api/v1/rulesets/{id}` creates the ruleset if no ruleset has that ID, and updates it otherwise. The ID is whatever you put in the path, for example `ruleset_1`.

```http
POST https://api.adnuntius.com/api/v1/rulesets/ruleset_1?context=<networkId>
```

```json
{
  "name": "Base floor",
  "description": "Minimum CPM across the publisher's inventory",
  "type": "INVENTORY",
  "teams": [{ "id": "team_1" }],
  "floorPrice": { "currency": "NOK", "amount": 8 },
  "advertiserFloorPrices": [
    {
      "advertiser": { "id": "advertiser_1" },
      "floorPrice": { "currency": "NOK", "amount": 12 }
    },
    {
      "team": { "id": "team_2" },
      "floorPrice": { "currency": "NOK", "amount": 15 }
    }
  ]
}
```

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | String | Yes | Name of the ruleset. Can't be empty. |
| `description` | String | No | A description of the ruleset |
| `type` | `INVENTORY`, `TARGETING`, `SIZE`, `LAYOUT`, `AUDIENCE` | No | What the floor price applies to. Defaults to `INVENTORY`. See [Ruleset types](#ruleset-types). |
| `floorPrice` | Money | No | The floor price, as a CPM. Can't be negative. A ruleset without a floor price gets a validation warning and is not used. Send `null` to remove it. |
| `advertiserFloorPrices` | Array of Object | No | Floor prices for particular advertisers or teams. See [Advertiser floor prices](#advertiser-floor-prices). |
| `targetingTypes` | Array of String | For `TARGETING` | The targeting types the floor price applies to. Required for a `TARGETING` ruleset, and not allowed for other types. See [Targeting types](#targeting-types). |
| `sizes` | Array of Object | No | The creative sizes the floor price applies to. Only used by a `SIZE` ruleset. See [Sizes](#sizes). |
| `layouts` | Array of Reference | No | The layouts the floor price applies to. Only allowed for a `LAYOUT` ruleset. |
| `layoutCategories` | Array of String | No | Categories of layouts the floor price applies to. Only allowed for a `LAYOUT` ruleset. See [Layout categories](#layout-categories). |
| `teams` | Array of Reference | No | The teams that have access to the ruleset. Only some users can change this field. See [Teams](#teams). |
| `objectState` | `ACTIVE`, `INACTIVE`, `HIDDEN` | No | Defaults to `ACTIVE`. Only an `ACTIVE` ruleset is used. If you have Marketplace publisher access, `HIDDEN` is ignored, so use `INACTIVE` instead. |

You can send a reference either as an object, `{ "id": "team_1" }`, or as a plain ID string, `"team_1"`.

Fields you leave out are not changed. `advertiserFloorPrices`, `targetingTypes`, `sizes`, `layouts`, `layoutCategories` and `teams` are replaced as a whole: send the full list, or an empty array to clear it. See [Updating fields](../api-requests.md#updating-fields).

When you send several rulesets as an array to `POST /api/v1/rulesets`, each one must have an `id`. They are saved in a single transaction: if one fails, none are saved. With one ruleset in the array you get that ruleset back; with several, you get them in `results`.

### Ruleset types

| Type | What the floor price applies to |
| --- | --- |
| `INVENTORY` | All inventory the ruleset is applied to. Apply it with the `siteRuleset` field. |
| `TARGETING` | Campaigns that use one of the listed `targetingTypes`. Needs at least one targeting type. |
| `SIZE` | Creatives with one of the listed `sizes` |
| `LAYOUT` | Creatives that use one of the listed `layouts`, or a layout in one of the `layoutCategories` |
| `AUDIENCE` | Accepted, but the ad server doesn't use it to set a floor price |

You can change `type` on an existing ruleset. If you do, clear any fields the new type doesn't allow in the same request, or the update is rejected.

### Advertiser floor prices

Each entry in `advertiserFloorPrices` sets a different floor price for one advertiser, or for every campaign in orders that belong to one team.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `advertiser` | Reference | Yes, or `team` | The advertiser the floor price applies to |
| `team` | Reference | Yes, or `advertiser` | The team the floor price applies to. It matches campaigns whose order belongs to this team. |
| `floorPrice` | Money | Yes | The floor price, as a CPM. Can't be negative. |

For a matching campaign, the entry's floor price is used instead of the ruleset's `floorPrice`, so it can be higher or lower. If both an advertiser entry and a team entry match, the advertiser entry wins. See [How the floor price is resolved](#how-the-floor-price-is-resolved).

### Sizes

Each entry in `sizes` is an object with one field:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `dimensions` | Array of Integer | Yes | The size as `[width, height]`, for example `[728, 90]`. Must have exactly two numbers. |

The size is compared with the width and height of the creative. All sizes in the ruleset share its `floorPrice`. To set different floors for different sizes, create one `SIZE` ruleset per floor.

```json
{
  "name": "Panorama floor",
  "type": "SIZE",
  "teams": [{ "id": "team_1" }],
  "floorPrice": { "currency": "NOK", "amount": 11 },
  "sizes": [
    { "dimensions": [728, 90] },
    { "dimensions": [980, 240] }
  ]
}
```

### Targeting types

A `TARGETING` ruleset sets a floor for campaigns whose line item or creative targeting of one of the listed types matched the ad request. These are the targeting types from the [Targeting object](../targeting-object.md):

`AD_UNIT`, `AD_UNIT_MATCHING_LABEL`, `AD_UNIT_VIEWABILITY`, `ARTICLE`, `CATEGORY`, `CREATIVE_SIZE`, `CREATIVE_TYPE`, `DATE`, `DAY_PARTING`, `DEVICE_PROPERTY`, `DOMAIN_NAME`, `FIRST_PARTY_AUDIENCE`, `GEOSPATIAL`, `IP_ADDRESS`, `KEYWORD`, `KEY_VALUE`, `NAMED_LOCATION`, `ORGANISATION`, `PUBLISHER`, `RETARGETING`, `SEMANTIC_CATEGORY`, `SIMILAR_KEYWORD`, `SITE`, `SITE_COUNTRY`, `SITE_GROUP`, `THIRD_PARTY_AUDIENCE`, `USER_SEGMENT`, `WEATHER`

```json
{
  "name": "Audience targeting floor",
  "type": "TARGETING",
  "teams": [{ "id": "team_1" }],
  "floorPrice": { "currency": "EUR", "amount": 10 },
  "targetingTypes": ["SEMANTIC_CATEGORY", "USER_SEGMENT"]
}
```

### Layout categories

A `LAYOUT` ruleset can select layouts by category instead of, or as well as, listing them in `layouts`. A category covers every active layout in the network that matches it, including layouts created or changed after the ruleset was saved.

| Value | Matches layouts where |
| --- | --- |
| `FULL_PAGE` | The layout is a full-page layout |
| `POLITICAL` | `political` is `true` |
| `IMAGE` | `detectedCategory` is `IMAGE` |
| `HTML` | `layoutType` is `HTML` |
| `VAST` | `layoutType` is `VAST` |
| `NATIVE` | `layoutType` is `NATIVE` |
| `THIRD_PARTY` | `layoutType` is `THIRD_PARTY` |
| `STANDARD` | `layoutType` is `STANDARD` |
| `DATA` | `layoutType` is `DATA` |

```json
{
  "name": "High impact floor",
  "type": "LAYOUT",
  "teams": [{ "id": "team_1" }],
  "floorPrice": { "currency": "NOK", "amount": 80 },
  "layouts": [{ "id": "layout_1" }],
  "layoutCategories": ["FULL_PAGE"]
}
```

### Teams

The `teams` field controls who can see and use the ruleset. It works differently from the other fields:

* Network administrators (users who can manage teams, users and roles) can set any teams.
* Marketplace publisher admins can only add or remove their own Marketplace publisher teams. Other teams on the ruleset are kept as they are.
* For everyone else, `teams` is ignored.

{% hint style="warning" %}
A ruleset with no teams, or with no active teams, gets a validation warning and is not used by the ad server.
{% endhint %}

Because a response only shows the teams you can see, leave `teams` out of an update when you don't mean to change it.

### Read-only fields

| Field | Type | Description |
| --- | --- | --- |
| `id` | String | The ruleset ID |
| `network` | Reference | The network the ruleset belongs to |
| `validationWarnings` | Array of Object | Problems with the ruleset. See [Validation](#validation). |
| `createUser`, `updateUser` | Reference | Who created and last updated the ruleset |
| `createTime`, `updateTime` | Date | When the ruleset was created and last updated |
| `url` | String | API path of the ruleset |

### Examples

Raise the floor price on an existing ruleset:

```bash
curl -X POST \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{ "floorPrice": { "currency": "NOK", "amount": 12 } }' \
  "https://api.adnuntius.com/api/v1/rulesets/ruleset_1?context=<networkId>"
```

Remove all advertiser floor prices:

```bash
curl -X POST \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{ "advertiserFloorPrices": [] }' \
  "https://api.adnuntius.com/api/v1/rulesets/ruleset_1?context=<networkId>"
```

## Response

The response is the saved ruleset, in the same format as a `GET`. References come back as objects with `id`, `name`, `objectState` and `url`, and the read-only fields are added. A field that has never been set, such as `description`, is left out.

```json
{
  "id": "ruleset_1",
  "createUser": { "id": "user_1", "name": "API user", "objectState": "ACTIVE", "url": "/api/v1/users/user_1" },
  "createTime": "2026-03-02T09:30:00Z",
  "updateUser": { "id": "user_1", "name": "API user", "objectState": "ACTIVE", "url": "/api/v1/users/user_1" },
  "updateTime": "2026-03-02T09:30:00Z",
  "objectState": "ACTIVE",
  "validationWarnings": [],
  "network": { "id": "<networkId>", "name": "My Network", "objectState": "ACTIVE", "url": "/api/v1/networks/<networkId>" },
  "name": "Base floor",
  "description": "Minimum CPM across the publisher's inventory",
  "type": "INVENTORY",
  "teams": [
    { "id": "team_1", "name": "My Publisher Team", "objectState": "ACTIVE", "url": "/api/v1/teams/team_1", "type": "AX_PUBLISHER" }
  ],
  "floorPrice": { "currency": "NOK", "amount": 8 },
  "advertiserFloorPrices": [
    {
      "advertiser": { "id": "advertiser_1", "name": "Example Advertiser", "objectState": "ACTIVE", "url": "/api/v1/advertisers/advertiser_1" },
      "floorPrice": { "currency": "NOK", "amount": 12 }
    }
  ],
  "targetingTypes": [],
  "layouts": [],
  "layoutCategories": [],
  "sizes": [],
  "url": "/api/v1/rulesets/ruleset_1"
}
```

## Validation

### Validation errors

The ruleset is rejected with `422 Unprocessable Entity`, and not saved, when:

| Field in the error | Reason |
| --- | --- |
| `name` | Missing or empty |
| `floorPrice` | Negative |
| `advertiserFloorPrices.advertiser` | An entry has neither `advertiser` nor `team` |
| `advertiserFloorPrices.floorPrice` | An entry has no floor price, or a negative one |
| `sizeFloorPrices.dimensions` | An entry in `sizes` has no `dimensions` |
| `targetingTypes` | Empty on a `TARGETING` ruleset, or not empty on a ruleset of another type |
| `layouts` | Not empty on a ruleset whose type is not `LAYOUT` |
| `layoutCategories` | Not empty on a ruleset whose type is not `LAYOUT` |

See [Validation Errors](../api-requests.md#validation-errors) for the format.

### Validation warnings

The ruleset is saved, but gets a warning in `validationWarnings`, when:

* Its `objectState` is not `ACTIVE`.
* It has no `floorPrice`.
* It is a `SIZE` ruleset with no `sizes`.
* It is a `LAYOUT` ruleset with neither `layouts` nor `layoutCategories`.
* It has no teams, or none of its teams are active.
* An entry in `advertiserFloorPrices` refers to an advertiser that is not active.

Apart from the last one, each of these warnings stops the ruleset from being used by the ad server. See [Validation Warnings](../api-requests.md#validation-warnings).

## Applying a ruleset

Apply a ruleset by posting its ID to one of these fields on an [earnings account](earningsaccounts.md), a [site](sites.md) or an [ad unit](adunits.md). The fields are the same on all three:

| Field | Type | Description |
| --- | --- | --- |
| `siteRuleset` | Reference | The one `INVENTORY` ruleset for this earnings account, site or ad unit |
| `targetingRulesets` | Array of Reference | `TARGETING` rulesets |
| `sizeRulesets` | Array of Reference | `SIZE` rulesets |
| `layoutRulesets` | Array of Reference | `LAYOUT` rulesets |

Put each ruleset in the field that matches its `type`. The array fields are replaced as a whole, so send every ruleset you want to keep.

```bash
curl -X POST \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "siteRuleset": { "id": "ruleset_1" },
    "layoutRulesets": [{ "id": "ruleset_2" }]
  }' \
  "https://api.adnuntius.com/api/v1/sites/site_1?context=<networkId>"
```

To find where a ruleset is used, send its ID in the `ruleset` parameter. This lists the earnings accounts, sites or ad units that have it in any of the four fields:

```http
GET https://api.adnuntius.com/api/v1/sites?context=<networkId>&ruleset=ruleset_1
```

## How the floor price is resolved

For each campaign that bids on an ad unit, the ad server works out four floors and uses the highest of them:

1. **Base floor.** If an advertiser floor price matches the campaign, that is the base floor. Otherwise it is the ad unit's own `floorPrice`, or, if the ad unit has none, the `floorPrice` of the inventory ruleset.
2. **Targeting floor.** The highest floor for any targeting type that matched for the campaign's line item or creative.
3. **Size floor.** The floor for the creative's size.
4. **Layout floor.** The floor for the creative's layout.

Rulesets at the three levels are combined like this:

* **Inventory ruleset:** the ad server uses the `siteRuleset` of the ad unit if it has one, otherwise the site's, otherwise the earnings account's. A site's inventory ruleset therefore hides the earnings account's, rather than adding to it.
* **Advertiser floor prices:** the `advertiserFloorPrices` of the inventory rulesets at all three levels are combined. When more than one level has an entry for the same advertiser or team, the most specific level wins: ad unit, then site, then earnings account.
* **Targeting, size and layout rulesets:** the rulesets at all three levels are combined. When more than one level sets a floor for the same targeting type, size or layout, the most specific level wins. Their `advertiserFloorPrices` work the same way as in an inventory ruleset: a matching entry replaces the ruleset's `floorPrice` for that campaign.

Floor prices in other currencies are converted to the network currency. Sponsorship line items, line items with a `dealId` (unless they are political), and line items on a house-ad tier are not held to floor prices.
