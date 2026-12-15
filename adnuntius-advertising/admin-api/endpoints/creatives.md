# /creatives

A creative is the ad itself. It uses a layout and fills in the layout's components (images, text, URLs and so on) through `layoutParameters`. A creative belongs to a [line item](lineitems.md) or to a [creative set](creativesets.md), and can have its own targeting on top of the line item's. Images and other files are uploaded as [assets](assets.md) of the creative.

```http
GET https://api.adnuntius.com/api/v1/creatives?context=<networkId>
```

Requests are authenticated as described in [API Requests](../api-requests.md). Creating, updating and copying creatives needs a role that can manage advertising, which includes Marketplace advertiser roles. Self-service advertisers can create and update creatives, but can't copy them.

## Calls

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/v1/creatives` | List creatives |
| `GET` | `/api/v1/creatives/{id}` | Get one creative |
| `HEAD` | `/api/v1/creatives/{id}` | Check whether a creative exists |
| `POST` | `/api/v1/creatives/{id}` | Create or update one creative |
| `POST` | `/api/v1/creatives` | Create or update several creatives, sent as a JSON array |
| `POST` | `/api/v1/creatives/{id}/copy` | Copy a creative and its assets. See [Copy a creative](#copy-a-creative). |
| `GET` | `/api/v1/creatives/info/{id}` | Get a creative together with its line item, order, team and advertiser. See [Creative info](#creative-info). |
| `GET` | `/api/v1/creatives/info` | The same for several creatives |

Creatives can't be deleted. Set `objectState` to `HIDDEN` instead, as described in [Object State](../api-requests.md#object-state).

## Get and list

```http
GET https://api.adnuntius.com/api/v1/creatives?context=<networkId>&lineItem=lineitem_1
```

| Parameter | Value | Description |
| --- | --- | --- |
| `lineItem` | Line item ID | Only creatives in this line item |
| `order` | Order ID | Only creatives in the line items of this order |
| `advertiser` | Advertiser ID | Only creatives for this advertiser: creatives with this `advertiser`, creatives in line items of the advertiser's orders, and creatives in creative sets of the advertiser's folios |
| `creativeSet` | Creative set ID | Only creatives in this creative set |
| `folio` | Folio ID | Only creatives in the creative sets of this folio |
| `layout` | Layout ID | Only creatives that use this layout |
| `externalDemandSource` | External demand source ID | Only creatives for this external demand source |
| `externalAdUnit` | External ad unit ID | Only creatives that list this external ad unit in `externalAdUnits` |
| `targeting` | A targeting type, for example `KEYWORD`, `NAMED_LOCATION` or `USER_SEGMENT` | Only creatives that use this type of targeting, either in `targeting` or through their `targetingPackage` |
| `id` | IDs separated by `;` | Only these creatives. See [Vectorized Parameters](../api-requests.md#vectorized-parameters). |
| `network` | Up to 20 network IDs separated by `;` | Also include creatives from these networks, in addition to the network in `context`. Sorting and paging apply to the combined list. You only get creatives you have access to in each network. |
| `concise` | Boolean | Leave out `layoutParameters`, `constraintsToAssets`, `constraintsToText` and `renderedHtml`, and return a shorter form of `targeting`. Defaults to `false`. |
| `minimal` | Boolean | Return only `id`, `name`, `description`, `objectState`, `network`, `type`, `dimensionType`, `width` and `height`. Defaults to `false`. |
| `orderBy` | Field name, for example `name` | Sort by this field |
| `orderByDirection` | `ASCENDING`, `DESCENDING` | Sort direction. Defaults to `ASCENDING`. |
| `includeHidden` | Boolean | Also list creatives whose `objectState` is `HIDDEN`. Defaults to `false`. |

Only one of the filters from `lineItem` to `externalAdUnit` is used per request, in the order listed. If the object you filter by doesn't exist, you get an empty list. `id` and `network` only apply when none of those filters is given.

Lists are paged as described in [Paging](../api-requests.md#paging). For more filtering, see [API Filters](../api-filters.md).

## Create and update

`POST` to `/api/v1/creatives/{id}` creates the creative if no creative has that ID, and updates it otherwise. The ID is whatever you put in the path, for example `creative_1`, and must be unique within the network. Fields you leave out are not changed. See [Updating fields](../api-requests.md#updating-fields).

A creative with images or other files is usually set up in three steps:

1. Create the creative with its line item, layout, size and any text or URL values.
2. Upload each file as an asset of the creative with `POST /api/v1/assets/{creativeId}/{assetId}`. See [/assets](assets.md).
3. Update the creative's `layoutParameters` so that each asset component points to its asset ID.

Step 1:

```http
POST https://api.adnuntius.com/api/v1/creatives/creative_1?context=<networkId>
```

```json
{
  "name": "Autumn sale 980x300",
  "lineItem": "lineitem_1",
  "layout": "layout_1",
  "width": 980,
  "height": 300,
  "layoutParameters": {
    "destination": "https://www.example.com/autumn-sale",
    "headline": "Autumn sale"
  }
}
```

Step 3, after uploading `asset_1`:

```json
{
  "layoutParameters": {
    "destination": "https://www.example.com/autumn-sale",
    "headline": "Autumn sale",
    "image": "asset_1"
  }
}
```

The keys in `layoutParameters` are the component tags of the layout you use. `destination`, `headline` and `image` are only examples. See [Layout parameters](#layout-parameters).

Only `name` is required for the creative to be saved. A creative that is missing something it needs to serve, such as a layout, a valid size or a mandatory layout component, is saved with validation warnings and is not served. See [Validation Warnings](../api-requests.md#validation-warnings).

{% hint style="warning" %}
If you fetch a creative and post the whole object back, remove `constraintsToAssets`, `constraintsToText` and `constraintsToUrls` first. When any of these deprecated fields is in the request, they are used instead of `layoutParameters`, and your changes to `layoutParameters` are ignored.
{% endhint %}

### General

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | String | Yes | Name of the creative. Can't be empty. |
| `description` | String | No | Free-text description |
| `labels` | Array of String | No | Labels for searching and filtering |
| `objectState` | `ACTIVE`, `INACTIVE`, `HIDDEN` | No | Defaults to `ACTIVE`. Users with a Marketplace advertiser or publisher role can't set `HIDDEN`; the value is ignored. |
| `userState` | `NOT_READY`, `REQUIRES_REVIEW`, `APPROVED`, `REJECTED`, `PAUSED` | No | Defaults to `APPROVED`. A creative that is not `APPROVED` gets a validation warning and is not served. |
| `rejectedReason` | `ADULT_CONTENT`, `BLANK_CONTENT`, `MALFORMED_CLICK_THROUGH`, `DRUG_RELATED_CONTENT`, `WEAPON_RELATED_CONTENT`, `ABUSIVE_CONTENT`, `HATE_SPEECH_CONTENT`, `LANDING_PAGE_REJECTED`, `OFFENSIVE_CONTENT`, `UNACCEPTABLE_VISUAL_EFFECTS`, `DECEPTIVE_CONTENT`, `GAMBLING_CONTENT`, `PROHIBITED_ELECTION_RELATED_CONTENT`, `SHOCKING_CONTENT`, `MALWARE_CONTENT`, `POOR_QUALITY` | When `userState` is `REJECTED` | Why the creative was rejected. Cleared automatically when `userState` is anything other than `REJECTED`. |

### Relations

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `lineItem` | Reference | No | The line item the creative belongs to. Can't be changed once it is set. |
| `creativeSet` | Reference | No | The creative set the creative belongs to. A creative can't have both a `lineItem` and a `creativeSet`. See [/creativesets](creativesets.md#creatives-in-a-creative-set). |
| `advertiser` | Reference | No | The advertiser of the creative. On networks that require an advertiser, such as Marketplace networks, it is filled in from the line item's order or the creative set's folio when you leave it out. A different advertiser than the order's or folio's gives a validation warning. |
| `layout` | Reference | No | The layout that renders the creative. A creative without a layout gets a validation warning. |

A creative with neither a line item nor a creative set gets a validation warning.

You can send a reference as an ID string, such as `"lineitem_1"`, or as an object, such as `{"id": "lineitem_1"}`.

### Content

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `layoutParameters` | Object | No | Values for the layout's components, keyed by component tag. See [Layout parameters](#layout-parameters). |
| `impressionTrackingUrls` | Array of String | No | Third-party URLs called when the creative is shown. Up to 3; more gives a validation warning. URLs that are invalid or not recognised also give warnings. |
| `copyrightStatus` | `UNSPECIFIED`, `ADVERTISER_CONFIRMED`, `ADVERTISER_UNCONFIRMED` | No | Whether the advertiser has confirmed that they hold the rights to the content. Defaults to `UNSPECIFIED`. |
| `verifiedSafe` | Boolean | No | Set to `true` to confirm that the creative contains no unsafe code. This matters when the layout can't be confirmed safe on its own: creatives that are not safe are left out when ads are delivered in limited mode, which creative tags for other ad servers use. |

### Size and rendering

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `dimensionType` | `FIXED`, `FIXED_WIDTH`, `FIXED_HEIGHT`, `FLEXIBLE` | No | How the size is defined. Defaults to `FIXED`. See the table below. |
| `width` | Integer | No | Width in pixels |
| `height` | Integer | No | Height in pixels |
| `renderOption` | `DIV`, `IFRAME`, `SANDBOXED_IFRAME` | No | How the creative is placed on the page. When set, it takes priority over the render option of the layout and the site. |

A size that doesn't match `dimensionType` gives a validation warning:

| `dimensionType` | `width` | `height` |
| --- | --- | --- |
| `FIXED` | Greater than 0 | Greater than 0 |
| `FIXED_WIDTH` | Greater than 0 | 0 or left out |
| `FIXED_HEIGHT` | 0 or left out | Greater than 0 |
| `FLEXIBLE` | 0 or left out | 0 or left out |

### Targeting and bidding

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `targeting` | Object | No | Targeting for this creative, on top of the line item's targeting. See [Targeting object](../targeting-object.md). |
| `targetingPackage` | Reference | No | A saved targeting package to use instead of `targeting`. You can't use both. Responses contain the whole targeting package, not only a reference. |
| `sponsorshipPercentage` | Number | No | Share of voice for this creative within its line item, as a percentage greater than 0 and up to 100. Other values give a validation warning. |
| `cpm` | Money | No | A CPM bid for this creative. When the creative is chosen, this bid is used instead of the line item's bid. Use a currency the line item bids in. Validation warnings are added if the currency differs, if the line item uses dynamic bidding, or if the bid is below the product's minimum CPM or the creative's format fee. |

`targeting` is replaced as a whole when you send it, with one exception: site, ad unit and publisher targets that you don't have access to are kept. Third-party audience targeting is not available on creatives and is removed when you save. Targeting types that your team charges a targeting fee for are removed as well.

### External creatives

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | `INTERNAL`, `EXTERNAL` | No | Defaults to `INTERNAL`. `EXTERNAL` is a creative that represents demand from an external demand source, such as a header bidding partner. |
| `externalDemandSource` | Reference | No | The external demand source. An `EXTERNAL` creative without one gets a validation warning. |
| `externalAdUnits` | Array of Reference | No | The external ad units the creative is limited to |

### Deprecated fields

| Field | Type | Description |
| --- | --- | --- |
| `constraintsToAssets` | Object | Deprecated. The asset values of `layoutParameters`, keyed by component tag. |
| `constraintsToText` | Object | Deprecated. The text values of `layoutParameters`. |
| `constraintsToUrls` | Object | Deprecated. The URL values of `layoutParameters`. |

These fields are still returned, but use `layoutParameters` when you send data. See the warning under [Create and update](#create-and-update).

### Read-only fields

| Field | Type | Description |
| --- | --- | --- |
| `id` | String | The creative ID |
| `network` | Reference | The network the creative belongs to |
| `source` | `DIRECT`, `MARKETPLACE`, `SELF_SERVICE` | Taken from the line item. `DIRECT` when the creative has no line item. |
| `thirdPartyContent` | Object | For layouts with a third-party component: the tag from `layoutParameters` (`originalContent`), the tag as it is served (`modifiedContent`), the detected tag format (`handlerType`) and the detected click URL (`destinationUrl`) |
| `renderedHtml` | String | HTML preview of the creative, rendered from the layout and assets. Empty for third-party layouts. |
| `assetHtmlUrls` | Object | For HTML5 creatives: the URLs of the files in the HTML asset, keyed by asset ID |
| `creativeFormatFee` | Object | The fee for using this layout, taken from the team's or advertiser's settings |
| `deliveryStatus` | `UNDELIVERED`, `HAS_RENDERED` | Changes to `HAS_RENDERED` once the creative has rendered impressions |
| `lineItemCode` | String | A short code for the creative's line item. Only present when the creative has a line item. |
| `validationWarnings` | Array of Object | Problems that stop the creative from serving. See [Validation Warnings](../api-requests.md#validation-warnings). |
| `createUser`, `updateUser` | Reference | Who created and last updated the creative |
| `createTime`, `updateTime` | Date | When the creative was created and last updated |
| `url` | String | API path of the creative |

### Saving several creatives

`POST` a JSON array to `/api/v1/creatives` to create or update several creatives at once. Every object needs an `id`. All creatives are saved in one transaction: if one fails, none are saved. If the array holds one creative, the response is that creative. Otherwise the saved creatives are returned in `results`.

### Limits and restrictions

* A line item can have at most 150 active, approved creatives. Saving one more approved creative fails with a validation error.
* Self-service advertisers, and Marketplace advertisers on some Marketplace Products, can only add creatives or change their content while the line item is `PROPOSED`. Switching `userState` between `APPROVED` and `PAUSED` is always allowed.

{% hint style="info" %}
**Political ads.** On networks with political advertising, a creative that uses a political layout can't have its layout, size, line item, `layoutParameters` or `targeting` changed once it has delivered (`deliveryStatus` is `HAS_RENDERED`). A creative with a political video (VAST) layout must belong to a line item that has an election.
{% endhint %}

## Layout parameters

`layoutParameters` holds a value for each component of the creative's layout, keyed by the component's tag. You find the tags in the layout's `layoutComponents`. What you send depends on the component type:

| Component | Value |
| --- | --- |
| Asset | The ID of an asset uploaded to this creative, as a string (`"asset_1"`) or an object (`{"id": "asset_1"}`). An asset that belongs to another creative gives a validation warning. |
| Text | A string. The layout sets the minimum and maximum length. Each value can be at most 600,000 characters, and all text values together at most 1,200,000. |
| URL | A URL, or a `mailto:` or `tel:` link. Invalid URLs and URLs on a blocked domain give validation warnings. |
| Choice | One of the options defined in the component |
| Third party | For layouts with a third-party component, put the third-party tag under the key `thirdParty`. The tag is then analysed and shown in `thirdPartyContent`. |

When you update `layoutParameters`:

* The map you send replaces the stored one, so include every value you want to keep.
* A key sent with the value `null`, or a URL or choice sent as an empty string, removes that value.
* Keys that don't match a component of the layout are dropped.
* A mandatory component without a value gives a validation warning.

In responses, asset values come back as objects with the asset's `id`, its API `url` and, for assets with text content, `content`:

```json
{
  "layoutParameters": {
    "destination": "https://www.example.com/autumn-sale",
    "headline": "Autumn sale",
    "image": {
      "id": "asset_1",
      "url": "/api/v1/assets/creative_1/asset_1"
    }
  }
}
```

## Response

The response is the saved creative. References come back as objects with `id`, `name` and `url`, and the read-only fields are added:

```json
{
  "id": "creative_1",
  "network": { "id": "<networkId>", "name": "Example network", "url": "/api/v1/networks/<networkId>" },
  "name": "Autumn sale 980x300",
  "objectState": "ACTIVE",
  "userState": "APPROVED",
  "lineItem": { "id": "lineitem_1", "name": "Autumn sale", "url": "/api/v1/lineitems/lineitem_1" },
  "lineItemCode": "b7k2m",
  "layout": { "id": "layout_1", "name": "Image", "url": "/api/v1/layouts/layout_1" },
  "dimensionType": "FIXED",
  "width": 980,
  "height": 300,
  "type": "INTERNAL",
  "source": "DIRECT",
  "copyrightStatus": "UNSPECIFIED",
  "deliveryStatus": "UNDELIVERED",
  "layoutParameters": {
    "destination": "https://www.example.com/autumn-sale",
    "headline": "Autumn sale",
    "image": { "id": "asset_1", "url": "/api/v1/assets/creative_1/asset_1" }
  },
  "constraintsToAssets": {
    "image": { "id": "asset_1", "url": "/api/v1/assets/creative_1/asset_1" }
  },
  "constraintsToText": { "headline": "Autumn sale" },
  "constraintsToUrls": { "destination": "https://www.example.com/autumn-sale" },
  "impressionTrackingUrls": [],
  "thirdPartyContent": {},
  "validationWarnings": [],
  "createUser": { "id": "user_1", "name": "Example User", "url": "/api/v1/users/user_1" },
  "createTime": "2026-10-01T08:00:00Z",
  "updateUser": { "id": "user_1", "name": "Example User", "url": "/api/v1/users/user_1" },
  "updateTime": "2026-10-01T08:05:00Z",
  "url": "/api/v1/creatives/creative_1"
}
```

`targeting`, `renderedHtml` and fields without a value are left out of this example.

## Copy a creative

`POST /api/v1/creatives/{id}/copy` creates a new creative from an existing one. The assets are copied too, and the copy's `layoutParameters` point to the new assets. The copy starts with `deliveryStatus` `UNDELIVERED`, and its format fee is worked out again.

```http
POST https://api.adnuntius.com/api/v1/creatives/creative_1/copy?context=<networkId>&lineItemId=lineitem_2&creativeId=creative_2
```

The request has no body. All options are query parameters:

| Parameter | Value | Description |
| --- | --- | --- |
| `lineItemId` | Line item ID | Put the copy in this line item. Defaults to the original's line item. |
| `creativeSetId` | Creative set ID | Put the copy in this creative set. If you give only `creativeSetId`, the copy has no line item. |
| `creativeId` | String | ID of the copy. Defaults to a generated ID. |
| `name` | String | Name of the copy. Defaults to the original's name. |
| `userState` | `NOT_READY`, `REQUIRES_REVIEW`, `APPROVED`, `REJECTED`, `PAUSED` | `userState` of the copy. Defaults to the original's. |
| `objectState` | `ACTIVE`, `INACTIVE`, `HIDDEN` | `objectState` of the copy. Defaults to the original's. |
| `dimensions` | `<width>x<height>`, for example `300x250` | New size for the copy. A width or height of 0 keeps the original's value. |
| `clearAdvertiser` | Boolean | Remove the advertiser from the copy |

When you copy into a line item or creative set, the copy's `advertiser` is set to the advertiser of that line item's order or that creative set's folio, if it has one.

The response is the new creative.

## Creative info

`GET /api/v1/creatives/info/{id}` returns a creative together with the objects above it, so you don't need separate calls for the line item, order and advertiser.

```http
GET https://api.adnuntius.com/api/v1/creatives/info/creative_1?context=<networkId>&concise=true
```

```json
{
  "creative": {
    "id": "creative_1",
    "name": "Autumn sale 980x300"
  },
  "lineItem": { "id": "lineitem_1", "name": "Autumn sale", "url": "/api/v1/lineitems/lineitem_1" },
  "order": { "id": "order_1", "name": "Autumn campaign", "url": "/api/v1/orders/order_1" },
  "team": { "id": "team_1", "name": "Sales team", "url": "/api/v1/teams/team_1" },
  "advertiser": { "id": "advertiser_1", "name": "Example Advertiser", "url": "/api/v1/advertisers/advertiser_1" },
  "bidType": "CPM"
}
```

The creative is shortened in this example.

| Key | Description |
| --- | --- |
| `creative` | The creative, in the same format as a normal `GET`. `concise=true` gives the concise format. |
| `lineItem`, `order`, `team`, `advertiser` | The creative's line item and the order, team and advertiser above it. Left out when the creative has no line item. |
| `bidType` | How the line item bids: `CPM`, `CPC` or `CPA` |

`GET /api/v1/creatives/info?id=creative_1;creative_2` returns the same for several creatives, in `results`.

## Marketplace networks

* Users on a Marketplace publisher team can't list creatives through their publisher team. When they get a creative from a buyer's campaign by ID, the response is in most cases limited to `id`, `name`, `description`, `objectState`, `network`, `userState`, `source`, `lineItem`, `layout`, `layoutParameters`, `width`, `height`, `dimensionType`, `renderOption`, `sponsorshipPercentage`, `validationWarnings`, `createUser`, `createTime`, `updateUser` and `updateTime`.
* Users with a Marketplace advertiser or publisher role can't hide creatives. See `objectState` under [General](#general).
* Marketplace advertisers may be limited in which creatives they can add or change. See [Limits and restrictions](#limits-and-restrictions).
