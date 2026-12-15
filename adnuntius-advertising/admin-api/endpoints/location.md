# /location

The location endpoint lets you look up named locations: continents, countries, regions, districts, cities and postcodes. You use a location's `id` in `namedLocationTarget` and `weatherTargets` in the [targeting object](../targeting-object.md#location-targets). The endpoint also lists [municipalities](#municipalities), which group postcodes and cities so you can target them as one area.

```
GET https://api.adnuntius.com/api/v1/location?context=<networkId>&q=Stockholm
```

Requests are authenticated as described in [API Requests](../api-requests.md).

## Calls

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/v1/location` | Search for locations, or list the locations below one location |
| `GET` | `/api/v1/location/municipalities?country=<code>` | List the municipalities of a country |
| `GET` | `/api/v1/location/municipalities/{id}/locations` | List the locations a municipality is made of |

## Search locations

```http
GET https://api.adnuntius.com/api/v1/location?context=<networkId>&q=Stockholm&countryId=SE
```

| Parameter | Value | Description |
| --- | --- | --- |
| `q` | String | Text to search for, such as a place name or a postcode. It matches anywhere in the name. End it with `*` (for example `Stock*`) to match only names that start with it. Separate several terms with commas to match any of them. Leave it out, or use `*`, to match every location. |
| `types` | Location type | Return only locations of this type. For several types, separate them with `;` or repeat the parameter. |
| `notTypes` | Location type | Leave out locations of this type. Same format as `types`. |
| `countryId` | Two-letter ISO country code, e.g. `SE` | Return only locations in this country. Not case-sensitive. For several countries, separate them with `;`. |
| `regionId` | Integer | The `id` of a location of type `REGION`. Returns only locations inside that region. |
| `parent` | Integer | The `id` of a location. Lists the locations directly below it instead of searching. See [Browse the location hierarchy](#browse-the-location-hierarchy). |
| `page` | Integer | Page number, starting at `0`. Default `0`. |
| `pageSize` | Integer | Results per page. Default `50`, maximum `200`. |

The location types are `CONTINENT`, `COUNTRY`, `REGION`, `DISTRICT`, `CITY` and `POSTCODE`.

With `q`, exact name matches come first, then names that start with the search text, then other matches. When matches are equally good, locations with more IP addresses come first. Without `q`, results are sorted by name.

An unknown country code or location type gives an empty result, not an error.

### Browse the location hierarchy

Set `parent` to a location's `id` to list the locations directly below it, for example the regions of a country or the postcodes of a city. Results are sorted by name.

```http
GET https://api.adnuntius.com/api/v1/location?context=<networkId>&parent=12801&notTypes=POSTCODE
```

With `parent`, the `q`, `types` and `countryId` parameters are ignored. `notTypes`, `page` and `pageSize` still apply. You can't combine `parent` with `regionId`: the result is then empty.

## Response

The search returns its own result format. It does not use `totalCount` and `results` like other list endpoints (see [Paging](../api-requests.md#paging)).

```json
{
  "totalHits": 2,
  "pageStart": 0,
  "pageEnd": 2,
  "searchResults": [
    {
      "id": 25859,
      "type": "CITY",
      "name": "Stockholm",
      "geonamesUrl": "https://www.geonames.org/1000003",
      "postcodeNames": [],
      "active": true,
      "ipReach": "VERY_HIGH",
      "context": "Stockholm, Sweden, Europe"
    },
    {
      "id": 25602,
      "type": "REGION",
      "name": "Stockholm",
      "geonamesUrl": "https://www.geonames.org/1000002",
      "postcodeNames": [],
      "active": true,
      "ipReach": "VERY_HIGH",
      "context": "Sweden, Europe"
    }
  ],
  "aggregations": {
    "types": {
      "buckets": {
        "CITY": { "name": "CITY", "filter": "CITY", "count": 1 },
        "REGION": { "name": "REGION", "filter": "REGION", "count": 1 }
      }
    }
  }
}
```

| Key | Type | Description |
| --- | --- | --- |
| `totalHits` | Integer | Number of matching locations across all pages |
| `pageStart`, `pageEnd` | Integer | The range of results on this page |
| `searchResults` | Array of Object | The locations on this page. See [Location fields](#location-fields). |
| `aggregations` | Object | `types.buckets` holds the number of matches per location type, keyed by type. Each bucket has `name`, `filter` and `count`. |

### Location fields

| Field | Type | Description |
| --- | --- | --- |
| `id` | Integer | The location's ID. Use this value in targeting. |
| `type` | `CONTINENT`, `COUNTRY`, `REGION`, `DISTRICT`, `CITY`, `POSTCODE` | Location type |
| `name` | String | Name of the location. For a postcode, this is the postcode. |
| `context` | String | The locations above this one, nearest first, separated by commas, e.g. `Stockholm, Sweden, Europe`. For postcodes, the city is left out. Not included for continents. |
| `postcodeNames` | Array of String | For postcodes, the names of the places the postcode covers. Empty for other types. |
| `geonamesUrl` | String | Link to the location on [GeoNames](https://www.geonames.org/), when the location has a GeoNames ID |
| `ipReach` | `VERY_LOW`, `LOW`, `MEDIUM`, `HIGH`, `VERY_HIGH` | A rough measure of the location's size, from the number of IP addresses that map to it: up to 10, 100, 10,000 and 25,000, and more than 25,000 |
| `active` | Boolean | Always `true` in these responses |

## Municipalities

A municipality, for example a Swedish *kommun*, groups the postcodes and cities that make up one municipality. Municipalities are currently available for Sweden (`SE`).

### List the municipalities of a country

```http
GET https://api.adnuntius.com/api/v1/location/municipalities?context=<networkId>&country=SE
```

| Parameter | Value | Description |
| --- | --- | --- |
| `country` | Two-letter ISO country code | Required. Not case-sensitive. |

The response is an array, sorted by municipality code. Leaving out `country` returns `400 Bad Request`. A country without municipalities returns an empty array.

```json
[
  {
    "id": 101,
    "scbCode": "0120",
    "name": "Värmdö",
    "region": "Stockholms län"
  },
  {
    "id": 102,
    "scbCode": "0180",
    "name": "Stockholm",
    "region": "Stockholms län"
  }
]
```

| Field | Type | Description |
| --- | --- | --- |
| `id` | Integer | The municipality's ID. Use this value in `namedLocationTarget.municipalities`. |
| `scbCode` | String | The official municipality code (for Sweden, the four-digit code from Statistics Sweden) |
| `name` | String | Name of the municipality |
| `region` | String | Name of the region (county) the municipality is in, when known |

### Locations in a municipality

```http
GET https://api.adnuntius.com/api/v1/location/municipalities/101/locations?context=<networkId>
```

Returns an array of the postcodes and cities that make up the municipality. Each item has the same [location fields](#location-fields) as a search result. An unknown municipality ID returns `404 Not Found`.

```json
[
  {
    "id": 51204,
    "type": "POSTCODE",
    "name": "139 60",
    "postcodeNames": ["Värmdö"],
    "active": true,
    "ipReach": "MEDIUM",
    "context": "Stockholm, Sweden, Europe"
  }
]
```

### Targeting a municipality

To target a whole municipality, put its `id` in `namedLocationTarget.municipalities`. To target only some of its parts, put the location IDs from the call above in `namedLocationTarget.locations` instead. See [Location targets](../targeting-object.md#location-targets).
