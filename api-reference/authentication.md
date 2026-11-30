---
title: "Authentication API reference"
sidebarTitle: "Authentication"
description: "Sign-in for command-line tools and AI agents: exchange a one-time connection code from the dashboard for an API key. A server application uses an API key from the dashboard instead."
---

| Operation | Request |
| --- | --- |
| [Exchange a one-time dashboard connection code for an API key](#exchange-a-one-time-dashboard-connection-code-for-an-api-key) | `POST /v1/auth/grant/exchange` |

## Exchange a one-time dashboard connection code for an API key

`POST /v1/auth/grant/exchange`

The dashboard creates the one-time code when a signed-in administrator copies a connection prompt. The answer is connection, with the new API key. Never retry it: a code works once.

Needs no API key.

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `grant_token` | string | yes |  |
| `label` | string | no |  |

**Example**

<CodeGroup>

```ts TypeScript
import { DefaultApi } from 'revdoku';

// This operation needs no API key, so it uses the generated API class.
const api = new DefaultApi();
const { data } = await api.exchangeConnectionGrant({
  exchangeConnectionGrantRequest: { grantToken: 'ONE_TIME_CODE' },
});
console.log(data);
```

```python Python
from revdoku import DefaultApi, ExchangeConnectionGrantRequest

# This operation needs no API key, so it uses the generated API class.
api = DefaultApi()
response = api.exchange_connection_grant(
    ExchangeConnectionGrantRequest(grant_token="ONE_TIME_CODE"),
)
print(response.data)
```

```sh cURL
curl -X POST "https://api.revdoku.com/v1/auth/grant/exchange" \
  -H "Content-Type: application/json" \
  -d '{"grant_token": "ONE_TIME_CODE"}'
```

</CodeGroup>

**Response** `201`

| Field | Type | Description |
| --- | --- | --- |
| `connection` | Connection | The connection of a credential: the answer of a sign-in (with api_key) and status.connection (api_key is null). One shape in both. |
| `connection.id` | string or null | The ID of the credential (atok_...). |
| `connection.api_key` | string or null | The secret API key. It has its value only in the answer that makes the key (a sign-in). Store it securely: no later answer shows it again. Null in status.connection. |
| `connection.label` | string or null |  |
| `connection.token_type` | string: `api` or null |  |
| `connection.scope` | string: `project_read`, `project_write`, `project_admin` or null |  |
| `connection.account_id` | string or null | The account that the connection belongs to. |
| `connection.account_name` | string or null |  |
| `connection.expires_at` | string (date-time) or null |  |
| `connection.last_used_at` | string (date-time) or null |  |
| `connection.project_access` | string: `all`, `selected` or null |  |
| `connection.project_ids` | array of string |  |
| `connection.denied_project_ids` | array of string |  |
| `connection.project_permissions` | object |  |
| `connection.permissions` | object | Fields: `read`, `write`, `admin`. |
| `connection.agent` | object or null |  |
| `connection.transport` | string or null |  |
| `connection.renewal` | object | Whether the connection should be renewed soon. next_action and browser_url are null while recommended is false. Fields: `recommended`, `next_action`, `browser_url`. |
| `connection.manage_access_url` | string (uri) or null | The dashboard page where a person reviews or removes this connection. It grants no access. |

Guide: [Authentication](/api#authentication)
