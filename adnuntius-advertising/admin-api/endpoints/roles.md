# /roles

A role is a named set of permissions. You give a role to a user in the network or in a team (see [/users](users.md)), and the role's permissions decide what that user can do there. Teams decide which objects a user can reach, and roles decide which actions the user can take on them.

```http
GET https://api.adnuntius.com/api/v1/roles?context=<networkId>
```

Requests are authenticated as described in [API Requests](../api-requests.md). For how to set up roles in the user interface, see [Roles](../../admin-ui/users/users-teams-and-roles-2.md).

## Calls

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/v1/roles` | List roles |
| `GET` | `/api/v1/roles/{id}` | Get one role |
| `HEAD` | `/api/v1/roles/{id}` | Check that a role exists. Returns `200` or `404`. |
| `POST` | `/api/v1/roles/{id}` | Create or update one role |
| `POST` | `/api/v1/roles` | Create or update several roles in one request |

## How roles are used

Every role has a `scope` and an `application`:

* A **network role** (`"scope": "NETWORK"`) is given to a user without a team and applies to the whole network. It holds network permissions such as `MANAGE_SYSTEM` or `MANAGE_LAYOUTS`.
* A **team role** (`"scope": "TEAM"`) is given to a user together with a team and applies to the objects that belong to that team. It holds team permissions such as `MANAGE_ADVERTISING` or `RUN_REPORTS`.
* The `application` says which Adnuntius product the role is for: `ADVERTISING`, `DATA` (Adnuntius Data) or `POLITICAL` (political advertising).

You assign roles in the user's `userRoles`. A team role is listed with its `team`; a network role is listed without one:

```json
{
  "userRoles": {
    "rolesByNetwork": [
      {
        "network": { "id": "<networkId>" },
        "roles": [
          { "role": { "id": "role_network_admin" } },
          { "role": { "id": "role_1" }, "team": { "id": "team_1" } }
        ]
      }
    ]
  }
}
```

A user can have one role per application in the network, and one role per application in each team. A user with an Advertising team role must also have an Advertising network role. If a user should have no network-wide permissions, give them a network role with an empty `permissions` list.

## Get and list

```http
GET https://api.adnuntius.com/api/v1/roles?context=<networkId>&id=role_1;role_2
```

| Parameter | Value | Description |
| --- | --- | --- |
| `id` | IDs separated by `;` | Only return these roles |

The list is paged and leaves out `HIDDEN` roles unless you send `includeHidden=true`. See [API Requests](../api-requests.md) for paging and the other common parameters, and [API Filters](../api-filters.md) for filtering.

The list only contains the roles your own permissions let you see:

| Your permissions | Roles in the list |
| --- | --- |
| `MANAGE_SYSTEM`, `DATA_ADMIN` or `POLITICAL_ADMIN` | All roles for the applications you have access to on the network |
| `AX_PUBLISHER_ADMIN` or `AX_PUBLISHER_TEAM_ADMIN` | Your own roles, Advertising roles with no permissions, and roles with `AX_PUBLISHER` or `AX_PUBLISHER_ADMIN` |
| `AX_ADVERTISER_ADMIN` or `AX_ADVERTISER_TEAM_ADMIN` | Your own roles, Advertising roles with no permissions, and roles with `AX_ADVERTISER` or `AX_ADVERTISER_ADMIN` |
| `SELF_SERVICE_USER_ADMIN` | Your own roles, Advertising roles with no permissions, and roles with `SELF_SERVICE_OWN_ADVERTISING` |
| Anything else | Only your own roles |

The rows are checked from the top, and the first one that matches decides the list.

## Create and update

To create or update a role you need the admin permission for the role's application in your network role:

| Role `application` | Permission you need |
| --- | --- |
| `ADVERTISING` | `MANAGE_SYSTEM` |
| `DATA` | `DATA_ADMIN` |
| `POLITICAL` | `POLITICAL_ADMIN` |

The application must also be enabled on the network.

{% hint style="warning" %}
Roles can't be saved with an [API key](../../admin-ui/admin/api-keys.md). Use an access token from a user who signed in with a two-factor code or a passkey. A password-only session gets `400` with `error.two.factor.auth.required`. See [Two-factor authentication](authenticate.md#two-factor-authentication).
{% endhint %}

The `id` in the path is the identifier you choose for the role. IDs are stored in lower case and can be up to 100 characters. Whitespace and the characters `& ? / \ [ ] { } $` are not allowed.

```http
POST https://api.adnuntius.com/api/v1/roles/role_1?context=<networkId>
```

```json
{
  "name": "Campaign manager",
  "description": "Manages campaigns and runs reports for the team",
  "application": "ADVERTISING",
  "scope": "TEAM",
  "permissions": [
    "MANAGE_ADVERTISING",
    "RUN_REPORTS"
  ]
}
```

To create or update several roles at once, post an array to `/api/v1/roles`. Each object must then include its `id`. All of them are saved, or none are if one fails validation.

```json
[
  {
    "id": "role_network_admin",
    "name": "Network admin",
    "application": "ADVERTISING",
    "scope": "NETWORK",
    "permissions": [
      "MANAGE_SYSTEM",
      "MANAGE_BUSINESS",
      "MANAGE_LAYOUTS",
      "MANAGE_REPORT_TEMPLATES"
    ]
  },
  {
    "id": "role_no_network_access",
    "name": "No network permissions",
    "application": "ADVERTISING",
    "scope": "NETWORK",
    "permissions": []
  }
]
```

When you update a role, always send `permissions`, `scope` and `application` together with the fields you change. `permissions` replaces the role's whole list of permissions.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | String | Yes | Your identifier for the role. Set it in the path, or in each object when you post an array. |
| `name` | String | Yes, on create | Name of the role |
| `description` | String | No | Free-text description |
| `application` | `ADVERTISING`, `DATA`, `POLITICAL` | No | The product the role is for. Defaults to `ADVERTISING`. Every permission in the role must belong to this application. |
| `scope` | `NETWORK`, `TEAM` | No | Whether the role is a network role or a team role. Defaults to `TEAM`. Every permission in the role must have this scope. |
| `permissions` | Array of permission values | No | What users with this role can do. See [Permissions](#permissions). Defaults to an empty list. |
| `objectState` | `ACTIVE`, `INACTIVE`, `HIDDEN` | No | Defaults to `ACTIVE`. A role that is not `ACTIVE` gets a validation warning. See [API Requests](../api-requests.md#object-state). |

### Read-only fields

| Field | Type | Description |
| --- | --- | --- |
| `network` | Reference | The network the role belongs to |
| `validationWarnings` | Array of Object | Warnings about the saved role. See [Validation Warnings](../api-requests.md#validation-warnings). |
| `createUser`, `updateUser` | Reference | Who created and last updated the role |
| `createTime`, `updateTime` | Date (ISO-8601) | When the role was created and last updated |
| `url` | String | API path of the role |

## Permissions

A permission can only be added to a role with the same `scope` and `application`. Team permissions with a team type in the tables below can only be used in teams of that type (the team's `type`, see [/teams](teams.md)). This is checked when you give the role to a user in a team.

### Advertising, network scope

| Permission | Lets the user |
| --- | --- |
| `MANAGE_SYSTEM` | Manage system objects: the network, teams, users and roles |
| `MANAGE_BUSINESS` | Manage advertisers and earnings accounts |
| `MANAGE_LAYOUTS` | Manage layouts |
| `MANAGE_REPORT_TEMPLATES` | Manage report templates |
| `MANAGE_NETWORK_DASHBOARDS` | Manage the network's dashboards |
| `MANAGE_CDN` | Upload and update files on the CDN that are not linked to a creative |
| `VIEW_ALL_OBJECTS` | View all team and user objects in the network, also in teams the user doesn't belong to |
| `DOWNLOAD_LOGS` | Download ad server logs |
| `SELF_SERVICE_USER_ADMIN` | Create self-service users |
| `AX_ADVERTISER_ADMIN` | Administer Marketplace advertiser teams and their users, limited to teams where the user also has a role |
| `AX_PUBLISHER_ADMIN` | Administer Marketplace publisher teams and their users, limited to teams where the user also has a role |

### Advertising, team scope

| Permission | Team type | Lets the user |
| --- | --- | --- |
| `MANAGE_ADVERTISING` | Any | Manage orders, line items, creatives and assets |
| `MANAGE_PUBLISHING` | Any | Manage sites and ad units |
| `RUN_REPORTS` | Any | Run reports |
| `MANAGE_AUDIENCES` | `AX_ADVERTISER` | Manage audiences |
| `AX_ADVERTISER` | `AX_ADVERTISER` | Buy as a Marketplace advertiser: manage advertising and run reports, with the restrictions that apply to Marketplace buyers |
| `AX_ADVERTISER_TEAM_ADMIN` | `AX_ADVERTISER` | Administer the Marketplace advertiser team. Needs `AX_ADVERTISER` in the same role. |
| `AX_PUBLISHER` | `AX_PUBLISHER` | Sell as a Marketplace publisher: manage publishing and run reports, with the restrictions that apply to Marketplace publishers |
| `AX_PUBLISHER_TEAM_ADMIN` | `AX_PUBLISHER` | Administer the Marketplace publisher team. Needs `AX_PUBLISHER` in the same role. |
| `CREATIVE_AGENCY` | `CREATIVE_AGENCY` | Create and update creatives and creative sets as a Marketplace creative agency |
| `SELF_SERVICE_OWN_ADVERTISING` | `SUI` | Manage only their own advertising, as a self-service advertiser |

### Data

| Permission | Scope | Lets the user |
| --- | --- | --- |
| `DATA_ADMIN` | `NETWORK` | Administer Adnuntius Data for the network |
| `MANAGE_DATA` | `TEAM` | Manage segments and folders in Adnuntius Data |

### Political

| Permission | Scope | Team type | Lets the user |
| --- | --- | --- | --- |
| `POLITICAL_ADMIN` | `NETWORK` | | Administer political advertising objects, such as political entities and campaigns, for the network |
| `CONTROLLER` | `TEAM` | `CONTROLLER` | Manage controller political entities |
| `SPONSOR` | `TEAM` | `SPONSOR` | Manage sponsor political entities |

### Combining permissions

Some permissions can't be combined with others in the same role:

| Permission | Can be combined with |
| --- | --- |
| `SELF_SERVICE_USER_ADMIN` | No other Advertising network permission |
| `SELF_SERVICE_OWN_ADVERTISING` | No other Advertising team permission |
| `AX_ADVERTISER_ADMIN`, `AX_PUBLISHER_ADMIN` | Only `DOWNLOAD_LOGS` |
| `AX_ADVERTISER` | Only `AX_ADVERTISER_TEAM_ADMIN` |
| `AX_PUBLISHER` | Only `AX_PUBLISHER_TEAM_ADMIN` |

## Validation

A request is rejected with a validation error when `name` is empty or when the permissions break one of these rules:

| Rule | Error code |
| --- | --- |
| A permission has a different scope than the role | `validation.error.illegal.permission` |
| A permission belongs to a different application than the role | `validation.error.role.permission.application.mismatch` |
| Two permissions can't be combined (see [Combining permissions](#combining-permissions)) | `validation.error.permission.limited.assignment` |
| `AX_ADVERTISER_TEAM_ADMIN` without `AX_ADVERTISER` | `validation.error.role.ax.advertiser.admin.requires.advertiser` |
| `AX_PUBLISHER_TEAM_ADMIN` without `AX_PUBLISHER` | `validation.error.role.ax.publisher.admin.requires.publisher` |

Once a role has been given to at least one user, some changes are no longer allowed:

| Change | Error code |
| --- | --- |
| Changing `scope` | `validation.error.role.scope.immutable` |
| Changing `application` | `validation.error.role.application.immutable` |
| Adding or removing `AX_ADVERTISER` or `AX_PUBLISHER` | `validation.error.role.ax.permission.immutable` |
| Adding or removing `SELF_SERVICE_OWN_ADVERTISING` | `validation.error.role.sui.permission.immutable` |

You also can't remove `MANAGE_SYSTEM` from a role that you have yourself (`validation.error.role.brick.network.prevention`). Some roles that Adnuntius creates together with the network can't be changed.

## Response

The response is the saved role, with the read-only fields added. If you post an array with more than one object, the saved roles are returned in `results`; an array with a single object returns that role on its own.

```json
{
  "id": "role_1",
  "network": { "id": "<networkId>" },
  "name": "Campaign manager",
  "description": "Manages campaigns and runs reports for the team",
  "permissions": [
    "MANAGE_ADVERTISING",
    "RUN_REPORTS"
  ],
  "scope": "TEAM",
  "application": "ADVERTISING",
  "objectState": "ACTIVE",
  "validationWarnings": [],
  "createUser": { "id": "user_1" },
  "createTime": "2026-03-02T10:15:00Z",
  "updateUser": { "id": "user_1" },
  "updateTime": "2026-03-02T10:15:00Z",
  "url": "/api/v1/roles/role_1"
}
```
