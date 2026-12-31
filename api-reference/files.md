---
title: "Files API reference"
sidebarTitle: "Files"
description: "The docs of a project, in the folder `_docs/`: list, read, write and delete files."
---

| Operation | Request |
| --- | --- |
| [List files](#list-files) | `GET /v1/projects/{project_id}/files` |
| [Write docs files](#write-docs-files) | `POST /v1/projects/{project_id}/files` |
| [Find a file by path](#find-a-file-by-path) | `GET /v1/projects/{project_id}/files/by_path` |
| [Read file metadata](#read-file-metadata) | `GET /v1/projects/{project_id}/files/{file_id}` |
| [Get a download link for a file](#get-a-download-link-for-a-file) | `GET /v1/projects/{project_id}/files/{file_id}/download` |
| [List file versions](#list-file-versions) | `GET /v1/projects/{project_id}/files/{file_id}/versions` |

Guide: [Files](/api#files)

## List files

`GET /v1/projects/{project_id}/files`

Lists the current files. `_docs/` holds the docs: a copy of the GitHub repository, or the docs that Revdoku keeps for a project without one.

**Parameters**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `project_id` | string | yes |  |
| `q` | string | no | Text in the path. |
| `folder` | string | no | Only this folder. An empty value is the root. |
| `limit` | integer | no |  |
| `cursor` | string | no | `pagination.next_cursor` of the page before. |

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
| `pagination` | Pagination | See [Lists](/api#lists). |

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

## Write docs files

`POST /v1/projects/{project_id}/files`

Writes and deletes files of `_docs/` in one call: all of them, or none. The next publish shows them. Docs are public: write no patient data. After an unknown result, list the files first. Requires the permission to publish the project.

With a connected GitHub repository, every write answers `422 SYNCED_COPY_READ_ONLY`. Change the files in the repository: `error.details` names it, with the branch, the connected folder and the `repo_path` of each file.

**Parameters**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `project_id` | string | yes |  |

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `files` | array of object | no | The files to write, each with `content` or `content_base64`. |
| `files[].path` | string | yes | A path in _docs/. |
| `files[].content` | string | no | The text, in UTF-8. |
| `files[].content_base64` | string | no | The bytes of an image, at most 256 KB. |
| `files[].expected_file_hash` | string | no | The `file_hash` that you read or wrote last. When the file changed since then, the answer is `409 FILE_VERSION_CONFLICT` and nothing is written. |
| `deletes` | array of object | no | The files to delete. To move a file, write the new path and delete the old one. |
| `deletes[].path` | string | yes |  |
| `deletes[].expected_file_hash` | string | no | As for `files`. |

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
| `files[].file_hash` | string | The hash of the new content. Send it as `expected_file_hash` with your next change. |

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

## Find a file by path

`GET /v1/projects/{project_id}/files/by_path`

The metadata of one file. To read the content, [get a download link](#get-a-download-link-for-a-file).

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

## Read file metadata

`GET /v1/projects/{project_id}/files/{file_id}`

The file with its current version. To read the content, [get a download link](#get-a-download-link-for-a-file).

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

## Get a download link for a file

`GET /v1/projects/{project_id}/files/{file_id}/download`

A temporary link to the current version, or to the one that `version_id` names.

**Parameters**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `project_id` | string | yes |  |
| `file_id` | string | yes |  |
| `version_id` | string | no |  |
| `disposition` | string: `attachment`, `inline` | no | `attachment` saves the file, and `inline` shows an image or a PDF file in the browser. Another value answers `422 INVALID_ARGUMENT`. |

**Example**

```sh
curl "https://api.revdoku.com/v1/projects/prj_example/files/df_example/download" \
  -H "Authorization: Bearer $REVDOKU_API_KEY"
```

**Response** `200`

| Field | Type | Description |
| --- | --- | --- |
| `download` | Download | Fetch `url` without an API key. After it expires, request a new link. |
| `download.url` | string (uri) |  |
| `download.name` | string |  |
| `download.content_type` | string or null |  |
| `download.expires_in_seconds` | integer `900` |  |
| `download.size_bytes` | integer (int64) |  |
| `version` | FileVersion |  |
| `version.id` | string |  |
| `version.file_id` | string |  |
| `version.name` | string or null |  |
| `version.content_type` | string |  |
| `version.file_hash` | string or null | The hash of the content. It changes only when the content changes. Send it as `expected_file_hash` with your next change. |
| `version.created_by_system` | string or null |  |
| `version.deleted` | boolean | True for the version that records a delete. |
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

## List file versions

`GET /v1/projects/{project_id}/files/{file_id}/versions`

Newest first.

**Parameters**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `project_id` | string | yes |  |
| `file_id` | string | yes |  |
| `limit` | integer | no |  |
| `cursor` | string | no | `pagination.next_cursor` of the page before. |

**Example**

```sh
curl "https://api.revdoku.com/v1/projects/prj_example/files/df_example/versions" \
  -H "Authorization: Bearer $REVDOKU_API_KEY"
```

**Response** `200`

| Field | Type | Description |
| --- | --- | --- |
| `versions` | array of FileVersion | Fields as in [Get a download link for a file](#get-a-download-link-for-a-file). |
| `pagination` | Pagination | See [Lists](/api#lists). |
