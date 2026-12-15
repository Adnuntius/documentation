# /teams

A team groups users and the objects they work on. Users get a role in a team (see [/users](users.md) and [/roles](roles.md)), and objects such as orders, advertisers, sites and earnings accounts belong to teams, so the team decides which objects its members can reach. The team's `type` decides what kind of team it is, for example a Marketplace advertiser team or a self-service team.

```http
GET https://api.adnuntius.com/api/v1/teams?context=<networkId>
```

Requests are authenticated as described in [API Requests](../api-requests.md). For how to set up teams in the user interface, see [Teams](../../admin-ui/users/users-teams-and-roles-1.md).

## Calls

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/v1/teams` | List teams |
| `GET` | `/api/v1/teams/{id}` | Get one team |
| `HEAD` | `/api/v1/teams/{id}` | Check that a team exists. Returns `200` or `404`. |
| `POST` | `/api/v1/teams/{id}` | Create or update one team |
| `POST` | `/api/v1/teams` | Create or update several teams in one request |

## How teams are used

A team has no list of members or objects of its own. The link is set on the other object:

* **Users** get a role in the team in their `userRoles`. See [/users](users.md) and [/roles](roles.md).
* **Orders** belong to one team (`team`). An order can't serve without an active team. See [/orders](orders.md).
* **Advertisers** have an `ownerTeam` and other `teams`. See [/advertisers](advertisers.md).
* **Sites** list the teams that can use them in `teams`, and **earnings accounts** belong to a `team`. See [/sites](sites.md) and [/earningsaccounts](earningsaccounts.md).
* **Site groups** list their `teams` and can have an `ownerTeam`. See [/sitegroups](sitegroups.md).

To give a team access to a site, update the site, not the team.

## Team types

| `type` | Description |
| --- | --- |
| `STANDARD` | A regular team. Used when you don't send a `type`. |
| `AX_ADVERTISER` | Marketplace advertiser (buyer) team |
| `AX_PUBLISHER` | Marketplace publisher (seller) team |
| `CREATIVE_AGENCY` | Marketplace creative agency team, which makes creatives and creative sets for advertisers |
| `SUI` | Adnuntius Self-Service team. Only on networks with self-service. |
| `CONTROLLER` | Political advertising: controller team |
| `SPONSOR` | Political advertising: sponsor team |

The type is set when the team is created and can't be changed afterwards. It decides:

* which team permissions can be used in roles for the team. See [Permissions](roles.md#permissions).
* the `source` of the team's orders: `MARKETPLACE` for `AX_ADVERTISER`, `AX_PUBLISHER` and `CREATIVE_AGENCY`, `SELF_SERVICE` for `SUI`, and `DIRECT` for the other types.
* which fee fields the team can have. See [Fees](#fees).

## Get and list

```http
GET https://api.adnuntius.com/api/v1/teams?context=<networkId>&teamTypes=AX_ADVERTISER;AX_PUBLISHER
```

| Parameter | Value | Description |
| --- | --- | --- |
| `id` | IDs separated by `;` | Only return these teams |
| `teamTypes` | Team types separated by `;` | Only return teams of these types. Unknown values are ignored. |
| `minimal` | Boolean | Return a short form of each team: `id`, `name`, `description`, `objectState`, `network`, `type` and `url`. Defaults to `false`. |

Use either `id` or `teamTypes`, not both.

The list is paged and leaves out `HIDDEN` teams unless you send `includeHidden=true`. See [API Requests](../api-requests.md) for paging and the other common parameters, and [API Filters](../api-filters.md) for filtering.

## Create and update

To create or update a team you need one of these permissions in your network role: **Manage System** (Adnuntius Advertising), **Data Admin** (Adnuntius Data) or **Political Admin** (political advertising). Users with only the political **Controller** permission can create `SPONSOR` teams. Any other type from them is rejected with `403 Forbidden` (`error.api.invalid.team.type`).

`POST` to `/api/v1/teams/{id}` creates the team if no team has that ID, and updates it otherwise. The `id` is the identifier you choose for the team. It can be up to 100 characters and can't contain whitespace, slashes, backslashes, ampersands or question marks.

```http
POST https://api.adnuntius.com/api/v1/teams/team_1?context=<networkId>
```

```json
{
  "name": "Sales Norway",
  "description": "Direct campaigns sold in Norway",
  "labels": ["norway"],
  "externalReference": "CRM-1001",
  "defaultCurrency": "NOK",
  "country": "NO",
  "timeZone": "Europe/Oslo"
}
```

To create or update several teams at once, post an array to `/api/v1/teams`. Each object must then include its `id`. All of them are saved, or none are if one fails. If the array has more than one object, the saved teams are returned in `results`; an array with a single object returns that team on its own.

Fields you leave out are not changed. `labels`, `supplementaryFees`, `layoutFees` and `targetingTypeTechFees` are replaced as a whole. `data` is merged instead; see the table below. Send `null` to remove `defaultCurrency`, `country`, `timeZone`, `reportAdUrl` or `defaultTargeting`. See [Updating fields](../api-requests.md#updating-fields).

### General

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | String | Yes | Name of the team. Can't be empty. |
| `description` | String | No | Free-text description |
| `type` | `STANDARD`, `AX_ADVERTISER`, `AX_PUBLISHER`, `CREATIVE_AGENCY`, `SUI`, `CONTROLLER`, `SPONSOR` | No | Defaults to `STANDARD`. Can only be set when the team is created. See [Team types](#team-types). |
| `objectState` | `ACTIVE`, `INACTIVE`, `HIDDEN` | No | Defaults to `ACTIVE`. A team that is not `ACTIVE` gets a validation warning, and its orders can't serve. See [Object State](../api-requests.md#object-state). |
| `labels` | Array of String | No | Labels for searching and filtering |
| `externalReference` | String | No | Your reference for the team, for example its ID in another system |
| `data` | Object | No | Your own key-value pairs, with string values. The keys you send are added or replaced, a key sent with the value `null` is removed, and keys you leave out are kept. |

### Defaults for campaigns

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `defaultCurrency` | String, e.g. `NOK` | No | The team's currency. Used as the billing currency of creative tag line items in the team's orders when the team's creative tag fee doesn't decide it. See `billingCurrency` on [/lineitems](lineitems.md). |
| `country` | String, e.g. `NO` | No | Country code for the team. You can filter line items on it with `teamCountry` on [/lineitems](lineitems.md). |
| `timeZone` | String, e.g. `Europe/Oslo` | No | The team's time zone, as an IANA time zone ID |
| `defaultTargeting` | Object | No | A [targeting object](../targeting-object.md). When a new line item is created through the API in one of the team's orders, this targeting is added to the line item's targeting. Use `skipTeamBasedTargeting` or `skipTeamBasedTargetingType` on [/lineitems](lineitems.md) to leave it out. |
| `reportAdUrl` | String (URL) | No | A URL where end users can report ads from this team. An identifier for the ad is added to the end of the URL, so it should end with a query string such as `?ad=`. Must be a valid URL. Without a `?` the team gets a validation warning. |

### Fees

Fees are only used on Marketplace advertiser (`AX_ADVERTISER`) and creative agency (`CREATIVE_AGENCY`) teams, with one exception: `techFeeCpm` can also be set on self-service (`SUI`) teams. Fee fields sent for other team types are ignored without an error.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `supplementaryFees` | Array of Fee | No | Fees added to `bidSpecification.supplementaryFees` of line items in the team's orders. A fee without a `name` is not used and gives the team a validation warning. `defaultAdvertisingFees` is accepted as another name. |
| `layoutFees` | Array of Object | No | Fees for creatives that use a given layout. Each entry has a `layout` (Reference) and a `fee` (Fee). If the creative's advertiser has its own fee for the layout, the advertiser's fee is used instead. Entries without a layout or a fee are dropped, and each layout can appear only once. `defaultLayoutFees` is accepted as another name. |
| `techFeeCpm` | Fee | No | The tech fee for line items in the team's orders. It appears as `bidSpecification.cpmTechFee` on the line item. Only network admins can change it. |
| `creativeTagTechFeeCpm` | Fee | No | The tech fee for creative tag line items and creative sets, used instead of `techFeeCpm`. Must be `MONETARY` or `MULTI_CURRENCY_MONETARY`. Only network admins can change it. See [/creativesets](creativesets.md). |
| `targetingTypeTechFees` | Object | No | Fees per targeting type, keyed by the type, such as `KEYWORD` or `SEMANTIC_CATEGORY`. When a line item in the team's orders uses that type of targeting, the fee is added to its `bidSpecification.audienceFees`. Creatives on these line items can't use these targeting types: that targeting is removed from the creative when it is saved. Only network admins can change it. |

"Network admins" means users with the **Manage System** permission. Values that others send for these fields are ignored without an error.

Each fee is an object:

| Fee field | Type | Description |
| --- | --- | --- |
| `type` | `MONETARY`, `PERCENTAGE`, `MULTI_CURRENCY_MONETARY` | Required. How the fee is given. |
| `monetary` | Money | The fee, for `MONETARY`. Can't be negative, and the currency must be one the network supports. |
| `percentage` | Number | The fee as a percentage from 0 to 100, for `PERCENTAGE` |
| `multiCurrencyMonetaryAmounts` | Array of Money | One amount per currency, for `MULTI_CURRENCY_MONETARY`. Each currency can appear only once, amounts can't be negative, and the currencies must be ones the network supports. |
| `name` | String | Name of the fee |

A Marketplace advertiser team with fees:

```json
{
  "name": "Example Agency",
  "type": "AX_ADVERTISER",
  "defaultCurrency": "NOK",
  "supplementaryFees": [
    { "type": "PERCENTAGE", "name": "Agency fee", "percentage": 10.0 }
  ],
  "layoutFees": [
    {
      "layout": { "id": "layout_1" },
      "fee": {
        "type": "MULTI_CURRENCY_MONETARY",
        "multiCurrencyMonetaryAmounts": [
          { "currency": "NOK", "amount": 5 },
          { "currency": "SEK", "amount": 5 }
        ]
      }
    }
  ]
}
```

### Marketplace agent booking

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `agentBooking` | Boolean | No | Whether the team's buyers can let an AI agent book campaigns for the team, on a network that allows agent booking. Only for `AX_ADVERTISER` teams, and only network admins can change it. Defaults to `false`. |

### Political advertising teams

When you create a `SPONSOR` team, your user is added to the new team with the network's political team role that has no permissions.

### Read-only fields

| Field | Type | Description |
| --- | --- | --- |
| `network` | Reference | The network the team belongs to |
| `validationWarnings` | Array of Object | Problems with the team. See [Validation](#validation). |
| `createUser`, `updateUser` | Reference | Who created and last updated the team |
| `createTime`, `updateTime` | Date | When the team was created and last updated |
| `url` | String | API path of the team |

## Validation

These problems reject the request with a validation error:

| Problem | Error code |
| --- | --- |
| `name` is empty | `validation.error.non.empty` |
| `type` is changed on an existing team | `validation.error.team.type.immutable` |
| `type` is `SUI` on a network without self-service, or `AX_ADVERTISER` or `AX_PUBLISHER` on a network without Adnuntius Advertising | `validation.error.team.type.invalid` |
| `layoutFees` has more than one fee for the same layout | `validation.error.team.layout.fee.duplicate` |
| A fee has a type that is not allowed for the field, such as a `PERCENTAGE` `creativeTagTechFeeCpm` | `validation.error.fee.type.not.allowed` |
| A `MULTI_CURRENCY_MONETARY` fee has the same currency twice | `validation.error.fee.multi.currency.duplicate.currency` |
| `reportAdUrl` is not a valid URL | `validation.error.invalid.url` |

A saved team can have these validation warnings:

| Warning | Error code |
| --- | --- |
| The team is not `ACTIVE` | `validation.warning.team.not.active` |
| A fee in `supplementaryFees` has no `name` | `validation.warning.team.supplementary.fee.name` |
| `reportAdUrl` has no query string | `validation.warning.team.report.ad.url` |

See [Validation Errors](../api-requests.md#validation-errors) and [Validation Warnings](../api-requests.md#validation-warnings).

## Response

`GET` and `POST` return the team with the read-only fields added. `supplementaryFees`, `layoutFees`, `targetingTypeTechFees`, `data`, `type` and `agentBooking` are always included. The other optional fields are left out when they have no value. References such as `layout` and `network` come back with `name`, `objectState` and `url` added.

```json
{
  "id": "team_2",
  "createUser": { "id": "user_1", "name": "Network admin", "objectState": "ACTIVE", "url": "/api/v1/users/user_1" },
  "createTime": "2026-03-02T10:15:00Z",
  "updateUser": { "id": "user_1", "name": "Network admin", "objectState": "ACTIVE", "url": "/api/v1/users/user_1" },
  "updateTime": "2026-03-02T10:15:00Z",
  "objectState": "ACTIVE",
  "validationWarnings": [],
  "network": { "id": "<networkId>", "name": "Example network", "objectState": "ACTIVE", "url": "/api/v1/networks/<networkId>" },
  "name": "Example Agency",
  "labels": [],
  "type": "AX_ADVERTISER",
  "techFeeCpm": { "type": "PERCENTAGE", "percentage": 15.0 },
  "supplementaryFees": [
    { "type": "PERCENTAGE", "name": "Agency fee", "percentage": 10.0 }
  ],
  "layoutFees": [
    {
      "layout": { "id": "layout_1", "name": "Video", "objectState": "ACTIVE", "url": "/api/v1/layouts/layout_1" },
      "fee": {
        "type": "MULTI_CURRENCY_MONETARY",
        "multiCurrencyMonetaryAmounts": [
          { "currency": "NOK", "amount": 5 },
          { "currency": "SEK", "amount": 5 }
        ]
      }
    }
  ],
  "targetingTypeTechFees": {
    "KEYWORD": {
      "type": "MULTI_CURRENCY_MONETARY",
      "multiCurrencyMonetaryAmounts": [
        { "currency": "NOK", "amount": 2 }
      ]
    }
  },
  "defaultCurrency": "NOK",
  "data": {},
  "agentBooking": false,
  "url": "/api/v1/teams/team_2"
}
```
