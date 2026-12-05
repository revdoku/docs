---
title: Your docs
sidebarTitle: Docs
description: Your docs come from a GitHub repository, or you write them in Revdoku. Revdoku publishes them as your portal.
---

The docs of a project are Markdown and MDX pages, in the format of Mintlify. They come from one of two places:

| Source | Where you change a page | When the portal changes |
| --- | --- | --- |
| A GitHub repository | On GitHub, or from your AI app through Revdoku | After each push to the connected branch |
| Revdoku | In **Docs** in the dashboard, or from your AI app | When you select **Republish** |

## Connect a GitHub repository

The setup after signup does this for you. To connect a repository later:

1. Open your project and select **Settings** → **GitHub**.
2. Select **Connect GitHub**. GitHub opens: install the Revdoku GitHub App on the account or organization that owns the repository, and choose the repositories that Revdoku can use.
3. Choose the repository. Revdoku finds the folder with your docs. To use another folder or branch, change it under the detected folder.
4. Select **Import and publish**. Revdoku copies the files and publishes your portal.

If the project already has docs, the files of the repository replace them. The dashboard asks you first. To keep the docs that you wrote in Revdoku, connect an empty repository: Revdoku then puts them into it.

No docs repository yet? Start from a template on GitHub: [template-api](https://github.com/revdoku/template-api), [template-product](https://github.com/revdoku/template-product), [template-sdk](https://github.com/revdoku/template-sdk), [template-mcp-server](https://github.com/revdoku/template-mcp-server) or [template-mobile-app](https://github.com/revdoku/template-mobile-app). Select **Use this template** on GitHub, then connect your copy.

## Write docs without GitHub

Without a repository, Revdoku keeps your docs and you edit them in **Docs**.

1. Open your project and select **Docs**.
2. Select **New page**, or open a page. Write in **Edit**, and check the result in **Preview**. **Add image** uploads an image and adds it to the page.
3. Select **Save**. **View diff** shows what you changed.
4. Select **Republish** at the top of the page to show the change on your portal.

The menu of a page has **Move…** and **Delete…**. A page shows whether it is on the live site, with **View on site**. The file `docs.json` holds the navigation: edit it the same way.

With a connected repository, **Docs** shows the files but does not edit them: change them on GitHub.

### Get pages from your website

Revdoku can read the public pages of your website and write one docs page for each page that helps a customer.

1. In **Docs**, select **Scan website…**.
2. Enter your website, or a list of its pages.
3. Select **Scan website**. When the scan finishes, open each page and check it.
4. Select **Republish** to show the pages on your portal.

A scan never replaces a page. It works for a project without a repository, and an account scans the website of its owner's work email. Each written page uses credits. See [Pricing](https://app.revdoku.com/pricing).

## Review the live site and suggest changes

Select **Edit** beside **Republish** and choose **Live site** or a preview. The site opens with a yellow toolbar: click any text to change it, or select text to add a comment. **Copy as prompt** copies all your changes as one prompt. Paste it into an AI app that is connected to Revdoku, and the app changes the source pages. You can send the same link to other people, so that they review the site too.

## What Revdoku publishes

A folder with `docs.json` or `mint.json`, or with at least one Markdown page and no `index.html`, becomes a docs site. A Mintlify repository works as it is, and so does a folder of plain Markdown files. A repository of another docs tool, such as Docusaurus, MkDocs or GitBook, publishes its Markdown pages, and the sidebar follows its folders. A folder with its own `index.html` at the root is published as it is. A project without a page has nothing to publish.

| Feature | How it works |
| --- | --- |
| Pages | Markdown and MDX. Mintlify components, such as `Card`, `Tabs`, `Steps`, `Accordion` and `CodeGroup`, work. |
| Navigation | From `navigation` in `docs.json` or `mint.json`, or from your folders. |
| API reference | One page for each tag of your OpenAPI document. Each endpoint has **Try it**, which sends a real request from the visitor's browser. Your API must allow browser requests (CORS). |
| Search | Every page is in the search of the portal. |
| Header and footer | `logo`, `favicon`, `navbar`, `footer` and `banner` in `docs.json`. **Settings** → **Navigation** can replace the links. See [Design and settings](/customize). |
| Page menu | **Copy page** and a menu to view the page as Markdown or open it in ChatGPT or Claude. Choose the items with `contextual.options`. |

### Keep a page off the site

| How | Effect |
| --- | --- |
| A line in `.mintignore` at the root of the docs folder | The file is not on the site. |
| `hidden: true` in the front matter of a page | The page keeps its address, but leaves the sidebar, the search and the sitemap. |
| `noindex: true` in the front matter | Search engines do not list the page. |

## Updates and previews

- Each push to the connected branch updates the files and publishes the portal again. To publish by hand, turn off **Auto-publish GitHub updates** in **Settings** → **GitHub**.
- To preview another branch, open the menu beside **Republish** and choose the branch. The preview has its own address and lasts 24 hours. A push to another branch builds nothing by itself. Without a repository, the same menu previews your saved pages.
- Each publish uses credits. See [Pricing](https://app.revdoku.com/pricing).
- Disconnect the repository in **Settings** → **GitHub**. The project keeps its files, and the portal stays live.

## Site addresses

Your docs are at the root of the portal.

| File | Address |
| --- | --- |
| `index.mdx` | `/` |
| `guides/setup.md` | `/guides/setup/` |
| The Markdown of a page | The address of the page with `.md`, such as `/guides/setup.md` |

Write links between your pages as on Mintlify, such as `/guides/setup` or a relative link. Without an index page, `/` opens the first page of the navigation. Images, the OpenAPI document and other files keep their addresses.

## Files that sync and publish

| Group | Files | What happens |
| --- | --- | --- |
| Never copied | Secrets and keys (`.env`, `.pem`, `credentials.*`), cloud and tool folders (`.aws`, `.ssh`), databases and logs, archives and programs, `.git`, `node_modules`, `.github/workflows`, and files above the size limit of your account | They never enter the project. **Settings** → **GitHub** lists the files that were too large. |
| Copied, never published | `AGENTS.md`, `CLAUDE.md`, `GEMINI.md` and other instructions for AI coding agents, dot files and dot folders (except `.well-known`), lock files and scripts | The project keeps them, but the site never serves them. |
| Published | Every other file of the published folder: pages, images and the OpenAPI document | A page that `docs.json` does not list is not in the sidebar, but it still has an address and is in search. |

Never keep private files in the published folder of a repository. In **Docs**, the dashboard previews Markdown, text, code, images and HTML. Other files download.

## Docs for AI agents

Every portal serves AI agents too: an MCP server at `/mcp`, `llms.txt` and the Markdown of each page. See [Docs for AI agents](/ai-agents).

## From code

The API, MCP and the CLI connect a repository and publish the portal with the same steps as the dashboard. An AI app or your code also edits the docs: with a repository, a change is a commit on a branch that starts with `revdoku/`, and publishing that branch puts it on your live branch, or opens a pull request when GitHub protects the branch. See [Files](/api#files) in the API guide, [Connect a GitHub repository](/quickstart#4-connect-your-github-repository) in the API quickstart, and the [GitHub](/api-reference/github) and [Publications](/api-reference/publications) reference.
