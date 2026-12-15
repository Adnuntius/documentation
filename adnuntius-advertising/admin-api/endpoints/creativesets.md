# /creativesets

A creative set is a group of creatives that is served through creative tags instead of through a line item. Each creative set belongs to a folio (`/api/v1/folios`), which ties it to an advertiser and a team. Creatives join a creative set through their own `creativeSet` field. See [Creatives in a creative set](#creatives-in-a-creative-set).

```http
GET https://api.adnuntius.com/api/v1/creativesets?context=<networkId>
```

Requests are authenticated as described in [API Requests](../api-requests.md). To create, update or copy creative sets, you need a role that can manage advertising, or Marketplace advertiser access.

## Calls

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/v1/creativesets` | List creative sets |
| `GET` | `/api/v1/creativesets/{id}` | Get one creative set |
| `HEAD` | `/api/v1/creativesets/{id}` | Check whether a creative set exists |
| `POST` | `/api/v1/creativesets/{id}` | Create or update one creative set |
| `POST` | `/api/v1/creativesets` | Create or update several creative sets, sent as a JSON array |
| `POST` | `/api/v1/creativesets/{id}/copy` | Copy a creative set, with or without its creatives. See [Copy](#copy). |
| `GET` | `/api/v1/creativesets/info/{id}` | Get the folio and advertiser of a creative set. See [Folio and advertiser](#folio-and-advertiser). |

Creative sets can't be deleted. Set `objectState` to `HIDDEN` instead, as described in [Object State](../api-requests.md#object-state).

## Get and list

```http
GET https://api.adnuntius.com/api/v1/creativesets/creativeset_1?context=<networkId>
```

| Parameter | Value | Description |
| --- | --- | --- |
| `folio` | Folio ID | Only return creative sets in this folio |
| `advertiser` | Advertiser ID | Only return creative sets in folios that belong to this advertiser |
| `id` | IDs separated by `;` | Only return these creative sets. See [Vectorized Parameters](../api-requests.md#vectorized-parameters). |
| `includeHidden` | Boolean | Also list creative sets whose `objectState` is `HIDDEN`. Defaults to `false`. |

Use only one of `folio`, `advertiser` and `id`. If you send `folio`, the other two are ignored, and if you send `advertiser`, `id` is ignored. If the folio or advertiser doesn't exist, the list is empty.

Lists are paged as described in [Paging](../api-requests.md#paging). For sorting and filtering, see [API Filters](../api-filters.md).

## Create and update

`POST` to `/api/v1/creativesets/{id}` creates the creative set if no creative set has that ID, and updates it otherwise. The ID is whatever you put in the path, for example `creativeset_1`. Fields you leave out are not changed, and `labels` is replaced as a whole. See [Updating fields](../api-requests.md#updating-fields).

```http
POST https://api.adnuntius.com/api/v1/creativesets/creativeset_1?context=<networkId>
```

```json
{
  "name": "Spring campaign creatives",
  "folio": "folio_1",
  "startDate": "2026-03-01T00:00:00Z",
  "endDate": "2026-05-31T23:59:59Z",
  "userState": "APPROVED",
  "billingCurrency": "NOK",
  "labels": ["spring-2026"]
}
```

When you send several creative sets as an array to `POST /api/v1/creativesets`, each one must have an `id`. They are saved in a single transaction: if one fails, none are saved.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | String | Yes | Name of the creative set. Can't be empty. |
| `folio` | Reference | No | The folio the creative set belongs to. You can send the ID as a plain string, as in the example. Send `null` to remove it. On some networks the folio is needed for serving and can't be changed once set. See [When a creative set serves](#when-a-creative-set-serves). |
| `startDate` | Date (ISO-8601) | No | When the creative set starts serving. Leave it out for no start date, or send `null` to remove it. See [Dates](../api-requests.md#dates). |
| `endDate` | Date (ISO-8601) | No | When the creative set stops serving. Leave it out for no end date, or send `null` to remove it. |
| `userState` | `APPROVED`, `INCOMPLETE`, `PAUSED` | No | Defaults to `APPROVED`. Only an `APPROVED` creative set serves. Use `INCOMPLETE` while you are setting it up and `PAUSED` to stop it. |
| `billingCurrency` | String | No | Currency code, such as `NOK`. Decides which currency the creative tag fee is charged in. See [Billing currency](#billing-currency). |
| `labels` | Array of String | No | Labels for searching and filtering |
| `objectState` | `ACTIVE`, `INACTIVE`, `HIDDEN` | No | Defaults to `ACTIVE`. Only an `ACTIVE` creative set serves. If you have Marketplace advertiser or publisher access, `HIDDEN` is ignored. |

Creative sets have no targeting of their own. To target, set `targeting` on the individual creatives, as described in [Targeting Object](../targeting-object.md).

### Billing currency

When the creative set's folio belongs to a team, `billingCurrency` is set from that team's creative tag fee:

* If the team's fee is in exactly one currency, `billingCurrency` is always set to that currency, whatever you send.
* If you leave `billingCurrency` out and the team has no creative tag fee, it is set to the network's default currency.
* If you leave `billingCurrency` out and the team's fee has several currencies, it stays empty. On networks that require a folio (see below), this gives the creative set a validation warning until you set one of the team's currencies.

### Read-only fields

| Field | Type | Description |
| --- | --- | --- |
| `id` | String | The creative set ID |
| `network` | Reference | The network the creative set belongs to |
| `creativeTagTechFeeCpm` | Object | The CPM fee for impressions served from the creative set. It appears as `creativeTagFee` in [stats](stats.md). It is taken from the folio's team each time the creative set is saved, as long as the creative set is new, is `INCOMPLETE`, or has no start date or a start date in the future. After that it keeps its value. Has `type` (`MONETARY`, `PERCENTAGE` or `MULTI_CURRENCY_MONETARY`), `name`, and the amount in `monetary`, `percentage` or `multiCurrencyMonetaryAmounts`. Left out when there is no fee. |
| `recentlyRequested` | Boolean | Set by the system. Tracks whether the creative set has been requested recently. |
| `validationWarnings` | Array of Object | Problems that stop the creative set from serving. See [Validation Warnings](../api-requests.md#validation-warnings) and [When a creative set serves](#when-a-creative-set-serves). |
| `createUser`, `updateUser` | Reference | Who created and last updated the creative set |
| `createTime`, `updateTime` | Date | When the creative set was created and last updated |
| `url` | String | API path of the creative set |

## Response

The response is the saved creative set. `folio` and `network` come back as objects, and the read-only fields are added. A new creative set has a validation warning until it has at least one creative:

```json
{
  "id": "creativeset_1",
  "network": { "id": "<networkId>" },
  "name": "Spring campaign creatives",
  "folio": { "id": "folio_1", "name": "Spring campaign" },
  "startDate": "2026-03-01T00:00:00Z",
  "endDate": "2026-05-31T23:59:59Z",
  "userState": "APPROVED",
  "billingCurrency": "NOK",
  "labels": ["spring-2026"],
  "objectState": "ACTIVE",
  "validationWarnings": [
    {
      "type": "ValidationWarningMessage",
      "code": "validation.warning.creative_set.no.creatives",
      "text": "The creative set requires at least one creative",
      "preventsAdServing": true
    }
  ],
  "createUser": { "id": "user_1" },
  "createTime": "2026-02-20T09:30:00Z",
  "url": "/api/v1/creativesets/creativeset_1"
}
```

When you post an array with one creative set, you get that creative set back. With several, you get them in `results`.

## When a creative set serves

These problems are rejected with a validation error, and the creative set is not saved:

* `name` is empty.
* On Marketplace networks, and on networks that require an advertiser on every order: `folio` is changed or removed after it has been set.

Other problems are saved, but give the creative set a validation warning. A creative set with any validation warning doesn't serve. You get a warning when:

* `objectState` is not `ACTIVE`.
* `userState` is not `APPROVED`.
* The creative set has no creatives, or none of its creatives can serve.
* On Marketplace networks, and on networks that require an advertiser on every order:
  * `folio` is missing, or the folio is not `ACTIVE` or has validation warnings of its own.
  * The folio's team has a creative tag fee and `billingCurrency` is not one of the fee's currencies.

A creative set without warnings serves between `startDate` and `endDate`. Only its creatives that are `ACTIVE` and `APPROVED` are served.

## Creatives in a creative set

To add a creative to a creative set, set the creative's `creativeSet` field to the creative set ID. To list the creatives in a creative set, use:

```http
GET https://api.adnuntius.com/api/v1/creatives?context=<networkId>&creativeSet=creativeset_1
```

See [/creatives](creatives.md) for the creative fields.

## Copy

```http
POST https://api.adnuntius.com/api/v1/creativesets/creativeset_1/copy?context=<networkId>&creativeSetId=creativeset_2&folioId=folio_2
```

Creates a new creative set from an existing one. The request has no body. The response is the new creative set.

| Parameter | Value | Description |
| --- | --- | --- |
| `creativeSetId` | String | ID of the copy. A random ID is generated if you leave it out. The ID must not already be in use. |
| `folioId` | Folio ID | Folio for the copy. Defaults to the folio of the original. |
| `name` | String | Name of the copy. Defaults to the name of the original. |
| `copyCreatives` | Boolean | Also copy the creatives. Defaults to `true`. |
| `clearAdvertiser` | Boolean | Only used when the copy's folio has no advertiser. `true` removes the advertiser from the copied creatives, `false` keeps it. Defaults to `false`. |
| `userState` | `APPROVED`, `INCOMPLETE`, `PAUSED` | User state of the copy. Overrides the rules below. |
| `objectState` | `ACTIVE`, `INACTIVE`, `HIDDEN` | Object state of the copy |

The copy has the same fields as the original, with these exceptions:

* If the original's `endDate` has passed, the copy gets `userState` `INCOMPLETE`.
* Otherwise, if the original's `startDate` has passed, the copy's `startDate` is set to the time of the copy.
* `creativeTagTechFeeCpm` and `billingCurrency` are set from the team of the copy's folio, as for a new creative set.

Copied creatives get new random IDs. If the copy's folio has an advertiser, the copied creatives get that advertiser. Hidden creatives are not copied.

## Folio and advertiser

```http
GET https://api.adnuntius.com/api/v1/creativesets/info/creativeset_1?context=<networkId>
```

Returns the creative set's folio and the folio's advertiser as full objects, in `folio` and `advertiser`. If the creative set has no folio, or the folio has no advertiser, that field is left out.

## Stats

To get stats for creative sets, use [/stats](stats.md) with `creativeSetId`, or group by `CREATIVE_SET`.
