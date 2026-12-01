---
title: "Accounts API reference"
sidebarTitle: "Accounts"
description: "The connection of your key, with the accounts that it reaches (GET /v1/status), and the limits of an account. An agency also creates client accounts here."
---

| Operation | Request |
| --- | --- |
| [Read the connection and its accounts](#read-the-connection-and-its-accounts) | `GET /v1/status` |
| [Create a client account](#create-a-client-account) | `POST /v1/accounts` |
| [Read effective account limits](#read-effective-account-limits) | `GET /v1/account/limits` |

## Read the connection and its accounts

`GET /v1/status`

Works with every API key, including project-scoped keys. The answer is status: the selected account, every account that the key reaches (accounts, with default_account_id), the connection, the user and the versions. Send an id of accounts as account_id to act in that account. Read quotas with GET /v1/account/limits.

**Example**

<CodeGroup>

```ts TypeScript
import { Revdoku } from 'revdoku';

const client = new Revdoku();
const { data } = await client.api.getStatus();
console.log(data);
```

```python Python
from revdoku import Revdoku

client = Revdoku()
response = client.api.get_status()
print(response.data)
```

```sh cURL
curl "https://api.revdoku.com/v1/status" \
  -H "Authorization: Bearer $REVDOKU_API_KEY"
```

</CodeGroup>

**Response** `200`

| Field | Type | Description |
| --- | --- | --- |
| `status` | Status | The connection of this API key and the account that it selected. |
| `status.connected` | boolean |  |
| `status.account` | Account | An account, in one shape in every answer: status.account, status.accounts and a created client account. Fields: see `Account` in [OpenAPI](/openapi.json). |
| `status.default_account_id` | string or null | Account used when a request does not send account_id. |
| `status.accounts` | array of Account | Every account that this connection may use: its own account and the client accounts that an agency owner granted to it. Fields: see `Account` in [OpenAPI](/openapi.json). |
| `status.server_version` | string |  |
| `status.client_version` | string | Current CLI and skill release. |
| `status.connection` | Connection | The connection of a credential: the answer of a sign-in (with api_key) and status.connection (api_key is null). One shape in both. Fields: see `Connection` in [OpenAPI](/openapi.json). |
| `status.user` | object | The signed-in person behind this credential. Fields: `id`, `email`, `name`. |
| `status.dashboard_url` | string (uri) or null | Dashboard link for the account. It grants no access. Null when the server has no public address. |

<Accordion title="Example response">

```json
{
  "success": true,
  "data": {
    "status": {
      "connected": true,
      "default_account_id": "acct_example",
      "accounts": [
        {
          "id": "acct_example",
          "name": "Acme",
          "account_kind": "standard",
          "client_name": null,
          "agency_account": null,
          "region": "us",
          "status": "active",
          "status_reason": null,
          "previous_status": null,
          "status_updated_at": null,
          "restriction": null,
          "support_email": null,
          "billing_message": null,
          "can_create_client_account": false,
          "can_manage_billing": true,
          "permissions": {
            "scope": "project_admin",
            "project_access": "all",
            "can_create_projects": true
          }
        }
      ],
      "server_version": "1.0.575",
      "client_version": "1.0.575",
      "account": {
        "id": "acct_example",
        "name": "Acme",
        "account_kind": "standard",
        "client_name": null,
        "agency_account": null,
        "region": "us",
        "status": "active",
        "status_reason": null,
        "previous_status": null,
        "status_updated_at": null,
        "restriction": null,
        "support_email": null,
        "billing_message": null,
        "can_create_client_account": false,
        "can_manage_billing": true,
        "permissions": {
          "scope": "project_admin",
          "project_access": "all",
          "can_create_projects": true
        }
      },
      "user": {
        "id": "user_example",
        "email": "ada@example.com",
        "name": "Ada Lovelace"
      },
      "dashboard_url": "https://app.revdoku.com/projects?account_id=acct_example",
      "connection": {
        "id": "atok_example",
        "api_key": null,
        "label": "Orders backend",
        "token_type": "api",
        "scope": "project_admin",
        "account_id": "acct_example",
        "account_name": "Acme",
        "expires_at": "2027-10-11T12:00:00.000000Z",
        "last_used_at": "2026-10-11T12:20:00.000000Z",
        "project_access": "all",
        "project_ids": [],
        "denied_project_ids": [],
        "project_permissions": {},
        "permissions": {"read": true, "write": true, "admin": true},
        "agent": null,
        "transport": "api_key",
        "renewal": {"recommended": false, "next_action": null, "browser_url": null},
        "manage_access_url": "https://app.revdoku.com/account/access?key=atok_example"
      }
    }
  }
}
```

</Accordion>

Guide: [Accounts](/api#accounts)

## Create a client account

`POST /v1/accounts`

The credential default does not change; send the new account_id on later requests. Never retry it automatically after an unknown result: read status.accounts of GET /v1/status first.

Requires an agency owner credential with client-account access.

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes |  |
| `client_name` | string | no | Optional client person or business name. |

**Example**

<CodeGroup>

```ts TypeScript
import { Revdoku } from 'revdoku';

const client = new Revdoku();
const { data } = await client.api.createClientAccount({
  createClientAccountRequest: { name: 'Example client' },
});
console.log(data);
```

```python Python
from revdoku import Revdoku, CreateClientAccountRequest

client = Revdoku()
response = client.api.create_client_account(
    CreateClientAccountRequest(name="Example client"),
)
print(response.data)
```

```sh cURL
curl -X POST "https://api.revdoku.com/v1/accounts" \
  -H "Authorization: Bearer $REVDOKU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "Example client"}'
```

</CodeGroup>

**Response** `201`

| Field | Type | Description |
| --- | --- | --- |
| `account` | Account | An account, in one shape in every answer: status.account, status.accounts and a created client account. |
| `account.id` | string |  |
| `account.name` | string | Account name, separate from the client person or business. |
| `account.account_kind` | string: `standard`, `agency`, `client` |  |
| `account.client_name` | string or null | Client person or business name, or null when unset. |
| `account.agency_account` | object or null | Parent agency only when granted to this credential. Null does not make a client independent. Fields: `id`, `name`. |
| `account.region` | string or null |  |
| `account.status` | string: `active`, `read_only` | The state of the account, which Revdoku or billing sets. It is not background work and has its own values, not those of WorkStatus: active, or read_only (changes are refused with 423 ACCOUNT_READ_ONLY or ACCOUNT_SUSPENDED; reads still work). |
| `account.status_reason` | string or null | Why the account is read_only, for example suspended or agency_subscription_inactive. Null while active. |
| `account.previous_status` | string or null | The status before the last change. Null without a change. |
| `account.status_updated_at` | string (date-time) or null | When the status changed last. |
| `account.restriction` | object or null | What a read_only account cannot do and why: {code, message}, with the policy link and the support address of a suspension. Null without a restriction. |
| `account.support_email` | string or null | The address that a suspended account writes to. Else null. |
| `account.billing_message` | string or null | How a client account is billed (its agency pays). Null for other accounts. |
| `account.can_create_client_account` | boolean | True when this connection can create a client account here (client_account_create). |
| `account.can_manage_billing` | boolean | True when the person of this connection manages the billing of the account. |
| `account.permissions` | object | What this connection may do in the account. Fields: `scope`, `project_access`, `can_create_projects`. |

Guide: [Client accounts](/api#client-accounts)

## Read effective account limits

`GET /v1/account/limits`

Answers one resource, limits. Values come from the plan and account overrides. Zero means no allowance; null means no cap. Storage, project and email traffic allowances are shared within a billing group. limits.credit_balance is the balance now, with the plan's monthly pool and its next refill. limits.usage is null for a connection that may not read it.

**Example**

<CodeGroup>

```ts TypeScript
import { Revdoku } from 'revdoku';

const client = new Revdoku();
const { data } = await client.api.getAccountLimits();
console.log(data);
```

```python Python
from revdoku import Revdoku

client = Revdoku()
response = client.api.get_account_limits()
print(response.data)
```

```sh cURL
curl "https://api.revdoku.com/v1/account/limits" \
  -H "Authorization: Bearer $REVDOKU_API_KEY"
```

</CodeGroup>

**Response** `200`

| Field | Type | Description |
| --- | --- | --- |
| `limits` | AccountLimits |  |
| `limits.account_id` | string | The account of these limits. |
| `limits.max_projects` | integer or null |  |
| `limits.max_project_creations_per_month` | integer or null |  |
| `limits.max_files_per_project` | integer or null |  |
| `limits.max_current_files` | integer or null |  |
| `limits.max_storage_bytes` | integer (int64) or null |  |
| `limits.max_file_size_bytes` | integer (int64) or null |  |
| `limits.max_file_versions_per_file` | integer or null |  |
| `limits.max_received_emails_per_month` | integer or null |  |
| `limits.max_received_email_bytes_per_month` | integer (int64) or null |  |
| `limits.max_received_email_message_bytes` | integer (int64) or null |  |
| `limits.max_sent_emails_per_month` | integer or null | Sent-email recipients per billing period, shared by the billing group. Each recipient counts once. |
| `limits.max_account_members` | integer or null |  |
| `limits.max_api_keys` | integer or null |  |
| `limits.max_agent_connections` | integer or null |  |
| `limits.api_rate_limit_requests_per_minute` | integer or null |  |
| `limits.audit_retention_days` | integer or null |  |
| `limits.credit_balance` | object | The credits of the account now. It is no credits object: credits names what one action used. Fields: `left`, `monthly`, `next_refill_at`. |
| `limits.usage` | object or null | The usage of the account. Null for a connection that may not read it: a connection to selected projects, or without the scope project_admin. Fields: `project_creations`. |

<Accordion title="Example response">

```json
{
  "success": true,
  "data": {
    "limits": {
      "account_id": "acct_example",
      "max_projects": 3,
      "max_project_creations_per_month": 12,
      "max_files_per_project": 25000,
      "max_current_files": 40000,
      "max_storage_bytes": 2147483648,
      "max_file_size_bytes": 52428800,
      "max_file_versions_per_file": 15,
      "max_received_emails_per_month": 1500,
      "max_received_email_bytes_per_month": 268435456,
      "max_received_email_message_bytes": 20971520,
      "max_sent_emails_per_month": 750,
      "max_account_members": 3,
      "max_api_keys": 4,
      "max_agent_connections": 7,
      "api_rate_limit_requests_per_minute": 240,
      "audit_retention_days": 45,
      "credit_balance": {
        "left": 8840,
        "monthly": 10000,
        "next_refill_at": "2026-12-01T00:00:00.000000Z"
      },
      "usage": {
        "project_creations": {
          "monthly_limit": 12,
          "used": 2,
          "remaining": 10,
          "resets_at": "2026-11-01T00:00:00.000000Z"
        }
      }
    }
  }
}
```

</Accordion>

Guide: [Limits](/api#limits)
