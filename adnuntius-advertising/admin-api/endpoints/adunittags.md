# /adunittags

The ad unit tags endpoint returns the HTML and JavaScript you put on a web page to request ads for an ad unit. It is read-only: the tags are generated from your [ad units](adunits.md), so you create and change ad units through `/adunits`.

```
GET https://api.adnuntius.com/api/v1/adunittags?context=<networkId>
```

Requests are authenticated as described in [API Requests](../api-requests.md).

## Calls

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/v1/adunittags` | List the tags for the ad units you have access to |
| `GET` | `/api/v1/adunittags/{id}` | Get the tags for one ad unit. `{id}` is the ad unit's `id`. |
| `HEAD` | `/api/v1/adunittags/{id}` | Check that the ad unit exists. Returns `200 OK` or `404 Not Found`. |

## Get and list

| Parameter | Value | Description |
| --- | --- | --- |
| `id` | Ad unit IDs separated by `;` | Only return tags for these ad units. IDs that don't match an ad unit you can see are left out. |
| `includeHidden` | Boolean | Include hidden ad units. Default `false`. |
| `orderBy` | Ad unit field name, e.g. `name` | Sort the results by this ad unit field |
| `orderByDirection` | `ASCENDING`, `DESCENDING` | Sort direction for `orderBy`. Default `ASCENDING`. |
| `page` | Integer | Page number, starting at `1`. Default `1`. |
| `pageSize` | Integer | Ad units per page. Default `100`. |

The list call also takes the flags and filters described in [API Filters](../api-filters.md). They apply to the ad unit fields, so for example `filterBy=name&filterByLike=footer` returns the tags for ad units with "footer" in the name.

```http
GET https://api.adnuntius.com/api/v1/adunittags?context=<networkId>&id=adunit_1;adunit_2
```

The list response contains only `results` and `totalCount`, with no `page` or `pageSize`. To get the tags for every ad unit, request the next `page` until a page has fewer results than `pageSize`.

A request for one ad unit (`GET /api/v1/adunittags/adunit_1`) returns a single tag object, without the `results` wrapper. If the ad unit doesn't exist, you get `404 Not Found`.

## Response

```json
{
  "results": [
    {
      "auId": "abc123",
      "auW": 980,
      "auH": 300,
      "tags": [
        {
          "name": "COM",
          "targetTag": "<div id=\"adn-abc123\" style=\"display:none\"></div>",
          "insertionTag": "<script>window.adn = window.adn || {}; adn.calls = adn.calls || []; adn.calls.push(function() { adn.request({ env: '<env>', adUnits: [ {auId: 'abc123', auW: 980, auH: 300 } ]}); });</script>"
        },
        {
          "name": "IFR",
          "targetTag": "<div id=\"adn-abc123\" style=\"display:none\"></div>",
          "insertionTag": "<script>window.adn = window.adn || {}; adn.calls = adn.calls || []; adn.calls.push(function() { adn.request({ auId: 'abc123', auW: 980, auH: 300, env: '<env>' }); });</script>"
        }
      ]
    }
  ],
  "totalCount": 1
}
```

| Key | Description |
| --- | --- |
| `results` | One tag object per ad unit |
| `totalCount` | Number of tag objects in `results` |

All fields are read-only.

### Tag object

| Field | Type | Description |
| --- | --- | --- |
| `auId` | String | The ad unit's tag ID, the same value as `tagId` on the ad unit. This is the `auId` you pass to `adn.request`. It is not the ad unit's `id`. |
| `auW` | Integer | The ad unit's `width`. `0` if the ad unit has no width. |
| `auH` | Integer | The ad unit's `height`. `0` if the ad unit has no height. |
| `tags` | Array of Object | The tag versions for the ad unit, `COM` and `IFR`. See [Tag versions](#tag-versions). |

The tag object doesn't include the ad unit's `id`. To match tag objects to your ad units, compare `auId` with the `tagId` that [/adunits](adunits.md) returns for each ad unit.

### Tag versions

Each entry in `tags` has these fields:

| Field | Type | Description |
| --- | --- | --- |
| `name` | `COM`, `IFR` | The tag version |
| `targetTag` | String | The `div` element the ad is loaded into, with the ID `adn-<auId>`. It starts hidden (`display:none`). Put it where the ad should appear. |
| `insertionTag` | String | The script that requests the ad with `adn.request` |

Both versions have the same `targetTag`. They differ in how `insertionTag` calls `adn.request`:

| Version | Call |
| --- | --- |
| `COM` | Passes the ad unit inside an `adUnits` array, the form `adn.request` uses to request several ad units at once |
| `IFR` | Passes `auId`, `auW` and `auH` directly, for one ad unit |

The `env` value in `insertionTag` is filled in by the API. Use the tag as it is returned rather than changing it.

The insertion tag queues the request in `adn.calls` and doesn't load adn.js itself, so the page also needs the adn.js script:

```html
<script src="https://cdn.adnuntius.com/adn.js" async></script>
```

For the options you can add to the `adn.request` call, such as targeting, key-values or several ad units in one request, see [Requesting an Ad](../../requesting-ads/intro/adn-request.md).
