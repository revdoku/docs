---
title: "Files API reference"
sidebarTitle: "Files"
description: "A project's docs, in the folder `_docs/`: a copy of its GitHub repository, or the docs that Revdoku keeps for a project without one. List the files, read one and its versions, and write docs."
---

| Operation | Request |
| --- | --- |
| [List files](#list-files) | `GET /v1/projects/{project_id}/files` |
| [Write docs files](#write-docs-files) | `POST /v1/projects/{project_id}/files` |
| [Find a file by path](#find-a-file-by-path) | `GET /v1/projects/{project_id}/files/by_path` |
| [Read file metadata](#read-file-metadata) | `GET /v1/projects/{project_id}/files/{file_id}` |
| [Get a download link for a file](#get-a-download-link-for-a-file) | `GET /v1/projects/{project_id}/files/{file_id}/download` |
| [List file versions](#list-file-versions) | `GET /v1/projects/{project_id}/files/{file_id}/versions` |

## List files

`GET /v1/projects/{project_id}/files`

Lists current files with their real paths: _docs/ holds the docs: the copy of the GitHub repository, or the docs that Revdoku keeps for a project without one.

**Parameters**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `project_id` | string | yes |  |
| `q` | string | no | Case-insensitive text in the path. |
| `folder` | string | no | List one folder. An empty value lists the root. |
| `limit` | integer | no |  |
| `cursor` | string | no | pagination.next_cursor from the previous page. |

**Example**

```sh
curl "https://api.revdoku.com/v1/projects/prj_example/files" \
  -H "Authorization: Bearer $REVDOKU_API_KEY"
```

**Response** `200`

| Field | Type | Description |
| --- | --- | --- |
| `files` | array of ProjectFile |  |
| `files[].id` | string |  |
| `files[].project_id` | string |  |
| `files[].name` | string or null |  |
| `files[].path` | string |  |
| `files[].role` | string |  |
| `files[].created_by_system` | string or null |  |
| `files[].deleted` | boolean |  |
| `files[].current_file_version` | FileVersion or null |  |
| `files[].created_by` | FileActor or null |  |
| `files[].created_at` | string (date-time) |  |
| `files[].updated_at` | string (date-time) |  |
| `files[].deleted_at` | string (date-time) or null |  |
| `files[].created_by_agent` | object or null |  |
| `files[].updated_by_agent` | object or null |  |
| `files[].created_by_api_key` | object or null |  |
| `files[].updated_by_api_key` | object or null |  |
| `pagination` | Pagination | One page of a list. Request the next page with cursor=next_cursor and the same filters. Cursors are opaque strings: do not build or decode them. |
| `pagination.limit` | integer |  |
| `pagination.has_more` | boolean | True when another page exists. |
| `pagination.next_cursor` | string or null | Cursor for the next page; null on the last page. |

<Accordion title="Example response">

```json
{
  "success": true,
  "data": {
    "files": [
      {
        "id": "df_example",
        "project_id": "prj_example",
        "name": "summary.txt",
        "path": "reports/summary.txt",
        "role": "source",
        "deleted": false,
        "current_file_version": {
          "id": "dfrev_example",
          "file_id": "df_example",
          "version_number": 0,
          "name": "summary.txt",
          "content_type": "text/plain",
          "size_bytes": 1234,
          "sha256": "0d6a3c2b8f5e41a7c9b2d4e6f8a1c3e5b7d9f1a3c5e7b9d1f3a5c7e9b1d3f5a7",
          "deleted": false,
          "ready": true,
          "has_text": false,
          "created_at": "2026-10-11T12:20:00.000000Z",
          "created_by": {
            "id": "user_example",
            "email": "ada@example.com",
            "name": "Ada Lovelace"
          },
          "updated_by": {
            "id": "user_example",
            "email": "ada@example.com",
            "name": "Ada Lovelace"
          },
          "created_by_api_key": {
            "id": "atok_example",
            "label": "Orders backend",
            "token_type": "api"
          },
          "created_by_agent": {"name": "Orders backend"},
          "updated_by_api_key": {
            "id": "atok_example",
            "label": "Orders backend",
            "token_type": "api"
          },
          "updated_by_agent": {"name": "Orders backend"},
          "created_by_system": null
        },
        "created_by": {
          "id": "user_example",
          "email": "ada@example.com",
          "name": "Ada Lovelace"
        },
        "created_by_api_key": {
          "id": "atok_example",
          "label": "Orders backend",
          "token_type": "api"
        },
        "created_by_agent": {"name": "Orders backend"},
        "updated_by_api_key": {
          "id": "atok_example",
          "label": "Orders backend",
          "token_type": "api"
        },
        "updated_by_agent": {"name": "Orders backend"},
        "created_at": "2026-10-11T12:20:00.000000Z",
        "updated_at": "2026-10-11T12:20:00.000000Z",
        "created_by_system": null,
        "deleted_at": null
      }
    ],
    "pagination": {"limit": 50, "has_more": false, "next_cursor": null}
  }
}
```

</Accordion>

Guide: [Files](/api#files)

## Write docs files

`POST /v1/projects/{project_id}/files`

Writes, changes and deletes files of _docs/ in one commit on a revdoku/ branch of the connected GitHub repository. Without branch, a new branch starts from the live branch, and the answer names it. Then preview the branch (POST …/publication/preview with branch) and publish it (POST …/publication with branch). Needs write access to the project and a GitHub App installation with write access (github.can_edit). Docs hold no patient data: Revdoku sends the edit to GitHub, and Git history keeps it. Never retried by a client.

**Parameters**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `project_id` | string | yes |  |

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `branch` | string | no | A revdoku/ branch that an earlier write answered. Omit it to start a new branch from the live branch. |
| `message` | string | no | The commit message. Omit it for "Update <file>". |
| `files` | array of object | no | The files to write: each with content or content_base64. |
| `files[].path` | string | yes | A path in _docs/, inside the folder that the link copies. |
| `files[].content` | string | no | The text of the file (UTF-8). |
| `files[].content_base64` | string | no | The bytes of the file, at most 256 KB (an image). |
| `files[].expected_sha` | string | no | Optional: the Git blob SHA that the client read. A stale value answers 409 FILE_VERSION_CONFLICT. |
| `deletes` | array of object | no | The files to delete. A move is a write of the new path and a delete of the old one. |
| `deletes[].path` | string | yes |  |
| `deletes[].expected_sha` | string | no |  |

**Example**

```sh
curl -X POST "https://api.revdoku.com/v1/projects/prj_example/files" \
  -H "Authorization: Bearer $REVDOKU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

**Response** `201`

| Field | Type | Description |
| --- | --- | --- |
| `files` | array of DocsWriteResult |  |
| `files[].path` | string |  |
| `files[].sha` | string | The Git blob SHA of the new version. |
| `branch` | string or null |  |

<Accordion title="Example response">

```json
{
  "success": true,
  "data": {
    "files": [
      {
        "path": "_docs/guides/setup.mdx",
        "sha": "3b18e512dba79e4c8300dd08aeb37f8e728b8dad"
      }
    ],
    "branch": "revdoku/guides-setup-4f2a"
  }
}
```

</Accordion>

Guide: [Files](/api#files)

## Find a file by path

`GET /v1/projects/{project_id}/files/by_path`

Returns file metadata only. Read content with the download endpoint. The disposition and content_url parameters return INVALID_ARGUMENT.

**Parameters**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `project_id` | string | yes |  |
| `path` | string | yes |  |

**Example**

```sh
curl -G "https://api.revdoku.com/v1/projects/prj_example/files/by_path" \
  -H "Authorization: Bearer $REVDOKU_API_KEY" \
  --data-urlencode "path=notes/todo.txt"
```

**Response** `200`

| Field | Type | Description |
| --- | --- | --- |
| `file` | ProjectFile | Fields as in [List files](#list-files). |

Guide: [Files](/api#files)

## Read file metadata

`GET /v1/projects/{project_id}/files/{file_id}`

Answers the file with its current version. Read the content with the download operation.

**Parameters**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `project_id` | string | yes |  |
| `file_id` | string | yes |  |

**Example**

```sh
curl "https://api.revdoku.com/v1/projects/prj_example/files/df_example" \
  -H "Authorization: Bearer $REVDOKU_API_KEY"
```

**Response** `200`

| Field | Type | Description |
| --- | --- | --- |
| `file` | ProjectFile | Fields as in [List files](#list-files). |

Guide: [Files](/api#files)

## Get a download link for a file

`GET /v1/projects/{project_id}/files/{file_id}/download`

Returns a temporary link. Send version_id for an older version. disposition decides how a browser treats the link.

**Parameters**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `project_id` | string | yes |  |
| `file_id` | string | yes |  |
| `version_id` | string | no |  |
| `disposition` | string: `attachment`, `inline` | no | How a browser treats the download link: attachment saves the file, inline shows it. Only images and PDF files show inline; other files are saved. Another value returns 422 INVALID_ARGUMENT. |

**Example**

```sh
curl "https://api.revdoku.com/v1/projects/prj_example/files/df_example/download" \
  -H "Authorization: Bearer $REVDOKU_API_KEY"
```

**Response** `200`

| Field | Type | Description |
| --- | --- | --- |
| `download` | Download | Temporary download link. Fetch url without an API key. Request a new link after it expires. |
| `download.url` | string (uri) |  |
| `download.name` | string |  |
| `download.content_type` | string or null |  |
| `download.expires_in_seconds` | integer `900` | Seconds until the link expires. |
| `download.size_bytes` | integer (int64) |  |
| `version` | FileVersion |  |
| `version.id` | string |  |
| `version.file_id` | string |  |
| `version.name` | string or null |  |
| `version.content_type` | string |  |
| `version.sha256` | string or null |  |
| `version.created_by_system` | string or null |  |
| `version.deleted` | boolean | True for the version that records a deletion. |
| `version.ready` | boolean |  |
| `version.has_text` | boolean |  |
| `version.version_number` | integer (int64) |  |
| `version.size_bytes` | integer (int64) or null |  |
| `version.created_at` | string (date-time) |  |
| `version.created_by` | FileActor or null |  |
| `version.updated_by` | FileActor or null |  |
| `version.created_by_agent` | object or null |  |
| `version.updated_by_agent` | object or null |  |
| `version.created_by_api_key` | object or null |  |
| `version.updated_by_api_key` | object or null |  |

Guide: [Files](/api#files)

## List file versions

`GET /v1/projects/{project_id}/files/{file_id}/versions`

Newest first.

**Parameters**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `project_id` | string | yes |  |
| `file_id` | string | yes |  |
| `limit` | integer | no |  |
| `cursor` | string | no | pagination.next_cursor from the previous page. |

**Example**

```sh
curl "https://api.revdoku.com/v1/projects/prj_example/files/df_example/versions" \
  -H "Authorization: Bearer $REVDOKU_API_KEY"
```

**Response** `200`

| Field | Type | Description |
| --- | --- | --- |
| `versions` | array of FileVersion | Fields as in [Get a download link for a file](#get-a-download-link-for-a-file). |
| `pagination` | Pagination | One page of a list. Request the next page with cursor=next_cursor and the same filters. Cursors are opaque strings: do not build or decode them. Fields as in [List files](#list-files). |

Guide: [Files](/api#files)
