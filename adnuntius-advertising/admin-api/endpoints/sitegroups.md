# /sitegroups

A site group is a named collection of sites. You put a site in a group with the site's `siteGroups` field (see [/sites](sites.md)). Line items and creatives can then target every site in the group at once with a [site group target](../targeting-object.md#site-group-targets). See [Site Groups](../../admin-ui/inventory/site-groups.md) for how site groups work in the user interface.

```http
GET https://api.adnuntius.com/api/v1/sitegroups?context=<networkId>
```

Requests are authenticated as described in [API Requests](../api-requests.md). To create or update site groups you need a role with the **Manage business** permission. On Marketplace networks, the **Marketplace Publisher Admin** permission also works. See [Marketplace publishers](#marketplace-publishers).

## Calls

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/v1/sitegroups` | List site groups |
| `GET` | `/api/v1/sitegroups/{id}` | Get one site group |
| `HEAD` | `/api/v1/sitegroups/{id}` | Check whether a site group exists. Returns `200 OK` or `404 Not Found`. |
| `POST` | `/api/v1/sitegroups/{id}` | Create or update one site group |
| `POST` | `/api/v1/sitegroups` | Create or update several site groups, sent as a JSON array |

You can't delete site groups. Set `objectState` to `HIDDEN` instead, as described in [Object State](../api-requests.md#object-state).

## Get and list

```http
GET https://api.adnuntius.com/api/v1/sitegroups/sitegroup_1?context=<networkId>
```

| Parameter | Value | Description |
| --- | --- | --- |
| `id` | IDs separated by `;` | Only return these site groups. See [Vectorized Parameters](../api-requests.md#vectorized-parameters). |
| `includeHidden` | Boolean | Also list site groups whose `objectState` is `HIDDEN`. Defaults to `false`. |
| `minimal` | Boolean | Return only `id`, `name`, `objectState`, `network` and `url` for each site group. Defaults to `false`. |

Lists are paged as described in [Paging](../api-requests.md#paging). For sorting and filtering, see [API Filters](../api-filters.md).

You only get the site groups you can see. A site group that has `teams` or an `ownerTeam` is visible to the members of those teams. Users who aren't in one of these teams can't see it, unless their role gives them access to the whole network. A site group with neither is visible to everyone in the network. In responses, `teams` only lists the teams you can see.

## Create and update

`POST` to `/api/v1/sitegroups/{id}` creates the site group if no site group has that ID, and updates it otherwise. The ID is whatever you put in the path, for example `sitegroup_1`. IDs are converted to lower case.

```http
POST https://api.adnuntius.com/api/v1/sitegroups/sitegroup_1?context=<networkId>
```

```json
{
  "name": "News sites",
  "description": "All sites with news content",
  "labels": ["news", "premium"]
}
```

Fields you leave out are not changed, and the `labels` and `teams` collections are replaced as a whole. See [Updating fields](../api-requests.md#updating-fields). References such as `ownerTeam` and the entries in `teams` can be sent as plain ID strings or as objects with an `id`. Fields you are not allowed to change are ignored without an error. See [Who can change which fields](#who-can-change-which-fields).

To create or update several site groups at once, post an array to `/api/v1/sitegroups`. Each object must then include its `id`. All of them are saved, or none are if one fails.

```json
[
  {
    "id": "sitegroup_1",
    "name": "News sites"
  },
  {
    "id": "sitegroup_2",
    "name": "Sports sites"
  }
]
```

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | String | Yes | Your identifier for the site group. Set it in the path, or in each object when you post an array. |
| `name` | String | Yes, on create | Name of the site group. Can't be empty. |
| `description` | String | No | Free-text description |
| `labels` | Array of String | No | Labels for organising and finding site groups |
| `objectState` | `ACTIVE`, `INACTIVE`, `HIDDEN` | No | Defaults to `ACTIVE`. Marketplace Publisher Admins can't set `HIDDEN`; the value is ignored. See [Object State](../api-requests.md#object-state). |
| `teams` | Array of Reference | No | Teams that can see and use the site group. When neither `teams` nor `ownerTeam` is set, everyone in the network can see it. Can't include Marketplace publisher teams. |
| `ownerTeam` | Reference | No | On Marketplace networks, the Marketplace publisher team that owns the site group. Its members can see the site group, and Marketplace Publisher Admins can only update site groups owned by one of their teams. |

### Who can change which fields

| Fields | Who can change them |
| --- | --- |
| `name`, `description`, `labels`, `objectState` | Everyone who can create or update site groups |
| `teams` | Users with the **Manage System** permission, who replace the whole list. Marketplace Publisher Admins whose permission covers the whole network can add and remove Marketplace advertiser teams; other teams on the site group are kept as they are. |
| `ownerTeam` | Users with the **Manage System** permission, at any time. Marketplace Publisher Admins, only when they create the site group. See [Marketplace publishers](#marketplace-publishers). |

### Marketplace publishers

On Marketplace networks, a Marketplace Publisher Admin can create site groups for their own publisher teams and choose which buyer teams can use them. Your publisher teams are the Marketplace publisher teams you have a role in, or, if your Marketplace Publisher Admin permission is for specific teams only, those teams.

```json
{
  "name": "Premium news",
  "ownerTeam": "publisher_team_1",
  "teams": ["buyer_team_1", "buyer_team_2"]
}
```

* You need at least one publisher team. Otherwise the request is rejected with `403 Forbidden`.
* When you create a site group, set `ownerTeam` to one of your publisher teams. If you have only one, you can leave `ownerTeam` out and that team is used. If you have several, send `ownerTeam`.
* You can only update site groups whose `ownerTeam` is one of your publisher teams. Other updates are rejected with `403 Forbidden`. `ownerTeam` is ignored on updates, so you can't move a site group to another owner team.
* `teams` can only be changed if your Marketplace Publisher Admin permission covers the whole network, and then only Marketplace advertiser teams are added or removed.

### Validation

A request is rejected with `400 Bad Request` when:

* `name` is empty, or missing on a new site group
* `teams` includes an active Marketplace publisher team
* an object in a posted array has no `id`

In these cases the site group is saved, but gets a warning in `validationWarnings` (see [Validation Warnings](../api-requests.md#validation-warnings)):

| Warning | When |
| --- | --- |
| The site group is not active | `objectState` is `INACTIVE` or `HIDDEN` |
| The owner team is not active | The `ownerTeam` is not `ACTIVE` |
| The owner team must be a Marketplace publisher team | `ownerTeam` is a team of another type |
| The site group has no active advertiser teams | The `ownerTeam` is a Marketplace publisher team and none of the `teams` is active |

### Read-only fields

| Field | Type | Description |
| --- | --- | --- |
| `network` | Reference | The network the site group belongs to |
| `validationWarnings` | Array of Object | Problems with the site group. See [Validation](#validation). |
| `createUser`, `updateUser` | Reference | Who created and last updated the site group |
| `createTime`, `updateTime` | Date (ISO-8601) | When the site group was created and last updated |
| `url` | String | API path of the site group |

## Response

The response is the saved site group, with the read-only fields added. If you post an array with more than one object, the saved site groups are returned in `results`; an array with a single object returns that object on its own.

References in the response are objects with an `id`, and a `name` and `url` for objects you can see.

```json
{
  "id": "sitegroup_1",
  "network": { "id": "<networkId>" },
  "name": "News sites",
  "description": "All sites with news content",
  "labels": ["news", "premium"],
  "teams": [],
  "objectState": "ACTIVE",
  "validationWarnings": [],
  "createUser": { "id": "user_1" },
  "createTime": "2026-03-02T10:15:00Z",
  "updateUser": { "id": "user_1" },
  "updateTime": "2026-03-02T10:15:00Z",
  "url": "/api/v1/sitegroups/sitegroup_1"
}
```

## Using site groups

### Add sites to a site group

Membership is stored on the site, not on the site group. Set the site's `siteGroups` field to the site groups it belongs to. A site can be in several site groups.

```http
POST https://api.adnuntius.com/api/v1/sites/site_1?context=<networkId>
```

```json
{
  "siteGroups": ["sitegroup_1", "sitegroup_2"]
}
```

`siteGroups` is replaced as a whole, so send every site group the site should be in. See [/sites](sites.md).

A site that has an `ownerTeam` can only be added to site groups that have no `ownerTeam` or the same `ownerTeam` as the site. If you change the site's `siteGroups` and one of them has a different owner team, the site update is rejected with a validation error.

### Target a site group

Add a `siteGroupTarget` to the targeting of a line item or creative. The line item or creative can then be delivered to ad units on any site in the listed site groups.

```json
{
  "targeting": {
    "siteGroupTarget": {
      "siteGroups": [{ "id": "sitegroup_1" }]
    }
  }
}
```

See [Site group targets](../targeting-object.md#site-group-targets) in the targeting object.
