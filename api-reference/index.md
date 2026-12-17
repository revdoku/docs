---
title: "API reference"
sidebarTitle: "Overview"
description: "Every operation of the Revdoku REST API, grouped by resource, from the account to its projects, tickets, files and site."
---

Requests go to `https://api.revdoku.com`. Every path starts with `/v1`, for example `https://api.revdoku.com/v1/projects`. Send your API key in the header `Authorization: Bearer $REVDOKU_API_KEY`, from your server only.

Every answer has the envelope `{"success": true, "data": {...}}`, or `{"success": false, "error": {...}}` with a stable `error.code`. Most operations take `account_id`: the [API guide](/api) explains it, with authentication, lists and errors.

[API guide](/api) · [Quickstart](/quickstart) · [OpenAPI](/openapi.json)

## [Accounts](/api-reference/accounts)

The connection of your key, with the accounts that it reaches (GET /v1/status), and the limits of an account. An agency also creates client accounts here.

| Operation | Request |
| --- | --- |
| [Read the connection and its accounts](/api-reference/accounts#read-the-connection-and-its-accounts) | `GET /v1/status` |
| [Create a client account](/api-reference/accounts#create-a-client-account) | `POST /v1/accounts` |
| [Read effective account limits](/api-reference/accounts#read-effective-account-limits) | `GET /v1/account/limits` |

## [Projects](/api-reference/projects)

A project is one support portal: its docs, its site and its support tickets. List, create, rename, archive and delete projects.

| Operation | Request |
| --- | --- |
| [List projects](/api-reference/projects#list-projects) | `GET /v1/projects` |
| [Create a project](/api-reference/projects#create-a-project) | `POST /v1/projects` |
| [Read a project](/api-reference/projects#read-a-project) | `GET /v1/projects/{project_id}` |
| [Update a project title, description or metadata](/api-reference/projects#update-a-project-title-description-or-metadata) | `PATCH /v1/projects/{project_id}` |
| [Archive a project](/api-reference/projects#archive-a-project) | `POST /v1/projects/{project_id}/archive` |
| [Unarchive a project](/api-reference/projects#unarchive-a-project) | `POST /v1/projects/{project_id}/unarchive` |

## [Tickets](/api-reference/tickets)

Support requests from the contact form, Ask and email. Read each ticket and its messages, reply to the requester, ask the Private AI Drafter for a draft, and solve tickets.

| Operation | Request |
| --- | --- |
| [List tickets](/api-reference/tickets#list-tickets) | `GET /v1/projects/{project_id}/tickets` |
| [Read a ticket](/api-reference/tickets#read-a-ticket) | `GET /v1/projects/{project_id}/tickets/{ticket_id}` |
| [Change a ticket: status, internal note or labels](/api-reference/tickets#change-a-ticket-status-internal-note-or-labels) | `PATCH /v1/projects/{project_id}/tickets/{ticket_id}` |
| [Read the draft of a reply](/api-reference/tickets#read-the-draft-of-a-reply) | `GET /v1/projects/{project_id}/tickets/{ticket_id}/draft` |
| [Start a draft of a reply](/api-reference/tickets#start-a-draft-of-a-reply) | `POST /v1/projects/{project_id}/tickets/{ticket_id}/draft` |
| [List the messages of a ticket](/api-reference/tickets#list-the-messages-of-a-ticket) | `GET /v1/projects/{project_id}/tickets/{ticket_id}/messages` |
| [Reply to the requester](/api-reference/tickets#reply-to-the-requester) | `POST /v1/projects/{project_id}/tickets/{ticket_id}/messages` |
| [Read a message](/api-reference/tickets#read-a-message) | `GET /v1/projects/{project_id}/tickets/{ticket_id}/messages/{message_id}` |
| [Get a download link for the original email](/api-reference/tickets#get-a-download-link-for-the-original-email) | `GET /v1/projects/{project_id}/tickets/{ticket_id}/messages/{message_id}/raw` |
| [Get a download link for an attachment](/api-reference/tickets#get-a-download-link-for-an-attachment) | `GET /v1/projects/{project_id}/tickets/{ticket_id}/messages/{message_id}/attachments/{attachment_id}` |

## [Support instructions](/api-reference/support-instructions)

The team's rules and facts for the Private AI Drafter: the tone, the signature, policies and when a person answers. The drafter reads every instruction on every draft.

| Operation | Request |
| --- | --- |
| [List the support instructions](/api-reference/support-instructions#list-the-support-instructions) | `GET /v1/projects/{project_id}/support_instructions` |
| [Create a support instruction](/api-reference/support-instructions#create-a-support-instruction) | `POST /v1/projects/{project_id}/support_instructions` |
| [Change a support instruction](/api-reference/support-instructions#change-a-support-instruction) | `PATCH /v1/projects/{project_id}/support_instructions/{support_instruction_id}` |
| [Delete a support instruction](/api-reference/support-instructions#delete-a-support-instruction) | `DELETE /v1/projects/{project_id}/support_instructions/{support_instruction_id}` |

## [Notes](/api-reference/notes)

Facts that the Public AI Agent of a project's site answers visitors from, such as prices, delivery times and return rules. A note is no docs page: no address of the site serves it. A website scan writes notes from the public pages of a website, and people and API clients edit them. A changed note is on the site after the next publish. Three titles have a meaning, for a note that a person or an API client writes: the note `character-and-rules` is the character and the rules of every answer of the agent (2,000 characters at most; without it Revdoku's default applies, and a new project starts with that default as a note), the note `starters` lists the starter questions of the Ask panel, one in each line (at most 8; without it Revdoku writes them from the docs and the notes), and the note `welcome-line` is the first line of the panel (its first line, 200 characters at most). These three notes are no facts: no answer and no draft of a reply reads them as a fact. A project has one note of each: a second one answers 422 INVALID_ARGUMENT with details.field title, so update the note that the list has.

| Operation | Request |
| --- | --- |
| [List the notes](/api-reference/notes#list-the-notes) | `GET /v1/projects/{project_id}/notes` |
| [Create a note](/api-reference/notes#create-a-note) | `POST /v1/projects/{project_id}/notes` |
| [Change a note](/api-reference/notes#change-a-note) | `PATCH /v1/projects/{project_id}/notes/{note_id}` |
| [Delete a note](/api-reference/notes#delete-a-note) | `DELETE /v1/projects/{project_id}/notes/{note_id}` |
| [Get the website scan](/api-reference/notes#get-the-website-scan) | `GET /v1/projects/{project_id}/website_scan` |
| [Scan a website for notes](/api-reference/notes#scan-a-website-for-notes) | `POST /v1/projects/{project_id}/website_scan` |
| [Stop the website scan](/api-reference/notes#stop-the-website-scan) | `DELETE /v1/projects/{project_id}/website_scan` |

## [Events](/api-reference/events)

Get an event when a ticket opens or a new message arrives: one signed webhook per project, or a live WebSocket subscription.

| Operation | Request |
| --- | --- |
| [Read the webhook](/api-reference/events#read-the-webhook) | `GET /v1/projects/{project_id}/webhook` |
| [Set the webhook](/api-reference/events#set-the-webhook) | `PUT /v1/projects/{project_id}/webhook` |
| [Remove the webhook](/api-reference/events#remove-the-webhook) | `DELETE /v1/projects/{project_id}/webhook` |
| [Get a live event subscription ticket](/api-reference/events#get-a-live-event-subscription-ticket) | `GET /v1/projects/{project_id}/events/subscription` |

## [Files](/api-reference/files)

A project's docs, in the folder `_docs/`: a copy of its GitHub repository, or the docs that Revdoku keeps for a project without one. List the files, read one and its versions, and write docs.

| Operation | Request |
| --- | --- |
| [List files](/api-reference/files#list-files) | `GET /v1/projects/{project_id}/files` |
| [Write docs files](/api-reference/files#write-docs-files) | `POST /v1/projects/{project_id}/files` |
| [Find a file by path](/api-reference/files#find-a-file-by-path) | `GET /v1/projects/{project_id}/files/by_path` |
| [Read file metadata](/api-reference/files#read-file-metadata) | `GET /v1/projects/{project_id}/files/{file_id}` |
| [Get a download link for a file](/api-reference/files#get-a-download-link-for-a-file) | `GET /v1/projects/{project_id}/files/{file_id}/download` |
| [List file versions](/api-reference/files#list-file-versions) | `GET /v1/projects/{project_id}/files/{file_id}/versions` |

## [Publications](/api-reference/publications)

The site of a project: publish it, make a 24-hour preview, read its status and analytics, change its settings, or take it down.

| Operation | Request |
| --- | --- |
| [Get the site](/api-reference/publications#get-the-site) | `GET /v1/projects/{project_id}/publication` |
| [Publish the site](/api-reference/publications#publish-the-site) | `POST /v1/projects/{project_id}/publication` |
| [Unpublish the site](/api-reference/publications#unpublish-the-site) | `DELETE /v1/projects/{project_id}/publication` |
| [Get the preview](/api-reference/publications#get-the-preview) | `GET /v1/projects/{project_id}/publication/preview` |
| [Preview the site](/api-reference/publications#preview-the-site) | `POST /v1/projects/{project_id}/publication/preview` |
| [List the previews](/api-reference/publications#list-the-previews) | `GET /v1/projects/{project_id}/publication/previews` |
| [Get the site's analytics](/api-reference/publications#get-the-sites-analytics) | `GET /v1/projects/{project_id}/analytics` |
| [Get the site settings](/api-reference/publications#get-the-site-settings) | `GET /v1/projects/{project_id}/site_settings` |
| [Change the site settings](/api-reference/publications#change-the-site-settings) | `PATCH /v1/projects/{project_id}/site_settings` |

## [GitHub](/api-reference/github)

Connect a GitHub repository to a project. Its docs become the project's `_docs/` folder, and each push updates them. Revdoku also writes to the repository: a docs write (POST /v1/projects/{project_id}/files) is a commit on a `revdoku/` branch, and a publish of that branch puts it on the live branch, or opens a pull request when the branch is protected.

| Operation | Request |
| --- | --- |
| [List connected GitHub accounts](/api-reference/github#list-connected-github-accounts) | `GET /v1/account/github/installations` |
| [List the repositories of a GitHub account](/api-reference/github#list-the-repositories-of-a-github-account) | `GET /v1/account/github/installations/{installation_id}/repositories` |
| [Scan a GitHub repository](/api-reference/github#scan-a-github-repository) | `GET /v1/projects/{project_id}/github/scan` |
| [Read the GitHub repository of a project](/api-reference/github#read-the-github-repository-of-a-project) | `GET /v1/projects/{project_id}/github` |
| [Connect a GitHub repository](/api-reference/github#connect-a-github-repository) | `POST /v1/projects/{project_id}/github` |
| [Change GitHub sync settings](/api-reference/github#change-github-sync-settings) | `PATCH /v1/projects/{project_id}/github` |
| [Disconnect the GitHub repository](/api-reference/github#disconnect-the-github-repository) | `DELETE /v1/projects/{project_id}/github` |
| [Sync the GitHub repository now](/api-reference/github#sync-the-github-repository-now) | `POST /v1/projects/{project_id}/github/sync` |
| [List the branches that can get a preview](/api-reference/github#list-the-branches-that-can-get-a-preview) | `GET /v1/projects/{project_id}/github/branches` |
| [Get the links to add a GitHub account](/api-reference/github#get-the-links-to-add-a-github-account) | `GET /v1/projects/{project_id}/github/setup_link` |
