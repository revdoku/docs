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
        "name": "index.md",
        "path": "_docs/index.md",
        "role": "source",
        "deleted": false,
        "current_file_version": {
          "id": "dfrev_example",
          "file_id": "df_example",
          "version_number": 0,
          "name": "index.md",
          "content_type": "text/markdown",
          "size_bytes": 1234,
          "file_hash": "0d6a3c2b8f5e41a7c9b2d4e6f8a1c3e5b7d9f1a3c5e7b9d1f3a5c7e9b1d3f5a7",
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

Writes, changes and deletes files of _docs/ of a project without a connected GitHub repository, in one call: all of them are saved, or none. The next publish shows them. Needs write access and the permission to publish the project. With a connected repository Revdoku only reads it, and every write answers 422 SYNCED_COPY_READ_ONLY: error.details names the repository, the branch, the connected folder and the repo_path of each file, so the client changes the files there. Docs hold no patient data: they are public. Never retried by a client.

**Parameters**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `project_id` | string | yes |  |

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `files` | array of object | no | The files to write: each with content or content_base64. |
| `files[].path` | string | yes | A path in _docs/. |
| `files[].content` | string | no | The text of the file (UTF-8). |
| `files[].content_base64` | string | no | The bytes of the file, at most 256 KB (an image). |
| `files[].expected_file_hash` | string | no | Optional: the file_hash of the file that you read or wrote last. When the file changed since then, the answer is 409 FILE_VERSION_CONFLICT and nothing is written. |
| `deletes` | array of object | no | The files to delete. A move is a write of the new path and a delete of the old one. |
| `deletes[].path` | string | yes |  |
| `deletes[].expected_file_hash` | string | no | Optional, as expected_file_hash of files. |

**Example**

```sh
curl -X POST "https://api.revdoku.com/v1/projects/prj_example/files" \
  -H "Authorization: Bearer $REVDOKU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"files": [{"path": "_docs/guides/setup.md", "content": "# Setup"}]}'
```

**Response** `201`

| Field | Type | Description |
| --- | --- | --- |
| `files` | array of DocsWriteResult |  |
| `files[].path` | string |  |
| `files[].file_hash` | string | The hash of the new content, as file_hash of a file version. It changes only when the content changes. Send it as expected_file_hash with your next change of the file. |

<Accordion title="Example response">

```json
{
  "success": true,
  "data": {
    "files": [
      {
        "path": "_docs/guides/setup.mdx",
        "file_hash": "0d6a3c2b8f5e41a7c9b2d4e6f8a1c3e5b7d9f1a3c5e7b9d1f3a5c7e9b1d3f5a7"
      }
    ]
  }
}
```

</Accordion>

Guide: [Files](/api#files)

## Find a file by path

`GET /v1/projects/{project_id}/files/by_path`

Returns file metadata only. Read content with the download endpoint.

**Parameters**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `project_id` | string | yes |  |
| `path` | string | yes |  |

**Example**

```sh
curl -G "https://api.revdoku.com/v1/projects/prj_example/files/by_path" \
  -H "Authorization: Bearer $REVDOKU_API_KEY" \
  --data-urlencode "path=_docs/index.md"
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
| `version.file_hash` | string or null | The hash of the file's content. It changes only when the content changes. Send it as expected_file_hash with your next change of the file. |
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
