# /advertisers

An advertiser is the client that buys advertising. It sits at the top of the advertising structure: orders belong to an advertiser, line items belong to orders, and creatives belong to line items. The advertiser also holds the client's contact and legal details, including the details needed for political advertising. See [Advertisers](../../admin-ui/advertising/advertisers.md) for how advertisers work in the user interface.

```http
GET https://api.adnuntius.com/api/v1/advertisers?context=<networkId>
```

Requests are authenticated as described in [API Requests](../api-requests.md). To create or update advertisers you need a role with the **Manage business** or **Marketplace Advertiser Admin** permission.

## Calls

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/v1/advertisers` | List advertisers |
| `GET` | `/api/v1/advertisers/{id}` | Get one advertiser |
| `HEAD` | `/api/v1/advertisers/{id}` | Check whether an advertiser exists. Returns `200 OK` or `404 Not Found`. |
| `POST` | `/api/v1/advertisers/{id}` | Create or update one advertiser |
| `POST` | `/api/v1/advertisers` | Create or update several advertisers, sent as a JSON array |
| `POST` | `/api/v1/advertisers/emailinvite/{id}` | Email someone a link to fill in the advertiser's details. See [Invite an editor](#invite-an-editor). |
| `POST` | `/api/v1/advertisers/emailinvitepoliticalentity/{id}` | Invite a political organisation to fill in the details, or withdraw that invite. See [Invite a political organisation](#invite-a-political-organisation). |
| `GET` | `/api/v1/advertisers/emailinvitepoliticalentity/{id}` | Show the active political organisation invite |

Advertisers can't be deleted. Set `objectState` to `HIDDEN` instead, as described in [Object State](../api-requests.md#object-state).

## Get and list

```http
GET https://api.adnuntius.com/api/v1/advertisers/advertiser_1?context=<networkId>
```

| Parameter | Value | Description |
| --- | --- | --- |
| `id` | IDs separated by `;` | Only return these advertisers. See [Vectorized Parameters](../api-requests.md#vectorized-parameters). |
| `network` | Network IDs separated by `;` | Also return advertisers from these networks, on top of the one in `context`. At most 20. You only get advertisers you have access to in each network, and an unknown network ID returns `404 Not Found`. Sorting and paging apply to the combined list. |
| `includeHidden` | Boolean | Also list advertisers whose `objectState` is `HIDDEN`. Defaults to `false`. |

Lists are paged as described in [Paging](../api-requests.md#paging). For sorting and filtering, see [API Filters](../api-filters.md).

{% hint style="info" %}
On Marketplace networks, advertisers you can only see through Marketplace publisher access are not included when you list advertisers. If all your teams are Marketplace publisher teams, an advertiser you fetch by ID contains only `id`, `name`, `description`, `objectState`, `network`, `ownerTeam`, `category`, `validationWarnings`, `url` and the create and update fields.
{% endhint %}

## Create and update

`POST` to `/api/v1/advertisers/{id}` creates the advertiser if no advertiser has that ID, and updates it otherwise. The ID is whatever you put in the path, for example `advertiser_1`. Fields you leave out are not changed, and collections such as `labels`, `teams` and `politicalBudgets` are replaced as a whole. See [Updating fields](../api-requests.md#updating-fields).

```http
POST https://api.adnuntius.com/api/v1/advertisers/advertiser_1?context=<networkId>
```

```json
{
  "name": "Example Motors",
  "description": "Car dealer, eastern region",
  "ownerTeam": { "id": "team_1" },
  "externalReference": "CRM-1042",
  "category": "IAB_1",
  "v1Category": "IAB2",
  "labels": ["key-account"],
  "contact": "Kari Nordmann",
  "email": "contact@example.com",
  "phone": "+47 00 00 00 00",
  "advertiserUrl": "https://www.example.com",
  "address": {
    "addressLine1": "Example Street 1",
    "postCode": "0150",
    "city": "Oslo",
    "country": "NO"
  }
}
```

To save several advertisers in one call, `POST` a JSON array to `/api/v1/advertisers`. Each advertiser in the array must have an `id`. The advertisers are saved together: if one of them is rejected, none are saved. With a single advertiser in the array you get that advertiser back; with more, you get them in `results`.

References such as `ownerTeam` can be sent as an object with an `id`, as in the example, or as a plain ID string. Some fields can only be changed with certain permissions. Fields you are not allowed to change are ignored without an error. See [Who can change which fields](#who-can-change-which-fields).

### General

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | String | Yes | The advertiser ID. Taken from the path when you post to `/api/v1/advertisers/{id}`; needed in each object when you post an array. |
| `name` | String | Yes | Name of the advertiser. Can't be empty. |
| `description` | String | No | Free-text description |
| `externalReference` | String | No | The advertiser's ID in another system, such as your CRM or invoicing system |
| `category` | IAB category, e.g. `IAB_1` | No | IAB content category of the advertiser, for example `IAB_1` (Automotive) or `IAB_1_4` (Auto Parts) |
| `v1Category` | IAB version 1 category, e.g. `IAB2` | No | Category from the older IAB version 1 taxonomy, for example `IAB2` (Automotive) or `IAB2_1` (Auto Parts) |
| `labels` | Array of String | No | Labels for searching, filtering and reporting |
| `objectState` | `ACTIVE`, `INACTIVE`, `HIDDEN` | No | Defaults to `ACTIVE`. Users on Marketplace teams can't hide advertisers: `HIDDEN` from them is ignored. |

### Contact and address

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `contact` | String | No | Name of the contact person. An empty string clears it. |
| `email` | String | No | Contact email address |
| `phone` | String | No | Contact phone number |
| `advertiserUrl` | String | No | The advertiser's website. Only `http` and `https` URLs are accepted; a value without a scheme is also allowed. |
| `address` | Object | No | Postal address, see below |

| `address` field | Type | Description |
| --- | --- | --- |
| `addressLine1` | String | First address line |
| `addressLine2` | String | Second address line |
| `city` | String | City |
| `state` | String | State or region |
| `postCode` | String | Postal code |
| `country` | String | Country, for example `NO` |

{% hint style="warning" %}
`address` is replaced as a whole. If you send an `address`, any address field you leave out is cleared.
{% endhint %}

### Teams and access

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `ownerTeam` | Reference | For Marketplace Advertiser Admins | The team that owns the advertiser. If your Marketplace Advertiser Admin permission is for some teams only, the owner team must be one of them. |
| `teams` | Array of Reference | No | Other teams with access to the advertiser |
| `viewOnlyTeams` | Array of Reference | No | Teams that can see the advertiser but not change it |
| `selfServiceUser` | Reference | No | The Adnuntius Self-Service user the advertiser belongs to. The user must be able to manage their own self-service advertising in the owner team. |

On networks that require advertiser teams, such as Marketplace networks, the team types are checked when you save:

* `ownerTeam` must be a team of type `STANDARD`, `AX_ADVERTISER` or `SUI`.
* `teams` must be of type `STANDARD` or `AX_ADVERTISER`.
* `viewOnlyTeams` must be of type `STANDARD`, `AX_ADVERTISER` or `CREATIVE_AGENCY`.

### Billing and fees

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `billingId` | String | No | Billing or customer number |
| `billingName` | String | No | First name of the billing contact |
| `billingSurname` | String | No | Surname of the billing contact |
| `billingEmail` | String | No | Email address for billing |
| `billingPhone` | String | No | Phone number for billing |
| `defaultCurrency` | String, e.g. `NOK` | No | Currency for the spend in `last24HourDeliveryStats` and `last7DayDeliveryStats` |
| `layoutFees` | Array of Object | No | Fees for creatives of this advertiser that use a given layout. For that layout, the advertiser's fee is used instead of the team's. See below. |

Each entry in `layoutFees` has a `layout` (Reference) and a `fee` (Object). Entries without a layout or a fee are dropped, and each layout can only appear once.

| `fee` field | Type | Description |
| --- | --- | --- |
| `type` | `MONETARY`, `PERCENTAGE`, `MULTI_CURRENCY_MONETARY` | Required. How the fee is given. |
| `monetary` | Money | The fee, for `MONETARY`. Can't be negative, and the currency must be one the network supports. |
| `percentage` | Number | The fee as a percentage from 0 to 100, for `PERCENTAGE` |
| `multiCurrencyMonetaryAmounts` | Array of Money | One amount per currency, for `MULTI_CURRENCY_MONETARY`. Each currency can appear only once. |
| `name` | String | Name of the fee |

### Read-only fields

| Field | Type | Description |
| --- | --- | --- |
| `network` | Reference | The network the advertiser belongs to |
| `validationWarnings` | Array of Object | Problems with the advertiser. See [Validation warnings](#validation-warnings). |
| `bidInLastDay`, `bidInLastWeek` | Boolean | Whether the advertiser has had delivery in the last 24 hours or 7 days. Updated periodically. |
| `last24HourDeliveryStats`, `last7DayDeliveryStats` | Object | Delivery in the last 24 hours or 7 days, with keys such as `impressionDelivery`, `renderedDelivery`, `viewableDelivery`, `clickDelivery`, `spendDelivery` (Money) and `ctr`. Updated periodically, and left out when there was no delivery. |
| `createUser`, `updateUser` | Reference | Who created and last updated the advertiser |
| `createTime`, `updateTime` | Date | When the advertiser was created and last updated |
| `url` | String | API path of the advertiser |

### Who can change which fields

| Fields | Who can change them |
| --- | --- |
| `teams`, `viewOnlyTeams`, `layoutFees` | Users with the Manage business permission |
| `ownerTeam`, `category`, `v1Category`, `labels`, `objectState`, `selfServiceUser` | Users with the Manage business or Marketplace Advertiser Admin permission |
| `name`, `description`, `externalReference`, `defaultCurrency` and the billing fields | The users above, and self-service users on their own advertiser |
| Contact, address and political fields | Everyone who can update the advertiser, including people who received an [editor invite](#invite-an-editor) |

## Political advertising

On networks with political advertising, the advertiser carries the sponsor details, budgets and other parties required for political ads. For what the regulation requires, see [POST /advertisers — Political Advertising](../../../other-useful-information/post-advertisers-political-advertising.md) and [Political advertising](../../../political-ads/political-advertising.md).

```json
{
  "type": "POLITICAL_PARTY",
  "legalName": "Example Party",
  "vatId": "999999999",
  "contact": "Kari Nordmann",
  "email": "contact@example.org",
  "advertiserUrl": "https://www.example.org",
  "address": {
    "addressLine1": "Example Street 1",
    "postCode": "0150",
    "city": "Oslo",
    "country": "NO"
  },
  "politicalBudgets": [
    {
      "election": { "id": "election_1" },
      "totalBudget": { "currency": "NOK", "amount": 200000 },
      "campaigns": {
        "Climate": { "currency": "NOK", "amount": 120000 },
        "Schools": { "currency": "NOK", "amount": 80000 }
      }
    }
  ],
  "entities": [
    {
      "type": "PAYING",
      "legalEntity": "CORPORATE_ENTITY_PRIVATE",
      "legalName": "Example Campaign Fund",
      "contactEmail": "fund@example.org",
      "url": "https://fund.example.org",
      "vatId": "888888888",
      "address": {
        "addressLine1": "Example Road 2",
        "postCode": "0151",
        "city": "Oslo",
        "country": "NO"
      }
    }
  ]
}
```

### Political fields

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | `CORPORATE_ENTITY_PUBLIC`, `CORPORATE_ENTITY_PRIVATE`, `POLITICAL_PARTY`, `INDIVIDUAL` | No | Legal form of the sponsor. Setting a `type` marks the advertiser as a political advertiser. |
| `legalName` | String | No | Registered legal name of the sponsor |
| `vatId` | String | No | VAT or company registration number |
| `politicalBudgets` | Array of Object | No | Budget per election, see below |
| `entities` | Array of Object | No | Other parties that control or pay for the advertising, if they are not the advertiser itself. See below. |
| `politicalCampaigns` | Array of Reference | No | Political campaigns from Adnuntius Political that the advertiser is linked to. Refer to each campaign by its `publicId`. When the advertiser is linked to campaigns, the political details are checked on the campaigns instead of `politicalBudgets` and `entities`. |

Each entry in `politicalBudgets`:

| Field | Type | Description |
| --- | --- | --- |
| `election` | Reference | The election. List elections with `GET /api/v1/elections`. |
| `totalBudget` | Money | Total budget for the election |
| `campaigns` | Object | Budget per topic. Each key is a topic name and each value is Money. Line items name the topic they belong to in `politicalCampaignTopic`. |

Each entry in `entities`:

| Field | Type | Description |
| --- | --- | --- |
| `type` | `CONTROLLING`, `PAYING` | The party's role. Each role can appear only once. |
| `legalEntity` | `CORPORATE_ENTITY_PUBLIC`, `CORPORATE_ENTITY_PRIVATE`, `POLITICAL_PARTY`, `INDIVIDUAL` | Legal form of the party |
| `legalName` | String | Registered legal name |
| `contactEmail` | String | Contact email address. Must be a valid email address. |
| `url` | String | Website. Only `http` and `https` URLs are accepted. |
| `vatId` | String | VAT or company registration number |
| `address` | Object | Address, with the same fields as the advertiser's `address` |

A save is rejected when:

* An entity has no `type`, or a `type` appears more than once.
* An entity's `contactEmail` is not a valid email address, or its `url` uses a scheme other than `http` or `https`.
* There is more than one budget for an election that has an election date.
* You remove or rename a topic that a line item still uses, if that line item is ready, running or has delivered, or that an active print line item uses.
* The advertiser is linked to two campaigns for the same election that has an election date, or a linked campaign is invalid.

## Validation warnings

An advertiser is saved even when details are missing, but it gets [validation warnings](../api-requests.md#validation-warnings). You get a warning when:

* The advertiser is not `ACTIVE`, or its owner team is not active.
* On networks that require advertiser teams, such as Marketplace networks, the advertiser has no owner team or the owner team has warnings.
* On Marketplace networks, the advertiser has no `advertiserUrl`. Advertisers created before 2 August 2026 are exempt.

On Marketplace networks and networks with political advertising, an advertiser with a `type` also needs:

* `contact`, `email`, `legalName` and `advertiserUrl`
* An `address` with `addressLine1` (at least 3 characters), `city`, `postCode` and `country`
* A `vatId`, unless `type` is `INDIVIDUAL`
* A political budget with at least one named topic whose amount is greater than zero

Each entry in `entities` needs `type`, `legalEntity`, `legalName`, `contactEmail`, `url` and `address`, and `vatId` unless `legalEntity` is `INDIVIDUAL`. If you set `politicalBudgets` or `entities` but no `type`, you get a warning that a political type is needed. Until the political details are complete, political line items for the advertiser also get validation warnings.

## Invite an editor

Send someone an email with a link where they can fill in the advertiser's contact, address, legal and political details without logging in to Adnuntius. This is the **Invite Editor** button in the user interface, see [Invite Editor](../../admin-ui/advertising/advertisers.md#invite-editor). The link works for 72 hours.

```http
POST https://api.adnuntius.com/api/v1/advertisers/emailinvite/advertiser_1?context=<networkId>
```

```json
{
  "name": "Kari Nordmann",
  "email": "kari@example.com",
  "subject": "Please complete your company details"
}
```

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | String | Yes | Name of the person you invite |
| `email` | String | Yes | Where the invite is sent. Must be a valid email address. |
| `subject` | String | No | Subject line of the email. A standard subject is used if you leave it out. |

You get `200 OK` with no body when the invite is sent. The call returns `400 Bad Request` if the email address or name is missing or invalid, if the advertiser has no `ownerTeam`, or if a political organisation invite is active for the advertiser. You need the Manage business or Marketplace Advertiser Admin permission. If your Marketplace Advertiser Admin permission is for some teams only, the advertiser must be owned by one of them.

## Invite a political organisation

If the sponsor is registered in Adnuntius Political, you can invite the organisation itself to fill in the advertiser's details. The invite email goes to the organisation's users who can edit it in Adnuntius Political, and the invite lasts 30 days.

```http
POST https://api.adnuntius.com/api/v1/advertisers/emailinvitepoliticalentity/advertiser_1?context=<networkId>
```

```json
{
  "idOfPoliticalEntity": "<publicId>",
  "subject": "Please complete your political advertiser details"
}
```

| Field | Type | Description |
| --- | --- | --- |
| `idOfPoliticalEntity` | String | The organisation's `publicId`. Public organisations are listed by `GET /api/v1/public/politicalentities`. |
| `subject` | String | Optional subject line of the email |
| `expiry` | Date | Send only this field, set to a time in the past, to withdraw the active invite |

The organisation must be an active sponsor or controller without validation warnings, and must have at least one user who can receive the invite. An advertiser can have only one active political organisation invite, and while it is active, [editor invites](#invite-an-editor) are refused. You get `200 OK` with no body on success and `400 Bad Request` with a message otherwise.

`GET /api/v1/advertisers/emailinvitepoliticalentity/{id}` shows the active invite:

```json
{
  "invitation": {
    "idOfPoliticalEntity": "<publicId>",
    "name": "Example Party",
    "expiry": "2026-12-04T10:00:00Z"
  }
}
```

If there is no active invite, `invitation` is left out.
