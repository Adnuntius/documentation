# /earningsaccounts

An earnings account represents a publisher: the business that owns one or more [sites](sites.md) and, through them, their [ad units](adunits.md). Revenue share, floor-price rulesets, blocklist, full-page sizes and political advertising settings on the earnings account apply to all of the publisher's sites and ad units, unless a site or ad unit has a setting of its own. Earnings accounts are also called publishers, for example in [stats](stats.md) (`earningsAccountId`) and in the [targeting object](../targeting-object.md) (`publisherTarget`).

```http
GET https://api.adnuntius.com/api/v1/earningsaccounts?context=<networkId>
```

Requests are authenticated as described in [API Requests](../api-requests.md). Creating earnings accounts needs a role with the **Manage Business** permission. Marketplace publisher admins can update the earnings accounts of their own publisher teams; see [Who can change which fields](#who-can-change-which-fields). See [Earnings Accounts](../../admin-ui/inventory/earnings-accounts.md) for how earnings accounts work in the user interface.

## Calls

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/v1/earningsaccounts` | List earnings accounts |
| `GET` | `/api/v1/earningsaccounts/{id}` | Get one earnings account |
| `HEAD` | `/api/v1/earningsaccounts/{id}` | Check whether an earnings account exists. Returns `200 OK` or `404 Not Found`. |
| `POST` | `/api/v1/earningsaccounts/{id}` | Create or update one earnings account |
| `POST` | `/api/v1/earningsaccounts` | Create or update several earnings accounts, sent as a JSON array |
| `GET` | `/api/v1/earningsaccounts/{id}/approvalnotifications` | List political ads waiting for the publisher's approval. See [Political ad approvals](#political-ad-approvals). |
| `POST` | `/api/v1/earningsaccounts/{id}/approvalnotifications/acknowledge` | Remove ads from that list |
| `POST` | `/api/v1/earningsaccounts/{id}/approve` | Approve or block political ads for the publisher |
| `POST` | `/api/v1/earningsaccounts/{id}/approvalhistory` | Get the publisher's approval decisions |

Earnings accounts can't be deleted. Set `objectState` to `HIDDEN` instead, as described in [Object State](../api-requests.md#object-state).

## Get and list

```http
GET https://api.adnuntius.com/api/v1/earningsaccounts/publisher_1?context=<networkId>
```

| Parameter | Value | Description |
| --- | --- | --- |
| `id` | IDs separated by `;` | Only return these earnings accounts. See [Vectorized Parameters](../api-requests.md#vectorized-parameters). |
| `team` | Team ID | Only earnings accounts that belong to this team |
| `ruleset` | Ruleset ID | Only earnings accounts that use this ruleset, in `siteRuleset` or in any of the ruleset lists. `siteRuleset` is accepted as another name for this parameter. |
| `blocklist` | Blocklist ID | Only earnings accounts that use this blocklist |

Use only one of `ruleset`, `blocklist` and `team` per request, and don't combine them with `id`. If you send more than one, `ruleset` is used before `blocklist`, `blocklist` before `team`, and `id` is ignored. If the team, ruleset or blocklist doesn't exist, you get an empty list.

Lists leave out `HIDDEN` earnings accounts unless you send `includeHidden=true`, and are paged as described in [Paging](../api-requests.md#paging). For sorting and filtering, see [API Filters](../api-filters.md).

{% hint style="info" %}
If you are on a Marketplace advertiser team as well as a publisher team, the list leaves out earnings accounts that you can only see through the advertiser team. Getting a single earnings account by its ID is not affected.
{% endhint %}

## Create and update

`POST` to `/api/v1/earningsaccounts/{id}` creates the earnings account if no earnings account has that ID, and updates it otherwise. The ID is whatever you put in the path, for example `publisher_1`. Fields you leave out are not changed, and list fields such as `labels` and the ruleset lists are replaced as a whole. See [Updating fields](../api-requests.md#updating-fields).

```http
POST https://api.adnuntius.com/api/v1/earningsaccounts/publisher_1?context=<networkId>
```

```json
{
  "name": "Example Media",
  "description": "Regional news sites",
  "labels": ["Norway"],
  "externalReference": "CUST-10442",
  "team": { "id": "team_1" },
  "address": {
    "addressLine1": "Storgata 1",
    "city": "Oslo",
    "postCode": "0155",
    "country": "NO"
  },
  "revenueShare": 70,
  "currency": "NOK",
  "siteRuleset": { "id": "ruleset_1" },
  "politicalAdvertising": "REQUIRES_APPROVAL"
}
```

To create or update several earnings accounts at once, post a JSON array to `/api/v1/earningsaccounts`. Each object must then include its `id`. All of them are saved, or none are if one fails.

References such as `team` and `siteRuleset` can be sent as an object with an `id`, as above, or as the ID on its own (`"team": "team_1"`). Send `null` to remove a single reference.

### General

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | String | Yes | Your ID for the earnings account. Set it in the path, or in each object when you post an array. |
| `name` | String | Yes, on create | Name of the publisher |
| `description` | String | | Free-text description |
| `externalReference` | String | | Your own reference for the publisher, for example its customer number in your invoicing system |
| `labels` | Array of String | | Labels for searching and reporting |
| `objectState` | `ACTIVE`, `INACTIVE`, `HIDDEN` | | Defaults to `ACTIVE`. See [Object State](../api-requests.md#object-state). |
| `team` | Reference | | The team the earnings account belongs to. Must be a standard team or a Marketplace publisher team. |
| `currency` | String | | ISO 4217 currency code, such as `NOK`. Bid amounts in ad responses for the publisher's ad units are converted to this currency, unless the ad request asks for a currency of its own. |
| `timeZone` | String | | IANA time zone ID, such as `Europe/Oslo` |

`name`, `description` and `externalReference` are not cleared by `null`. To clear `description` or `externalReference`, send an empty string.

### Address and transparency details

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `address` | Object | | Postal address with the string fields `addressLine1`, `addressLine2`, `city`, `state`, `postCode` and `country`. When you send `address`, all six parts are replaced, so parts you leave out are cleared. |
| `legalName` | String | | The publisher's registered company name |
| `vatId` | String | | The publisher's company registration or VAT number |
| `email` | String | | Email address for contacting the publisher |
| `privacyPolicyUrl` | String | | Link to the publisher's privacy policy. Must use `http` or `https`, or have no scheme. |
| `consentRevocationUrl` | String | | Link where a visitor can withdraw consent to tracking, if the privacy policy doesn't cover this. Must use `http` or `https`, or have no scheme. |

The address and these details are shown on the transparency notice of political ads on the publisher's inventory.

### Revenue share

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `revenueShare` | Number | | The publisher's share, as a percentage from `0` to `100`, of the cost of the impressions, clicks and other events on its ad units. It is reported as `revenueShare` in [publishing stats](stats.md#fields-per-stats-type). |
| `directDealRevenueShare` | Number | | Percentage from `0` to `100` used instead of `revenueShare` for direct deals: line items that have a deal ID and use a Marketplace Product. With no value or `0`, `revenueShare` is used for direct deals too. |

{% hint style="info" %}
The revenue share is stored with each event when it happens, so a change applies from then on and does not change stats already recorded. While the earnings account is not `ACTIVE`, no revenue share is recorded for its sites.
{% endhint %}

### Inventory settings

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `siteRuleset` | Reference | | The `INVENTORY` [ruleset](rulesets.md) for the publisher. See [Floor-price rulesets](#floor-price-rulesets). |
| `targetingRulesets` | Array of Reference | | `TARGETING` rulesets for the publisher |
| `sizeRulesets` | Array of Reference | | `SIZE` rulesets for the publisher |
| `layoutRulesets` | Array of Reference | | `LAYOUT` rulesets for the publisher |
| `blocklist` | Reference | | A [blocklist](../../admin-ui/inventory/blocklists.md) for the publisher's inventory. It is used for an ad unit only when neither the ad unit nor its site has a blocklist. |
| `fullPageSizes` | Object | | Screen sizes for full-page ad units on the publisher's sites. See [Full-page sizes](#full-page-sizes). |

### Political ads

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `politicalAdvertising` | `ALLOWED`, `BLOCKED`, `REQUIRES_APPROVAL` | | Whether political ads can show on the publisher's sites. See [Political advertising](#political-advertising). |
| `politicalAdTargetingTcfCustomPurpose` | Integer | | Number, from `1` to `10`, of the TCF custom purpose that your consent management platform uses for consent to political ad targeting. See [Political advertising](#political-advertising). |
| `contactUsers` | Array of Reference | | Users who get an email when political ads are waiting for the publisher's approval. If the earnings account has a `team`, each user must have Marketplace publisher access in that team. |

### Marketplace team filter

These fields are only used on Marketplace networks. On other networks, values you send are ignored.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `filterTeamsType` | `INCLUDES`, `EXCLUDES`, `NONE` | | Which teams have access to the publisher, and to those of its sites whose `filterTeamsType` is `INHERITED`. `INCLUDES`: only the teams in `filterTeams`, besides the publisher's own team. `EXCLUDES`: every team except those in `filterTeams`. Defaults to `NONE`, no filter. |
| `filterTeams` | Array of Reference | | The teams that `filterTeamsType` includes or excludes |

### Who can change which fields

Users with the **Manage Business** permission can create earnings accounts and set every field above.

Marketplace publisher admins, for the whole network or for a team, can update earnings accounts that belong to one of their Marketplace publisher teams:

* They can't create earnings accounts, and can't update earnings accounts of other teams. Both are rejected with `403 Forbidden`.
* Values they send for `objectState`, `team`, `revenueShare`, `directDealRevenueShare`, `fullPageSizes`, `filterTeamsType` and `filterTeams` are ignored.
* On Marketplace networks they can change the rulesets, `blocklist` and `politicalAdTargetingTcfCustomPurpose`. On other networks, values they send for these fields are ignored too.

### Validation

The earnings account is rejected and not saved if:

| Field | Reason |
| --- | --- |
| `name` | Missing or empty |
| `revenueShare`, `directDealRevenueShare` | Below `0` or above `100` |
| `privacyPolicyUrl`, `consentRevocationUrl` | Uses a scheme other than `http` or `https`, such as `javascript:` |
| `team` | Not a standard team or a Marketplace publisher team |
| `team` | On a Marketplace network: you set or change the team while some of the publisher's sites have a different owner team. The error lists those sites. |
| `contactUsers` | A user doesn't have Marketplace publisher access in the earnings account's `team` |
| `fullPageSizes` | A width or height is negative |
| `filterTeamsType` | `filterTeams` is not empty while `filterTeamsType` is `NONE`, or you change `filterTeamsType` to `NONE` while active sites inherit the filter |

The earnings account is saved with a [validation warning](../api-requests.md#validation-warnings) if:

* `objectState` is not `ACTIVE`.
* Its `team` is not active.

## Floor-price rulesets

Rulesets set floor prices across inventory. You create them at [/rulesets](rulesets.md) and apply them to the publisher with `siteRuleset` (one `INVENTORY` ruleset) and the three ruleset lists (any number of `TARGETING`, `SIZE` and `LAYOUT` rulesets). Rulesets on the earnings account cover every site and ad unit of the publisher.

```bash
curl -X POST \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{ "siteRuleset": { "id": "ruleset_1" } }' \
  "https://api.adnuntius.com/api/v1/earningsaccounts/publisher_1?context=<networkId>"
```

The ruleset lists are replaced by whatever you post, so include every ruleset you want the publisher to keep:

```bash
curl -X POST \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{ "targetingRulesets": [ { "id": "ruleset_2" }, { "id": "ruleset_3" } ] }' \
  "https://api.adnuntius.com/api/v1/earningsaccounts/publisher_1?context=<networkId>"
```

To remove a ruleset, post the list without it. Post an empty list to remove all of them, or `"siteRuleset": null` to remove the inventory ruleset:

```bash
curl -X POST \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{ "targetingRulesets": [], "siteRuleset": null }' \
  "https://api.adnuntius.com/api/v1/earningsaccounts/publisher_1?context=<networkId>"
```

How the publisher's rulesets combine with those on its sites and ad units:

* The base floor price comes from the ad unit's own `floorPrice`, or else from the first inventory ruleset found on the ad unit, its site or the publisher, in that order. The publisher's `siteRuleset` therefore sets the base floor price only for ad units where neither the ad unit nor its site has an inventory ruleset.
* Advertiser floor prices in inventory rulesets are combined from all three levels. Where two levels have a floor price for the same advertiser, the ad unit's wins over the site's, and the site's over the publisher's.
* Targeting, size and layout rulesets are combined from all three levels in the same way: where two levels have a floor price for the same targeting type, size or layout, the more specific level wins.

See [/rulesets](rulesets.md) for the ruleset types and fields.

## Full-page sizes

`fullPageSizes` gives the screen sizes used by full-page ad units (ad units with `isFullPage` set to `true`, see [/adunits](adunits.md)) on the publisher's sites. The ad server uses the size as the size of the ad unit when it picks and renders full-page creatives.

```json
{
  "fullPageSizes": {
    "DESKTOP": "1920x1080",
    "MOBILE": "1080x1920",
    "MOBILE_TOP_SCROLL": "1080x1600"
  }
}
```

Each key is a size type, and each value is `"<width>x<height>"` in pixels. The keys are `DESKTOP`, `MOBILE`, `TOP_SCROLL`, `MOBILE_TOP_SCROLL`, `MID_SCROLL`, `MOBILE_MID_SCROLL`, `DOUBLE_FULLSCREEN` and `MOBILE_DOUBLE_FULLSCREEN`. When you send `fullPageSizes`, the whole object is replaced.

For each of the ad unit's `fullPageFormats`, the ad server uses the first of these keys that has a size. An ad unit with no full-page formats is treated as `UNSPECIFIED`.

| Ad unit format | Mobile and tablet visitors | Other visitors |
| --- | --- | --- |
| `UNSPECIFIED` | `MOBILE`, `DESKTOP` | `DESKTOP` |
| `TOP_SCROLL` | `MOBILE_TOP_SCROLL`, `TOP_SCROLL`, `MOBILE`, `DESKTOP` | `TOP_SCROLL`, `DESKTOP` |
| `MID_SCROLL` | `MOBILE_MID_SCROLL`, `MID_SCROLL`, `MOBILE`, `DESKTOP` | `MID_SCROLL`, `DESKTOP` |
| `DOUBLE_FULLSCREEN` | `MOBILE_DOUBLE_FULLSCREEN`, `DOUBLE_FULLSCREEN`, `MOBILE`, `DESKTOP` | `DOUBLE_FULLSCREEN`, `DESKTOP` |

A full-page ad unit gets a validation warning if its publisher has no full-page sizes.

## Political advertising

`politicalAdvertising` decides whether political line items can deliver on the publisher's sites:

| Value | Description |
| --- | --- |
| `ALLOWED` | Political ads can show |
| `REQUIRES_APPROVAL` | Political ads show only after the publisher has approved them. See [Political ad approvals](#political-ad-approvals). |
| `BLOCKED` | Political ads never show |

For each site, the more restrictive of the publisher's and the site's setting applies, and an ad unit's own setting is checked as well. If none of them is set, political ads can show.

`politicalAdTargetingTcfCustomPurpose` names the TCF custom purpose that stands for consent to political ad targeting. When a political ad is shown on the publisher's inventory to a visitor who has not consented to that purpose, or when the field is not set, the ad server sets no cookies in the response and doesn't apply frequency capping to political line items.

## Political ad approvals

When political ads need approval, the publisher approves or blocks them with these calls. A decision recorded here applies to all of the publisher's sites and ad units. The calls need a role with the **Manage Publishing** permission, or Marketplace publisher access.

### Ads waiting for approval

When the ad server would have shown a political ad that the publisher hasn't approved, the creative is added to the publisher's list of ads waiting for approval, and the users in `contactUsers` get an email. If `contactUsers` is empty, the publisher admins of the earnings account's team get the email instead.

```http
GET https://api.adnuntius.com/api/v1/earningsaccounts/publisher_1/approvalnotifications?context=<networkId>
```

```json
{
  "needsApproval": [
    {
      "creative": { "id": "creative_1", "name": "Election banner", "url": "/api/v1/creatives/creative_1" },
      "lineItem": { "id": "lineitem_1", "name": "Election campaign", "url": "/api/v1/lineitems/lineitem_1" },
      "order": { "id": "order_1", "name": "Election 2026", "url": "/api/v1/orders/order_1" },
      "advertiser": { "id": "advertiser_1", "name": "Example Party", "url": "/api/v1/advertisers/advertiser_1" },
      "team": { "id": "team_2", "name": "Example Party team", "url": "/api/v1/teams/team_2" }
    }
  ]
}
```

A creative leaves the list while its line item can't deliver, for example while it is paused, and comes back when it can. To remove creatives from the list without deciding on them, acknowledge them:

```http
POST https://api.adnuntius.com/api/v1/earningsaccounts/publisher_1/approvalnotifications/acknowledge?context=<networkId>
```

```json
{
  "creatives": ["creative_1"]
}
```

### Approve or block

```http
POST https://api.adnuntius.com/api/v1/earningsaccounts/publisher_1/approve?context=<networkId>
```

```json
{
  "creative": "creative_1",
  "approval": "APPROVED"
}
```

| Field | Value | Description |
| --- | --- | --- |
| `creative`, `lineItem`, `order`, `advertiser`, `approvedTeam` | ID | What the decision applies to: one creative, or every creative of a line item, order, advertiser or advertising team. Send one of them. If you send more than one, the first in this order is used: `approvedTeam`, `advertiser`, `order`, `lineItem`, `creative`. |
| `approval` | `APPROVED`, `BLOCKED`, `PENDING` | The decision. `PENDING` withdraws an earlier decision. |

The request is rejected with `400 Bad Request` if `approval` or the object is missing. Approving or blocking also removes the affected creatives from the list of ads waiting for approval.

### Approval history

```http
POST https://api.adnuntius.com/api/v1/earningsaccounts/publisher_1/approvalhistory?context=<networkId>&pageSize=50&page=1
```

Send an empty object (`{}`) as the body to get every decision for the publisher. To get only the decisions that affect one object, send its ID as `creative`, `lineItem`, `order`, `advertiser` or `team`, for example `{ "lineItem": "lineitem_1" }`. This includes decisions on the objects above and below it, such as its order, advertiser and creatives.

| Parameter | Value | Description |
| --- | --- | --- |
| `page` | Integer | Page number, starting at `1` |
| `pageSize` | Integer | Number of decisions per page |
| `approvalLevel` | `ADVERTISER`, `TEAM`, `ORDER`, `LINE_ITEM`, `CREATIVE` | Only decisions made at this level |

The newest decision comes first:

```json
{
  "results": [
    {
      "time": "2026-05-04T09:30:00Z",
      "user": { "id": "user_1", "name": "Jane Doe", "url": "/api/v1/users/user_1" },
      "approval": "APPROVED",
      "creative": { "id": "creative_1", "name": "Election banner", "url": "/api/v1/creatives/creative_1" }
    }
  ],
  "totalCount": 1
}
```

Each entry has the object the decision was made for (`creative`, `lineItem`, `order`, `advertiser` or `team`), the decision, who made it and when.

## Response

`GET` and `POST` return the earnings account with references expanded and the read-only fields added. Fields without a value are left out.

```json
{
  "id": "publisher_1",
  "createUser": {
    "id": "user_1",
    "name": "Jane Doe",
    "objectState": "ACTIVE",
    "url": "/api/v1/users/user_1"
  },
  "createTime": "2026-03-02T10:15:00Z",
  "updateUser": {
    "id": "user_1",
    "name": "Jane Doe",
    "objectState": "ACTIVE",
    "url": "/api/v1/users/user_1"
  },
  "updateTime": "2026-03-02T10:15:00Z",
  "objectState": "ACTIVE",
  "validationWarnings": [],
  "network": {
    "id": "<networkId>",
    "name": "Example Network",
    "objectState": "ACTIVE",
    "url": "/api/v1/networks/<networkId>"
  },
  "name": "Example Media",
  "description": "Regional news sites",
  "labels": ["Norway"],
  "externalReference": "CUST-10442",
  "address": {
    "addressLine1": "Storgata 1",
    "city": "Oslo",
    "postCode": "0155",
    "country": "NO"
  },
  "revenueShare": 70.0,
  "team": {
    "id": "team_1",
    "name": "Example Media team",
    "objectState": "ACTIVE",
    "url": "/api/v1/teams/team_1",
    "type": "STANDARD"
  },
  "siteRuleset": {
    "id": "ruleset_1",
    "name": "Base floor",
    "objectState": "ACTIVE",
    "url": "/api/v1/rulesets/ruleset_1"
  },
  "targetingRulesets": [],
  "sizeRulesets": [],
  "layoutRulesets": [],
  "currency": "NOK",
  "countries": ["NO"],
  "politicalAdvertising": "REQUIRES_APPROVAL",
  "url": "/api/v1/earningsaccounts/publisher_1"
}
```

### Read-only fields

| Field | Type | Description |
| --- | --- | --- |
| `id` | String | The earnings account's ID. You choose it when you create the earnings account. |
| `url` | String | API path of the earnings account |
| `network` | Reference | The network the earnings account belongs to |
| `countries` | Array of String | Two-letter ISO country codes of the publisher's sites, for the sites that have a country |
| `validationWarnings` | Array of Object | See [Validation Warnings](../api-requests.md#validation-warnings) |
| `createUser`, `updateUser` | Reference | Who created and last updated the earnings account |
| `createTime`, `updateTime` | Date (ISO-8601) | When the earnings account was created and last updated |
