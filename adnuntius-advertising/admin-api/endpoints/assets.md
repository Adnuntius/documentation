# /assets

Assets are the files a creative is built from: images, videos, audio, fonts, HTML5 packages and text files such as HTML, CSS and JavaScript. Every asset belongs to one [creative](creatives.md), and the creative's layout decides how its assets are used.

```http
GET https://api.adnuntius.com/api/v1/assets/<creativeId>?context=<networkId>
```

Requests are authenticated as described in [API Requests](../api-requests.md). To read assets you need access to the creative. To upload or change assets you need the **Manage Advertising** permission, or access to the creative as a Marketplace advertiser or self-service advertiser.

## Calls

All paths start with the ID of the creative the assets belong to.

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/v1/assets/{creativeId}` | List the assets of a creative |
| `GET` | `/api/v1/assets/{creativeId}/{assetId}` | Get one asset |
| `HEAD` | `/api/v1/assets/{creativeId}/{assetId}` | Check whether the asset exists on the creative |
| `POST` | `/api/v1/assets/{creativeId}/{assetId}` | Multipart: [upload a file](#upload-a-file). JSON: [update, create or copy](#update-create-and-copy-with-json) an asset. |
| `POST` | `/api/v1/assets/{creativeId}` | Multipart: [upload several files](#upload-several-files) and get layout suggestions. JSON: update several assets, sent as an array. |

The request's `Content-Type` decides which `POST` you get: `multipart/form-data` for uploads, `application/json` for JSON.

Assets can't be deleted. Set `objectState` to `HIDDEN` instead, as described in [Object State](../api-requests.md#object-state).

## Get and list

```http
GET https://api.adnuntius.com/api/v1/assets/creative_1?context=<networkId>
GET https://api.adnuntius.com/api/v1/assets/creative_1/asset_1?context=<networkId>
```

Getting a single asset returns the asset object. You get `404 Not Found` if the asset doesn't exist or belongs to another creative. Hidden assets are returned when you ask for them by ID.

Listing returns a plain JSON array of assets, not a paged object with `totalCount`.

| Parameter | Value | Description |
| --- | --- | --- |
| `id` | IDs separated by `;` | Only return these assets. See [Vectorized Parameters](../api-requests.md#vectorized-parameters). |
| `includeHidden` | Boolean | Also list assets whose `objectState` is `HIDDEN`. Defaults to `false`. |
| `concise` | Boolean | With `true`, the supporting files of recognised HTML5 packages are left out, so each package is listed as its main HTML file only. See [HTML5 and other zip files](#html5-and-other-zip-files). |
| `responseType` | `STANDARD`, `LAYOUT_SUGGESTIONS` | `LAYOUT_SUGGESTIONS` returns the assets together with the layouts they fit. See [Layout suggestions](#layout-suggestions). |
| `page`, `pageSize` | Integer | The list holds at most `pageSize` assets, 100 by default. The first page is `1`. Because there is no `totalCount`, keep asking for the next page until you get fewer than `pageSize` assets. |

For sorting and filtering, see [API Filters](../api-filters.md).

## Upload a file

Send the file as `multipart/form-data` to `/api/v1/assets/{creativeId}/{assetId}`. You choose the asset ID. If an asset with that ID already exists on the creative, its file is replaced and the ID stays the same. If the ID is used by an asset on another creative, you get `404 Not Found`.

{% tabs %}
{% tab title="cURL" %}
```bash
curl -H "Authorization: Bearer <token>" \
  -F file=@leaderboard.png \
  "https://api.adnuntius.com/api/v1/assets/creative_1/asset_1?context=<networkId>"
```
{% endtab %}

{% tab title="Node.js" %}
Uses the `fetch`, `FormData` and `Blob` that are built into Node.js 18 and later.

```javascript
const fs = require("fs");

const token = "<token>";
const networkId = "<networkId>";
const creativeId = "creative_1";
const assetId = "asset_1";

const form = new FormData();
form.append("file", new Blob([fs.readFileSync("./leaderboard.png")]), "leaderboard.png");

fetch(`https://api.adnuntius.com/api/v1/assets/${creativeId}/${assetId}?context=${networkId}`, {
  method: "POST",
  headers: { Authorization: `Bearer ${token}` },
  body: form
})
  .then((response) => response.json())
  .then((asset) => console.log(asset.mimeType, asset.width, asset.height));
```
{% endtab %}
{% endtabs %}

| Form part | Description |
| --- | --- |
| The file | Exactly one file. The part can have any name. The file name you give the part is stored as `fileName` and helps detect the file type. |
| `transcodeConfig` | Optional. A JSON string with transcoding settings for a video. See [Video transcoding](#video-transcoding). |

The response is the new or updated asset. A zip file is unpacked into several assets instead. See [HTML5 and other zip files](#html5-and-other-zip-files).

### What happens to the file

* The file type is detected from the file's content and name, and stored as `mimeType`. Files of a type that isn't supported are rejected. See [Supported file types](#supported-file-types).
* The file is stored on the Adnuntius CDN, and its address is returned in `cdnId`.
* For images, `width` and `height` are read from the file. Uploaded JPEG, PNG and GIF images larger than 3,000 bytes and at least 50 pixels wide also get a smaller preview copy in `previewCdnId`. Images from a zip don't.
* JPEG images larger than 300,000 bytes are saved as progressive JPEGs when the result looks the same. `fileSizeBytes` is the size of the stored file.
* For videos, `width`, `height`, `duration` and `kbps` are read from the file. For MP3 audio, `duration` and `kbps`.
* Text files (HTML, CSS, JavaScript, JSON, CSV, VTT, SRT, plain text) are also stored as text in `content`.

### Limits

* A request can be at most 500 MB.
* Empty files are rejected. JavaScript files inside a zip are the exception.
* Text files must be smaller than 1,000,000 bytes. CSS and JavaScript files in a recognised HTML5 package are exempt.
* The `width` and `height` read from an image or video must be greater than zero. SVG images are exempt.
* For self-service advertisers, and Marketplace advertisers on products whose workflow locks creative changes, assets on a line item's creatives can only be uploaded or changed while the line item is still a proposal (`userState` is `PROPOSED`).

### Supported file types

| Kind | `mimeType` values |
| --- | --- |
| Images | `IMAGE_GIF`, `IMAGE_JPEG`, `IMAGE_PJPEG`, `IMAGE_PNG`, `IMAGE_X_PNG`, `IMAGE_SVG`, `IMAGE_WEBP` |
| Video | `VIDEO_MP4`, `VIDEO_M4V`, `VIDEO_X_M4V`, `VIDEO_WEBM`, `VIDEO_QUICKTIME`, `VIDEO_HLS`, `VIDEO_DASH` |
| Audio | `AUDIO_MP3` |
| Text | `TEXT_HTML`, `TEXT_XHTML`, `TEXT_CSS`, `TEXT_JAVASCRIPT`, `APPLICATION_JAVASCRIPT`, `APPLICATION_JSON`, `TEXT_CSV`, `TEXT_PLAIN`, `TEXT_VTT`, `TEXT_SRT` |
| Fonts | `APPLICATION_FONT_WOFF`, `APPLICATION_X_FONT_WOFF`, `APPLICATION_X_WOFF`, `APPLICATION_X_FONT_TTF`, `APPLICATION_X_FONT_OTF`, `APPLICATION_MS_FONT_OBJECT` |
| Spreadsheets | `APPLICATION_XLS`, `APPLICATION_XLSX` |
| Other | `APPLICATION_OCTET_STREAM`, for files whose type can't be detected |

Zip files are unpacked, as described below. Flash files and types not listed here, such as TIFF images, are rejected.

## HTML5 and other zip files

Upload a zip file the same way as any other file. Each file in the zip becomes its own asset on the creative, with the IDs `<assetId>_1`, `<assetId>_2` and so on. Numbers that are already in use are skipped. The response lists the new assets:

```json
{
  "results": [
    {
      "id": "asset_1_1",
      "mimeType": "TEXT_HTML",
      "fileName": "index.html",
      "htmlCreativeType": "GOOGLE_WEB_DESIGNER",
      "primaryHtmlAsset": true,
      "zipName": "spring-banner.zip",
      "htmlUrls": {
        "Destination": "https://www.example.com/spring"
      },
      "url": "/api/v1/assets/creative_1/asset_1_1"
    },
    {
      "id": "asset_1_2",
      "mimeType": "IMAGE_PNG",
      "fileName": "images/background.png",
      "htmlCreativeType": "GOOGLE_WEB_DESIGNER",
      "primaryHtmlAsset": false,
      "zipName": "spring-banner.zip",
      "url": "/api/v1/assets/creative_1/asset_1_2"
    }
  ],
  "totalCount": 2
}
```

The assets in this example are shortened.

* Send the zip with the part content type `application/zip`, `application/x-zip-compressed`, `application/x-compressed`, `multipart/x-zip` or `application/octet-stream`. With any other content type the zip isn't unpacked, and the upload fails.
* Folders, hidden files (names starting with `.`) and `__MACOSX` folders are skipped. So are files of types that aren't supported, except Flash files, which make the whole upload fail.
* The files in the zip can add up to at most 500 MB uncompressed.
* `fileName` keeps the file's path inside the zip, and every asset gets the zip's name in `zipName` and the address of the original zip in `zipCdnId`.

When the zip is an HTML5 ad from a tool Adnuntius recognises, every asset from it gets `htmlCreativeType`, the main HTML file gets `primaryHtmlAsset: true`, and the click-through URLs found in the HTML are stored in `htmlUrls` on that file. The recognised tools are:

| `htmlCreativeType` | Tool |
| --- | --- |
| `GOOGLE_WEB_DESIGNER` | Google Web Designer |
| `ADOBE_ANIMATE` | Adobe Animate |
| `ADOBE_EDGE_5` | Adobe Edge Animate |
| `TUMULT_HYPE_3` | Tumult Hype |
| `ADFORM_STUDIO` | Adform Studio |
| `ADLAYER` | Adlayer |
| `ADNAMI` | Adnami |
| `BANNERFLOW` | Bannerflow |
| `TACTIC` | Tactic |
| `CREATOPY` | Creatopy |
| `BASIC` | Any other HTML ad |

## Upload several files

Send several files as `multipart/form-data` to `/api/v1/assets/{creativeId}`. Each file becomes an asset with a generated ID, and zip files are unpacked as described above. A `transcodeConfig` part applies to every video in the request.

```bash
curl -H "Authorization: Bearer <token>" \
  -F image1=@leaderboard.png \
  -F image2=@skyscraper.png \
  "https://api.adnuntius.com/api/v1/assets/creative_1?context=<networkId>"
```

The response has the new assets and the layouts they fit, as described in the next section.

## Layout suggestions

After [uploading several files](#upload-several-files), or when you list assets with `responseType=LAYOUT_SUGGESTIONS`, you get the assets together with suggested layouts:

```json
{
  "results": [
    {
      "id": "asset_1",
      "mimeType": "IMAGE_PNG",
      "fileName": "leaderboard.png",
      "fileSizeBytes": 48211,
      "width": 728,
      "height": 90,
      "url": "/api/v1/assets/creative_1/asset_1"
    }
  ],
  "totalCount": 1,
  "layoutSuggestions": [
    {
      "layout": {
        "id": "layout_1",
        "name": "Image with click-through"
      },
      "layoutParameters": {
        "image": {
          "id": "asset_1",
          "url": "/api/v1/assets/creative_1/asset_1"
        }
      }
    }
  ]
}
```

The assets and the layout in this example are shortened. `layout` is the full layout object.

| Key | Description |
| --- | --- |
| `results` | The assets |
| `totalCount` | Number of assets in `results` |
| `layoutSuggestions` | Layouts the assets fit, each with a `layout` and the `layoutParameters` that place the assets in it |

Only active, valid layouts on your network are considered. A layout is suggested when each of its mandatory asset components can be filled by a different asset whose file type, file size and aspect ratio meet the component's requirements. Layouts that use every asset come first, followed by layouts that use only some of them.

`layoutParameters` maps each component's tag to an asset, in the same form you use in the `layoutParameters` of a [creative](creatives.md).

## Update, create and copy with JSON

`POST` an asset as `application/json` to `/api/v1/assets/{creativeId}/{assetId}`. What happens depends on whether the asset ID already exists on the creative.

To send several assets at once, `POST` a JSON array to `/api/v1/assets/{creativeId}`. Each asset in the array must have an `id`. Either all of them are saved or none are. With one asset in the array, the response is that asset; with more, it is an object with `results` and `totalCount`.

### Update an asset

For an existing asset, you can change only these fields. Other fields you send are ignored, so to change the file itself, [upload a new file](#upload-a-file) to the same asset ID.

```json
{
  "fileName": "leaderboard-spring.png",
  "objectState": "INACTIVE"
}
```

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `fileName` | String | No | The file name. Sending `null` leaves it unchanged. |
| `objectState` | `ACTIVE`, `INACTIVE`, `HIDDEN` | No | Defaults to `ACTIVE` |
| `htmlUrls` | Object | No | Click-through URLs of an HTML5 package, keyed by click tag name. The whole map is replaced. See [HTML5 and other zip files](#html5-and-other-zip-files). |

An asset can't be moved to another creative.

### Create a text asset

If the asset ID doesn't exist yet, the asset is created from the JSON. This lets you create a text asset, such as an HTML snippet or a stylesheet, without uploading a file.

```http
POST https://api.adnuntius.com/api/v1/assets/creative_1/asset_2?context=<networkId>
```

```json
{
  "mimeType": "TEXT_HTML",
  "fileName": "banner.html",
  "content": "<div class=\"banner\">Spring sale</div>",
  "fileSizeBytes": 37
}
```

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `mimeType` | One of the text types in [Supported file types](#supported-file-types) | Yes | The type of the text |
| `content` | String | Yes | The text |
| `fileSizeBytes` | Integer | Yes | The size of `content` in bytes. Must be greater than zero and less than 1,000,000. It is not calculated for you. |
| `fileName` | String | No | A file name for the asset |
| `objectState` | `ACTIVE`, `INACTIVE`, `HIDDEN` | No | Defaults to `ACTIVE` |

### Copy an asset to another creative

You can also create an asset by posting an existing asset, as you got it from a `GET`, to a new asset ID on another creative. The new asset gets the file type, size, dimensions, content, file address and HTML5 details of the posted asset, and uses the same stored file, so nothing is uploaded again.

```http
GET https://api.adnuntius.com/api/v1/assets/creative_1/asset_1?context=<networkId>
POST https://api.adnuntius.com/api/v1/assets/creative_2/asset_3?context=<networkId>
```

The `cdnId` of the copy has a query string added to it, which is expected.

## Video transcoding

When video transcoding is turned on for your network, uploaded videos are converted into several output formats in the background, such as streaming formats and MP4 files in different sizes. Your network's transcoding settings decide which outputs are made. The progress of each output is shown in the asset's `transcode` field. When transcoding is off for your network, videos are stored as uploaded and `transcodeConfig` has no effect.

To change the settings for one video, send a `transcodeConfig` part with the upload:

```bash
curl -H "Authorization: Bearer <token>" \
  -F file=@spring-spot.mp4 \
  -F 'transcodeConfig={"input":{"crop":{"x":0,"y":0,"width":1280,"height":720}}}' \
  "https://api.adnuntius.com/api/v1/assets/creative_1/asset_4?context=<networkId>"
```

Each of the three top-level keys you send replaces your network's setting for that key. Keys you leave out keep the network's setting.

| Key | Type | Description |
| --- | --- | --- |
| `enabled` | Boolean | `false` skips transcoding for this video |
| `input` | Object | Changes to the video before it is converted. See the table below. |
| `outputs` | Object | The outputs to make, keyed by output name. Replaces the network's whole set of outputs. Each output has a `type`: `dash`, `hls`, `mpeg4`, `quicktime` or `jpg` (a preview image), plus settings for that type. To change outputs, start from the `transcodeConfig` of an existing video asset. |

| `input` key | Fields | Rules |
| --- | --- | --- |
| `crop` | `x`, `y`, `width`, `height` (Integer) | All must be even numbers, `width` and `height` at least 2, and the area must fit inside the video |
| `prerollImage` | `imageCdnId` (String, the image's address), `seconds` (Integer) | Shows an image before the video. `imageCdnId` is required, and `seconds` must be from 1 to 59. |
| `imageOverlay` | `imageCdnId` (String), `imageX`, `imageY`, `opacity` (Integer) | Puts an image on top of the video. `imageCdnId` is required, and `imageX` and `imageY` must be even numbers. |

When the video is transcoded, its `width` and `height` must be even numbers of at least 2, or the upload is rejected. Send `transcodeConfig` with the upload: posting it later with JSON has no effect once transcoding has started.

The `transcode` field on the asset has one entry per output:

```json
{
  "transcode": {
    "hls": {
      "status": "SUCCESS",
      "cdnId": "https://assets.example.com/video/spring-spot.m3u8",
      "bps": 2500000,
      "width": 1280,
      "height": 720,
      "mimeType": "application/x-mpegURL"
    },
    "mpeg4_720": {
      "status": "QUEUED",
      "mimeType": "video/mp4"
    }
  }
}
```

| Key | Description |
| --- | --- |
| `status` | `QUEUED`, `SUCCESS` or `ERROR` |
| `errorMessage` | Why the output failed |
| `cdnId` | Address of the finished output |
| `bps` | Bitrate of the output, in bits per second |
| `width`, `height` | Size of the output |
| `mimeType` | Standard MIME type of the output, such as `video/mp4` |

## Response

An asset looks like this:

```json
{
  "id": "asset_1",
  "objectState": "ACTIVE",
  "network": {
    "id": "network_1",
    "url": "/api/v1/networks/network_1"
  },
  "mimeType": "IMAGE_PNG",
  "fileName": "leaderboard.png",
  "cdnId": "https://assets.example.com/9f2c4e7a.png",
  "previewCdnId": "https://assets.example.com/1b8d3f60.png",
  "primaryHtmlAsset": false,
  "fileSizeBytes": 48211,
  "width": 728,
  "height": 90,
  "transcode": {},
  "createTime": "2026-03-02T09:15:00Z",
  "updateTime": "2026-03-02T09:15:00Z",
  "validationWarnings": [],
  "url": "/api/v1/assets/creative_1/asset_1"
}
```

Fields without a value may be left out. Fields you can set are described in [Update, create and copy with JSON](#update-create-and-copy-with-json). Everything else is set when the file is uploaded.

### File

| Field | Type | Description |
| --- | --- | --- |
| `id` | String | The asset ID |
| `objectState` | `ACTIVE`, `INACTIVE`, `HIDDEN` | The asset's state |
| `fileName` | String | The uploaded file's name. For files from a zip, the path inside the zip. |
| `mimeType` | See [Supported file types](#supported-file-types) | The file type |
| `fileSizeBytes` | Integer | Size of the stored file in bytes |
| `cdnId` | String | Address of the stored file |
| `previewCdnId` | String | Address of a smaller, lower-quality copy of an image, for fast previews |
| `content` | String | The text of a text asset |

### Dimensions and duration

| Field | Type | Description |
| --- | --- | --- |
| `width` | Integer | Width in pixels of an image or video |
| `height` | Integer | Height in pixels of an image or video |
| `duration` | Number | Length of a video or MP3 file, in seconds |
| `kbps` | Number | Approximate data rate of a video or MP3 file, calculated from its size and length |

### HTML5 packages

| Field | Type | Description |
| --- | --- | --- |
| `htmlCreativeType` | See [HTML5 and other zip files](#html5-and-other-zip-files) | The tool the HTML5 package was made with |
| `primaryHtmlAsset` | Boolean | `true` on the main HTML file of an HTML5 package |
| `htmlUrls` | Object | Click-through URLs found in the main HTML file, keyed by click tag name |
| `zipName` | String | Name of the zip file the asset came from |
| `zipCdnId` | String | Address of the original zip file |

### Video transcoding

| Field | Type | Description |
| --- | --- | --- |
| `transcodeConfig` | Object | The transcoding settings used for a video. See [Video transcoding](#video-transcoding). |
| `transcode` | Object | The transcoded outputs and their status, keyed by output name |

### Read-only fields

| Field | Type | Description |
| --- | --- | --- |
| `network` | Reference | The network |
| `createTime` | Date | When the asset was created |
| `createUser` | Reference | The user who created the asset. May be left out for self-service advertisers. |
| `updateTime` | Date | When the asset was last changed |
| `updateUser` | Reference | The user who last changed the asset. May be left out for self-service advertisers. |
| `validationWarnings` | Array of Object | Problems with the asset, for example that it isn't `ACTIVE`. See [Validation Warnings](../api-requests.md#validation-warnings). |
| `url` | String | API path of the asset |
