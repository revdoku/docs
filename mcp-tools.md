---
title: MCP tools
sidebarTitle: Tools
description: Every tool of the Revdoku MCP server at mcp.revdoku.com, with its actions and its arguments.
---

These are the tools that your AI app gets from `https://mcp.revdoku.com`. You ask the app, and it chooses the tool. To connect an app, see [Connect an AI app](/mcp).

- A tool that does more than one thing has the argument `action`. The first action in its table is the default. The link of an action opens its API page, with the fields of the answer and the errors.
- **Required** marks an argument that every action needs. The API page of an action shows what else it needs.
- **Read-only** marks a tool that changes nothing.
- A publish, a preview, a website scan and a draft use credits. See [Pricing](https://app.revdoku.com/pricing).

These arguments mean the same in every tool, so the tables leave them out:

| Argument | Type | Description |
| --- | --- | --- |
| `project_id` | string | The project, from `project_list`. Every tool for one project needs it. |
| `account_id` | string | The account, from `revdoku_status`. Without it, the app uses its own account. |
| `ticket_id` | string | The ticket (`tkt_…`), from `project_ticket_list`. Every tool for one ticket needs it. |
| `limit` | integer | The size of a page. |
| `cursor` | string | The next page: `pagination.next_cursor` of the page before. |

## Account

### revdoku_status

Checks the connection: the account, the other accounts that the app can use, and the permission. Start here when something does not work. Read-only. API: [Read the connection and its accounts](/api-reference/accounts#read-the-connection-and-its-accounts).

### account_limits

Reads the plan, the limits, the usage and the credits of the account. Read-only. API: [Read effective account limits](/api-reference/accounts#read-effective-account-limits).

### client_account_create

Creates a client account. It needs the connection of the agency owner, with access to client accounts. API: [Create a client account](/api-reference/accounts#create-a-client-account).

| Argument | Type | Description |
| --- | --- | --- |
| `name` | string | **Required.** The name of the account. |
| `client_name` | string | The client person or business. |

## Projects

### project_list

Lists your projects. Read-only. API: [List projects](/api-reference/projects#list-projects).

| Argument | Type | Description |
| --- | --- | --- |
| `q` | string | Text in the title, the email address or the ID. |
| `status` | string | `active` (default), `archived` or `all`. |
| `tag` | string | Only projects with this tag. |
| `include_client_accounts` | boolean | Also the projects of the agency's client accounts. |

### project_get

Reads one project: its support address, its email counts and what the app can do with it. Read-only. API: [Read a project](/api-reference/projects#read-a-project).

### project_create

Creates a project. API: [Create a project](/api-reference/projects#create-a-project).

| Argument | Type | Description |
| --- | --- | --- |
| `email` | object | Without it, Revdoku takes the name of the title, or makes one. |
| `email.username` | string | The name of the project: 3 to 63 lowercase letters, digits and hyphens. It gives the site `<name>.revdoku.net` and the support address `support@<name>.revdoku.net`. |
| `email.domain` | string | The built-in domain, `revdoku.net`. |
| `title` | string | The title, unique among the active projects. |
| `description` | string | A public sentence, for link previews of the site. |
| `tags` | list of strings | Private tags, such as demo. Only the owner and the administrators see them. |
| `internal_note` | string or null | Private note for the members of the account. |
| `metadata` | object | Your own JSON object. |

### project_update

Changes a project, or archives it.

| `action` | What it does |
| --- | --- |
| [`update`](/api-reference/projects#update-a-project-title-description-tags-internal-note-or-metadata) | Changes the title, the description, the tags, the internal note or the metadata. |
| [`archive`](/api-reference/projects#archive-a-project) | Archives the project, which then receives no email. Unpublish a live site first. |
| [`unarchive`](/api-reference/projects#unarchive-a-project) | Brings an archived project back. |

| Argument | Type | Description |
| --- | --- | --- |
| `title` | string or null | The new title. Empty or `null` clears it. |
| `description` | string | The new public description. |
| `tags` | list of strings | The new private tags. The list replaces the old one, and `[]` removes them. |
| `internal_note` | string or null | The new private note. `null` removes it. |
| `expected_internal_note` | string or null | The note that you read, or `null`. After a change by someone else, the answer is `INTERNAL_NOTE_CONFLICT` and nothing changes. |
| `metadata` | object | Replaces the whole object. |
| `expected_metadata_version` | string | The `metadata_version` that you read. After a change by someone else, the answer is `PROJECT_METADATA_CONFLICT` and nothing changes. |

### project_transfer

For the owner of an agency: gives one project to another account. See [Transfer a project](/what-is-a-project#transfer-a-project).

| `action` | What it does |
| --- | --- |
| [`get`](/api-reference/projects#read-a-transfer) | Reads the state of the move and the link. |
| [`create`](/api-reference/projects#transfer-a-project) | With `type` `account`, moves the project to `target_account_id`. With `type` `link`, creates the public link, or returns the link that exists. |

## Tickets

### project_ticket_list

Lists the support tickets, the newest activity first. Read-only. API: [List tickets](/api-reference/tickets#list-tickets).

| Argument | Type | Description |
| --- | --- | --- |
| `status` | string | `open`, `pending`, `solved` or `all` (default). |
| `channel` | string | Where the ticket started: `email`, `chat`, `feedback` or `manual`. |
| `label` | string | Only tickets with a message that has this label. |
| `updated_after` | string | Only tickets with activity after this ISO 8601 time. |
| `number` | integer | Only the ticket with this number, such as 12. |
| `requester` | string | Only the tickets of this email address. |

### project_ticket_get

Reads one ticket with its messages and its draft. Read-only. API: [Read a ticket](/api-reference/tickets#read-a-ticket).

### project_ticket_reply

Answers the person who opened the ticket, or starts a draft.

| `action` | What it does |
| --- | --- |
| [`send`](/api-reference/tickets#reply-to-the-requester) | Sends `text` by email at once. |
| [`draft`](/api-reference/tickets#start-a-draft-of-a-reply) | Sends nothing: the Private AI Drafter writes a reply. Read it with `project_ticket_get`, then send its text. |

| Argument | Type | Description |
| --- | --- | --- |
| `text` | string | The reply. `send` needs it. |
| `subject` | string | Default: `Re:` and the subject of the ticket. |
| `html` | string | The reply as HTML. |
| `file_ids` | list of strings | Project files (`df_…`) to attach. |

### project_ticket_update

Solves or reopens a ticket, and changes its labels and its private notes. API: [Change a ticket: status, internal notes or labels](/api-reference/tickets#change-a-ticket-status-internal-notes-or-labels).

| Argument | Type | Description |
| --- | --- | --- |
| `status` | string | `open`, `pending` (waits for the requester) or `solved`. |
| `add_labels` | list of strings | Labels to add. |
| `remove_labels` | list of strings | Labels to remove. |
| `add_internal_note` | string | Adds a private note to the thread, never sent to the requester. |
| `requester_internal_note` | string or null | The private note about the requester, the same on all their tickets. An empty text removes it. |
| `expected_requester_internal_note` | string or null | The note about the requester that you read, or `null`. After a change by someone else, the answer is `TICKET_NOTE_CONFLICT` and nothing changes. |

### project_ticket_download

Gives a download link for 15 minutes. Read-only.

| `action` | What it does |
| --- | --- |
| [`raw`](/api-reference/tickets#get-a-download-link-for-the-original-email) | The original email as an `.eml` file. |
| [`attachment`](/api-reference/tickets#get-a-download-link-for-an-attachment) | One attachment of a message. |

| Argument | Type | Description |
| --- | --- | --- |
| `message_id` | string | **Required.** The message (`eml_…`), from `project_ticket_get`. |
| `attachment_id` | string | With `attachment`: its ID, from `project_ticket_get`. |

## Notes

### project_notes

The facts and rules for the two AI agents of a project: see [Notes](/chat#notes). A project has one note `support-chat-soul`, the [character and rules](/chat#character-rules-and-starter-questions) of the Public AI Agent, and one note `support-chat-starters`, the starter questions of the chat. To change them, list the notes, then update the note.

| `action` | What it does |
| --- | --- |
| [`list`](/api-reference/notes#list-the-notes) | Lists the notes with their whole text. |
| [`create`](/api-reference/notes#create-a-note) | Adds a note. |
| [`update`](/api-reference/notes#change-a-note) | Changes a note. |
| [`delete`](/api-reference/notes#delete-a-note) | Deletes a note for good. |

| Argument | Type | Description |
| --- | --- | --- |
| `note_id` | string | With `update` and `delete`: the note (`note_…`). |
| `title` | string | The title. `create` needs it. |
| `text` | string | The text, in Markdown. `create` needs it. |
| `replies_only` | boolean | `true` keeps the note for the drafts of replies, at most 4,000 characters. Default `false`: visitors can get it. |
| `expected_version` | integer | With `update` and `delete`: the version that you read. After a change by someone else, the answer is `NOTE_VERSION_CONFLICT`. |

### project_website_scan

Reads a public website and writes notes from it, or copies the README of a public GitHub repository. The scan of a website also takes its main color, its icon, and its links for sign-in, sign-up, privacy and terms, where the project has none and the plan has advanced customization.

It writes no docs page from a website: see [Create a docs website from your company website](/guides/docs-from-your-website).

| `action` | What it does |
| --- | --- |
| [`start`](/api-reference/notes#scan-a-website-for-notes-or-copy-a-repository) | Starts the scan, in the background. |
| [`get`](/api-reference/notes#get-the-website-scan) | Reads the newest scan and its pages. |
| [`stop`](/api-reference/notes#stop-the-website-scan) | Stops the scan. The notes that it wrote stay. |

| Argument | Type | Description |
| --- | --- | --- |
| `urls` | list of strings | With `start`: one page of a website (the scan also reads the pages that it links), two or more pages (exactly those), or one `github.com/owner/repo` address. |
| `max_pages` | integer | With `start`: the most notes to write, or at most 3 pages of a repository. |

## Events

### project_webhook

The webhook sends each ticket event to your server. See [Webhooks and events](/guides/email-events).

| `action` | What it does |
| --- | --- |
| [`get`](/api-reference/events#read-the-webhook) | Reads the webhook. |
| [`set`](/api-reference/events#set-the-webhook) | Sets the address, or makes a new signing secret. |
| [`delete`](/api-reference/events#remove-the-webhook) | Removes the webhook. |

| Argument | Type | Description |
| --- | --- | --- |
| `url` | string | With `set`: the HTTPS URL of a running receiver. |
| `rotate_secret` | boolean | With `set`: a new signing secret for the same address. |

### project_events_subscription

Gives a token for live events over a WebSocket, for a program that keeps running. Read-only. API: [Get a live event subscription ticket](/api-reference/events#get-a-live-event-subscription-ticket).

## Docs

### project_file_list

Lists the files of the project. The docs are in the folder `_docs/`. Read-only. API: [List files](/api-reference/files#list-files).

| Argument | Type | Description |
| --- | --- | --- |
| `q` | string | Text in the path. |
| `folder` | string | Only the files directly in this folder. An empty text is the root. |

### project_file_read

Reads a file, or its earlier versions. Read-only.

| `action` | What it does |
| --- | --- |
| [`read`](/api-reference/files#read-file-metadata) | Reads the text of the file, and gives a download link. |
| [`versions`](/api-reference/files#list-file-versions) | Lists the versions of the file. |

| Argument | Type | Description |
| --- | --- | --- |
| `file_id` | string | The file (`df_…`). Send `file_id` or `path`. `versions` also finds a deleted file by its ID. |
| `path` | string | The path, such as `_docs/index.md`. |
| `version_id` | string | With `read`: an earlier version, from `versions`. |

### project_file_write

Writes and deletes docs pages of a project without a GitHub repository. With a repository, change the pages on GitHub. API: [Write docs files](/api-reference/files#write-docs-files).

| Argument | Type | Description |
| --- | --- | --- |
| `files` | list of objects | The files to write. |
| `files[].path` | string | **Required.** The path, such as `_docs/guides/setup.md`. |
| `files[].content` | string | The text. |
| `files[].content_base64` | string | The bytes of an image, at most 256 KB. |
| `files[].expected_file_hash` | string | The `file_hash` that you read. When the file changed since then, nothing is written. |
| `deletes` | list of objects | The files to delete. |
| `deletes[].path` | string | **Required.** The path. |
| `deletes[].expected_file_hash` | string | As for `files`. |

## Site

### project_publication_get

Reads the site, its previews, its settings and its analytics. Read-only.

| `action` | What it does |
| --- | --- |
| [`get`](/api-reference/publications#get-the-site) | Reads the site: its address, whether it is live and whether it needs a new publish. `edit_url` opens it in [edit mode](/coding-agents#edit-in-the-browser-apply-with-an-agent). |
| [`preview`](/api-reference/publications#get-the-preview) | Reads the newest preview. |
| [`previews`](/api-reference/publications#list-the-previews) | Lists the previews. |
| [`settings`](/api-reference/publications#get-the-site-settings) | Reads the settings of the site. |
| [`analytics`](/api-reference/publications#get-the-sites-analytics) | Reads the traffic, the searches, the chat, the readers and the missing pages as tables. |

| Argument | Type | Description |
| --- | --- | --- |
| `period` | string | With `analytics`: `today`, `yesterday`, `current_week` (default), `previous_week`, `current_month`, `previous_month`, `current_year`, `all`, `7d`, `30d`, `90d` or `365d`. |
| `starts_on` | string | With `analytics`: the first day of a range (`YYYY-MM-DD`), in place of `period`. Send `ends_on` too. |
| `ends_on` | string | The last day of the range. |
| `tables` | string | With `analytics`: table names with commas between them, such as `pages,missing_pages`. Default: 20 rows of each main table. `more_tables` names the others, and `limit` and `cursor` read one table in full. |

### project_publish

Publishes the site and changes its settings. A publish and a preview run in the background: read `project_publication_get` until `status` is `ready` or `failed`.

| `action` | What it does |
| --- | --- |
| [`publish`](/api-reference/publications#publish-the-site) | Publishes the saved docs and settings. |
| [`preview`](/api-reference/publications#preview-the-site) | Makes a preview for 24 hours, of the saved docs or of a branch. |
| [`unpublish`](/api-reference/publications#unpublish-the-site) | Takes the site offline. The files stay. |
| [`settings`](/api-reference/publications#change-the-site-settings) | Changes the settings that you send. Publish after it. |

| Argument | Type | Description |
| --- | --- | --- |
| `branch` | string | With `preview`: a branch from `branches` of `project_github`. It needs a live site. |
| `confirm_source_code` | boolean | With `publish`: `true` publishes a folder that looks like source code. Send it only after the person agrees that its files are public. |
| `site_address` | string | With `publish`: the name of a new site. `acme-docs` gives `acme-docs.revdoku.net`. Only the dashboard changes the name of a site that has one. |

**Site settings.** Send only those that you want to change. `null` removes one.

| Argument | Type | Description |
| --- | --- | --- |
| `support` | object | How visitors reach a person, also with `publish`. With `settings`, `null` is the contact form. |
| `support.handoff` | string | `form` (default), `form_email`, `email`, `link` or `none` (no way to a person). |
| `support.link_url` | string | With `link`: an `https` page where you take questions, such as GitHub Discussions. |
| `layout` | string | `sidebar`, `notebook` or `minimal`. Paid plans. |
| `hide_from_search_engines` | boolean | `true` asks search engines not to index the site. |
| `notify_search_engines` | boolean | `true` sends changed pages to IndexNow after a publish. Paid plans. |
| `password` | string | The password of the site and its previews, 4 characters or more. A simple one such as `demo123` is fine. Empty removes it. It applies at once. Paid plans. |
| `show_badge` | boolean | The Revdoku branding. Off by default. |
| `chat` | object | The chat. |
| `chat.answers` | boolean | The AI answers on the docs website. |
| `chat.widget_answers` | boolean | The AI answers in the widget. |
| `chat.message` | boolean | Visitors can reach a person. |
| `chat.offer` | string | When **Contact us** shows under an answer: `always`, `second`, `third` or `unhelpful`. |
| `chat.launcher` | string | The floating button on the docs pages: `button_right`, `button_left`, or `bar` for the search bar alone. |
| `chat.title` | string | The title of the panel: `Support`, `Questions` or `Ask`. |
| `chat.widget_websites` | list of strings | Only these websites show the widget. An empty list: every website. |
| `chat.widget_demo` | boolean | The page `/widget-demo` with the widget. Agency plan. |
| `navigation` | object | The header and the footer. A link is `{label, href}`. Paid plans. |
| `navigation.links` | list of objects | The header links. |
| `navigation.primary` | object | The header button. |
| `navigation.footer_columns` | list of objects | The footer columns, each with a `header` and `items`, which are links. |
| `navigation.privacy_url` | string | Your privacy page, linked at the end of each page. `null`: the built-in page. |
| `navigation.terms_url` | string | Your terms page, linked at the end of each page. |
| `primary_color` | string | The main color, such as `#2563eb`. It wins over `docs.json`. Paid plans. |
| `primary_color_dark` | string | The main color in the dark theme. `null`: Revdoku chooses it. Paid plans. |
| `announcement` | string | One line of Markdown at the top of every page. Paid plans. |
| `show_announcement` | boolean | `false` hides the announcement and keeps its text. |
| `redirects` | list of objects | `{from, to, status}` rules, replaced as a whole. |
| `headers` | list of objects | `{for, headers}` rules, replaced as a whole. |
| `analytics` | object | The analytics. |
| `analytics.enabled` | boolean | Count the visits. |
| `analytics.client_events` | boolean | Count clicks and downloads. |

### project_ref_links

For the Agency plan: an address of the site for one person, such as a client who gets a demo. See [Ref links](/analytics#ref-links).

| `action` | What it does |
| --- | --- |
| [`list`](/api-reference/publications#list-the-ref-links) | Lists the links with their opens. |
| [`create`](/api-reference/publications#create-a-ref-link) | Makes a link with a name. |
| [`rename`](/api-reference/publications#rename-a-ref-link) | Changes the name of a link. |

| Argument | Type | Description |
| --- | --- | --- |
| `ref_link_id` | string | With `rename`: the link (`rlnk_…`). |
| `name` | string | With `create` and `rename`: the name, such as Demo for Maria. |
| `code` | string | With `create`: the text after `?ref=`, such as demo. Visitors see it. Default: a random code. |

## GitHub

### project_github

Connects a repository to the project and copies its docs. A person installs the Revdoku GitHub App once, with the link of `setup_link`. The argument `action` is required.

| `action` | What it does |
| --- | --- |
| [`installations`](/api-reference/github#list-connected-github-accounts) | Lists the connected GitHub accounts. |
| [`repositories`](/api-reference/github#list-the-repositories-of-a-github-account) | Lists the repositories of one GitHub account. |
| [`setup_link`](/api-reference/github#get-the-links-to-add-a-github-account) | Gives the links to connect a GitHub account. |
| [`scan`](/api-reference/github#scan-a-github-repository) | Finds the docs folder of a repository, and changes nothing. |
| [`connect`](/api-reference/github#connect-a-github-repository) | Connects the repository and starts the first copy. |
| [`get`](/api-reference/github#read-the-github-repository-of-a-project) | Reads the repository and the state of its copy. |
| [`sync`](/api-reference/github#sync-the-github-repository-now) | Copies the newest commit now. |
| [`update`](/api-reference/github#change-github-sync-settings) | Turns auto-publish on or off. |
| [`branches`](/api-reference/github#list-the-branches-that-can-get-a-preview) | Lists the branches for a preview. |
| [`disconnect`](/api-reference/github#disconnect-the-github-repository) | Disconnects the repository. The files stay. |

| Argument | Type | Description |
| --- | --- | --- |
| `project_id` | string | Every action needs it, except `installations` and `repositories`. |
| `installation_id` | integer | A GitHub account from `installations`. `repositories` needs it. `connect` and `scan` find it from `repo_owner`. |
| `repo_owner` | string | With `connect` and `scan`: the owner, such as `acme`. A `scan` without it reads the connected repository. |
| `repo_name` | string | With `connect` and `scan`: the name, such as `docs`. |
| `branch` | string | With `connect` and `scan`. Default: the repository's default branch. |
| `repo_path` | string | The folder to copy or to scan, such as `docs`. Default: the whole repository. |
| `auto_publish` | boolean | With `update`: publish the site after each sync. `project_publish` makes the first publish. |
