---
title: Authentication
description: Use an API key from the dashboard, or let a command-line tool or AI agent sign in and get its own API key.
---

A server application uses an API key from the dashboard: **Connect** → **Connect via API** → **Copy API key**. Send it in every request as `Authorization: Bearer YOUR_API_KEY`. See [Authentication](/api#authentication) in the API guide for the scopes.

## OAuth device flow

A command-line tool or a local AI agent can sign in instead, and get its own API key. The person opens a link, signs in or signs up, and approves in the browser. [Sign up with an AI agent](/auth) has the requests. Leave out `prompt` when your users have an account.

Only an owner or an administrator of the account can approve. The API itself creates no accounts. Never ask a person to paste a password, a two-factor code or an API key into an AI chat.

## Permissions

A sign-in asks for `project_admin`. To ask for less, add `permission_scope` to the request of `/oauth/device_authorization`.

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
