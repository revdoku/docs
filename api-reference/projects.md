---
title: "Projects API reference"
sidebarTitle: "Projects"
description: "A project is one website: its docs, its chat and its support tickets. List, create, rename and archive projects."
---

| Operation | Request |
| --- | --- |
| [List projects](#list-projects) | `GET /v1/projects` |
| [Create a project](#create-a-project) | `POST /v1/projects` |
| [Read a project](#read-a-project) | `GET /v1/projects/{project_id}` |
| [Update a project title, description, tags, internal note or metadata](#update-a-project-title-description-tags-internal-note-or-metadata) | `PATCH /v1/projects/{project_id}` |
| [Archive a project](#archive-a-project) | `POST /v1/projects/{project_id}/archive` |
| [Unarchive a project](#unarchive-a-project) | `POST /v1/projects/{project_id}/unarchive` |
| [Read the transfer link](#read-the-transfer-link) | `GET /v1/projects/{project_id}/transfer_link` |
| [Create the transfer link](#create-the-transfer-link) | `POST /v1/projects/{project_id}/transfer_link` |

## List projects

`GET /v1/projects`

Lists active projects by default, newest first. Counts and pages cover only projects this credential can access. Reads no email content.

**Parameters**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `status` | string: `active`, `archived`, `all` | no |  |
| `q` | string | no | Case-insensitive text in the project ID, or in the title or address when the key can see the address, or in the internal note, or in the tags when it can see them. |
| `tag` | string | no | Only the projects with this tag. A connection that may not read tags gets no project. |
| `include_client_accounts` | boolean | no | True also lists the projects of the client accounts of the agency; account_id of each project names its account. Needs a connection of the agency owner that includes the client accounts, else the answer is 422 INVALID_ARGUMENT. |
| `limit` | integer | no |  |
| `cursor` | string | no | pagination.next_cursor from the previous page. |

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
| `projects[].title` | string or null | Project title chosen by people. Defaults to the email username given at creation. Null when unset or when the caller cannot see email.address. |
| `projects[].description` | string or null | A short public description of the site. Link previews show it for a page without its own description. For a private note use internal_note. |
| `projects[].metadata` | object | Your application data. PATCH replaces the whole object. |
| `projects[].metadata_version` | string | Send as expected_metadata_version on PATCH. Changes only when description or metadata changes. |
| `projects[].email` | ProjectEmail | The project's email address and whether it can receive and send now. Counts read the email index without reading content. Fields: `address`, `message_count`, `unread_count`, `last_received_at`, `receiving_enabled`, `receiving_blocked_reason`, `sending_enabled`, `sending_blocked_reason`. |
| `projects[].status` | string: `active`, `archived` | The lifecycle that a person sets with archive and unarchive: active or archived. It is not background work. An archived project stops receiving email and rejects changes. |
| `projects[].archived_at` | string (date-time) or null |  |
| `projects[].storage_bytes` | integer (int64) |  |
| `projects[].files_count` | integer (int64) | Current files. |
| `projects[].project_version` | string or null | The current version of the project's file tree. It changes when a sync copies new files from GitHub, and with every file write, move, restore and delete. |
| `projects[].version_number` | integer |  |
| `projects[].tags` | array of string or null | The team's tags of the project, in lower case, such as demo. Only the owner and the administrators of the account read them: of the agency, for a project of a client account. Null for a connection that is not one of that account for all of its projects. |
| `projects[].internal_note` | string or null | The team's own note about the project. It is never public. Everyone who can read the project reads it, also the people of a client account. Null without a note. |
| `projects[].site_updated_at` | string (date-time) or null | When a person, an AI app or GitHub last put a new version of the site live. A rebuild by Revdoku does not count. Null before the first publish. |
| `projects[].last_opened_at` | string (date-time) or null | The newest open of a ref link of the site. Null while nobody opened one. |
| `projects[].created_at` | string (date-time) or null |  |
| `projects[].updated_at` | string (date-time) or null |  |
| `projects[].dashboard_url` | string (uri) or null | Opens the project for signed-in members. It does not grant access. |
| `counts` | ProjectCounts | Exact authorized project totals after query filtering, before status filtering and pagination. |
| `counts.active` | integer (int64) |  |
| `counts.archived` | integer (int64) |  |
| `counts.total` | integer (int64) |  |
| `pagination` | Pagination | One page of a list. Request the next page with cursor=next_cursor and the same filters. Cursors are opaque strings: do not build or decode them. |
| `pagination.limit` | integer |  |
| `pagination.has_more` | boolean | True when another page exists. |
| `pagination.next_cursor` | string or null | Cursor for the next page; null on the last page. |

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

Guide: [Projects](/api#projects)

## Create a project

`POST /v1/projects`

Waits until the address can receive email. Every project gets the address support@<name>.revdoku.net. email.username is the project's name: lowercase letters, digits and single hyphens, 3 to 63 characters, also the name of its site. A name that another project uses as an address or a site address, or that another account used, returns EMAIL_ALREADY_EXISTS; your account can use its own earlier names again. Without email.username the address takes the title's name when it is free, else two readable words. If confirmation does not finish, EMAIL_NOT_READY returns the created project_id in error.details: read that project instead of creating another. The title defaults to email.username; a title that another active project uses returns 409 PROJECT_TITLE_TAKEN. Its docs come from a GitHub repository (connect one with the GitHub operations), or from the files that you write. Never retry a creation automatically.

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `title` | string | no | Optional title. Defaults to email.username as given, or to the generated name. A title that another active project uses returns 409 PROJECT_TITLE_TAKEN. |
| `description` | string | no | A short public description of the site. Link previews show it for a page without its own description. For a private note use internal_note. |
| `tags` | array of string or null | no | At most 5 tags of the team, such as demo. The list replaces the tags; an empty list or null removes them. Needs a connection of the owner or an administrator of the account (of the agency, for a client account) for all of its projects. |
| `internal_note` | string or null | no | The team's own note about the project. It is never public. Null removes it. It needs the same connection as tags. |
| `metadata` | object | no | Your own JSON object. Revdoku keeps some keys for itself, such as each key that starts with publication_: they answer 422 INVALID_ARGUMENT. The settings of the site have their own operation: PATCH /v1/projects/{project_id}/site_settings. |
| `email` | ProjectEmailOptions | no |  |
| `email.username` | string | no | The project's name, the same name as its site; the address is support@<name>.revdoku.net. Dots and underscores become hyphens; it needs 3 to 63 lowercase letters, digits and single hyphens (fewer than 3 returns EMAIL_NAME_INVALID). Omit to use the title's name or two readable words; blank/null is invalid. Unavailable names return EMAIL_ALREADY_EXISTS. |
| `email.domain` | string | no | The built-in domain revdoku.net. Omit for the default domain. |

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
| `project` | Project | A project holds one docs site: the files, the published site, the site analytics, and the support email address with its tickets. Name it with title (the address part of email.address when title is null). Use id in API calls. Fields as in [List projects](#list-projects). |

<Accordion title="Example response">

```json
{
  "success": true,
  "data": {
    "project": {
      "id": "prj_example",
      "account_id": "acct_example",
      "title": "acme-orders",
      "description": null,
      "metadata": {},
      "metadata_version": "44136fa355b3678a1146ad16f7e8649e94fb4fc21fe77e8310c060f61caaff8a",
      "email": {
        "address": "support@acme-orders.revdoku.net",
        "message_count": 0,
        "unread_count": 0,
        "last_received_at": null,
        "receiving_enabled": true,
        "sending_enabled": true,
        "receiving_blocked_reason": null,
        "sending_blocked_reason": null
      },
      "status": "active",
      "archived_at": null,
      "storage_bytes": 0,
      "files_count": 0,
      "project_version": "prjrv_example",
      "version_number": 0,
      "tags": [],
      "internal_note": null,
      "site_updated_at": null,
      "last_opened_at": null,
      "created_at": "2026-10-11T12:00:00.000000Z",
      "updated_at": "2026-10-11T12:00:00.000000Z",
      "dashboard_url": "https://app.revdoku.com/projects/view?account_id=acct_example&id=prj_example"
    }
  }
}
```

</Accordion>

**Errors**

| Status | Description |
| --- | --- |
| `401` | Missing or invalid API key |

Error codes named above: `EMAIL_ALREADY_EXISTS`, `EMAIL_NOT_READY`, `PROJECT_TITLE_TAKEN`.

Guide: [Create a project](/api#create-a-project)

## Read a project

`GET /v1/projects/{project_id}`

Reading never changes the project. Read its tickets, files and site with their own operations.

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
| `project` | Project | A project holds one docs site: the files, the published site, the site analytics, and the support email address with its tickets. Name it with title (the address part of email.address when title is null). Use id in API calls. Fields as in [List projects](#list-projects). |

<Accordion title="Example response">

```json
{
  "success": true,
  "data": {
    "project": {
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
  }
}
```

</Accordion>

Guide: [Projects](/api#projects)

## Update a project title, description, tags, internal note or metadata

`PATCH /v1/projects/{project_id}`

metadata must be a JSON object. It replaces the stored object; {} clears it. Send expected_metadata_version from your last read; a stale value changes nothing and returns PROJECT_METADATA_CONFLICT. Titles are unique among active projects; a used title returns 409 PROJECT_TITLE_TAKEN. tags and internal_note are the team's own marks: a connection that may not set them gets 403 PROJECT_PERMISSION_DENIED, and nothing changes. Send expected_internal_note with a new internal_note, so a note that somebody wrote in the meantime is not lost.

**Parameters**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `project_id` | string | yes |  |

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `title` | string or null | no | New title. An empty string or null clears it. A title that another active project uses returns 409 PROJECT_TITLE_TAKEN. |
| `description` | string | no | A short public description of the site. Link previews show it for a page without its own description. For a private note use internal_note. |
| `tags` | array of string or null | no | At most 5 tags of the team, such as demo. The list replaces the tags; an empty list or null removes them. Needs a connection of the owner or an administrator of the account (of the agency, for a client account) for all of its projects. |
| `internal_note` | string or null | no | The team's own note about the project. It is never public. Null removes it. It needs the same connection as tags. |
| `expected_internal_note` | string or null | no | Only with internal_note: the note that you read, or null when the project had no note. When the stored note is another one, the answer is 409 INTERNAL_NOTE_CONFLICT and nothing changes. |
| `metadata` | object | no | Replaces the whole object. Your own JSON object. Revdoku keeps some keys for itself, such as each key that starts with publication_: they answer 422 INVALID_ARGUMENT. The settings of the site have their own operation: PATCH /v1/projects/{project_id}/site_settings. |
| `expected_metadata_version` | string | no |  |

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
| `project` | Project | A project holds one docs site: the files, the published site, the site analytics, and the support email address with its tickets. Name it with title (the address part of email.address when title is null). Use id in API calls. Fields as in [List projects](#list-projects). |

Guide: [Update a project](/api#update-a-project)

## Archive a project

`POST /v1/projects/{project_id}/archive`

Archived projects keep their files and emails and become read-only. A project with a live site answers 409 PROJECT_PUBLICATION_ACTIVE: unpublish the site first.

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
| `project` | Project | A project holds one docs site: the files, the published site, the site analytics, and the support email address with its tickets. Name it with title (the address part of email.address when title is null). Use id in API calls. Fields as in [List projects](#list-projects). |

Guide: [Archive a project](/api#archive-a-project)

## Unarchive a project

`POST /v1/projects/{project_id}/unarchive`

The project becomes writable again. If another active project has the same title, the title gets a number suffix. A project that is not archived returns PROJECT_NOT_ARCHIVED.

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
| `project` | Project | A project holds one docs site: the files, the published site, the site analytics, and the support email address with its tickets. Name it with title (the address part of email.address when title is null). Use id in API calls. Fields as in [List projects](#list-projects). |

Guide: [Projects](/api#projects)

## Read the transfer link

`GET /v1/projects/{project_id}/transfer_link`

Requires project read permission. transfer_link is null when there is no link. Only the owner of an agency has it, for a project in a client account: any other call answers 403 AGENCY_ACCOUNT_REQUIRED. The example names the client account with account_id.

**Parameters**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `project_id` | string | yes |  |

**Example**

```sh
curl "https://api.revdoku.com/v1/projects/prj_example/transfer_link?account_id=acct_example" \
  -H "Authorization: Bearer $REVDOKU_API_KEY"
```

**Response** `200`

| Field | Type | Description |
| --- | --- | --- |
| `transfer_link` | TransferLink or null | The public link where a person asks to take over a project of a client account. The whole client account moves. |
| `transfer_link.url` | string (uri) or null | The address to send or to publish. Null while no website of the account is live, because the page does not open. |
| `transfer_link.projects` | array of object | Every project that a transfer moves. Fields: `id`, `title`. |

Guide: [Transfer a project](/what-is-a-project#transfer-a-project)

## Create the transfer link

`POST /v1/projects/{project_id}/transfer_link`

Requires the permission to publish the project. Makes a public page where a person asks to take over the project. The link gives no access: the agency owner gets each request, and transfers the project or declines in the dashboard. A link that exists stays the same, so you can repeat the call. Only the dashboard replaces a link or turns it off. Only the owner of an agency has it, for a project in a client account: any other call answers 403 AGENCY_ACCOUNT_REQUIRED. The example names the client account with account_id.

**Parameters**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `project_id` | string | yes |  |

**Example**

```sh
curl -X POST "https://api.revdoku.com/v1/projects/prj_example/transfer_link" \
  -H "Authorization: Bearer $REVDOKU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"account_id": "acct_example"}'
```

**Response** `201`

| Field | Type | Description |
| --- | --- | --- |
| `transfer_link` | TransferLink | The public link where a person asks to take over a project of a client account. Fields as in [Read the transfer link](#read-the-transfer-link). |

<Accordion title="Example response">

```json
{
  "success": true,
  "data": {
    "transfer_link": {
      "url": "https://app.revdoku.com/transfer/EXAMPLE",
      "projects": [
        {
          "id": "prj_example",
          "title": "Acme Docs"
        }
      ]
    }
  }
}
```

</Accordion>

Guide: [Transfer a project](/what-is-a-project#transfer-a-project)
