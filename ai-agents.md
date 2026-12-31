---
title: Docs for AI agents
description: Every docs website has a search for AI agents, an MCP server, llms.txt and a Markdown copy of each page, so that AI apps read your docs.
---

People ask ChatGPT, Claude and coding agents about your product. Your docs website gives them your docs, without sign-in.

| Address | What it gives |
| --- | --- |
| `<website>/mcp` | An MCP server with three read-only tools: `search_docs`, `read_page` and `list_pages`. |
| `<website>/llms.txt` | The pages by section, with a summary of each page. |
| `<website>/llms-full.txt` | Every page in one file. |
| `<page>.md` | The Markdown of one page, such as `/guides/setup.md`. |
| `<website>/.well-known/search?q=` | A search with a simple GET request. The answer is Markdown: the pages that match, with their address and the matching text. |
| `<website>/_revdoku/search?q=` | The same search results as JSON. |
| `<website>/.well-known/mcp` | The discovery document that names the MCP server. |
| `<website>/all` | **Site Index**: one page that lists every page by section, for people and for AI agents that work in a browser. |

Each page links its Markdown, `llms.txt`, `llms-full.txt` and the MCP server, and its `agent:` meta tags name the search. Agents that know Cloudflare's [Search for Agents](https://developers.cloudflare.com/ai-search/how-to/search-for-agents/) find it at once.

An agent needs no MCP client. It can find a page with the search, then read it as Markdown:

```sh
curl "https://acme.revdoku.net/.well-known/search?q=rotate+an+api+key"
curl "https://acme.revdoku.net/guides/keys.md"
```

## Add your docs to an AI app

Add `<website>/mcp` as a remote MCP server with the Streamable HTTP transport. It needs no sign-in. In Claude Code:

```sh
claude mcp add --transport http acme-docs https://acme.revdoku.net/mcp
```

The page menu beside the title of each page also has **Copy MCP server URL**.

## What AI agents can read

The MCP server reads only the published pages of your website, never your [notes](/chat#notes) or support tickets. You can also [keep a page off the site](/docs-sites#keep-a-page-off-the-site).

Too many requests from one network get `429` with `Retry-After`. **Analytics** shows which AI agents read your docs, and what they search.

## Manage your projects from an AI app

The MCP server of a docs website only reads its docs. To publish your website, edit your docs or answer tickets from an AI app, connect the [Revdoku MCP server](/mcp).
