# /targetingquery/articles2

The article query finds recently published articles whose content is similar in meaning to a sentence you send. Only articles that have been crawled and analysed for your network are searched. You can limit the search to the inventory in a [targeting object](../targeting-object.md), for example the sites a line item targets.

```
POST https://api.adnuntius.com/api/v1/targetingquery/articles2?context=<networkId>&sentence=<sentence>
```

Requests are authenticated as described in [API Requests](../api-requests.md). You need access to Advertising or Self-service on the network.

## Calls

| Method | Path | Description |
| --- | --- | --- |
| `POST` | `/api/v1/targetingquery/articles2` | Finds articles similar to `sentence`, limited to the inventory in the targeting object in the body |
| `POST` | `/api/v1/targetingquery/articles` | Same as `articles2` |
| `GET` | `/api/v1/targetingquery/articles` | The same search with the same query parameters, but with no body, so all sites are searched |

The `GET` call also needs a role that can manage advertising, such as an advertising, Marketplace advertiser or self-service advertiser role.

## Query parameters

| Parameter | Value | Description |
| --- | --- | --- |
| `sentence` | String | Required. The text to find similar articles for, URL-encoded. |
| `thresholdScore` | Number, usually `0` to `1` | Minimum similarity. Only articles with a `score` above this value are returned. The closer to `1`, the more similar the articles must be. Default `0.4`. |
| `publishedDate` | Date (ISO-8601, UTC), e.g. `2026-10-01T00:00:00Z` | Only articles published after this time. Default: 30 days ago. Send a full timestamp; a value that can't be read, such as a date without a time, is replaced by the default. |
| `languages` | Language codes separated by `;` | Only articles in these languages. See [Languages](#languages). |
| `lineItemId` | String | A line item to take the language filter from when you don't send `languages`. See [Languages](#languages). |
| `positiveSentimentOnly` | Boolean | `true` returns only articles with a `sentimentScore` of `0` or higher. Articles without a sentiment score are then left out. Default `false`. |
| `concise` | Boolean | `true` returns each article in the short format described under [Response](#response). Default `false`. |
| `totalHits` | Boolean | `true` counts all matching articles. See [Response](#response). Default `false`. |
| `page` | Integer | Page number, starting at `1`. Default `1`. |
| `pageSize` | Integer | Number of articles per page. Default `50`. |

Articles without a known published time are never returned.

### Languages

`languages` is matched exactly against the language recorded for each article. That language is taken from the page's metadata, or detected from its text when the page doesn't state one. Pages can state the same language in different ways, so list every code you want to include, each code once, for example `languages=da;dan`.

If you leave out `languages` and send `lineItemId`, the language filter is taken from that line item:

1. If the line item has a site country target, each targeted country of `DK`, `NO` or `SE` adds that country's language.
2. If it has no site country target, a bid currency of `DKK`, `NOK` or `SEK` adds that language.

| Language | Codes added |
| --- | --- |
| Danish | `da`, `dan` |
| Norwegian | `nb`, `no`, `nn`, `nor`, `nno`, `nob` |
| Swedish | `sv`, `swe` |

Any other country or currency adds no language. If no language is added, articles in all languages are returned. `lineItemId` affects only the language filter, not which sites are searched.

## Limit the search to inventory

The body of a `POST` is a [targeting object](../targeting-object.md). It decides which sites the articles are taken from. Send `{}` to search all sites.

Only these parts of the targeting object are used:

| Target | Effect |
| --- | --- |
| [`adUnitTarget`](../targeting-object.md#ad-unit-targets) | Articles on the sites the ad units belong to. A negated ad unit target is ignored. |
| [`siteTarget`](../targeting-object.md#site-targets) | Articles on these sites. When negated, these sites are left out. |
| [`publisherTarget`](../targeting-object.md#publisher-targets) | Articles on the sites of these earnings accounts. When negated, those sites are left out. |
| [`siteCountryTarget`](../targeting-object.md#site-country-targets) | Articles on sites in these countries. When negated, sites in these countries are left out. See below for when it is used. |

All other targets are ignored, so you can send a line item's whole `targeting` object as it is.

Use one kind of positive (not negated) inventory target per request. If the targeting has more than one of ad unit, site and publisher targets, only the first of them in that order is used. A later target is also used when it has the same `matchingGroup` as the first one; their sites are then combined. Negated site and publisher targets always apply.

`siteCountryTarget` is used only when there is no positive ad unit, site or publisher target, or when it has the same `matchingGroup` as the first of them.

## Example

```http
POST /api/v1/targetingquery/articles2?context=<networkId>&sentence=electric%20cars%20and%20home%20charging&thresholdScore=0.5&concise=true&pageSize=20 HTTP/1.1
Host: api.adnuntius.com
Authorization: Bearer <token>
Content-Type: application/json

{
  "siteTarget": {
    "sites": [
      { "id": "site_1" },
      { "id": "site_2" }
    ]
  }
}
```

## Response

This is the response with `concise=true`:

```json
{
  "results": [
    {
      "url": "news.example.com/cars/how-to-charge-your-electric-car-at-home",
      "title": "How to charge your electric car at home",
      "image": "https://news.example.com/images/charging.jpg",
      "description": "A guide to home charging for new electric car owners.",
      "publishedTime": "2026-10-28T07:30:00Z",
      "keywords": ["charging", "car", "electric", "home"],
      "matched": [],
      "availableImpressionsLastDay": 12400,
      "score": 0.62,
      "sentimentScore": 0.4
    }
  ],
  "totalCount": 1,
  "totalAvailableImpressionsLastDay": 12400
}
```

| Key | Type | Description |
| --- | --- | --- |
| `results` | Array of Object | The articles on this page |
| `totalCount` | Integer | The number of articles in `results`. With `totalHits=true` and a full page (`pageSize` articles), it is the number of all matching articles instead. |
| `totalAvailableImpressionsLastDay` | Integer | The sum of `availableImpressionsLastDay` for the articles that `totalCount` counts. Left out when there are no results. |

{% hint style="info" %}
`totalCount` does not follow the usual [paging](../api-requests.md#paging) rules. To get the number of all matching articles, send `totalHits=true` and read `totalCount` from a full page.
{% endhint %}

### Article fields

| Field | Type | Description |
| --- | --- | --- |
| `url` | String | Address of the article, without the scheme (`https://` or `http://`) |
| `title` | String | The page's `og:title` |
| `image` | String | The page's `og:image` |
| `description` | String | The page's `og:description`, or its `description` meta tag when there is no `og:description` |
| `publishedTime` | Date | When the article was published, read from the page's metadata. If the page states no published time, its last-modified time is used. |
| `keywords` | Array of String | Words extracted from the article, including inflected forms of its nouns, verbs and adjectives |
| `matched` | Array of String | Not used by this endpoint. Always empty. |
| `availableImpressionsLastDay` | Integer | Page views of the article over the last 24 hours. Articles with only a few views may have no value. |
| `score` | Number | How similar the article is to `sentence`. Higher is more similar, and the maximum is `1`. |
| `sentimentScore` | Number | The article's sentiment. `0` or higher counts as positive. |

Fields without a value are left out.

### Sort order

Articles are sorted by `availableImpressionsLastDay`, highest first, with articles that have no value last. Articles with the same value are sorted by `publishedTime`, newest first.

{% hint style="info" %}
Results are not sorted by `score`. To get the closest matches only, raise `thresholdScore`.
{% endhint %}

### Without `concise`

Without `concise=true`, each entry in `results` holds the article's full stored profile in `contentProfileRecord`, together with `score`. That format is not described here. Use `concise=true` in integrations.

## Errors

If the sentence can't be analysed, you get `400 Bad Request` with the message `The API service is temporarily unavailable`. Other errors are described in [API Requests](../api-requests.md#error-responses).
