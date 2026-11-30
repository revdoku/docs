---
title: Authentication
description: Use an API key from the dashboard, or let a command-line tool or AI agent sign in to an existing account.
---

A server application uses an API key from the dashboard: **Connect** → **Connect via API** → **Copy API key**. Send it in every request as `Authorization: Bearer YOUR_API_KEY`. See [Authentication](/api#authentication) in the API guide for the scopes.

A command-line tool or a local AI agent can sign in to an existing account instead, and get its own API key. The person approves each sign-in in the browser. To create an account, use the [sign-up page](https://app.revdoku.com/users/sign_up): the API creates no accounts.

| Flow | Use it for | Endpoints |
| --- | --- | --- |
| OAuth device flow | Local tools and agents. The person approves in the browser. | `https://app.revdoku.com/oauth/device_authorization`, `/oauth/token` |
| Connection code | A one-time code that the dashboard gives to an AI app. | `POST /v1/auth/grant/exchange` |

Never ask a person to paste a password, a two-factor code or an API key into an AI chat.

## OAuth device flow

1. Register the client once, then start the flow:

```http
POST https://app.revdoku.com/oauth/register
Content-Type: application/json

{"client_name": "Acme CLI", "redirect_uris": [], "grant_types": ["urn:ietf:params:oauth:grant-type:device_code", "refresh_token"], "response_types": [], "token_endpoint_auth_method": "none"}

POST https://app.revdoku.com/oauth/device_authorization
Content-Type: application/json

{"client_id": "mcp_client_...", "scope": "revdoku:mcp", "resource": "https://mcp.revdoku.com"}
```

2. Open `verification_uri_complete` in the browser, and show `user_code` to the person as the **Connection ID**.
3. The person checks that the browser shows the same Connection ID, chooses the projects and the permission, and selects **Connect**.
4. Poll `POST /oauth/token` every `interval` seconds. `authorization_pending` means wait, `slow_down` means poll less often, and `access_denied` or `expired_token` means start again.
5. The token answer has `revdoku_api_key`, an API key for the REST API. Store it privately.

The `revdoku` command-line tool does this with `revdoku login`.

## Connection code

In the dashboard, **Connect** → **Connect your AI** → **Copy setup prompt** puts a one-time connection code into the prompt for an AI app. The app exchanges the code for its own API key:

```http
POST https://api.revdoku.com/v1/auth/grant/exchange
Content-Type: application/json

{"grant_token": "...", "label": "Acme agent on laptop"}
```

The answer has `data.connection.api_key`. Only this answer shows the key. A code works once: when it is refused, the person copies a new prompt.

## Permissions

| `permission_scope` | Access |
| --- | --- |
| `project_read` | Read projects, files, tickets and messages. |
| `project_write` | Also reply to tickets and change them. |
| `project_admin` | Also change projects, edit the docs and publish sites. |

The person can narrow or remove each connection in **Account Settings** → **Access**.

## Name your tool in the activity log

Optional headers show your tool in the activity log of the account:

```http
User-Agent: AcmeCLI/1.0
X-Revdoku-Agent: acme-cli
X-Revdoku-Agent-Version: 1.0.0
```
