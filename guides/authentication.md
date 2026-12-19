---
title: Authentication
description: Use an API key from the dashboard, or let a command-line tool or AI agent sign in and get its own API key.
---

A server application uses an API key from the dashboard: **Connect** → **Connect via API** → **Copy API key**. Send it in every request as `Authorization: Bearer YOUR_API_KEY`. See [Authentication](/api#authentication) in the API guide for the scopes.

A command-line tool or a local AI agent can sign in instead, and get its own API key. The person approves each sign-in in the browser. A person without an account signs up on the way: the sign-in page leads to the sign-up page, and then back to the approval. A new account starts with a 30-day trial of the Starter plan, without a card. The API itself creates no accounts.

| Flow | Use it for | Endpoints |
| --- | --- | --- |
| OAuth device flow | Local tools and agents. The person approves in the browser. | `https://app.revdoku.com/oauth/device_authorization`, `/oauth/token` |

Never ask a person to paste a password, a two-factor code or an API key into an AI chat.

## OAuth device flow

1. Register the client once, then start the flow:

```http
POST https://app.revdoku.com/oauth/register
Content-Type: application/json

{"client_name": "Acme agent", "redirect_uris": [], "grant_types": ["urn:ietf:params:oauth:grant-type:device_code", "refresh_token"], "response_types": [], "token_endpoint_auth_method": "none"}

POST https://app.revdoku.com/oauth/device_authorization
Content-Type: application/json

{"client_id": "mcp_client_...", "scope": "revdoku:mcp", "resource": "https://mcp.revdoku.com"}
```

The answer has `device_code`, `user_code`, `verification_uri_complete`, `interval` and `expires_in` (10 minutes).

2. Open `verification_uri_complete` in the browser, and show `user_code` to the person as the **Connection ID**.
3. The person signs in, or signs up, checks that the browser shows the same Connection ID, chooses the projects and the permission, and selects **Connect**. Only an owner or an administrator of the account can approve.
4. Poll the token endpoint every `interval` seconds. `authorization_pending` means wait, `slow_down` means poll less often, and `access_denied` or `expired_token` means start again.

```http
POST https://app.revdoku.com/oauth/token
Content-Type: application/x-www-form-urlencoded

grant_type=urn:ietf:params:oauth:grant-type:device_code&client_id=mcp_client_...&device_code=mcp_dc_...
```

5. The token answer has `revdoku_api_key`, an API key for the REST API. Store it privately, for example in `.env` as `REVDOKU_API_KEY`, and never print it. Each sign-in makes a new connection, and the plan limits the connections of an account: keep the key, and sign in again only when it stops working.

## Permissions

| `permission_scope` | Access |
| --- | --- |
| `project_read` | Read projects, files, notes, tickets and messages. |
| `project_write` | Also reply to tickets and change them. |
| `project_admin` | Also change projects, edit the docs and the notes, scan a website and publish sites. |

The person can narrow or remove each connection in **Account Settings** → **Access**.

## Name your tool in the activity log

Optional headers show your tool in the activity log of the account:

```http
User-Agent: AcmeCLI/1.0
X-Revdoku-Agent: acme-agent
X-Revdoku-Agent-Version: 1.0.0
```
