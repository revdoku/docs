---
title: "Projects API reference"
sidebarTitle: "Projects"
description: "A project is one website: its docs, its chat and its support tickets."
---

| Operation | Request |
| --- | --- |
| [List projects](#list-projects) | `GET /v1/projects` |
| [Create a project](#create-a-project) | `POST /v1/projects` |
| [Read a project](#read-a-project) | `GET /v1/projects/{project_id}` |
| [Update a project title, description, tags, internal note or metadata](#update-a-project-title-description-tags-internal-note-or-metadata) | `PATCH /v1/projects/{project_id}` |
| [Archive a project](#archive-a-project) | `POST /v1/projects/{project_id}/archive` |
| [Unarchive a project](#unarchive-a-project) | `POST /v1/projects/{project_id}/unarchive` |
| [Read a transfer](#read-a-transfer) | `GET /v1/projects/{project_id}/transfer` |
| [Transfer a project](#transfer-a-project) | `POST /v1/projects/{project_id}/transfer` |

Guide: [Projects](/api#projects) · [Create a project](/api#create-a-project) · [Update a project](/api#update-a-project) · [Archive a project](/api#archive-a-project) · [Transfer a project](/what-is-a-project#transfer-a-project)

## List projects

`GET /v1/projects`

Lists the projects that this key can access, the newest first. Without `status`, only active ones.

**Parameters**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `status` | string: `active`, `archived`, `all` | no |  |
| `q` | string | no | Text in the project ID, the title, the address, the internal note or the tags, as far as the key can see them. |
| `tag` | string | no | Only projects with this tag. A key that may not read tags gets no project. |
| `include_client_accounts` | boolean | no | True also lists the projects of the agency's client accounts. Needs a key of the agency owner that includes them, else `422 INVALID_ARGUMENT`. |
| `limit` | integer | no |  |
| `cursor` | string | no | `pagination.next_cursor` of the page before. |

**Example**

```sh
curl "https://api.revdoku.com/v1/projects" \
  -H "Authorization: Bearer $REVDOKU_API_KEY"
```

**Response** `200`

| Field | Type | Description |
| --- | --- | --- |
| `projects` | array of Project |  |
| `projects[].id` | string |  |
| `projects[].account_id` | string |  |
| `projects[].title` | string or null | Null when unset, or when the key cannot see `email.address`. |
| `projects[].description` | string or null | A public description of the site, for link previews. |
| `projects[].metadata` | object | Your own data. |
| `projects[].metadata_version` | string | Send it as `expected_metadata_version` with a `PATCH`. It changes only with the description or the metadata. |
| `projects[].email` | ProjectEmail | The support address, its counts, and whether it can receive and send now. Fields: `address`, `message_count`, `unread_count`, `last_received_at`, `receiving_enabled`, `receiving_blocked_reason`, `sending_enabled`, `sending_blocked_reason`. |
| `projects[].status` | string: `active`, `archived` | An archived project receives no email and refuses changes. |
| `projects[].archived_at` | string (date-time) or null |  |
| `projects[].storage_bytes` | integer (int64) |  |
| `projects[].files_count` | integer (int64) | Current files. |
| `projects[].project_version` | string or null | The version of the project's files. It changes with every sync, write, move, restore and delete. |
| `projects[].version_number` | integer |  |
| `projects[].tags` | array of string or null | The team's private tags, in lower case. Null for a key that may not read them. Only the owner and the administrators of the account do (of the agency, for a client account), with a key for all projects. |
| `projects[].internal_note` | string or null | The team's private note. Everyone who can read the project reads it, also the people of a client account. |
| `projects[].site_updated_at` | string (date-time) or null | When a person, an AI app or GitHub last put a new version of the site live. A rebuild by Revdoku does not count. |
| `projects[].last_opened_at` | string (date-time) or null | The newest open of a ref link of the site. |
| `projects[].created_at` | string (date-time) or null |  |
| `projects[].updated_at` | string (date-time) or null |  |
| `projects[].dashboard_url` | string (uri) or null | Opens the project for signed-in members. It grants no access. |
| `counts` | ProjectCounts | All projects that match the filters, in every status and on every page. |
| `counts.active` | integer (int64) |  |
| `counts.archived` | integer (int64) |  |
| `counts.total` | integer (int64) |  |
| `pagination` | Pagination | See [Lists](/api#lists). |

<Accordion title="Example response">

```json
{
  "success": true,
  "data": {
    "projects": [
      {
        "id": "prj_example",
        "account_id": "acct_example",
        "title": "acme-orders",
        "description": null,
        "metadata": {},
        "metadata_version": "44136fa355b3678a1146ad16f7e8649e94fb4fc21fe77e8310c060f61caaff8a",
        "email": {
          "address": "support@acme-orders.revdoku.net",
          "message_count": 1,
          "unread_count": 1,
          "last_received_at": "2026-10-11T12:05:00.000000Z",
          "receiving_enabled": true,
          "sending_enabled": true,
          "receiving_blocked_reason": null,
          "sending_blocked_reason": null
        },
        "status": "active",
        "archived_at": null,
        "storage_bytes": 51840,
        "files_count": 3,
        "project_version": "prjrv_example",
        "version_number": 0,
        "tags": ["demo"],
        "internal_note": "For the demo on January 3",
        "site_updated_at": "2026-10-11T12:10:00.000000Z",
        "last_opened_at": null,
        "created_at": "2026-10-11T12:00:00.000000Z",
        "updated_at": "2026-10-11T12:05:00.000000Z",
        "dashboard_url": "https://app.revdoku.com/projects/view?account_id=acct_example&id=prj_example"
      }
    ],
    "counts": {"active": 1, "archived": 0, "total": 1},
    "pagination": {"limit": 50, "has_more": false, "next_cursor": null}
  }
}
```

</Accordion>

## Create a project

`POST /v1/projects`

`email.username` is the name of the project: its site is `<name>.revdoku.net`, and its support address is `support@<name>.revdoku.net`. Without it, Revdoku takes the name of the title when it is free, else two readable words.

The answer comes when the address can receive email. `EMAIL_NOT_READY` means that the project exists and its address is not confirmed yet: read the project that `error.details.project_id` names. After an unknown result, list the projects before you create one again.

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `title` | string | no | Defaults to `email.username`, or to the generated name. A title that another active project uses answers `409 PROJECT_TITLE_TAKEN`. |
| `description` | string | no | A public description of the site, for link previews. |
| `tags` | array of string or null | no | At most 5 private tags of the team, such as `demo`. The list replaces the tags; an empty list or null removes them. Needs a key of the owner or an administrator of the account (of the agency, for a client account) for all projects. |
| `internal_note` | string or null | no | The team's private note. Null removes it. It needs the same key as `tags`. |
| `metadata` | object | no | Your own JSON object. Some keys belong to Revdoku, such as those that start with `publication_`: they answer `422 INVALID_ARGUMENT`. The site has [its own settings](/api-reference/publications#change-the-site-settings). |
| `email` | ProjectEmailOptions | no |  |
| `email.username` | string | no | 3 to 63 lowercase letters, digits and single hyphens. Leave it out in place of null. Dots and underscores become hyphens, and a shorter name answers `EMAIL_NAME_INVALID`. A name that another project or account uses, or used before, answers `409 EMAIL_ALREADY_EXISTS`. Your account can use its own earlier names again. |
| `email.domain` | string | no | The built-in domain, `revdoku.net`. |

**Example**

```sh
curl -X POST "https://api.revdoku.com/v1/projects" \
  -H "Authorization: Bearer $REVDOKU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"title": "Acme docs", "email": {"username": "acme-docs"}}'
```

**Response** `201`

| Field | Type | Description |
| --- | --- | --- |
| `project` | Project | Fields as in [List projects](#list-projects). |

## Read a project

`GET /v1/projects/{project_id}`

Read its tickets, files and site with their own operations.

**Parameters**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `project_id` | string | yes |  |

**Example**

```sh
curl "https://api.revdoku.com/v1/projects/prj_example" \
  -H "Authorization: Bearer $REVDOKU_API_KEY"
```

**Response** `200`

| Field | Type | Description |
| --- | --- | --- |
| `project` | Project | Fields as in [List projects](#list-projects). |

## Update a project title, description, tags, internal note or metadata

`PATCH /v1/projects/{project_id}`

`metadata` replaces the stored object, and `{}` clears it. A key that may not set `tags` or `internal_note` gets `403 PROJECT_PERMISSION_DENIED`, and nothing changes.

**Parameters**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `project_id` | string | yes |  |

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `title` | string or null | no | An empty text or null clears it. A title in use answers `409 PROJECT_TITLE_TAKEN`. |
| `description` | string | no | As in [Create a project](#create-a-project). |
| `tags` | array of string or null | no | As in [Create a project](#create-a-project). |
| `internal_note` | string or null | no | As in [Create a project](#create-a-project). |
| `expected_internal_note` | string or null | no | With `internal_note`: the note that you read, or null when there was none. When someone changed it since, the answer is `409 INTERNAL_NOTE_CONFLICT` and nothing changes. |
| `metadata` | object | no | Replaces the whole object. As in [Create a project](#create-a-project). |
| `expected_metadata_version` | string | no | The `metadata_version` that you read. When it changed since, the answer is `409 PROJECT_METADATA_CONFLICT` and nothing changes. |

**Example**

```sh
curl -X PATCH "https://api.revdoku.com/v1/projects/prj_example" \
  -H "Authorization: Bearer $REVDOKU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"title": "Support", "tags": ["demo"]}'
```

**Response** `200`

| Field | Type | Description |
| --- | --- | --- |
| `project` | Project | Fields as in [List projects](#list-projects). |

## Archive a project

`POST /v1/projects/{project_id}/archive`

The project keeps its files and emails and becomes read-only. A project with a live site answers `409 PROJECT_PUBLICATION_ACTIVE`: unpublish the site first.

**Parameters**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `project_id` | string | yes |  |

**Example**

```sh
curl -X POST "https://api.revdoku.com/v1/projects/prj_example/archive" \
  -H "Authorization: Bearer $REVDOKU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

**Response** `200`

| Field | Type | Description |
| --- | --- | --- |
| `project` | Project | Fields as in [List projects](#list-projects). |

## Unarchive a project

`POST /v1/projects/{project_id}/unarchive`

The project takes changes again. When another active project has the same title, this title gets a number at its end. A project that is not archived answers `PROJECT_NOT_ARCHIVED`.

Requires project-admin permission.

**Parameters**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `project_id` | string | yes |  |

**Example**

```sh
curl -X POST "https://api.revdoku.com/v1/projects/prj_example/unarchive" \
  -H "Authorization: Bearer $REVDOKU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

**Response** `200`

| Field | Type | Description |
| --- | --- | --- |
| `project` | Project | Fields as in [List projects](#list-projects). |

## Read a transfer

`GET /v1/projects/{project_id}/transfer`

Read it until `status` is `ready` or `failed`. After a move, this address still answers for the account where you started it. Every other call of the project then needs `target_account_id` as `account_id`. Only the owner of an agency can transfer a project: any other call answers `403 AGENCY_ACCOUNT_REQUIRED`. Requires project read permission.

**Parameters**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `project_id` | string | yes |  |

**Example**

```sh
curl "https://api.revdoku.com/v1/projects/prj_example/transfer?account_id=acct_example" \
  -H "Authorization: Bearer $REVDOKU_API_KEY"
```

**Response** `200`

| Field | Type | Description |
| --- | --- | --- |
| `transfer` | ProjectTransfer | The last move between the accounts of the agency, and the public link. |
| `transfer.status` | string or null | `queued`, `processing`, `ready` or `failed`. Null when the project was never moved. |
| `transfer.target_account_id` | string or null | The account that gets the project. |
| `transfer.error` | WorkError or null | Why the move failed. The project is still in its account. |
| `transfer.link` | object or null | The public link. Null when there is none. |
| `transfer.link.url` | string (uri) or null | The address to send or to publish. Null while the website of the project is not live. |

## Transfer a project

`POST /v1/projects/{project_id}/transfer`

Transfers one project with its website, files, tickets, notes, settings and analytics. An account is never transferred. Only the owner of an agency can do it: any other call answers `403 AGENCY_ACCOUNT_REQUIRED`. Requires project-admin permission.

- `type: account` moves the project between the agency and its client accounts, in the background. The website stays online. During a move, a second one answers `409 PROJECT_TRANSFER_IN_PROGRESS`.
- `type: link` makes a public page where a person asks for the project, or returns the link that exists. The link gives no access: the agency owner confirms or declines each person in the dashboard. Only the dashboard replaces a link or turns it off.

Do not send a move again after an uncertain result: [read it](#read-a-transfer) first.

**Parameters**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `project_id` | string | yes |  |
| `type` | string | yes | `account` or `link`. |
| `target_account_id` | string | no | Only with `type: account`, and then required: the agency or one of its client accounts. |

**Example**

```sh
curl -X POST "https://api.revdoku.com/v1/projects/prj_example/transfer" \
  -H "Authorization: Bearer $REVDOKU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"account_id": "acct_example", "type": "account", "target_account_id": "acct_client"}'
```

**Response** `202` for a move, `201` for a link

| Field | Type | Description |
| --- | --- | --- |
| `transfer` | ProjectTransfer | Fields as in [Read a transfer](#read-a-transfer). |

<Accordion title="Example response">

```json
{
  "success": true,
  "data": {
    "transfer": {
      "status": "queued",
      "target_account_id": "acct_client",
      "error": null,
      "link": null
    }
  }
}
```

</Accordion>
