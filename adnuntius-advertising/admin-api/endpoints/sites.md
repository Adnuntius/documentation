# /sites

A site is a website, app or other property where you show ads. A site holds [ad units](adunits.md), belongs to a publisher ([earnings account](earningsaccounts.md)) and can be part of one or more [site groups](sitegroups.md). Line items and creatives can target sites, as described in [Site targets](../targeting-object.md#site-targets).

```http
GET https://api.adnuntius.com/api/v1/sites?context=<networkId>
```

Requests are authenticated as described in [API Requests](../api-requests.md). Creating and updating sites needs a role with the **Manage Publishing** permission, or Marketplace publisher access (see [Marketplace publishers](#marketplace-publishers)). See [Sites](../../admin-ui/inventory/sites.md) for how sites work in the user interface.

## Calls

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/v1/sites` | List sites |
| `GET` | `/api/v1/sites/{id}` | Get one site |
| `HEAD` | `/api/v1/sites/{id}` | Check whether a site exists. Returns `200 OK` or `404 Not Found`. |
| `POST` | `/api/v1/sites/{id}` | Create or update one site |
| `POST` | `/api/v1/sites` | Create or update several sites, sent as a JSON array |
| `GET` | `/api/v1/sites/availablecountries` | List the countries set on sites. See [Site countries](#site-countries). |

Sites can't be deleted. Set `objectState` to `HIDDEN` instead, as described in [Object State](../api-requests.md#object-state).

## Get and list

```http
GET https://api.adnuntius.com/api/v1/sites/site_1?context=<networkId>
```

| Parameter | Value | Description |
| --- | --- | --- |
| `id` | IDs separated by `;` | Only return these sites. See [Vectorized Parameters](../api-requests.md#vectorized-parameters). |
| `earningsAccount` | Earnings account ID | Only sites that belong to this publisher |
| `siteGroup` | Site group ID | Only sites in this site group |
| `team` | Team ID | Only sites this team has access to, either through `teams` or through a team filter. See [Teams and access](#teams-and-access). |
| `blocklist` | Blocklist ID | Only sites that use this blocklist |
| `ruleset` | Ruleset ID | Only sites that use this ruleset, in `siteRuleset` or in any of the ruleset lists. `siteRuleset` is accepted as another name for this parameter. |
| `includeHidden` | Boolean | Also list sites whose `objectState` is `HIDDEN`. Defaults to `false`. |

Use only one of `earningsAccount`, `siteGroup`, `team`, `blocklist` and `ruleset` per request, and don't combine them with `id`. A request with both `id` and `earningsAccount` is rejected with `400 Bad Request`. If the publisher, site group, team, blocklist or ruleset doesn't exist, you get an empty list.

Lists are paged as described in [Paging](../api-requests.md#paging). For sorting and filtering, see [API Filters](../api-filters.md).

{% hint style="info" %}
If you are on a Marketplace advertiser team as well as a publisher team, the list leaves out sites that you can only see through the advertiser team. Getting a single site by its ID is not affected.
{% endhint %}

## Create and update

`POST` to `/api/v1/sites/{id}` creates the site if no site has that ID, and updates it otherwise. The ID is whatever you put in the path, for example `site_1`. Fields you leave out are not changed, and list fields such as `labels`, `siteGroups` and the ruleset lists are replaced as a whole. See [Updating fields](../api-requests.md#updating-fields).

```http
POST https://api.adnuntius.com/api/v1/sites/site_1?context=<networkId>
```

```json
{
  "name": "cars.example.com",
  "description": "Car reviews and news",
  "siteUrl": "https://cars.example.com",
  "earningsAccount": { "id": "publisher_1" },
  "siteGroups": [
    { "id": "sitegroup_1" }
  ],
  "teams": [
    { "id": "team_1" }
  ],
  "labels": ["motor"],
  "country": "NO",
  "iabCategories": ["IAB_1"],
  "renderOption": "IFRAME",
  "politicalAdvertising": "REQUIRES_APPROVAL",
  "siteRuleset": { "id": "ruleset_1" },
  "sizeRulesets": [
    { "id": "ruleset_2" }
  ],
  "blocklist": { "id": "blocklist_1" }
}
```

Only `name` is required. A site that no team has access to is saved with a validation warning, because it can't deliver ads. See [Validation](#validation).

To save several sites in one call, `POST` a JSON array to `/api/v1/sites`. Each site in the array must have an `id`. The sites are saved together: if one of them is rejected, none are saved. With a single site in the array you get that site back; with more, you get them in `results`.

References such as `earningsAccount` and `siteRuleset` take an object with an `id`. Send `null` to remove a single reference, or an empty array to remove all entries from a list.

### General

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | String | Yes | Name of the site |
| `description` | String | | Description of the site |
| `objectState` | `ACTIVE`, `INACTIVE`, `HIDDEN` | | Defaults to `ACTIVE`. See [Object State](../api-requests.md#object-state). |
| `siteUrl` | String | | URL of the site, for example `https://cars.example.com`. Send an empty string to remove it. |
| `labels` | Array of String | | Labels for organising and reporting, for example with `pubObjectLabel` in [/stats](stats.md) |
| `country` | String | | Two-letter ISO 3166-1 country code of the site, for example `NO`. Line items can target sites by this country with [site country targets](../targeting-object.md#site-country-targets). |
| `iabCategories` | Array of String | | IAB content categories of the site, for example `IAB_1` (Automotive) or `IAB_1_1` (Auto Body Styles). See [Categories](#categories). |
| `timeZone` | String | | Time zone of the site, as an IANA time zone name such as `Europe/Oslo`. Send `null` to remove it. |

### Relations

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `earningsAccount` | Reference | | The publisher ([earnings account](earningsaccounts.md)) the site belongs to |
| `siteGroups` | Array of Reference | | The [site groups](sitegroups.md) the site is part of |
| `teams` | Array of Reference | | The [teams](teams.md) that have access to the site. See [Teams and access](#teams-and-access) for who can change this field. |
| `ownerTeam` | Reference | | Marketplace networks: the publisher team that owns the site. See [Marketplace publishers](#marketplace-publishers). |
| `filterTeamsType` | `NONE`, `EXCLUDES`, `INHERITED` | | Marketplace networks: how access is decided. Defaults to `NONE`. See [Teams and access](#teams-and-access). |
| `filterTeams` | Array of Reference | | Marketplace networks: the teams to leave out when `filterTeamsType` is `EXCLUDES` |

### Floor prices and blocking

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `siteRuleset` | Reference | | The `INVENTORY` [ruleset](rulesets.md) for the site |
| `targetingRulesets` | Array of Reference | | `TARGETING` rulesets for the site |
| `sizeRulesets` | Array of Reference | | `SIZE` rulesets for the site |
| `layoutRulesets` | Array of Reference | | `LAYOUT` rulesets for the site |
| `blocklist` | Reference | | A [blocklist](../../admin-ui/inventory/blocklists.md) of advertising that must not show on the site |

See [Floor prices and rulesets](#floor-prices-and-rulesets).

### Delivery

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `renderOption` | `DIV`, `IFRAME`, `SANDBOXED_IFRAME` | | How ads are rendered on the page. A render option set on the creative, its layout or the ad unit takes precedence over the site's. |
| `politicalAdvertising` | `ALLOWED`, `BLOCKED`, `REQUIRES_APPROVAL` | | Whether political line items can deliver on the site. With `BLOCKED` they can't; with `REQUIRES_APPROVAL` they need the publisher's approval first. When the ad unit, its site and its publisher have different settings, the most restrictive one applies. |
| `retailMerchantIds` | Array of Integer | | IDs of the product-feed merchants whose product ads can show on the site. A creative linked to a retail product from another merchant can't deliver here. Empty means no restriction. |

### Categories

When an ad request sends no categories, and the ad unit doesn't take its category from the page URL (`urlAsCategory` on the [ad unit](adunits.md)), the site's `iabCategories` are used as the categories for [category targeting](../targeting-object.md#category-targets). Each category also counts as its parent categories, so a site with `IAB_1_1` matches line items that target `IAB_1` as well.

The values follow the IAB content taxonomy, written with underscores: `IAB_1`, `IAB_1_1`, `IAB_1_1_1` and so on.

### Teams and access

The teams on a site decide which users can see the site and its ad units, and whose line items can deliver to it. A site that no active team has access to can't deliver ads.

Only users with the **Manage System** permission can change `teams`. Marketplace publisher admins can add and remove Marketplace advertiser teams; other teams on the site are kept. For other users, `teams` is ignored. `teams` can't include Marketplace publisher teams; use `ownerTeam` for those.

When you read a site, `teams` only lists the teams you can see.

On Marketplace networks, users with the **Manage System** permission can use a team filter instead of a fixed list of teams:

| `filterTeamsType` | Teams with access |
| --- | --- |
| `NONE` | The teams listed in `teams` |
| `EXCLUDES` | Every team in the network except those in `filterTeams` |
| `INHERITED` | Decided by the team filter on the site's publisher. The publisher must have a team filter of its own. |

When `filterTeamsType` is `EXCLUDES` or `INHERITED`, `teams` is cleared and not used. A site with `filterTeams` and `filterTeamsType` set to `NONE` is rejected.

### Marketplace publishers

Users with Marketplace publisher access can create and update sites when they are also Marketplace publisher admins, either for the whole network or for their team. Otherwise the request is rejected with `403 Forbidden`.

* When a Marketplace publisher creates a site, `ownerTeam` is set to the team they send, if it is one of their publisher teams. If they send no `ownerTeam` and belong to exactly one publisher team, that team is used.
* A Marketplace publisher can't update a site owned by another publisher team. The request is rejected with `403 Forbidden`.
* `HIDDEN` is ignored when a Marketplace publisher sets `objectState`.

Users with the **Manage System** permission can set `ownerTeam` on any site. On a Marketplace network, the publisher (`earningsAccount`) of a site owned by a publisher team must belong to that same team.

### Floor prices and rulesets

Rulesets set floor prices across inventory. You create them at [/rulesets](rulesets.md) and apply them to a site with `siteRuleset` (one `INVENTORY` ruleset) and the three ruleset lists (any number of `TARGETING`, `SIZE` and `LAYOUT` rulesets).

```bash
curl -X POST \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{ "siteRuleset": { "id": "ruleset_1" } }' \
  "https://api.adnuntius.com/api/v1/sites/site_1?context=<networkId>"
```

The ruleset lists are replaced by whatever you post, so include every ruleset you want the site to keep:

```bash
curl -X POST \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{ "layoutRulesets": [ { "id": "ruleset_3" }, { "id": "ruleset_4" } ] }' \
  "https://api.adnuntius.com/api/v1/sites/site_1?context=<networkId>"
```

To remove a ruleset, post the list without it. Post an empty list to remove all of them, or `"siteRuleset": null` to remove the inventory ruleset:

```bash
curl -X POST \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{ "layoutRulesets": [], "siteRuleset": null }' \
  "https://api.adnuntius.com/api/v1/sites/site_1?context=<networkId>"
```

How the site's rulesets combine with those on its ad units and its publisher:

* The base floor price comes from the ad unit's own `floorPrice`, or else from the first inventory ruleset found on the ad unit, the site or the publisher, in that order. A site's inventory ruleset is therefore used instead of the publisher's, not added to it.
* Targeting, size and layout rulesets on the site are combined with those on the publisher and the ad units. Where two of them set a floor price for the same targeting type, size or layout, the ad unit's is used over the site's, and the site's over the publisher's.
* The ad server charges the highest floor price that applies to the line item.

See [/rulesets](rulesets.md) for the full rules.

### Validation

The site is rejected and not saved if:

| Field | Reason |
| --- | --- |
| `name` | Missing or empty |
| `country` | Not a valid two-letter country code |
| `teams` | Includes an active Marketplace publisher team |
| `filterTeams` | Set while `filterTeamsType` is `NONE` |
| `earningsAccount` | `filterTeamsType` is `INHERITED` and the site has no publisher, or its publisher has no team filter |
| `earningsAccount` | On a Marketplace network, the site is owned by a publisher team and its publisher belongs to a different team |
| `siteGroups` | When the site groups change: a site group has an owner team that is different from the site's `ownerTeam` |

See [Validation Errors](../api-requests.md#validation-errors) for the format of the response.

The site is saved with a [validation warning](../api-requests.md#validation-warnings) if:

* `objectState` is not `ACTIVE`.
* It has no `ownerTeam`, no team filter, and no teams, or none of its teams are active.
* Its `ownerTeam` is not active, or is not a Marketplace publisher team.
* Its `ownerTeam` is a Marketplace publisher team, it has no team filter, and none of its teams are active.
* Its `siteRuleset` or `blocklist` is not active.

## Response

`GET` and `POST` return the site with references expanded and the read-only fields added. Fields without a value are left out.

```json
{
  "id": "site_1",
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
  "name": "cars.example.com",
  "description": "Car reviews and news",
  "siteUrl": "https://cars.example.com",
  "labels": ["motor"],
  "earningsAccount": {
    "id": "publisher_1",
    "name": "Example Media",
    "objectState": "ACTIVE",
    "url": "/api/v1/earningsaccounts/publisher_1"
  },
  "siteGroups": [
    {
      "id": "sitegroup_1",
      "name": "Motor sites",
      "objectState": "ACTIVE",
      "url": "/api/v1/sitegroups/sitegroup_1"
    }
  ],
  "iabCategories": ["IAB_1"],
  "politicalAdvertising": "REQUIRES_APPROVAL",
  "country": "NO",
  "teams": [
    {
      "id": "team_1",
      "name": "Sales",
      "objectState": "ACTIVE",
      "url": "/api/v1/teams/team_1",
      "type": "STANDARD"
    }
  ],
  "renderOption": "IFRAME",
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
  "blocklist": {
    "id": "blocklist_1",
    "name": "Blocked advertisers",
    "objectState": "ACTIVE",
    "url": "/api/v1/blocklists/blocklist_1"
  },
  "paywalled": true,
  "retailMerchantIds": [],
  "requestedInLastDay": true,
  "url": "/api/v1/sites/site_1"
}
```

### Read-only fields

| Field | Type | Description |
| --- | --- | --- |
| `id` | String | The site's ID. You choose it when you create the site. |
| `url` | String | API path of the site |
| `network` | Reference | The network the site belongs to |
| `requestedInLastDay` | Boolean | Whether any of the site's ad units received ad requests during the last day. Updated periodically. |
| `creativeTypesRequestedInLastDay` | Array of String | Marketplace networks only. The creative types, other than banners, that the site's ad units have recently been requested for. Updated periodically. |
| `scanCreativesPolicy` | String | The [creative scanning](../../admin-ui/inventory/creative-scanning.md) policy that applies to the site. Set by Adnuntius on request. |
| `paywalled` | Boolean | Whether the site's pages are treated as being behind a paywall when Adnuntius reads their article content. Set by Adnuntius. |
| `validationWarnings` | Array of Object | See [Validation Warnings](../api-requests.md#validation-warnings) |
| `createUser`, `updateUser` | Reference | Who created and last updated the site |
| `createTime`, `updateTime` | Date | When the site was created and last updated |

## Site countries

`GET /api/v1/sites/availablecountries` lists the countries set on the active sites you can see, with the number of sites per country, most common first. Sites without a `country` are counted under an empty string.

```http
GET https://api.adnuntius.com/api/v1/sites/availablecountries?context=<networkId>
```

```json
{
  "countries": [
    { "country": "NO", "count": 12 },
    { "country": "SE", "count": 4 },
    { "country": "", "count": 1 }
  ]
}
```

Use these codes in [site country targets](../targeting-object.md#site-country-targets).
