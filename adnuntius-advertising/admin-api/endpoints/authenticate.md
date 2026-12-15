# /authenticate

The authenticate endpoint signs a user in and returns an access token. You send that token in the `Authorization: Bearer` header on every other API request, as described in [API Requests](../api-requests.md#authorization).

```http
POST https://api.adnuntius.com/api/authenticate
```

Calls to this endpoint don't need a token or a `context` parameter. The only exception is `/authenticate/2fa`, which takes the short-lived challenge token from the first step of a [two-factor sign-in](#two-factor-authentication).

{% hint style="info" %}
For server-to-server integrations you can use an [API key](../../admin-ui/admin/api-keys.md) instead of signing in with a password. Send the key in the `Authorization: Bearer` header in place of an access token. You then don't need to sign in, give two-factor codes or refresh tokens.
{% endhint %}

## Calls

| Method | Path | Description |
| --- | --- | --- |
| `POST` | `/api/authenticate` | Sign in with username and password, or get a new access token with a refresh token |
| `POST` | `/api/authenticate/2fa` | Finish a sign-in that needs a two-factor code |
| `POST` | `/api/authenticate/reset` | Ask for a password reset email |

## Sign in

Send the request body as JSON (`Content-Type: application/json`) or as form fields (`Content-Type: application/x-www-form-urlencoded`). The field names are the same in both cases.

```json
{
  "grant_type": "password",
  "scope": "ng_api",
  "username": "user@example.com",
  "password": "<password>"
}
```

The same request with form fields:

```bash
curl -d grant_type=password -d scope=ng_api \
     -d username=user@example.com -d password='<password>' \
     https://api.adnuntius.com/api/authenticate
```

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `grant_type` | `password`, `refresh_token` | Yes | `password` signs in with username and password. `refresh_token` gets a new access token. See [Refresh the access token](#refresh-the-access-token). |
| `scope` | `ng_api` | With `password` | Must be `ng_api`. Not case-sensitive. Not used with `refresh_token`. |
| `username` | String | With `password` | The user's username. Not case-sensitive. |
| `password` | String | With `password` | The user's password |
| `refresh_token` | String | With `refresh_token` | A refresh token from an earlier response |

If the user doesn't have to give a two-factor code, you get `200 OK` with the access token:

```json
{
  "username": "user@example.com",
  "access_token": "<accessToken>",
  "token_type": "bearer",
  "expires_in": "3600",
  "scope": "NG_API",
  "refresh_token": "<refreshToken>",
  "auth_type": "PASSWORD"
}
```

If the user has to give a two-factor code, you get `401 Unauthorized` with a challenge token instead. See [Two-factor authentication](#two-factor-authentication).

## Response

| Field | Type | Description |
| --- | --- | --- |
| `access_token` | String | The token to send as `Authorization: Bearer <access_token>` |
| `token_type` | String | Always `bearer` |
| `expires_in` | String | Number of seconds until the token expires, as a string. Use this value instead of assuming a fixed lifetime. |
| `scope` | `NG_API`, `TWO_FACTOR_AUTH`, `FORCED_TWO_FACTOR_AUTH` | `NG_API` is a full access token. The other two are challenge tokens that only work on `/authenticate/2fa`. |
| `refresh_token` | String | Use it to get a new access token. Only included when `scope` is `NG_API`. |
| `username` | String | The username of the signed-in user |
| `auth_type` | `PASSWORD`, `TWO_FACTOR_AUTH`, `EMAIL_TWO_FACTOR_AUTH`, `PASSKEY` | How the session was signed in. A challenge token always has `PASSWORD`. A refresh keeps the original value. |
| `two_factor_auth_type` | `APP`, `EMAIL` | Only on a challenge. Tells you where the user gets the code. |

## Two-factor authentication

A user has to give a two-factor code when they sign in if two-factor sign-in is turned on for them. New users created in Adnuntius usually have it turned on, with codes sent by email. Adnuntius can also ask for a code when a user signs in from a different country than last time.

In these cases the password step returns `401 Unauthorized` with a challenge token:

```json
{
  "username": "user@example.com",
  "access_token": "<challengeToken>",
  "token_type": "bearer",
  "expires_in": "300",
  "scope": "TWO_FACTOR_AUTH",
  "auth_type": "PASSWORD",
  "two_factor_auth_type": "EMAIL"
}
```

The challenge token has no refresh token and only works on `/authenticate/2fa`. Other calls made with it return `403 Forbidden`.

* With `two_factor_auth_type` `EMAIL`, Adnuntius emails a code to the user as soon as the password is accepted.
* With `two_factor_auth_type` `APP`, the user reads the code from their authenticator app.

`scope` is `FORCED_TWO_FACTOR_AUTH` instead of `TWO_FACTOR_AUTH` when the code is asked for only because of a new country. You complete both the same way.

Send the code with the challenge token:

```http
POST https://api.adnuntius.com/api/authenticate/2fa
Authorization: Bearer <challengeToken>
Content-Type: application/json

{
  "code": "123456"
}
```

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `code` | String | Yes | The six-digit code. Users with an authenticator app can send one of their recovery codes instead, and each recovery code works once. If you send form fields, name the field `twoFactorAuthCode`. |

The response is `200 OK` with a full access token and refresh token, in the same format as a [password sign-in](#response). `auth_type` is `TWO_FACTOR_AUTH` for app codes and `EMAIL_TWO_FACTOR_AUTH` for email codes.

Send the code before the challenge token expires (see `expires_in`). Email codes are accepted for about five minutes after they are sent. A wrong code returns `400` with `error.auth.failed` and counts as a failed sign-in attempt (see [Errors](#errors)).

{% hint style="info" %}
Some actions need a session that was signed in with a two-factor code or a passkey: creating users, changing other users, and saving roles or API keys. With a password-only token these calls return `400` with `error.two.factor.auth.required`. API keys can't do these actions either.
{% endhint %}

## Refresh the access token

When the access token is about to expire, use the refresh token to get a new one without sending the password again:

```json
{
  "grant_type": "refresh_token",
  "refresh_token": "<refreshToken>"
}
```

The response has the same format as a sign-in, with a new access token and a new refresh token.

* Each refresh token works only once. Always keep the refresh token from the latest response.
* A refresh token expires 24 hours after it is issued.
* `auth_type` stays the same as in the original sign-in, so a session that was signed in with a two-factor code keeps that status.
* You can keep refreshing for at most three days after the original sign-in. After that, sign in again with the password (and a code, if needed).
* A refresh token is rejected if it is used from a different country than the one the user signed in from. Sign in again if that happens.

Calls made with an expired access token return `401 Unauthorized`. An access token used from a different country than the one it was issued in returns `400` with `error.access.token.country.mismatch` and stops working, so sign in again.

## Request a password reset

Send the username as a form field. If the user exists and is allowed to sign in, Adnuntius emails them a link to set a new password.

```bash
curl -d username=user@example.com https://api.adnuntius.com/api/authenticate/reset
```

When you send a username, the response is always `200 OK`, so you can't use it to check whether a username exists. A request without `username` returns `400`.

## Errors

Failed sign-ins return `400 Bad Request` with an error message in the format described in [API Requests](../api-requests.md#error-responses). The `code` tells you what went wrong:

| `code` | Cause |
| --- | --- |
| `error.grant` | `grant_type` is missing or is not `password` or `refresh_token` |
| `error.scope` | `scope` is missing or is not `ng_api` (password sign-in) |
| `error.auth.failed` | Wrong username or password, or a wrong two-factor code |
| `error.account.locked` | Five failed attempts in a row (wrong password or wrong code) lock the account. Adnuntius emails the user a link to reset the password, which unlocks it. |
| `error.account.disabled` | Sign-in is turned off for this user |
| `error.password.expired` | The password has expired. Adnuntius emails the user a link to set a new one. |
| `error.user.missing.two.factor.auth` | The user must sign in with a two-factor code but has not set up two-factor authentication |
| `error.user.invalid.two.factor.code` | No `code` was sent to `/authenticate/2fa` |
| `error.refresh.token` | The refresh token is invalid, has expired, has already been used, or the session is more than three days old |
| `error.refresh.token.country.mismatch` | The refresh token was used from a different country than the original sign-in |
