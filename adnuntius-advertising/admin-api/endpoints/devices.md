# /devices

The devices endpoint lists the device types, operating systems and device brands you can target. You use these values in `deviceTargets` in the [targeting object](../targeting-object.md#device-targets) on line items, creatives and other objects that have targeting.

```http
GET https://api.adnuntius.com/api/v1/devices?context=<networkId>
```

Requests are authenticated as described in [API Requests](../api-requests.md). You need access to Advertising or Data on the network.

The endpoint takes no other parameters. There is no paging or filtering, and the list is the same on every network.

## Response

The response has one entry per field in a device target: `targetedBrands`, `targetedOSes` and `targetedDeviceTypes`.

```json
{
  "results": [
    {
      "group": "targetedBrands",
      "properties": [
        { "param": "targetedBrands", "value": "OTHERS", "example": "targetedBrands=OTHERS" },
        { "param": "targetedBrands", "value": "SAMSUNG", "example": "targetedBrands=SAMSUNG" },
        { "param": "targetedBrands", "value": "XIAOMI", "example": "targetedBrands=XIAOMI" },
        { "param": "targetedBrands", "value": "OPPO", "example": "targetedBrands=OPPO" },
        { "param": "targetedBrands", "value": "VIVO", "example": "targetedBrands=VIVO" },
        { "param": "targetedBrands", "value": "REALME", "example": "targetedBrands=REALME" },
        { "param": "targetedBrands", "value": "LENOVO", "example": "targetedBrands=LENOVO" },
        { "param": "targetedBrands", "value": "HUAWEI", "example": "targetedBrands=HUAWEI" },
        { "param": "targetedBrands", "value": "TRANSSION", "example": "targetedBrands=TRANSSION" },
        { "param": "targetedBrands", "value": "HONOR", "example": "targetedBrands=HONOR" }
      ]
    },
    {
      "group": "targetedOSes",
      "properties": [
        { "param": "targetedOSes", "value": "OTHERS", "example": "targetedOSes=OTHERS" },
        { "param": "targetedOSes", "value": "ANDROID", "example": "targetedOSes=ANDROID" },
        { "param": "targetedOSes", "value": "APPLE", "example": "targetedOSes=APPLE" },
        { "param": "targetedOSes", "value": "WINDOWS", "example": "targetedOSes=WINDOWS" }
      ]
    },
    {
      "group": "targetedDeviceTypes",
      "properties": [
        { "param": "targetedDeviceTypes", "value": "OTHERS", "example": "targetedDeviceTypes=OTHERS" },
        { "param": "targetedDeviceTypes", "value": "MOBILE", "example": "targetedDeviceTypes=MOBILE" },
        { "param": "targetedDeviceTypes", "value": "TABLET", "example": "targetedDeviceTypes=TABLET" },
        { "param": "targetedDeviceTypes", "value": "DESKTOP", "example": "targetedDeviceTypes=DESKTOP" },
        { "param": "targetedDeviceTypes", "value": "TV", "example": "targetedDeviceTypes=TV" },
        { "param": "targetedDeviceTypes", "value": "READER", "example": "targetedDeviceTypes=READER" },
        { "param": "targetedDeviceTypes", "value": "CONSOLE", "example": "targetedDeviceTypes=CONSOLE" }
      ]
    }
  ],
  "totalCount": 3
}
```

| Key | Type | Description |
| --- | --- | --- |
| `results` | Array of Object | One entry per device target field |
| `results[].group` | String | The field in a device target: `targetedBrands`, `targetedOSes` or `targetedDeviceTypes` |
| `results[].properties` | Array of Object | The values you can use in that field |
| `properties[].param` | String | The field name, the same as `group` |
| `properties[].value` | String | A value you can put in the field |
| `properties[].example` | String | The field and value written as `param=value` |
| `totalCount` | Integer | Number of entries in `results` (always `3`) |

## Values

| Device target field | Values |
| --- | --- |
| `targetedDeviceTypes` | `OTHERS`, `MOBILE`, `TABLET`, `DESKTOP`, `TV`, `READER`, `CONSOLE` |
| `targetedOSes` | `OTHERS`, `ANDROID`, `APPLE`, `WINDOWS` |
| `targetedBrands` | `OTHERS`, `SAMSUNG`, `XIAOMI`, `OPPO`, `VIVO`, `REALME`, `LENOVO`, `HUAWEI`, `TRANSSION`, `HONOR` |

* `OTHERS` matches devices that are not recognised as any of the other values in the field.
* `DESKTOP` also covers laptops.
* `APPLE` in `targetedOSes` covers both iOS and macOS.
* `targetedBrands` lists Android device brands only. To target Apple devices, use `APPLE` in `targetedOSes`.

## Use in targeting

Put the values in a device target on a line item or creative. See [Device targets](../targeting-object.md#device-targets) in the targeting object.

```json
{
  "targeting": {
    "deviceTargets": [
      {
        "targetedDeviceTypes": ["MOBILE", "TABLET"],
        "targetedOSes": ["ANDROID"],
        "targetedBrands": []
      }
    ]
  }
}
```

{% hint style="warning" %}
Values that are not in the list are not rejected when you save targeting. In `targetedOSes`, `IOS` and values starting with `MAC` (such as `MACINTOSH`) are read as `APPLE`. Other unknown values, such as values from older versions of this list (`WINDOWS_PHONE`, `LINUX`, `NOKIA` …) or a misspelling, are read as `OTHERS`. Don't send `APPLE` in `targetedBrands`. Check your values against this endpoint before you save.
{% endhint %}
