# /contextserviceconnections

A context service configuration turns on the Adnuntius page crawler for your network and controls how it reads your pages. The crawler picks keywords and categories from the pages your ads are shown on and adds them to the ad requests from those pages, so line items and creatives can use [keyword targets](../targeting-object.md#keyword-targets) and [category targets](../targeting-object.md#category-targets). See [Context Services](../../admin-ui/admin/context-services.md) for how this works in the user interface.

```http
GET https://api.adnuntius.com/api/v1/contextserviceconfigurations?context=<networkId>
```

Requests are authenticated as described in [API Requests](../api-requests.md).

{% hint style="info" %}
This endpoint has moved to `/api/v1/contextserviceconfigurations`. Requests to the old path `/api/v1/contextserviceconnections` get a `307 Temporary Redirect` to the same call on the new path. Use the new path in your integration.
{% endhint %}

## Calls

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/v1/contextserviceconfigurations` | List context service configurations |
| `GET` | `/api/v1/contextserviceconfigurations/{id}` | Get one configuration |
| `HEAD` | `/api/v1/contextserviceconfigurations/{id}` | Check that a configuration exists. Returns `200` or `404`. |
| `POST` | `/api/v1/contextserviceconfigurations/{id}` | Create or update one configuration |
| `POST` | `/api/v1/contextserviceconfigurations` | Create or update several configurations, sent as a JSON array |
| `POST` | `/api/v1/contextserviceconfigurations/{id}/keywords` | Replace the tracked keywords with the contents of a CSV file. See [Upload tracked keywords](#upload-tracked-keywords). |

Configurations can't be deleted. Set `objectState` to `HIDDEN` instead, as described in [Object State](../api-requests.md#object-state).

## Get and list

```http
GET https://api.adnuntius.com/api/v1/contextserviceconfigurations/crawler_1?context=<networkId>
```

| Parameter | Value | Description |
| --- | --- | --- |
| `id` | IDs separated by `;` | Only return these configurations. See [Vectorized Parameters](../api-requests.md#vectorized-parameters). |
| `includeHidden` | Boolean | Also list configurations whose `objectState` is `HIDDEN`. Defaults to `false`. |

Lists are paged as described in [Paging](../api-requests.md#paging). For sorting and filtering, see [API Filters](../api-filters.md).

## Create and update

Creating and updating configurations requires the Manage System permission (in Adnuntius Data, the Data Admin permission).

`POST` to `/api/v1/contextserviceconfigurations/{id}` creates the configuration if no configuration has that ID, and updates it otherwise. The ID is whatever you put in the path, for example `crawler_1`. IDs are converted to lower case.

```http
POST https://api.adnuntius.com/api/v1/contextserviceconfigurations/crawler_1?context=<networkId>
```

```json
{
  "name": "Page crawler",
  "description": "Keywords and categories for contextual targeting",
  "contextService": "ADNUNTIUS",
  "crawlerConfig": {
    "keywordMetaTags": ["keywords"],
    "categoryMetaTags": ["categories"],
    "deriveKeywordsFromUrl": true,
    "trackedKeywords": [
      { "keyword": "suv", "mappings": ["crossover", "four wheel drive"] },
      { "keyword": "electric car", "mappings": ["ev", "electric vehicle"] }
    ],
    "categoryKeywords": {
      "IAB_1_1_12": ["suv"]
    },
    "selectorConfiguration": {
      "example.com": {
        "mainSelector": "article.main",
        "excludeSelector": "div.related",
        "isMobile": false
      }
    }
  }
}
```

The smallest working configuration only needs `contextService`:

```json
{
  "contextService": "ADNUNTIUS"
}
```

To create or update several configurations at once, post an array to `/api/v1/contextserviceconfigurations`. Each object must then include its `id`. If you post one object, the response is that object. If you post several, they are returned in `results`.

Fields you leave out are not changed, and lists are replaced as a whole. See [Updating fields](../api-requests.md#updating-fields).

### General

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | String | Yes | Your identifier for the configuration. Set it in the path, or in each object when you post an array. |
| `contextService` | `ADNUNTIUS` | Yes, on create | The context service. `ADNUNTIUS` is the Adnuntius page crawler. `CXENSE` is no longer supported and is rejected with `400 Bad Request`. |
| `name` | String | No | Name of the configuration. Defaults to the `contextService` value, for example `ADNUNTIUS`. |
| `description` | String | No | Free-text description |
| `objectState` | `ACTIVE`, `INACTIVE`, `HIDDEN` | No | Defaults to `ACTIVE`. The crawler only runs while the network has an `ACTIVE` configuration with `contextService` `ADNUNTIUS`. |
| `crawlerConfig` | Object | No | How the crawler reads your pages. See [Crawler settings](#crawler-settings). Send `null` to remove all crawler settings. |

A network can have only one `ACTIVE` configuration per context service. Saving a second one returns a validation error ("A connection for this context service already exists"). Set the other one to `INACTIVE` or `HIDDEN` first.

### Crawler settings

Without `crawlerConfig`, the crawler finds keywords in the page text by itself. Use these settings to point it at your own metadata, limit which keywords it picks up, assign IAB categories, or tell it where the article text is.

| Field | Type | Description |
| --- | --- | --- |
| `keywordMetaTags` | Array of String | Names of HTML `<meta>` tags whose content is read as keywords, in addition to the keywords found in the page text |
| `categoryMetaTags` | Array of String | Names of HTML `<meta>` tags whose content is read as categories |
| `deriveKeywordsFromUrl` | Boolean | Also take keywords from the words in the page URL. Defaults to `false`. |
| `trackedKeywords` | Array of Object | Only detect these keywords in the page text. See [Tracked keywords](#tracked-keywords). Send `null` or `[]` to remove them. |
| `categoryKeywords` | Object | Assigns IAB categories to pages. Each key is an IAB category code, such as `IAB_1` (Automotive) or `IAB_1_1_12` (SUV). Each value is an array of keywords. When the crawler detects one of the keywords on a page, the page gets that category and its parent categories (for `IAB_1_1_12`, also `IAB_1_1` and `IAB_1`). Send `null` to remove them. |
| `selectorConfiguration` | Object | Tells the crawler where the article text is, per site. See [Content selectors](#content-selectors). |

Each list or map you send inside `crawlerConfig` replaces the stored one. Send the complete `crawlerConfig` whenever you change it.

Keywords and categories are only taken from pages the crawler recognises as articles.

#### Tracked keywords

By default the crawler picks the most frequent words on a page as keywords. With `trackedKeywords`, it only picks the keywords you list, which keeps the set advertisers choose from small and predictable. You can also send the list as a CSV file, see [Upload tracked keywords](#upload-tracked-keywords).

| Field | Type | Description |
| --- | --- | --- |
| `keyword` | String | The keyword to detect. Can be a phrase of several words, such as `electric car`. |
| `mappings` | Array of String | Other words or phrases that count as this keyword. For example, with `"keyword": "red"` and `"mappings": ["crimson", "scarlet"]`, a page that mentions "scarlet" gets the keyword `red`. |

`categoryKeywords` are matched against the keywords the crawler detects. When you use `trackedKeywords`, only tracked keywords are detected in the page text, so include the keywords you use in `categoryKeywords` in `trackedKeywords` too.

#### Content selectors

`selectorConfiguration` is an object where each key is a host name and each value is a selector object. A key matches pages on that host and on hosts that end with it, so `example.com` also covers `www.example.com`. An exact host match is used before a partial one. Pages on hosts without a selector use automatic text detection.

| Field | Type | Description |
| --- | --- | --- |
| `mainSelector` | String | CSS selector for the article content, for example `article.main` or `p.article, div.content` |
| `excludeSelector` | String | CSS selector for elements inside the main content to leave out, such as related-article links |
| `isMobile` | Boolean | Fetch the page with a mobile browser user agent, for sites that serve a different layout to mobile devices |

### Other fields

These fields are stored and returned, but the `ADNUNTIUS` context service does not use them.

| Field | Type | Description |
| --- | --- | --- |
| `username` | String | User name for an external context service |
| `apiKey` | String | API key for an external context service |
| `teamMappings` | Array of Object | Each object has `team` (Reference) and `siteGroup` (String) |

### Read-only fields

| Field | Type | Description |
| --- | --- | --- |
| `network` | Reference | The network the configuration belongs to |
| `validationWarnings` | Array of Object | Warnings about the configuration. See [Validation Warnings](../api-requests.md#validation-warnings). |
| `createUser`, `updateUser` | Reference | Who created and last updated the configuration |
| `createTime`, `updateTime` | Date (ISO-8601) | When the configuration was created and last updated |
| `url` | String | API path of the configuration |

## Upload tracked keywords

Instead of sending `trackedKeywords` as JSON, you can upload them as a CSV file. The upload replaces all tracked keywords on the configuration.

```http
POST https://api.adnuntius.com/api/v1/contextserviceconfigurations/crawler_1/keywords?context=<networkId>
Content-Type: multipart/form-data
```

Each row is one tracked keyword. The first column is the keyword and any further columns are its mappings:

```bash
cat > keywords.csv <<'EOF'
suv,crossover,four wheel drive
electric car,ev,electric vehicle
sedan
EOF

curl -X POST \
  -H "Authorization: Bearer <token>" \
  -F "file=@keywords.csv" \
  "https://api.adnuntius.com/api/v1/contextserviceconfigurations/crawler_1/keywords?context=<networkId>"
```

* Send one file, of at most 1,000,000 bytes, as the first part of a `multipart/form-data` request.
* Rows with an empty first column and empty mapping cells are skipped. Spaces around values are trimmed.
* Only the first 1,000 rows are read. If the file has more, the rest are ignored and the response includes a validation warning saying how many were ignored.
* An empty file changes nothing.
* The configuration must exist and have `contextService` `ADNUNTIUS`. Otherwise you get `404 Not Found` or `400 Bad Request`.
* The same permissions apply as for [Create and update](#create-and-update).

The response is the updated configuration (shortened here):

```json
{
  "id": "crawler_1",
  "contextService": "ADNUNTIUS",
  "crawlerConfig": {
    "trackedKeywords": [
      { "keyword": "suv", "mappings": ["crossover", "four wheel drive"] },
      { "keyword": "electric car", "mappings": ["ev", "electric vehicle"] },
      { "keyword": "sedan", "mappings": [] }
    ]
  }
}
```

## Test a configuration

These calls crawl a single page and show what the crawler finds. They need the Manage System permission or, on Marketplace networks, a Marketplace publisher admin role.

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/v1/crawler?url=<pageUrl>` | Crawls the page with the network's active `ADNUNTIUS` configuration and returns the result. The response is empty if the network has no active `ADNUNTIUS` configuration or the page can't be fetched. |
| `POST` | `/api/v1/crawler?url=<pageUrl>` | Crawls the page with the keyword and category settings in the request body, a `crawlerConfig` object, instead of the saved ones. Nothing is saved. |
| `GET` | `/api/v1/crawler/refresh?url=<pageUrl>` | Queues the page to be crawled again. The crawl runs in the background, so check the result with a later call. |

Pages that were crawled before you changed the configuration keep their old keywords and categories until they are crawled again. Use the refresh call to re-crawl a page straight away.

```http
GET https://api.adnuntius.com/api/v1/crawler?context=<networkId>&url=https://www.example.com/cars/family-suvs
```

```json
{
  "language": "en",
  "publishedTime": "2026-03-02T07:30:00Z",
  "keyAndValues": [
    {
      "key": "nouns",
      "values": [
        { "value": "suv", "score": 100 }
      ]
    },
    {
      "key": "categories",
      "values": [
        { "value": "IAB_1_1_12", "score": 100 },
        { "value": "IAB_1_1", "score": 100 },
        { "value": "IAB_1", "score": 100 }
      ]
    }
  ],
  "properties": {
    "TITLE": "Ten family SUVs tested"
  }
}
```

| Key | Description |
| --- | --- |
| `language` | Language of the page |
| `publishedTime` | When the page was published, if the page says |
| `keyAndValues` | What the crawler found. Keywords are grouped by word type under `nouns`, `properNouns`, `verbs` and `adjectives`, with words that have no word type under `keywords`. Categories are under `categories`. `score` is `100` for detected keywords and categories, and lower for other words found on the page. |
| `properties` | Page properties such as `TITLE` |
