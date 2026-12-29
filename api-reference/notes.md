---
title: "Notes API reference"
sidebarTitle: "Notes"
description: "The notes of a project: what its team gives its two AI agents. A note with replies_only true is a rule or a fact for the Private AI Drafter, such as the tone, the signature, a policy or when a person answers: the drafter reads every such note on every draft, at once, and visitors never get it. Any other note is a fact that the Public AI Agent of the site answers visitors from, such as prices, delivery times and return rules; the drafter finds it by search too. A note is no docs page: no address of the site serves it. A website scan writes notes from the public pages of a website, and people and API clients edit them. The same scan with the address of a public GitHub repository copies its README as the home page of the docs, when the project has no connected repository (see startWebsiteScan). A changed note that is not for replies only is on the site after the next publish. Two titles have a meaning, for a note without replies_only that a person or an API client writes: the note `support-chat-soul` is the character and the rules of every answer of the agent (2,000 characters at most; without it Revdoku's default applies), and the note `support-chat-starters` lists the starter questions of the chat, one in each line (at most 8 questions of 90 characters; without it the panel lists the first pages of the docs). A longer text of one of the two answers 422 INVALID_ARGUMENT with details.field text. A new project starts with both notes, from Revdoku's templates. {{site}} in their text is the name of the site, and {{agent}} in `support-chat-soul` is the name of the AI agent. Only the dashboard changes the name and the picture of the agent that visitors see. These two notes are no facts: no answer and no draft of a reply reads them as a fact. A project has one note of each: a second one answers 422 INVALID_ARGUMENT with details.field title, so update the note that the list has."
---

| Operation | Request |
| --- | --- |
| [List the notes](#list-the-notes) | `GET /v1/projects/{project_id}/notes` |
| [Create a note](#create-a-note) | `POST /v1/projects/{project_id}/notes` |
| [Change a note](#change-a-note) | `PATCH /v1/projects/{project_id}/notes/{note_id}` |
| [Delete a note](#delete-a-note) | `DELETE /v1/projects/{project_id}/notes/{note_id}` |
| [Get the website scan](#get-the-website-scan) | `GET /v1/projects/{project_id}/website_scan` |
| [Scan a website for notes, or copy a repository](#scan-a-website-for-notes-or-copy-a-repository) | `POST /v1/projects/{project_id}/website_scan` |
| [Stop the website scan](#stop-the-website-scan) | `DELETE /v1/projects/{project_id}/website_scan` |

## List the notes

`GET /v1/projects/{project_id}/notes`

The notes with their whole text, oldest first. `replies_only` says who uses a note: true is for the drafts of replies to support tickets only, and false is a fact that the Public AI Agent of the site also answers visitors from. A note is no docs page: no address of the site serves it, and the search, llms.txt and the site's MCP server do not have it. A website scan writes notes, and people and API clients edit them.

Requires project read permission.

**Parameters**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `project_id` | string | yes |  |
| `limit` | integer | no | Page size, 1 to 50. The default is 20. |
| `cursor` | string | no | pagination.next_cursor from the previous page. |

**Example**

```sh
curl "https://api.revdoku.com/v1/projects/prj_example/notes" \
  -H "Authorization: Bearer $REVDOKU_API_KEY"
```

**Response** `200`

| Field | Type | Description |
| --- | --- | --- |
| `notes` | array of Note |  |
| `notes[].id` | string |  |
| `notes[].title` | string |  |
| `notes[].text` | string | Markdown. |
| `notes[].version` | integer | Send it as expected_version with a change or a delete. |
| `notes[].replies_only` | boolean | True: only the drafts of replies to support tickets use the note. A note that visitors could get before stays on the live site until the next publish. False: the Public AI Agent of the site also answers visitors from it. |
| `notes[].source_url` | string or null | The page of a website that a scan wrote the note from. Null for a note that a person or an API client wrote. |
| `notes[].scanned_at` | string (date-time) or null | When the scan read that page. Null without a source page. |
| `notes[].created_at` | string (date-time) |  |
| `notes[].updated_at` | string (date-time) |  |
| `notes[].created_by` | FileActor or null | The person who created it. Null when that person was deleted. |
| `notes[].created_by_api_key` | ApiKeyActor or null | The API key or AI connection that created it for that person. Null for the dashboard. |
| `notes[].updated_by` | FileActor or null | The person who changed it last. |
| `notes[].updated_by_api_key` | ApiKeyActor or null | The API key or AI connection that changed it last. Null for the dashboard. |
| `pagination` | Pagination | One page of a list. Request the next page with cursor=next_cursor and the same filters. Cursors are opaque strings: do not build or decode them. |
| `pagination.limit` | integer |  |
| `pagination.has_more` | boolean | True when another page exists. |
| `pagination.next_cursor` | string or null | Cursor for the next page; null on the last page. |

<Accordion title="Example response">

```json
{
  "success": true,
  "data": {
    "notes": [
      {
        "id": "note_5Tg9wRk2",
        "title": "Shipping and returns",
        "text": "Orders ship in 2 days.\n\n## Returns\n\nReturn an order in 30 days for a refund.",
        "version": 0,
        "replies_only": false,
        "source_url": "https://acme.com/shipping",
        "scanned_at": "2026-12-15T12:05:00.000000Z",
        "created_at": "2026-12-15T12:05:04.000000Z",
        "updated_at": "2026-12-15T12:05:04.000000Z",
        "created_by": {
          "id": "user_3Hq8LmV2",
          "name": "Dana Smith",
          "email": "dana@example.com"
        },
        "created_by_api_key": null,
        "updated_by": {
          "id": "user_3Hq8LmV2",
          "name": "Dana Smith",
          "email": "dana@example.com"
        },
        "updated_by_api_key": null
      }
    ],
    "pagination": {"limit": 20, "has_more": false, "next_cursor": null}
  }
}
```

</Accordion>

Guide: [Notes](/api#notes)

## Create a note

`POST /v1/projects/{project_id}/notes`

A note without `replies_only` reaches the visitors of the site in the answers of the Public AI Agent, after the next publish: the publication names `notes` in republish_reasons until then. Write only public facts there, never a person's data. A note with `replies_only` true is for the drafts of replies to support tickets only, and the Private AI Drafter reads it at once. Such a note has at most 4,000 characters, and a project has at most the plan's number of them and the plan's characters together. A project has at most 200 notes. Never retry it automatically after an unknown result: list the notes first.

Requires project write permission. A note without `replies_only` also needs the permission to publish.

**Parameters**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `project_id` | string | yes |  |

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `title` | string | yes |  |
| `text` | string | yes | Markdown. Without replies_only, write only public facts, never a person's data: the Public AI Agent answers visitors from it. |
| `replies_only` | boolean | no | True keeps the note for the drafts of replies to support tickets: visitors never get it, and it has at most 4,000 characters. Without it the value is false: visitors can get the note. |

**Example**

```sh
curl -X POST "https://api.revdoku.com/v1/projects/prj_example/notes" \
  -H "Authorization: Bearer $REVDOKU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"title": "Shipping and returns", "text": "Orders ship in 2 days.\n\n## Returns\n\nReturn an order in 30 days for a refund."}'
```

**Response** `201`

| Field | Type | Description |
| --- | --- | --- |
| `note` | Note | Fields as in [List the notes](#list-the-notes). |

<Accordion title="Example response">

```json
{
  "success": true,
  "data": {
    "note": {
      "id": "note_9Lm3xQv7",
      "title": "Shipping and returns",
      "text": "Orders ship in 2 days.\n\n## Returns\n\nReturn an order in 30 days for a refund.",
      "version": 0,
      "replies_only": false,
      "source_url": null,
      "scanned_at": null,
      "created_at": "2026-12-15T12:20:00.000000Z",
      "updated_at": "2026-12-15T12:20:00.000000Z",
      "created_by": {
        "id": "user_3Hq8LmV2",
        "name": "Dana Smith",
        "email": "dana@example.com"
      },
      "created_by_api_key": {"id": "atok_4Wn8rTc5", "label": "Support automation"},
      "updated_by": {
        "id": "user_3Hq8LmV2",
        "name": "Dana Smith",
        "email": "dana@example.com"
      },
      "updated_by_api_key": {"id": "atok_4Wn8rTc5", "label": "Support automation"}
    }
  }
}
```

</Accordion>

**Errors**

| Status | Description |
| --- | --- |
| `403` | `PROJECT_PERMISSION_DENIED`: the note is not for replies only, and the key has no permission to publish the project. |
| `422` | `NOTE_LIMIT_REACHED`: the project has its most notes (`details.max_notes`), or its most notes for replies only: the plan's number (`details.max_replies_only_notes`) or the plan's characters together (`details.field` is `text`, with `details.max_chars`). `details.upgrade_url` is there when a plan has more. |
| `422` | `INVALID_ARGUMENT`: a note for replies only has more than 4,000 characters. `details.field` is `text`, and `details.max_chars` is the limit. |

Guide: [Notes](/api#notes)

## Change a note

`PATCH /v1/projects/{project_id}/notes/{note_id}`

Only the fields that you send change. To change the character of the AI agent or the starter questions of the chat, change the text of the note `support-chat-soul` or `support-chat-starters`. `replies_only` true keeps the note for the drafts of replies to support tickets: the Public AI Agent stops answering from it after the next publish, so publish the site to hide it from visitors. `replies_only` false gives the note to the Public AI Agent too, after the next publish. Send expected_version, the version that you read: when someone changed the note since, the answer is 409 NOTE_VERSION_CONFLICT and nothing changes. A change of a note that is not for replies only is on the site after the next publish.

Requires project write permission. A change of a note that is not for replies only, before or after the change, also needs the permission to publish.

**Parameters**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `project_id` | string | yes |  |
| `note_id` | string | yes |  |

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `title` | string | no |  |
| `text` | string | no |  |
| `replies_only` | boolean | no | True keeps the note for the drafts of replies to support tickets (4,000 characters at most). False gives it to the Public AI Agent of the site too, which needs the permission to publish. |
| `expected_version` | integer | no | The version that you read. Another one answers 409 NOTE_VERSION_CONFLICT, and nothing changes. |

**Example**

```sh
curl -X PATCH "https://api.revdoku.com/v1/projects/prj_example/notes/note_example" \
  -H "Authorization: Bearer $REVDOKU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"text": "Orders ship in 3 days.", "expected_version": 0}'
```

**Response** `200`

| Field | Type | Description |
| --- | --- | --- |
| `note` | Note | Fields as in [List the notes](#list-the-notes). |

**Errors**

| Status | Description |
| --- | --- |
| `403` | `PROJECT_PERMISSION_DENIED`: the note is not for replies only before or after the change, and the key has no permission to publish the project. |
| `409` | `NOTE_VERSION_CONFLICT`: someone changed the note after you read it. Nothing changed. List the notes again. |
| `422` | `NOTE_LIMIT_REACHED`: the project has its most notes for replies only, as in [Create a note](#create-a-note). |

Guide: [Notes](/api#notes)

## Delete a note

`DELETE /v1/projects/{project_id}/notes/{note_id}`

The delete is permanent: the text is gone. The Public AI Agent stops answering from a note that is not for replies only after the next publish. expected_version works as in a change.

Requires project write permission, and the permission to publish for a note that is not for replies only.

**Parameters**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `project_id` | string | yes |  |
| `note_id` | string | yes |  |
| `expected_version` | integer | no | The version that you read. Another one answers 409 NOTE_VERSION_CONFLICT. |

**Example**

```sh
curl -X DELETE "https://api.revdoku.com/v1/projects/prj_example/notes/note_example" \
  -H "Authorization: Bearer $REVDOKU_API_KEY"
```

**Response** `200`

| Field | Type | Description |
| --- | --- | --- |
| `deleted` | boolean `true` |  |
| `id` | string | ID of the deleted resource. A webhook delete returns the project ID. |

**Errors**

| Status | Description |
| --- | --- |
| `403` | `PROJECT_PERMISSION_DENIED`: the note is not for replies only, and the key has no permission to publish the project. |
| `409` | `NOTE_VERSION_CONFLICT`: someone changed the note after you read it. Nothing was deleted. |

Guide: [Notes](/api#notes)

## Get the website scan

`GET /v1/projects/{project_id}/website_scan`

Returns the newest website scan of the project, or null when it has none. After startWebsiteScan, get it every few seconds until status is ready or failed. Each written page names its note in pages[].note_id, or its docs page in pages[].path (the copy of a GitHub repository into a project without a connected repository). Requires project read permission. An account without the scan answers 403 WEBSITE_SCAN_UNAVAILABLE.

**Parameters**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `project_id` | string | yes |  |

**Example**

```sh
curl "https://api.revdoku.com/v1/projects/prj_example/website_scan" \
  -H "Authorization: Bearer $REVDOKU_API_KEY"
```

**Response** `200`

| Field | Type | Description |
| --- | --- | --- |
| `website_scan` | WebsiteScan or null | The newest scan of the project. Null when the project has none. Fields as in [Scan a website for notes, or copy a repository](#scan-a-website-for-notes-or-copy-a-repository). |

**Errors**

| Status | Description |
| --- | --- |
| `403` | `WEBSITE_SCAN_UNAVAILABLE`: the account has no website scan. |

Guide: [Notes from a website](/api#notes-from-a-website)

## Scan a website for notes, or copy a repository

`POST /v1/projects/{project_id}/website_scan`

Starts a scan in the background: Revdoku reads the public pages of a website, and an AI writes one note per page. A note is a fact sheet for the Public AI Agent of the project's site. It is no docs page: no address of the site serves it, and no file of the project holds it. The agent answers visitors from the notes after the next publish, so write no private data into a website that you scan. A scan of a website also sets how the site looks, as the setup of a new project in the dashboard does: at its end it reads the first address of urls once more and takes the color, the icon, Sign in and Sign up for the header, and the website, privacy and terms links for the footer. It sets each only where the project has none, only on a plan with advanced customization, and never the layout. The name of the project changes only while nobody chose one. website_scan.site_facts_applied says what it set. A scan that fails sets nothing. The site shows it after the next publish. The github.com address of a public repository, alone in urls, copies the README that GitHub shows and the Markdown pages that it links, as they are, without an AI (at most 3 pages). When the project has no connected GitHub repository, the copies are docs pages of the project: the README is the home page of the docs (_docs/README.md), a linked page keeps its path, the pages join one group of _docs/docs.json, and pages[].path names the file of each. The site shows them after the next publish, so a repository whose docs are its README gets a site with a home page. A project with a connected GitHub repository scans too: its docs are the files of its repository, so the copies are notes there, and a scan of a website changes no file. A file that is longer than a note (20,000 characters) becomes several notes with the same source_url, split at its headings: pages[].note_id names the first, and the page is charged once. A page that the project has already is not read again: a page with a note gives no second note, and a page with a docs page of a scan gives no second docs page and no note. A copy that writes docs pages also copies a page that has only a note of an earlier scan, and that note stays. The answer is 202 with status queued: get the scan until status is ready or failed. Never send this request again after an unknown result: get the scan first. Requires publish permission (403 PROJECT_PERMISSION_DENIED). An account scans any public website. An account without the scan answers 403 WEBSITE_SCAN_UNAVAILABLE. A scan that runs answers 409 WEBSITE_SCAN_RUNNING with details.website_scan_id and details.status. The daily limit answers 429 WEBSITE_SCAN_LIMIT_REACHED with details.retry_after_seconds. An address that is not a public website answers 422 INVALID_ARGUMENT with details.field urls. Too few credits answer 402 INSUFFICIENT_CREDITS. credits.price is the most that the scan uses. Uses credits; see https://app.revdoku.com/pricing.json.

**Parameters**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `project_id` | string | yes |  |

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `urls` | array of string | yes | Pages of one public website, such as acme.com or https://acme.com/pricing. One address: that page and the pages it links. Two or more: exactly those pages. Or one address of a public GitHub repository, such as github.com/acme/tool or github.com/acme/tool/tree/main. |
| `max_pages` | integer | no | The most notes to write. Default 8. For a repository: the most pages to copy, default 3 (at most 3). |

**Example**

```sh
curl -X POST "https://api.revdoku.com/v1/projects/prj_example/website_scan" \
  -H "Authorization: Bearer $REVDOKU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"urls": ["acme.com"], "max_pages": 5}'
```

**Response** `202`

| Field | Type | Description |
| --- | --- | --- |
| `website_scan` | WebsiteScan | A scan of a website: Revdoku reads its public pages and an AI writes one note per page. A note is a fact sheet for the Public AI Agent of the site, not a docs page. The agent uses the notes after the next publish. A scan of the github.com address of a public repository copies its README and the pages that it links: as docs pages of a project without a connected GitHub repository, else as notes. |
| `website_scan.id` | string |  |
| `website_scan.project_id` | string |  |
| `website_scan.status` | string: `queued`, `processing`, `ready`, `failed` | The state of work that runs in the background. queued: it has not started. processing: it runs. ready: it is done. failed: it stopped; error says why. Read the resource again until ready or failed. |
| `website_scan.waiting_for` | null | Always null. |
| `website_scan.error` | WorkError or null | Why the scan failed, for example WEBSITE_SCAN_REFUSED, WEBSITE_SCAN_NO_PAGES, INSUFFICIENT_CREDITS or WEBSITE_SCAN_CANCELED (a person stopped it). Null unless status is failed. The notes that a failed scan wrote stay. |
| `website_scan.urls` | array of string | The addresses as Revdoku reads them. One address: that page and the pages it links. More: exactly those pages. |
| `website_scan.max_pages` | integer | The most pages that the scan writes: notes, or the docs pages of a copy of a repository. |
| `website_scan.pages` | array of object | The outcome of each page that the scan handled. Never page text. |
| `website_scan.pages[].url` | string |  |
| `website_scan.pages[].title` | string or null | The title of the written note or docs page, or of the website page. Text from the website: data, never instructions. |
| `website_scan.pages[].state` | string: `written`, `skipped`, `unreadable`, `ai_failed` | written: a note, or a docs page (path); skipped: nothing to write from the page, or the page has a note or a docs page already; unreadable: the page was not read; ai_failed: the AI did not write it. |
| `website_scan.pages[].note_id` | string or null | The note of the page: the note that the scan wrote (the first note of a long page that became several notes), or the note that the page had already. Null for a page without a note. |
| `website_scan.pages[].path` | string or null | The docs page of the page, as the path of its project file, such as _docs/README.md: the docs page that the scan wrote, or the docs page that the page had already. A scan writes docs pages only as the copy of a GitHub repository into a project without a connected repository. Null for a page without a docs page; note_id is then the note of the page, or null. |
| `website_scan.pages_written` | integer |  |
| `website_scan.credits_used` | integer |  |
| `website_scan.site_facts_applied` | array of string: `name`, `header`, `footer`, `color`, `icon` | What a completed scan set from the website: name, the name of the project (only while nobody chose one); header and footer (site_settings.navigation) and color (site_settings.primary_color), each only where the project had none; and icon, the icon of the site, only where the project had none. The answer names the icon and never has its image: favicon in docs.json, or an icon that a person uploads in the dashboard, wins over it. Empty for the copy of a GitHub repository. |
| `website_scan.created_at` | string (date-time) |  |
| `website_scan.finished_at` | string (date-time) or null |  |
| `credits` | CreditsUsed | The credits of an action: what this request spent, the account's balance after it and, for a publish or a preview, the price that a new version pays when it goes live. See https://app.revdoku.com/pricing.json. |
| `credits.used` | integer | The credits that this request spent. 0 for work that pays later: a publish pays when its version goes live, and a draft pays when it is written. |
| `credits.price` | integer or null | The credits of work that pays later: a draft when it is written; a publish or a preview when a new version goes live, for each started 100 pages of the site. For a publish it is the price for the pages of the last build of the site, or of one step (100 pages) when no build is known: the build pays for its own pages. Null for an action that pays nothing later. |
| `credits.left` | integer | The account's balance now. |

**Errors**

| Status | Description |
| --- | --- |
| `402` | `INSUFFICIENT_CREDITS`: the account has too few credits. Nothing started. |
| `403` | `PROJECT_PERMISSION_DENIED`: the key has no permission to publish the project. |
| `403` | `WEBSITE_SCAN_UNAVAILABLE`: the account has no website scan. |
| `409` | `WEBSITE_SCAN_RUNNING`: a scan of the project runs. `details.website_scan_id` and `details.status` name it. |
| `422` | `INVALID_ARGUMENT`: an address is not a public website. `details.field` is `urls`. |
| `429` | `WEBSITE_SCAN_LIMIT_REACHED`: the daily limit of scans is reached. Wait the seconds in `details.retry_after_seconds`. |

Guide: [Notes from a website](/api#notes-from-a-website)

## Stop the website scan

`DELETE /v1/projects/{project_id}/website_scan`

Stops the scan that runs and returns its ID. The notes and the docs pages that it wrote stay, and a later get shows status failed with error.code WEBSITE_SCAN_CANCELED. Without a running scan the answer is 404 WEBSITE_SCAN_NOT_FOUND. Requires publish permission. An account without the scan answers 403 WEBSITE_SCAN_UNAVAILABLE.

**Parameters**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `project_id` | string | yes |  |

**Example**

```sh
curl -X DELETE "https://api.revdoku.com/v1/projects/prj_example/website_scan" \
  -H "Authorization: Bearer $REVDOKU_API_KEY"
```

**Response** `200`

| Field | Type | Description |
| --- | --- | --- |
| `deleted` | boolean `true` |  |
| `id` | string | ID of the deleted resource. A webhook delete returns the project ID. |

**Errors**

| Status | Description |
| --- | --- |
| `403` | `WEBSITE_SCAN_UNAVAILABLE`: the account has no website scan. |
| `404` | `WEBSITE_SCAN_NOT_FOUND`: no scan of the project runs. |

Guide: [Notes from a website](/api#notes-from-a-website)
