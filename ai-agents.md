---
title: Docs for AI agents
description: Every portal has a search for AI agents, an MCP server, llms.txt and a Markdown copy of each page, so that AI apps read your docs.
---

People ask ChatGPT, Claude and coding agents about your product. Every portal gives those AI apps your docs, without sign-in.

| Address | What it gives |
| --- | --- |
| `<portal>/mcp` | An MCP server with three read-only tools: `search_docs`, `read_page` and `list_pages`. |
| `<portal>/llms.txt` | The pages by section, with a summary of each page. |
| `<portal>/llms-full.txt` | Every page in one file. |
| `<page>.md` | The Markdown of one page: its address with `.md` in place of the last slash, such as `/guides/setup.md`. |
| `<portal>/.well-known/search?q=` | A search with a simple GET request. The answer is Markdown: the pages that match, with their address and the matching text. |
| `<portal>/_revdoku/search?q=` | The same search results as JSON. |
| `<portal>/.well-known/mcp` | The discovery document that names the MCP server. |
| `<portal>/all` | **Site Index**: one page that lists every page of the portal by section, for people and for AI agents that work in a browser. |

The last line of every page links these addresses under **For AI agents**, and the page list ends with **Site Index**.
The Markdown of a page starts with the address of the search and one line that links `llms.txt`, `llms-full.txt` and the MCP server, so an agent that reads one page finds the others. The HTML of a page names the search too, in its `agent:` meta tags. The address and the tags are those of Cloudflare's [Search for Agents](https://developers.cloudflare.com/ai-search/how-to/search-for-agents/), so an agent that knows them can search your portal at once.

An agent needs no MCP client to use your docs. It can find a page with the search, then read it as Markdown:

```sh
curl "https://acme.revdoku.net/.well-known/search?q=rotate+an+api+key"
curl "https://acme.revdoku.net/guides/keys.md"
```

## Add your docs to an AI app

Add `<portal>/mcp` as a remote MCP server with the Streamable HTTP transport. It needs no sign-in. In Claude Code:

```sh
claude mcp add --transport http acme-docs https://acme.revdoku.net/mcp
```

The page menu beside the title of each page also has **Copy MCP server URL**.

## What AI agents can read

The MCP server reads only the published pages of your portal. It never reads your [notes](/ask#notes), support tickets or the internal note of a ticket. A page that you keep off the site is not there either: see [Keep a page off the site](/docs-sites#keep-a-page-off-the-site).

Too many requests from one network get `429` with `Retry-After`. **Analytics** shows which AI agents read your docs, and what they search.

## Manage your projects from an AI app

The MCP server of a portal only reads its docs. To let an AI app publish your portal, edit your docs or answer tickets, connect the Revdoku MCP server: see [MCP](/mcp).
