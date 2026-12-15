# /segments/upload

Use this endpoint to create and update segment definitions from a DMP or another data source in bulk: the segment ID, name, description, state and which teams can see it. Uploaded segments appear under [/segments](segments.md) and can be used in [segment targeting](../targeting-object.md#segment-targets). To put users into segments, use [/segments/users/upload](segmentsusersupload.md).

```http
POST https://api.adnuntius.com/api/v1/segments/upload?context=<networkId>
```

Requests are authenticated as described in [API Requests](../api-requests.md). You can use the access token of a user with access to Adnuntius Advertising on the network, or an [API key](../../admin-ui/admin/api-keys.md) with the Upload User Segments scope, sent in the `Authorization: Bearer` header (see [/authenticate](authenticate.md)).

## Calls

| Method | Path | Description |
| --- | --- | --- |
| `POST` | `/api/v1/segments/upload` | Upload segments as a JSON array (`Content-Type: application/json`). See [Upload JSON](#upload-json). |
| `POST` | `/api/v1/segments/upload` | Upload segments as a CSV file (`Content-Type: multipart/form-data`). See [Upload a CSV file](#upload-a-csv-file). |

Both calls return the same [response](#response).

## Upload JSON

Send an array of segments:

```json
[
  {
    "segmentId": "sports",
    "name": "Sports",
    "description": "Interested in sports",
    "dataSource": "ADNUNTIUS",
    "type": "INTERESTS",
    "state": "ACTIVE"
  },
  {
    "segmentId": "1234",
    "name": "Movies",
    "description": "Interested in movies",
    "dataSource": "PERMUTIVE",
    "team": "team_1"
  },
  {
    "segmentId": "food",
    "name": "Food",
    "dataSource": "ADNUNTIUS",
    "teams": ["team_1", "team_2"]
  }
]
```

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `segmentId` | String | Yes | The segment's ID in your data source. Together with `dataSource` it identifies the segment. See [Data sources](#data-sources) for the ID the segment gets in Adnuntius. |
| `name` | String | Yes | Name of the segment. Must not be blank. |
| `dataSource` | See [Data sources](#data-sources) | Yes | Where the segment comes from |
| `description` | String | No | Description of the segment. Left unchanged if you leave it out. |
| `state` | `ACTIVE`, `INACTIVE`, `ARCHIVED` | No | Defaults to `ACTIVE`. See [How segments are created and updated](#how-segments-are-created-and-updated). |
| `type` | `GEO`, `INTERESTS`, `BEHAVIOUR`, `DEMOGRAPHIC`, `INTENT` | No | Category of the segment. Left unchanged if you leave it out. |
| `team` | String | No | ID of a team. Only this team can see the segment. A reference object such as `{"id": "team_1"}` also works. |
| `teams` | Array of String | No | IDs of teams. Only these teams can see the segment. |

* Entries without `segmentId` or `dataSource`, or with a blank `name`, are skipped. The rest of the request is still processed.
* Send fewer than 5,000 segments per request. If the array has 5,000 entries or more, none of them are processed and `uploaded` is `0`.
* If a team ID in `team` or `teams` doesn't exist or isn't visible to you, the whole request is rejected.
* Other fields are ignored. Time-to-live can't be set here; set it on the segment with [/segments](segments.md).

## Upload a CSV file

Send one CSV file in a `multipart/form-data` request. The file can be at most 1,000,000 bytes.

```bash
curl -H "Authorization: Bearer <token>" \
  -F "file=@segments.csv" \
  "https://api.adnuntius.com/api/v1/segments/upload?context=<networkId>&header=1"
```

By default the columns are, in this order: segment ID, data source, name, description, state and type. This file has a header line, so it is sent with `header=1`:

```csv
segmentId,dataSource,name,description,state,type
sports,ADNUNTIUS,Sports,Interested in sports,ACTIVE,INTERESTS
1234,PERMUTIVE,Movies,Interested in movies,ACTIVE
```

### Query parameters

Columns are numbered from `0`.

| Parameter | Value | Description |
| --- | --- | --- |
| `delimiter` | String | Column separator. Defaults to `,`. For tab-separated files, send a URL-encoded tab (`%09`). |
| `header` | Integer | Number of lines to skip at the top of the file. Defaults to `0`. |
| `idField` | Integer | Column with the segment ID. Defaults to `0`. Must be `0` or higher. |
| `dataSourceField` | Integer | Column with the data source. Defaults to `1`. Set to `-1` when you use `dataSource` instead. |
| `nameField` | Integer | Column with the name. Defaults to `2`. Must be `0` or higher. |
| `descriptionField` | Integer | Column with the description. Defaults to `3`. |
| `stateField` | Integer | Column with the state. Defaults to `4`. Set to `-1` when you use `state` instead. |
| `typeField` | Integer | Column with the type. Defaults to `5`. |
| `dataSource` | See [Data sources](#data-sources) | Use this data source for every row instead of reading it from a column. Required when `dataSourceField=-1`. |
| `state` | `ACTIVE`, `INACTIVE`, `ARCHIVED` | Use this state for every row instead of reading it from a column. Required when `stateField=-1`. |
| `type` | `GEO`, `INTERESTS`, `BEHAVIOUR`, `DEMOGRAPHIC`, `INTENT` | Use this type for every row instead of reading it from a column |

### Rows

* Every row needs a segment ID, data source, name, description and state. Rows where one of these is blank, or where the data source or state is not a valid value, are skipped.
* If a row has no state column, the state is `ACTIVE`.
* A type that is not a valid value is ignored, and the row is still uploaded.
* Values are split on the delimiter. Quoted values are not supported, so a value can't contain the delimiter. Spaces are kept, so don't put spaces after the delimiter.
* Only the first 5,000 rows are processed. Rows after that are counted in `received` but not uploaded.
* Teams can't be set from a CSV file. Use the JSON upload for that.

### Errors

The call returns `400 Bad Request` when:

* `idField` or `nameField` is below `0`.
* `dataSourceField` is `-1` and `dataSource` is not given, or `stateField` is `-1` and `state` is not given.
* The request contains no file, or the file can't be read or is larger than 1,000,000 bytes.

## Response

Both calls return a message with the number of segments received and the number accepted for processing. The counts are strings.

```json
{
  "type": "SegmentUploadMessage",
  "code": "segments.uploaded",
  "text": "Received {{received}} segments and uploaded {{uploaded}}",
  "parameters": {
    "received": "3",
    "uploaded": "3"
  }
}
```

| Key | Description |
| --- | --- |
| `parameters.received` | Number of segments in the request, or rows in the file |
| `parameters.uploaded` | Number of segments accepted for processing. The difference from `received` is the number skipped. |

{% hint style="info" %}
Segments are created and updated in the background after the call returns, so they can take a short while to show up in [/segments](segments.md).
{% endhint %}

## How segments are created and updated

A segment is identified by the network, the data source and the segment ID. Uploading a segment ID that already exists for the same data source updates that segment.

* **New segments** can be seen by all teams, unless you send `team` or `teams`.
* **Name** is replaced on every upload. `description` and `type` are only changed when you send them.
* **Teams**: sending `team` or `teams` replaces the segment's team list, so only those teams can see it. This is applied when `state` is `ACTIVE`. If you leave both out, the existing team list is kept.
* **State** sets the segment's [object state](../api-requests.md#object-state): `ACTIVE` and `INACTIVE` map to the same values, and `ARCHIVED` hides the segment (`HIDDEN`). Use `includeHidden=true` to see archived segments in [/segments](segments.md).
* **Data source** can't be changed. If a segment with the same ID already exists with a different data source, the upload of that segment is ignored, even though it is counted in `uploaded`.

## Data sources

`dataSource` takes one of these values, in upper case. For some data sources, the data source name is added in front of the segment ID, and that is the `id` the segment gets in [/segments](segments.md).

| Value | Segment ID in Adnuntius |
| --- | --- |
| `ADNUNTIUS`, `CXENSE`, `SCHIBSTED`, `FIRST_PARTY` | `segmentId` as sent, e.g. `sports` |
| `ADOBE`, `RELAY42`, `LYTICS`, `GAMMA_SSP`, `PERMUTIVE`, `ADEX` | `segmentId` with the data source name in lower case and a dot in front, e.g. `permutive.1234`. If `segmentId` already starts with that prefix, it is not added again. |

Because segment IDs from `ADNUNTIUS`, `CXENSE`, `SCHIBSTED` and `FIRST_PARTY` are not prefixed, the same `segmentId` from two of these data sources refers to the same segment.
