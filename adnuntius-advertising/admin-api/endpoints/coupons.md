# /coupons

Coupons give self-service advertisers a discount on their campaign payments. A coupon has a code that the advertiser enters when signing up or when creating a campaign, a discount (a fixed amount or a percentage), and rules for when it can be claimed and how long a claim lasts. Coupons can be limited to specific self-service [products](../../admin-ui/design/products.md). See [Coupons](../../admin-ui/design/coupons.md) for how they work in the user interface.

```http
GET https://api.adnuntius.com/api/v1/coupons?context=<networkId>
```

Requests are authenticated as described in [API Requests](../api-requests.md). Except for the [self-service lookups](#lookups-for-self-service-advertisers), every call on `/api/v1/coupons` needs a role with the **Manage System** permission.

## Calls

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/v1/coupons` | List coupons |
| `GET` | `/api/v1/coupons/{id}` | Get one coupon |
| `HEAD` | `/api/v1/coupons/{id}` | Check whether a coupon exists. Returns `200 OK` or `404 Not Found`. |
| `POST` | `/api/v1/coupons/{id}` | Create or update one coupon |
| `POST` | `/api/v1/coupons` | Create or update several coupons, sent as a JSON array |
| `GET` | `/api/v1/coupons/{id}/claimedcoupons` | List the claims advertisers have made on a coupon |
| `GET` | `/api/v1/coupons/signupcoupon` | Self-service: the sign-up coupon you have claimed |
| `GET` | `/api/v1/coupons/coupon/{code}/{productId}` | Self-service: look up a campaign coupon by code |
| `GET` | `/api/v1/coupons/coupon/{productId}` | Self-service: check whether a product has a campaign coupon |
| `GET` | `/api/v1/sui/coupon/{code}` | Before sign-up: check a sign-up code. No authentication needed. |

Coupons can't be deleted. Set `objectState` to `HIDDEN` instead, as described in [Object State](../api-requests.md#object-state).

## Get and list

```http
GET https://api.adnuntius.com/api/v1/coupons/coupon_1?context=<networkId>
```

| Parameter | Value | Description |
| --- | --- | --- |
| `id` | IDs separated by `;` | Only return these coupons. See [Vectorized Parameters](../api-requests.md#vectorized-parameters). |
| `includeHidden` | Boolean | Also list coupons whose `objectState` is `HIDDEN`. Defaults to `false`. |

Lists are paged as described in [Paging](../api-requests.md#paging). For sorting and filtering, see [API Filters](../api-filters.md).

## Create and update

`POST` to `/api/v1/coupons/{id}` creates the coupon if no coupon has that ID, and updates it otherwise. The ID is whatever you put in the path, for example `coupon_1`. Fields you leave out are not changed, and `products`, `labels` and `claimableAts` are replaced as a whole. See [Updating fields](../api-requests.md#updating-fields).

```http
POST https://api.adnuntius.com/api/v1/coupons/coupon_1?context=<networkId>
```

```json
{
  "name": "Spring welcome offer",
  "description": "500 off for new advertisers",
  "code": "SPRING26",
  "type": "MONETARY",
  "discountMonetary": {
    "currency": "NOK",
    "amount": 500
  },
  "products": [
    { "id": "product_1" },
    { "id": "product_2" }
  ],
  "labels": ["spring-2026"],
  "couponStatus": "PUBLISHED",
  "validFrom": "2026-03-01T00:00:00Z",
  "validTo": "2026-05-31T23:59:59Z",
  "claimableAts": ["SIGN_UP", "CAMPAIGN_CREATION"],
  "couponEndDateType": "EXPIRY",
  "expiry": "P30D",
  "oneTimeValidity": true
}
```

Only `name` is required for the coupon to be saved. Most other fields are needed before the coupon can be used, though. A coupon that is missing them is saved with validation warnings and can't be claimed. See [When a coupon can be used](#when-a-coupon-can-be-used).

To save several coupons in one call, `POST` a JSON array to `/api/v1/coupons`. Each coupon in the array must have an `id`. The coupons are saved together: if one of them is rejected, none are saved. With a single coupon in the array you get that coupon back; with more, you get them in `results`.

### General

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | String | Yes | Name of the coupon. Can't be empty. |
| `description` | String | No | Free-text description |
| `code` | String | No | The code advertisers enter. Must be unique within the network. Case is ignored, both in this check and when advertisers enter the code. |
| `labels` | Array of String | No | Labels for searching and filtering |
| `objectState` | `ACTIVE`, `INACTIVE`, `HIDDEN` | No | Defaults to `ACTIVE`. A coupon that is not `ACTIVE` can't be used. |

### Discount

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | `MONETARY`, `PERCENTAGE` | No | How the discount is calculated. Defaults to `PERCENTAGE`. |
| `discountMonetary` | Money | No | The amount taken off a payment. Used when `type` is `MONETARY`. Must be greater than zero and in the network's default currency. |
| `discountPercentage` | Number | No | The percentage taken off a payment, for example `20` for 20 %. Used when `type` is `PERCENTAGE`. Must be greater than zero. |
| `products` | Array of Reference | No | The self-service products the coupon can be used on. Empty means all products. You can also send plain ID strings, such as `["product_1"]`. Unknown product IDs are rejected. |

### Availability

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `couponStatus` | `PENDING`, `PUBLISHED`, `STOPPED` | No | Defaults to `PENDING`. Only `PUBLISHED` coupons can be claimed. |
| `validFrom` | Date | No | Start of the period in which advertisers can claim the coupon |
| `validTo` | Date | No | End of that period. Must be after `validFrom`. |
| `claimableAts` | Array of `SIGN_UP`, `CAMPAIGN_CREATION` | No | Where advertisers can enter the code: when they sign up (`SIGN_UP`), when they create a campaign (`CAMPAIGN_CREATION`), or both |

### After a coupon is claimed

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `couponEndDateType` | `EXPIRY`, `VALID_TO`, `GREATEST_OF_EXPIRY_OR_VALID_TO` | No | When an advertiser's claim stops working. Defaults to `EXPIRY`. See the table below. |
| `expiry` | String (ISO-8601 period) | No | How long a claim lasts after it is activated, in days, weeks, months or years, for example `P30D`, `P2W` or `P1M`. Needed unless `couponEndDateType` is `VALID_TO`. |
| `oneTimeValidity` | Boolean | No | Defaults to `true`, which means each advertiser can use the discount on one payment only. With `false`, the discount applies to every payment until the claim ends. |

| `couponEndDateType` | The claim ends |
| --- | --- |
| `EXPIRY` | `expiry` after the claim was activated |
| `VALID_TO` | At `validTo` |
| `GREATEST_OF_EXPIRY_OR_VALID_TO` | At whichever of the two is later |

### Read-only fields

| Field | Type | Description |
| --- | --- | --- |
| `id` | String | The coupon ID |
| `network` | Reference | The network the coupon belongs to |
| `validationWarnings` | Array of Object | Problems that stop the coupon from being used. See [Validation Warnings](../api-requests.md#validation-warnings). |
| `createUser`, `updateUser` | Reference | Who created and last updated the coupon |
| `createTime`, `updateTime` | Date | When the coupon was created and last updated |
| `url` | String | API path of the coupon |

## Response

The response is the saved coupon. References such as `products` come back as objects, fields you didn't set come back with their defaults, and the read-only fields are added:

```json
{
  "id": "coupon_1",
  "network": { "id": "<networkId>" },
  "name": "Spring welcome offer",
  "description": "500 off for new advertisers",
  "code": "SPRING26",
  "expiry": "P30D",
  "type": "MONETARY",
  "discountMonetary": { "currency": "NOK", "amount": 500 },
  "products": [
    { "id": "product_1", "name": "Display campaign", "url": "/api/v1/product/product_1" },
    { "id": "product_2", "name": "Video campaign", "url": "/api/v1/product/product_2" }
  ],
  "labels": ["spring-2026"],
  "validFrom": "2026-03-01T00:00:00Z",
  "validTo": "2026-05-31T23:59:59Z",
  "couponStatus": "PUBLISHED",
  "oneTimeValidity": true,
  "couponEndDateType": "EXPIRY",
  "claimableAts": ["SIGN_UP", "CAMPAIGN_CREATION"],
  "objectState": "ACTIVE",
  "validationWarnings": [],
  "createUser": { "id": "user_1" },
  "createTime": "2026-02-20T09:30:00Z",
  "updateUser": { "id": "user_1" },
  "updateTime": "2026-02-20T09:30:00Z",
  "url": "/api/v1/coupons/coupon_1"
}
```

## When a coupon can be used

Some problems are rejected with a validation error, and the coupon is not saved:

* `name` is empty.
* `discountMonetary` or `discountPercentage` is zero or less.
* `type` is `MONETARY` and `discountMonetary` is not in the network's default currency.
* `validTo` is not after `validFrom`.
* `code` is already used by another coupon in the network.

Other problems are saved, but give the coupon a validation warning. You get a warning when:

* `objectState` is not `ACTIVE`.
* `couponStatus` is not `PUBLISHED`.
* `code` is empty.
* `validFrom` or `validTo` is missing.
* `expiry` is missing and `couponEndDateType` is not `VALID_TO`.
* `type` is `MONETARY` without `discountMonetary`, or `PERCENTAGE` without `discountPercentage`.
* `claimableAts` is empty.

A coupon with any validation warning is not accepted at sign-up and is not returned by the [self-service lookups](#lookups-for-self-service-advertisers). A coupon without warnings can be claimed between `validFrom` and `validTo`, where `claimableAts` allows it, and, for campaigns, on the products listed in `products`.

### How claims work

Each advertiser user claims a coupon separately.

* **Sign-up coupons** are claimed when the advertiser signs up with the code, and activated when the advertiser logs in for the first time, provided that is between `validFrom` and `validTo`.
* **Campaign coupons** are claimed and activated the first time the advertiser uses the code on a campaign payment.

When a claim is activated, its end time is set according to `couponEndDateType`. The discount is never larger than the payment it is applied to. When a payment that used the discount goes through, the claim's `discountApplied` becomes `true`; if `oneTimeValidity` is `true`, the claim can't be used again after that.

{% hint style="info" %}
A claim keeps the code, discount, `validFrom`, `validTo`, `expiry`, `couponEndDateType` and `oneTimeValidity` the coupon had when it was claimed. If you change these fields later, the change only affects new claims.
{% endhint %}

## Claimed coupons

```http
GET https://api.adnuntius.com/api/v1/coupons/coupon_1/claimedcoupons?context=<networkId>
```

Returns every claim made on the coupon, in `results`, with `totalCount`. The list is not paged. Each claim has these fields:

| Field | Type | Description |
| --- | --- | --- |
| `coupon` | Reference | The coupon |
| `claimedByUser` | Reference | The advertiser user who claimed it |
| `claimedAt` | `SIGN_UP`, `CAMPAIGN_CREATION` | Where it was claimed |
| `claimedTime` | Date | When it was claimed |
| `activated` | Boolean | Whether the claim has been activated |
| `activatedTime` | Date | When it was activated. Left out until then. |
| `endTime` | Date | When the claim stops working. Left out if it has no end. |
| `discountApplied` | Boolean | Whether the discount has been used on a payment |
| `code`, `type`, `discountMonetary`, `discountPercentage`, `validFrom`, `validTo`, `expiry`, `oneTimeValidity`, `couponEndDateType` | | Copied from the coupon when it was claimed |

## Lookups for self-service advertisers

These calls answer questions for the logged-in self-service advertiser. They don't need the Manage System permission. `{productId}` is the ID of a self-service product, and codes are matched without regard to case.

| Call | Returns |
| --- | --- |
| `GET /api/v1/coupons/signupcoupon` | The sign-up coupon you have claimed, in `results`, if the claim is activated and has not ended. A one-time coupon whose discount has been used is not returned. Otherwise `results` is empty. |
| `GET /api/v1/coupons/coupon/{code}/{productId}` | The coupon with this code, if you can use it on a campaign for the product right now: published, without validation warnings, between `validFrom` and `validTo`, claimable at `CAMPAIGN_CREATION`, and valid for the product. Returns `404 Not Found` otherwise, or if you have already used a one-time coupon. |
| `GET /api/v1/coupons/coupon/{productId}` | `{"hasCoupon": true}` if the product has at least one campaign coupon that is published, has no validation warnings, is between `validFrom` and `validTo`, and is valid for the product. Otherwise `{"hasCoupon": false}`. This doesn't check whether you have already used the coupon. |

### Check a sign-up code

Before an advertiser has an account, you can check whether a sign-up code is valid. This call needs no authentication.

```http
GET https://api.adnuntius.com/api/v1/sui/coupon/SPRING26?context=<networkId>
```

If the code belongs to a coupon that is published, has no validation warnings, is between `validFrom` and `validTo` and is claimable at `SIGN_UP`, you get the coupon ID:

```json
{
  "id": "coupon_1"
}
```

Otherwise you get `404 Not Found`.
