# /segments/users/upload

Use this endpoint to tell Adnuntius which segments your users belong to, for example from a DMP. When an ad request sends the same user ID, line items that [target these segments](../targeting-object.md#segment-targets) can reach that user. To create and name the segments themselves, use [/segments/upload](segmentsupload.md).

```http
POST https://api.adnuntius.com/api/v1/segments/users/upload?context=<networkId>
```

Requests are authenticated as described in [API Requests](../api-requests.md). You can use the access token of a user with access to Adnuntius Advertising on the network, or an [API key](../../admin-ui/admin/api-keys.md) with the Upload User Segments scope, sent in the `Authorization: Bearer` header (see [/authenticate](authenticate.md)).

## Upload

Send a JSON array with one entry per user:

```json
[
  {
    "userId": "user_1",
    "siteId": "site_1",
    "dataSource": "ADNUNTIUS",
    "segments": ["sports", "travel"]
  },
  {
    "userId": "user_2",
    "dataSource": "PERMUTIVE",
    "segments": ["1234"],
    "updateMode": "ADD",
    "expiryTime": "2026-12-31T00:00:00Z"
  }
]
```

```bash
curl -X POST \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d @users.json \
  "https://api.adnuntius.com/api/v1/segments/users/upload?context=<networkId>"
```

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `userId` | String | Yes | The user's ID. Send the same value as `userId` in your ad requests. Matching is not case-sensitive. |
| `segments` | Array of String | Yes | IDs of the segments, as they are in your data source. See [Segments](#segments). With `REPLACE`, an empty array removes all of the user's segments. |
| `dataSource` | `ADNUNTIUS`, `CXENSE`, `ADOBE`, `RELAY42`, `LYTICS`, `GAMMA_SSP`, `PERMUTIVE`, `ADEX`, `SCHIBSTED`, `FIRST_PARTY` | Yes | Where the segments come from |
| `siteId` | String | No | The site identifier your ad requests send as `siteId`. See [How ad requests use the segments](#how-ad-requests-use-the-segments). |
| `updateMode` | `REPLACE`, `ADD`, `REMOVE` | No | How the segments are applied to what is already stored for the user. Defaults to `REPLACE`. See [Update modes](#update-modes). |
| `expiryTime` | Date (ISO-8601) | No | When these segment assignments expire. Defaults to 30 days after the upload. See [Expiry](#expiry). |

* Send at most 1,000 entries per request. A request with more is rejected with `400 Bad Request`, and none of its entries are processed.
* Entries with a blank `userId`, or without `segments` or `dataSource`, are skipped. The rest of the request is still processed. Compare `received` and `uploaded` in the [response](#response) to see how many were skipped.
* You can also send a single object instead of an array. Other fields are ignored.
* Requests are rate-limited as described in [API Requests](../api-requests.md).

## Update modes

Segments are stored per user ID and site ID. An upload only changes the stored segments for the same `userId` and `siteId`. An upload without `siteId` is stored separately from uploads with one.

| Value | Effect |
| --- | --- |
| `REPLACE` | Default. The user's segments become exactly the ones you send. Segments that are not in the list are removed. |
| `ADD` | The segments you send are added. Segments the user already has are kept. |
| `REMOVE` | The segments you send are removed. The user's other segments are kept. |

## Segments

Use the segment IDs from your data source, the same `segmentId` values you send to [/segments/upload](segmentsupload.md). For `ADOBE`, `RELAY42`, `LYTICS`, `GAMMA_SSP`, `PERMUTIVE` and `ADEX`, Adnuntius adds the data source name in front of the ID, for example `permutive.1234`. You can send the ID with or without this prefix. See [Data sources](segmentsupload.md#data-sources) for details.

If a segment does not exist in the network yet, it is created automatically, visible to all teams, with the segment ID as its name. To give it a proper name and description, upload it with [/segments/upload](segmentsupload.md).

## Expiry

Each segment assignment has an expiry time, set by `expiryTime` or 30 days after the upload by default. Uploading a segment again with `REPLACE` or `ADD` sets a new expiry time for it, so upload active users regularly to keep their segments.

Expired assignments are removed in a daily cleanup. Assignments that have not been uploaded again for 100 days are also removed, even if their `expiryTime` is later.

## How ad requests use the segments

The ad server looks up a user's uploaded segments with the `userId` and `siteId` from the ad request. See [userId](../../requesting-ads/intro/adn-request.md#userid) and [siteId](../../requesting-ads/intro/adn-request.md#siteid) for adn.js, or the [HTTP API](../../requesting-ads/http-api.md) for server-side requests.

* Send the same `siteId` in your uploads and in your ad requests, or leave it out of both.
* Upload the user IDs that your site or DMP sends as `userId`. Uploaded segments are not looked up for user IDs that Adnuntius generated itself, such as the ID in the Adnuntius user cookie.
* If the ad request already includes segments, for example with `segments` or `userSegments`, the uploaded segments are not looked up.
* If the ad request is subject to consent, the uploaded segments are only used when it has consent for personalised advertising (TCF purpose 4).

## Response

The call returns a message with the number of entries received and the number accepted for processing. The counts are strings.

```json
{
  "type": "SegmentUploadMessage",
  "code": "segments.uploaded",
  "text": "Received {{received}} segments and uploaded {{uploaded}}",
  "parameters": {
    "received": "2",
    "uploaded": "2"
  }
}
```

| Key | Description |
| --- | --- |
| `parameters.received` | Number of entries (users) in the request |
| `parameters.uploaded` | Number of entries accepted for processing. The difference from `received` is the number skipped. |

If the request has more than 1,000 entries, the call returns `400 Bad Request`:

```json
{
  "type": "ErrorMessage",
  "code": "error.generic",
  "text": "Received error: {{message}}",
  "parameters": {
    "message": "You cannot upload more than 1000 records"
  }
}
```

{% hint style="info" %}
Uploads are processed in the background after the call returns, so changes can take a short while to affect ad serving.
{% endhint %}
