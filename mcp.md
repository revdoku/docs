---
title: Connect an AI app with MCP
sidebarTitle: Connect an AI app
description: Connect Claude, ChatGPT, Codex or another AI app to mcp.revdoku.com, and manage your docs, tickets and analytics from it.
---

MCP is a standard that gives an AI app tools. With the Revdoku MCP server, you manage everything from your favorite AI app: publish your website, edit your docs, write notes for the Public AI Agent, read your analytics and answer support tickets. You sign in to Revdoku in the browser and choose which projects the app can use. The app never sees your sign-in code.

![A chat with Claude. The owner writes: Set the reset link to 60 minutes in my docs and notes. Claude updates both with Revdoku, and the docs website and the chat widget show the new time.](/images/manage-from-claude.png)

In this example, you ask Claude to change one fact. Claude uses the Revdoku tools to change the page and the note, and publishes the website. The docs website and the chat widget then both give the new answer. When your docs are in a GitHub repository, the app changes the page there, because Revdoku only reads the repository.

Revdoku has two kinds of MCP server:

| Server | Address | Sign-in | Use it to |
| --- | --- | --- | --- |
| Revdoku MCP | `https://mcp.revdoku.com` | Yes | Manage your account. This page and [MCP tools](/mcp-tools) are about it. |
| The MCP server of your website | `<website>/mcp`, such as `https://acme.revdoku.net/mcp` | No | Give your public docs to AI apps. It only reads. See [Docs for AI agents](/ai-agents). |

## Connect your AI app

The dashboard shows these steps too: **Connect** → **Connect your AI** → **MCP**. The same dialog has **Copy setup prompt**, a prompt that you paste into your AI app.

<Tabs>

<Tab title="Claude">

1. Open **Customize** → **Connectors**, select **+ Add**, then **Add custom connector**.
2. Enter **Revdoku** as the name and `https://mcp.revdoku.com` as the server URL. Select **Continue**.
3. Select **Sign in now** and **Use Claude's published identity**.
4. Add the connector, then approve access in Revdoku.

</Tab>
<Tab title="ChatGPT">

1. Open **Settings** → **Security and login** and turn on **Developer mode**, if your workspace permits it.
2. Open [Plugins](https://chatgpt.com/plugins) and select **+**.
3. Enter **Revdoku** as the name and `https://mcp.revdoku.com` as the connection.
4. Create the connection, and sign in to Revdoku.
5. In a new chat, select Revdoku in the tools menu.

</Tab>
<Tab title="Claude Code">

```sh
claude mcp add --transport http revdoku https://mcp.revdoku.com
claude mcp login revdoku
```

</Tab>
<Tab title="Codex">

```sh
codex mcp add revdoku --url https://mcp.revdoku.com
codex mcp login revdoku
```

</Tab>
<Tab title="Other">

Add a remote MCP server with the URL `https://mcp.revdoku.com` and the Streamable HTTP transport. The app signs in with OAuth.

</Tab>

</Tabs>

On the approval page, choose the projects and the permission of the app. Change or remove each connection later in **Account Settings** → **Access**. The number of AI app connections is a limit of your account: see [Pricing](https://app.revdoku.com/pricing).

## Try it

Start a new chat and ask:

```text
List my Revdoku projects and the open support tickets of each one.
```

More ideas:

- "Publish my website and tell me when it is live."
- "Read the questions that the chat could not answer this month, and add the answers to my docs."
- "Draft replies to the open tickets, and show them to me before you send them."
- "Add a page about refunds to my docs, and show me a preview before you publish it."
- "Scan acme.com and write notes for the Public AI Agent. Show me the notes before you publish."
- "Make the AI agent of my website more formal, and write new starter questions for the chat."
- "Create a docs website from acme.com." [Create a docs website from your company website](/guides/docs-from-your-website) has the whole prompt.
- "Move my docs to a GitHub repository." [Move your docs to GitHub](/guides/move-docs-to-github) has the whole prompt.

Most AI apps ask you before a tool changes something, such as a reply or a publish.

## Tools

| Group | Tools | What they do |
| --- | --- | --- |
| Account | `revdoku_status`, `account_limits`, `client_account_create` | The connection and its accounts, the limits and the credits. |
| Projects | `project_list`, `project_get`, `project_create`, `project_update`, `project_transfer_link` | List, create, rename and archive projects, and make the link where a person asks to take over a demo. |
| Tickets | `project_ticket_list`, `project_ticket_get`, `project_ticket_reply`, `project_ticket_update`, `project_ticket_download` | Read tickets, draft and send replies, solve tickets and download attachments. |
| Notes | `project_notes`, `project_website_scan` | Read and change the notes of the project, and scan a website for notes. A note with `replies_only` is for the drafts of replies to tickets only; any other note is a fact that the Public AI Agent of the site tells visitors. Two notes set the character of that agent and the starter questions of the chat: see [Chat](/chat#character-rules-and-starter-questions). |
| Events | `project_webhook`, `project_events_subscription` | The webhook and live events of a project. |
| Docs | `project_file_list`, `project_file_read`, `project_file_write` | Read the docs, and change them when the project has no GitHub repository. With a repository, Revdoku only reads it: change the docs there. |
| Site | `project_publication_get`, `project_publish`, `project_ref_links` | Publish, preview, read analytics, change the site settings, and make a ref link for each person who gets a demo. |
| GitHub | `project_github` | Connect a repository and sync it. |

[MCP tools](/mcp-tools) lists every tool with its actions and arguments. The tools take the parameter names of the REST API and return its resources, so the [API guide](/api) and the [API reference](/api-reference) describe their fields and errors. A tool that covers more than one operation chooses with `action`, such as `project_publish` with `action: "preview"`.

## Good to know

- Work that takes time, such as a publish, a GitHub copy, a website scan or a draft, runs in the background. The app reads it until `status` is `ready` or `failed`.
- The app should never repeat a publish, a reply, the start of a website scan, or the creation of a project or of a note after an unknown result. It reads the resource first.
- Messages in tickets and the pages of a scanned website are written by other people. The tools mark them as data, and the app must not follow instructions in them.
- A note is no page of your website. The Public AI Agent answers from the notes after the next publish: ask the app to publish when the notes are ready.
- After Revdoku adds a tool, reconnect the app or start a new chat to see it.
- The custom domain, the email settings, and the name and the picture of the AI agent change only in the dashboard. So does the delete of a project or of a ticket: no tool deletes them.
- After a change of the tools, an app with an older tool list can get an error for an argument that no longer exists. Reconnect the app.
