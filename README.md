# Revdoku documentation

This repository is the one source of the [Revdoku](https://revdoku.com) documentation at [docs.revdoku.com](https://docs.revdoku.com/):
the guides, the API reference and the MCP guide. No other repository has a copy to edit.
Revdoku publishes this repository as a docs site. Each push to `main` publishes the site again.
A preview of another branch is made on request (the menu beside **Republish** in the dashboard) and lasts 24 hours.

## Layout

| Path | Contents | Change it |
| --- | --- | --- |
| `docs.json` | Navigation, header, footer, page menu and redirects, in the Mintlify `docs.json` format. | Here |
| `index.mdx`, `what-is-a-project.md`, `get-started.md`, `how-this-site-works.md` | Get started. `how-this-site-works.md` says how this site is made; the header links it. | Here |
| `docs-sites.md`, `chat.md`, `tickets.md`, `widget.md`, `customize.md`, `guides/custom-domain.md`, `analytics.md`, `ai-agents.md`, `guides/chat-security-check.md` | Guides for the owner of a website. | Here |
| `faq.md` | Short answers with links to the guides. The homepage of revdoku.com links this page. Its question links ask the chat, in their own words, and the chat answers from the docs. The FAQ of [Pricing](https://app.revdoku.com/pricing) asks the chat in the same way. So keep an answer here for each question of the two pages. | Here |
| `quickstart.md`, `api.md`, `guides/authentication.md`, `guides/email-events.md`, `coding-agents.md`, `support.md` | Guides for developers and support. | Here |
| `auth.md` | How an AI agent starts a trial for a person and publishes the docs. The API (error `401`), the plugins and revdoku.com link this address: keep it. | Here |
| `mcp.md`, `guides/docs-from-your-website.md`, `guides/move-docs-to-github.md`, `mcp-tools.md` | The MCP section: how to connect an AI app, a prompt that makes docs from a company website, a prompt that moves docs to a GitHub repository, and every tool with its actions and arguments. | Here |
| `changelog.md` | The public changelog. It starts with an H1 and has no front matter, because the release check reads that format. It is high level only: what a person can do now, never how Revdoku works. Add the entry of a release after the release is live. | Here |
| `images/` | The pictures of the guides. Give each picture an alt text that says what it shows: AI agents read the text, not the picture. | Here |
| `openapi.json` | The OpenAPI document of the Revdoku API. The API playground and the reference read it. | Here |
| `api-reference/` | One page for each resource of the API, and `index.md` with every operation. | Here |

## Every file is edited here

This repository is separate from the Revdoku application. Nothing copies files into it or generates them: edit every page here, also `openapi.json` and `api-reference/`.
When the API changes, update `openapi.json`, the page of each changed resource in `api-reference/`, the tool in `mcp-tools.md` and the guides that show it, in one pull request.

## Edit a page

1. Edit the Markdown. Link other pages with site paths, such as `/api#errors` or `/api-reference/files#list-files`.
2. Add a new page to `navigation` in `docs.json`. When you remove or rename a page, add a redirect to `redirects`.
3. Push a branch, then make its preview from the menu beside **Republish** in the Revdoku dashboard, and open it from there.
4. Open a pull request. After the merge, the site publishes again.

A page starts with front matter: `title`, `description` and an optional `sidebarTitle`. It has no H1: the site shows the `title`.
Write for people first: short sentences, one paragraph on one line, tables for facts and numbered steps for tasks.
Pages can use the Mintlify components `Note`, `Tip`, `Warning`, `Card`, `CardGroup`, `CodeGroup`, `Steps`, `Tabs` and `Accordion`.
In a `.md` file, put a blank line after the opening tag of a component and before its closing tag, and do not indent its content: indented text is code.
In an `.mdx` file, braces outside code are expressions: write pages with literal braces, such as `{project_id}`, as `.md` files.

For questions, email [support@revdoku.com](mailto:support@revdoku.com).

## Examples

Code examples are snippets inside the pages: cURL in the quickstart, the API guide and the API reference, and JavaScript, TypeScript and Python in [Webhooks and events](guides/email-events.md).
This repository has no separate example project. The API playground of the reference pages sends a real request.
