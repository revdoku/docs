---
title: "Accounts API reference"
sidebarTitle: "Accounts"
description: "The accounts that your key reaches, and their limits. An agency creates client accounts here."
---

| Operation | Request |
| --- | --- |
| [Read the connection and its accounts](#read-the-connection-and-its-accounts) | `GET /v1/status` |
| [Create a client account](#create-a-client-account) | `POST /v1/accounts` |
| [Read effective account limits](#read-effective-account-limits) | `GET /v1/account/limits` |

Guide: [Accounts](/api#accounts) · [Client accounts](/api#client-accounts) · [Limits](/api#limits)

## Read the connection and its accounts

`GET /v1/status`

Works with every API key. Send the `id` of an account in `status.accounts` as `account_id` to act in that account.

**Example**

```sh
curl "https://api.revdoku.com/v1/status" \
  -H "Authorization: Bearer $REVDOKU_API_KEY"
```

**Response** `200`

| Field | Type | Description |
| --- | --- | --- |
| `status` | Status | The connection and the account that it selected. |
| `status.connected` | boolean |  |
| `status.account` | Account | Fields as in [Create a client account](#create-a-client-account). |
| `status.default_account_id` | string or null | The account of a request without `account_id`. |
| `status.accounts` | array of Account | The key's own account, and the client accounts that an agency owner gave it. |
| `status.server_version` | string |  |
| `status.connection` | Connection | The connection of the key, never the key itself. Fields: see `Connection` in [OpenAPI](/openapi.json). |
| `status.user` | object | The person behind the key. Fields: `id`, `email`, `name`. |
| `status.dashboard_url` | string (uri) or null | The account in the dashboard. It grants no access. |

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
        "manage_access_url": "https://app.revdoku.com/account/access?account_id=acct_example&key=atok_example"
      }
    }
  }
}
```

</Accordion>

## Create a client account

`POST /v1/accounts`

The default account of the key does not change: send the new `account_id` on later requests. After an unknown result, read `status.accounts` of `GET /v1/status` before you send this again.

Needs a key of the agency owner with access to client accounts.

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes |  |
| `client_name` | string | no | The client person or business. |

**Example**

```sh
curl -X POST "https://api.revdoku.com/v1/accounts" \
  -H "Authorization: Bearer $REVDOKU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "Example client"}'
```

**Response** `201`

| Field | Type | Description |
| --- | --- | --- |
| `account` | Account |  |
| `account.id` | string |  |
| `account.name` | string |  |
| `account.account_kind` | string: `standard`, `agency`, `client` |  |
| `account.client_name` | string or null | The client person or business. |
| `account.agency_account` | object or null | The agency, only when this key reaches it. Fields: `id`, `name`. |
| `account.region` | string or null |  |
| `account.status` | string: `active`, `read_only` | `read_only` refuses changes with `423 ACCOUNT_READ_ONLY` or `ACCOUNT_SUSPENDED`. Reads still work. |
| `account.status_reason` | string or null | Why the account is `read_only`: `suspension` (a policy hold), `billing` (Revdoku made it read-only after its plan ended), `agency_subscription_inactive` (the Agency plan ended), or `manual` or `demo` (set by Revdoku). |
| `account.previous_status` | string or null | The status before the last change. |
| `account.status_updated_at` | string (date-time) or null |  |
| `account.restriction` | object or null | What a `read_only` account cannot do and why: `code` and `message`, with the policy link and the support address of a suspension. |
| `account.support_email` | string or null | The address that a suspended account writes to. |
| `account.billing_message` | string or null | How a client account is billed: its agency pays. |
| `account.can_create_client_account` | boolean | True when this key can create a client account here. |
| `account.can_manage_billing` | boolean | True when the person of this key manages the billing. |
| `account.permissions` | object | What this key may do in the account. Fields: `scope`, `project_access`, `can_create_projects`. |

## Read effective account limits

`GET /v1/account/limits`

`0` means no allowance, and `null` means no limit. An agency and its client accounts share the storage, the projects and the emails.

**Example**

```sh
curl "https://api.revdoku.com/v1/account/limits" \
  -H "Authorization: Bearer $REVDOKU_API_KEY"
```

**Response** `200`

| Field | Type | Description |
| --- | --- | --- |
| `limits` | AccountLimits |  |
| `limits.account_id` | string |  |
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
| `limits.max_sent_emails_per_month` | integer or null | Recipients of sent emails in a billing period. Each recipient counts once. |
| `limits.max_account_members` | integer or null |  |
| `limits.max_api_keys` | integer or null |  |
| `limits.max_agent_connections` | integer or null |  |
| `limits.api_rate_limit_requests_per_minute` | integer or null |  |
| `limits.audit_retention_days` | integer or null |  |
| `limits.plan` | object | A client account has the plan of its agency. |
| `limits.plan.name` | string or null | Such as Starter. |
| `limits.plan.status` | string | `trial`: the 7-day trial runs. `payment_failed`: a payment failed, and the payment provider still tries. `ended`: the trial or the subscription ended, and the credits get no refill. `active`: every other account. The account works in every status. |
| `limits.plan.trial_ends_at` | string or null | The end of the trial, only while `status` is `trial`. |
| `limits.credit_balance` | object | The credits of the account now. Fields: `left`, `monthly`, `next_refill_at`. |
| `limits.usage` | object or null | Null for a key for selected projects, or without the scope `project_admin`. Fields: `project_creations`. |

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
      "plan": {
        "name": "Starter",
        "status": "trial",
        "trial_ends_at": "2027-01-14T09:30:00.000000Z"
      },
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
