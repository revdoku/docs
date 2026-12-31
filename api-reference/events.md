---
title: "Events API reference"
sidebarTitle: "Events"
description: "An event for each new ticket and message: one signed webhook per project, or a live WebSocket subscription."
---

| Operation | Request |
| --- | --- |
| [Read the webhook](#read-the-webhook) | `GET /v1/projects/{project_id}/webhook` |
| [Set the webhook](#set-the-webhook) | `PUT /v1/projects/{project_id}/webhook` |
| [Remove the webhook](#remove-the-webhook) | `DELETE /v1/projects/{project_id}/webhook` |
| [Get a live event subscription ticket](#get-a-live-event-subscription-ticket) | `GET /v1/projects/{project_id}/events/subscription` |

Guide: [Webhooks and live subscriptions](/api#webhooks-and-live-subscriptions)

## Read the webhook

`GET /v1/projects/{project_id}/webhook`

`signing_secret` is always null here: only the request that makes the secret returns it.

Requires project-admin permission.

**Parameters**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `project_id` | string | yes |  |

**Example**

```sh
curl "https://api.revdoku.com/v1/projects/prj_example/webhook" \
  -H "Authorization: Bearer $REVDOKU_API_KEY"
```

**Response** `200`

| Field | Type | Description |
| --- | --- | --- |
| `webhook` | Webhook or null | Null when no webhook is set. Fields as in [Set the webhook](#set-the-webhook). |

## Set the webhook

`PUT /v1/projects/{project_id}/webhook`

The webhook gets every ticket event of the project: see [Webhooks and events](/guides/email-events). A new URL or `rotate_secret` true makes a new signing secret, returns it once and cancels the waiting deliveries.

Requires project-admin permission and a public HTTPS URL.

**Parameters**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `project_id` | string | yes |  |

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string (uri) | yes | The HTTPS URL of a running receiver. |
| `rotate_secret` | boolean | no | True makes a new signing secret for the same URL. |

**Example**

```sh
curl -X PUT "https://api.revdoku.com/v1/projects/prj_example/webhook" \
  -H "Authorization: Bearer $REVDOKU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://example.com/revdoku/webhook"}'
```

**Response** `200`

| Field | Type | Description |
| --- | --- | --- |
| `webhook` | Webhook |  |
| `webhook.url` | string (uri) |  |
| `webhook.events` | array of string: `ticket.created`, `ticket.message_received`, `ticket.status_changed` | The event types that the webhook gets. |
| `webhook.signing_secret` | string or null | The secret that signs each delivery, only in the answer that makes it. Store it. |

## Remove the webhook

`DELETE /v1/projects/{project_id}/webhook`

Cancels the waiting deliveries. One that runs can finish. Without a webhook, the answer is `404 NOT_FOUND`.

**Parameters**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `project_id` | string | yes |  |

**Example**

```sh
curl -X DELETE "https://api.revdoku.com/v1/projects/prj_example/webhook" \
  -H "Authorization: Bearer $REVDOKU_API_KEY"
```

**Response** `200`

| Field | Type | Description |
| --- | --- | --- |
| `deleted` | boolean `true` |  |
| `id` | string | The project ID. |

## Get a live event subscription ticket

`GET /v1/projects/{project_id}/events/subscription`

Connect to `websocket_url` with `subscription_token=TOKEN` within 60 seconds, then subscribe to `ProjectEventsChannel` with `account_id` and `project_id`. After every connect, catch up: list the tickets with `updated_after`. [Live subscription](/guides/email-events#live-subscription) has the code.

Requires project read permission.

**Parameters**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `project_id` | string | yes |  |

**Example**

```sh
curl "https://api.revdoku.com/v1/projects/prj_example/events/subscription" \
  -H "Authorization: Bearer $REVDOKU_API_KEY"
```

**Response** `200`

| Field | Type | Description |
| --- | --- | --- |
| `subscription` | EventSubscription |  |
| `subscription.token` | string |  |
| `subscription.expires_in_seconds` | integer `60` |  |
| `subscription.channel` | string `"ProjectEventsChannel"` |  |
| `subscription.account_id` | string |  |
| `subscription.project_id` | string |  |
| `subscription.websocket_url` | string (uri) | Add `subscription_token` as a query parameter. |
