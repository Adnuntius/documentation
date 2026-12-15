# /segments

A segment is a group of users that line items and creatives can target with [segment targeting](../targeting-object.md#segment-targets). Segments are built in [Adnuntius Data](../../../adnuntius-data/user-interface-guide/segmentation/segments.md), come from your own first-party data, or are imported from a DMP or another data provider. Use this endpoint to list segments, and to create and update Adnuntius and first-party segments.

```http
GET https://api.adnuntius.com/api/v1/segments?context=<networkId>
```

Requests are authenticated as described in [API Requests](../api-requests.md). You need access to Adnuntius Advertising or Adnuntius Data on the network, and you only see the segments your teams have access to. An [API key](../../admin-ui/admin/api-keys.md) with the Upload User Segments scope can also use the `GET` and `HEAD` calls.

Creating and updating segments needs a team role with the **Manage Publishing** or **Manage Adnuntius Data** permission. Users with Marketplace publisher access can only add and remove their own publishers on a segment. See [Marketplace publishers](#marketplace-publishers).

## Calls

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/v1/segments` | List segments |
| `GET` | `/api/v1/segments/{id}` | Get one segment |
| `HEAD` | `/api/v1/segments/{id}` | Check whether a segment exists. Returns `200 OK` or `404 Not Found`. |
| `POST` | `/api/v1/segments/{id}` | Create or update one segment |
| `POST` | `/api/v1/segments` | Create or update several segments, sent as a JSON array |
| `POST` | `/api/v1/segments/withtargeting` | List the segments linked to the publishers a targeting object reaches. See [Segments for a targeting](#segments-for-a-targeting). |
| `POST` | `/api/v1/segments/upload` | Create and update segments from a DMP or another data source in bulk. See [/segments/upload](segmentsupload.md). |
| `POST` | `/api/v1/segments/users/upload` | Add users to segments. See [/segments/users/upload](segmentsusersupload.md). |

Segments can't be deleted. Set `objectState` to `HIDDEN` instead, as described in [Object State](../api-requests.md#object-state).

## Get and list

```http
GET https://api.adnuntius.com/api/v1/segments/segment_1?context=<networkId>
```

| Parameter | Value | Description |
| --- | --- | --- |
| `id` | IDs separated by `;` | Only return these segments. See [Vectorized Parameters](../api-requests.md#vectorized-parameters). |
| `dataSource` | A data source, e.g. `ADNUNTIUS` | Only segments from this data source. See [Data sources](segmentsupload.md#data-sources) for the values. |
| `type` | `GEO`, `INTERESTS`, `BEHAVIOUR`, `DEMOGRAPHIC`, `INTENT` | Only segments of this type |
| `publisherIds` | Earnings account IDs separated by `;` | Only segments linked to at least one of these publishers in `publishers` |
| `includeHidden` | Boolean | Also list segments whose `objectState` is `HIDDEN`. Defaults to `false`. |

Lists are paged as described in [Paging](../api-requests.md#paging). For sorting and filtering, see [API Filters](../api-filters.md).

```json
{
  "results": [
    {
      "id": "segment_1",
      "name": "Car enthusiasts",
      "dataSource": "ADNUNTIUS",
      "type": "INTERESTS",
      "objectState": "ACTIVE",
      "url": "/api/v1/segments/segment_1"
    }
  ],
  "totalCount": 1
}
```

Each segment in `results` has all the fields shown under [Response](#response). The example above is shortened.

The segment `id` is what you use in [segment targeting](../targeting-object.md#segment-targets) and in the `segments` of an [ad request](../../requesting-ads/intro/adn-request.md#requesting-with-segments).

### Segments for a targeting

`POST` a [targeting object](../targeting-object.md) to `/api/v1/segments/withtargeting` to list the segments that are linked, through `publishers`, to the publishers the targeting reaches.

```http
POST https://api.adnuntius.com/api/v1/segments/withtargeting?context=<networkId>&type=INTERESTS
```

```json
{
  "siteTarget": {
    "sites": [
      { "id": "site_1" },
      { "id": "site_2" }
    ]
  }
}
```

The publishers are worked out from these parts of the targeting:

| Target | Publishers |
| --- | --- |
| `publisherTarget` | The publishers in the target. If the target is negated, all other publishers. |
| `siteTarget` | The publishers of the sites |
| `adUnitTarget` | The publishers of the sites the ad units belong to |
| `siteCountryTarget` | The publishers with sites in these countries |

For a negated site, ad unit or site country target, the publishers of the sites, ad units or countries that are not excluded are used. When the targeting has more than one of these targets, only the publishers that match all of them are used. Other targets are ignored.

The response is a list of segments, in the same format as `GET /api/v1/segments`, with each segment linked to at least one of these publishers. The call takes the same query parameters as the list. If the targeting doesn't lead to any publishers, `publisherIds` is used instead.

## Create and update

`POST` to `/api/v1/segments/{id}` creates the segment if no segment has that ID, and updates it otherwise. The ID is whatever you put in the path, for example `segment_1`. Fields you leave out are not changed, except `global` (see the table below), and `folders`, `publishers`, `childUserSegments` and `labels` are replaced as a whole. See [Updating fields](../api-requests.md#updating-fields).

```http
POST https://api.adnuntius.com/api/v1/segments/segment_1?context=<networkId>
```

```json
{
  "name": "Car enthusiasts",
  "description": "Read three or more car reviews",
  "dataSource": "ADNUNTIUS",
  "type": "INTERESTS",
  "global": false,
  "folders": [
    { "id": "folder_1" }
  ],
  "timeToLiveType": "THIS_WEEK",
  "labels": ["auto"]
}
```

Only `name` and `dataSource` are required when you create a segment.

To save several segments in one call, `POST` a JSON array to `/api/v1/segments`. Each segment in the array must have an `id`. The segments are saved together: if one of them is rejected, none are saved. With a single segment in the array you get that segment back; with more, you get them in `results`.

References such as `folders` and `publishers` can be sent as objects with an `id`, as in the example, or as plain ID strings, such as `["folder_1"]`.

### General

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | String | Yes | Name of the segment. Can't be empty. Users who can choose the segment in segment targeting can see the name. |
| `description` | String | No | Free-text description |
| `dataSource` | `ADNUNTIUS`, `FIRST_PARTY` | Yes, when creating | Where the segment comes from: `ADNUNTIUS` for segments built in Adnuntius Data, `FIRST_PARTY` for your own first-party segments. Creating a segment with any other value, or without a value, is rejected with `403 Forbidden`. Segments from other data sources are created with [/segments/upload](segmentsupload.md). When you update a segment, other values are ignored. |
| `type` | `GEO`, `INTERESTS`, `BEHAVIOUR`, `DEMOGRAPHIC`, `INTENT` | No | Category of the segment |
| `labels` | Array of String | No | Labels for searching and filtering |
| `objectState` | `ACTIVE`, `INACTIVE`, `HIDDEN` | No | Defaults to `ACTIVE` |

### Access

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `global` | Boolean | No | `true` makes the segment available to every team on the network. `false` limits it to the teams that have access to the segment's `folders`. Defaults to `true`, also when you leave it out of an update, so send `global` every time you update a segment that is limited to folders. |
| `folders` | Array of Reference | No | The [Adnuntius Data folders](../../../adnuntius-data/user-interface-guide/segmentation/folders.md) whose teams can use the segment. Only saved when `global` is `false`. |
| `publishers` | Array of Reference | No | Publishers ([earnings accounts](earningsaccounts.md)) linked to the segment. Used by the `publisherIds` parameter and by [Segments for a targeting](#segments-for-a-targeting). |

### Membership

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `timeToLiveType` | `FIXED_DURATION`, `TODAY`, `THIS_WEEK`, `THIS_MONTH`, `UNTIL_MONDAY`, `UNTIL_TUESDAY`, `UNTIL_WEDNESDAY`, `UNTIL_THURSDAY`, `UNTIL_FRIDAY`, `UNTIL_SATURDAY`, `UNTIL_SUNDAY` | No | How long a user stays in the segment after Adnuntius Data adds them. Defaults to `FIXED_DURATION`. See the table below. |
| `timeToLive` | String (ISO-8601 duration) | No | The time a user stays in the segment when `timeToLiveType` is `FIXED_DURATION`, for example `P30D` for 30 days. Without it, users stay for 90 days. |
| `childUserSegments` | Array of Reference | No | Other segments to include in this one. Segment targeting on this segment also matches users who are in any of these segments. This only works while this segment is `ACTIVE`. |

| `timeToLiveType` | The user leaves the segment |
| --- | --- |
| `FIXED_DURATION` | `timeToLive` after being added, or 90 days if `timeToLive` is not set |
| `TODAY` | At the end of the day |
| `THIS_WEEK` | At the end of the next Sunday, the same as `UNTIL_SUNDAY` |
| `THIS_MONTH` | At the end of the month |
| `UNTIL_MONDAY` … `UNTIL_SUNDAY` | At the end of the next Monday … Sunday |

Days end at midnight in the user's time zone, when it is known, and otherwise at midnight UTC.

{% hint style="info" %}
These settings apply to users that Adnuntius Data adds to the segment. Users you add with [/segments/users/upload](segmentsusersupload.md) get their expiry time from that upload instead.
{% endhint %}

### Read-only fields

| Field | Type | Description |
| --- | --- | --- |
| `id` | String | The segment ID |
| `network` | Reference | The network the segment belongs to |
| `teams` | Array of Reference | For segments from external data sources: the teams that can use the segment, as set with [/segments/upload](segmentsupload.md). Always empty for `ADNUNTIUS` segments. |
| `members` | Integer | Number of users in the segment. Left out until the segment has been counted. |
| `folderMembers` | Array of Object | Number of users in the segment per folder. Each entry has the folder's `id` and `name`, and `count`. |
| `validationWarnings` | Array of Object | See [Validation Warnings](../api-requests.md#validation-warnings) |
| `createUser`, `updateUser` | Reference | Who created and last updated the segment |
| `createTime`, `updateTime` | Date | When the segment was created and last updated |
| `url` | String | API path of the segment |

## Response

The response is the saved segment. References come back as objects, fields you didn't set come back with their defaults, and the read-only fields are added:

```json
{
  "id": "segment_1",
  "createUser": { "id": "user_1", "name": "Jane Doe", "url": "/api/v1/users/user_1" },
  "createTime": "2026-03-02T10:15:00Z",
  "updateUser": { "id": "user_1", "name": "Jane Doe", "url": "/api/v1/users/user_1" },
  "updateTime": "2026-03-02T10:15:00Z",
  "objectState": "ACTIVE",
  "validationWarnings": [],
  "name": "Car enthusiasts",
  "description": "Read three or more car reviews",
  "network": { "id": "<networkId>", "name": "My network", "url": "/api/v1/networks/<networkId>" },
  "dataSource": "ADNUNTIUS",
  "type": "INTERESTS",
  "global": false,
  "teams": [],
  "folders": [
    { "id": "folder_1", "name": "Website visitors", "url": "/api/v1/folders/folder_1" }
  ],
  "publishers": [],
  "folderMembers": [],
  "timeToLiveType": "THIS_WEEK",
  "labels": ["auto"],
  "childUserSegments": [],
  "url": "/api/v1/segments/segment_1"
}
```

If `name` is empty, the segment is not saved and you get a validation error.

## Marketplace publishers

On Marketplace networks, users with Marketplace publisher access but without the Manage Publishing or Manage Adnuntius Data permission can update existing segments, but only `publishers`:

* They can add and remove the publishers that belong to teams where they have Marketplace publisher access. Other publishers on the segment are kept.
* All other fields they send are ignored. The call still succeeds and returns the segment.
* They can't create segments. Posting a new segment ID is rejected with `403 Forbidden`.

For example, a publisher user removes their publisher `publisher_1` from a segment by posting the publishers they want to keep:

```http
POST https://api.adnuntius.com/api/v1/segments/segment_1?context=<networkId>
```

```json
{
  "publishers": []
}
```

If the segment was also linked to `publisher_2`, which belongs to a team where the user has no Marketplace publisher access, `publisher_2` stays on the segment.
