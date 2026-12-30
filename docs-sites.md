---
title: Your docs
sidebarTitle: Docs
description: Your docs come from a GitHub repository, or you write them in Revdoku. Revdoku publishes them as your website.
---

The docs of a project are Markdown and MDX pages. Revdoku reads plain Markdown and the formats of Mintlify, MkDocs and Docusaurus: see [What Revdoku publishes](#what-revdoku-publishes). The docs come from one of two places:

| Source | Where you change a page | When the website changes |
| --- | --- | --- |
| A GitHub repository | On GitHub | After each push to the connected branch |
| Revdoku | In **Docs** in the dashboard, or from your AI app | When you select **Republish** |

## Humans and AI agents read the same docs

![The docs website docs.myapp.com. A person searches for “reset password”, one AI agent reads the Markdown of the page, another AI agent searches with MCP, and crawlers index the pages. All find the same answer.](/images/docs-website-readers.png)

You publish your docs once. Each reader gets them in its own way:

- **A person** types in **Search or chat** and opens the page, or asks the [chat](/chat).
- **An AI agent** reads the Markdown of a page: the address of the page with `.md`, such as `/reset-password.md`.
- **An AI agent with MCP** searches your docs with the tool `search_docs` of your website's own MCP server.
- **Crawlers** of search engines and AI apps read and index the pages, so that Google, Bing, ChatGPT and Claude can find them.

This is on for every website, with no setup. [Docs for AI agents](/ai-agents) has the addresses. To publish your docs, connect a repository or write the pages in Revdoku, as the next sections show.

## Connect a GitHub repository

The setup after signup does this for you. To connect a repository later:

1. Open your project and select **Settings** → **GitHub**.
2. Select **Connect GitHub repository with docs**. GitHub opens: install the Revdoku GitHub App on the account or organization that owns the repository, and choose the repositories that Revdoku can use.
3. Choose the repository. Revdoku finds the folder with your docs. To use another folder or branch, change it under the detected folder.
4. Select **Import and publish**. Revdoku copies the files and publishes your website.

A project that has files in **Docs** cannot connect a repository, also not an empty one. Add those files to the repository, delete them from **Docs**, then connect. Your AI app can do this for you: see [Move your docs to GitHub](/guides/move-docs-to-github).

No docs repository yet? Start from a template on GitHub: [template-api](https://github.com/revdoku/template-api), [template-product](https://github.com/revdoku/template-product), [template-sdk](https://github.com/revdoku/template-sdk), [template-mcp-server](https://github.com/revdoku/template-mcp-server) or [template-mobile-app](https://github.com/revdoku/template-mobile-app). Select **Use this template** on GitHub, then connect your copy.

## Write docs without GitHub

Without a repository, Revdoku keeps your docs and you edit them in **Docs**.

1. Open your project and select **Docs**.
2. Select **New page**, or open a page. Write in **Edit**, and check the result in **Preview**. **Add image** uploads an image and adds it to the page.
3. Select **Save**. **View diff** shows what you changed.
4. Select **Republish** at the top of the page to show the change on your website.

The menu of a page has **Move…** and **Delete…**. A page shows whether it is on the live site, with **View on site**. The file `docs.json` holds the navigation: edit it the same way.

With a connected repository, **Docs** shows the files but does not edit them: change them on GitHub. Revdoku only reads the repository.

A website scan writes no docs page. It reads the public pages of your company's website and writes notes: facts that the Public AI Agent answers from, which are not pages of your docs website. **Scan website…** is in **Support** → **Notes**. See [Notes](/chat#notes). To get docs pages from your website, let your AI app write them: see [Create a docs website from your company website](/guides/docs-from-your-website).

## Review the live site and suggest changes

Select **Edit** beside **Republish** to open the live site in edit mode. The arrow beside **Edit** lists the live site and your previews. The site opens with a yellow toolbar: click any text to change it, or select text to add a comment. **Copy as prompt** copies your changes of the open page as one prompt, and **Copy as prompt (all)** copies those of every page. Paste it into an AI app that is connected to Revdoku, and the app changes the source pages. You can send the same link to other people, so that they review the site too.

An AI app that is connected to Revdoku can give you the link: ask it to open your site in edit mode. Edit in the browser, paste the copied prompt back, and the app changes the source pages. See [Edit in the browser, apply with an agent](/coding-agents#edit-in-the-browser-apply-with-an-agent).

## What Revdoku publishes

Revdoku publishes docs. A folder with a docs config, or with at least one Markdown or MDX page, becomes your website. Revdoku reads these formats:

| Format | Revdoku finds it by | What Revdoku reads |
| --- | --- | --- |
| Mintlify | `docs.json` or `mint.json` | The navigation, the colors, the logo, the header and the footer, the redirects and the components. |
| MkDocs | `mkdocs.yml` | The name, `nav`, the color and the logo of the Material theme, the redirects, and the pages of `docs_dir`. Admonitions, content tabs and snippets work. |
| Docusaurus | `docusaurus.config.js` (or `.ts`) | The navbar, the footer, the sidebars and the docs folder. Admonitions, `Tabs` and partials work. |
| Plain Markdown | A folder of `.md` and `.mdx` pages | The sidebar follows your folders. |

- For MkDocs and Docusaurus, connect the folder that holds the config file, not the `docs` folder inside it.
- A site that moves from MkDocs or Docusaurus keeps the addresses of its pages.
- A repository of another docs tool, such as VitePress, Starlight or GitBook, publishes as plain Markdown.
- Revdoku never runs code of your repository. So plugins, React pages and components, and the CSS of a theme are not read.
- A folder of HTML pages is not a docs site: Revdoku publishes no HTML page of a repository. A project without a Markdown page has no docs to publish: while the chat is on, its website is the [support page](/chat#the-support-page) alone.

| Feature | How it works |
| --- | --- |
| Pages | Markdown and MDX. Mintlify components, such as `Card`, `Tabs`, `Steps`, `Accordion` and `CodeGroup`, work. |
| Navigation | From `navigation` in `docs.json` or `mint.json`, or from your folders. |
| API reference | One page for each tag of your OpenAPI document. Each endpoint has **Try it**, which sends a real request from the visitor's browser. Your API must allow browser requests (CORS). |
| Search | Every page is in the search of the website. |
| Search engines | `sitemap.xml` lists every page with the date of its last change. Revdoku can also tell Bing and other search engines about new and changed pages after each publish: see **Notify search engines of changes** in [Design and settings](/customize#general-settings). |
| Header and footer | `logo`, `favicon`, `navbar`, `footer` and `banner` in `docs.json`. **Settings** → **Navigation** can replace the links. See [Design and settings](/customize). |
| Page menu | **Copy page** and a menu to view the page as Markdown or open it in ChatGPT or Claude. Choose the items with `contextual.options`. |

### Keep a page off the site

| How | Effect |
| --- | --- |
| A line in `.mintignore` at the root of the docs folder | The file is not on the site. |
| `hidden: true` in the front matter of a page | The page keeps its address, but leaves the sidebar, the search and the sitemap. |
| `noindex: true` in the front matter | Search engines do not list the page. |

## Updates and previews

- Each push to the connected branch updates the files and publishes the website again. To publish by hand, turn off **Auto-publish GitHub updates** in **Settings** → **GitHub**.
- To preview another branch, open the menu beside **Republish** and choose the branch. The preview has its own address and lasts 24 hours. A bar at the top of each page says that it is a preview and when it expires. A push to another branch builds nothing by itself. Without a repository, the same menu previews your saved pages.
- Each publish uses credits. See [Pricing](https://app.revdoku.com/pricing).
- Disconnect the repository in **Settings** → **GitHub**. The project keeps its files, and the website stays live.

## Protect a site with a password

A site can ask its visitors for one shared password, for example while your team reviews the docs before a launch.

1. Open **Settings** → **Docs Website** and select **Protect with password**.
2. Type a password of 4 characters or more and select **Save**. The icons beside it show the password and copy it.
3. Republish the site. The publish moves the files of the site to private storage.

- The password page shows at once, on the site and on its previews. Visitors and AI agents need the password for every page, `llms.txt`, the Markdown of the pages, the MCP server, the search and the chat.
- A browser keeps the password for 30 days. A new password asks every visitor again.
- Search engines stop listing the site, and the chat widget does not show on other websites.
- Analytics still count the visits after the password.
- To remove the password, clear **Protect with password**, then republish the site.

## Site addresses

Your docs are at the root of the website.

| File | Address |
| --- | --- |
| `index.mdx` | `/` |
| `guides/setup.md` | `/guides/setup/` |
| The Markdown of a page | The address of the page with `.md`, such as `/guides/setup.md` |

Without an index page, `/` opens the first page of the navigation. Images, the OpenAPI document and the other published files keep their addresses. A website with the chat also has a support page at `/contact-support/`: see [The support page](/chat#the-support-page).

### Links in a page

| Link | Where it leads |
| --- | --- |
| A path from the root, such as `/guides/setup` | That address of your website. |
| A relative link, such as `shot.png` or `../install` | It starts at the folder of its file, as on GitHub. In `guides/setup.md`, `shot.png` is `/guides/shot.png`. |
| A relative link to the file of a page, such as `../install.md` | The address of that page. |
| A full address, such as `https://github.com/acme/app/issues` | It stays as you wrote it. |

Revdoku adds no link to GitHub by itself. To link a file that is not on your website, such as the license of your repository, write its full address.

## Files that sync and publish

| Group | Files | What happens |
| --- | --- | --- |
| Never copied | Secrets and keys (`.env`, `.pem`, `credentials.*`), cloud and tool folders (`.aws`, `.ssh`), databases and logs, archives and programs, `.git`, `node_modules`, `.github/workflows`, and files above the size limit of your account | They never enter the project. **Settings** → **GitHub** lists the files that were too large. |
| Copied, never published | `AGENTS.md`, `CLAUDE.md`, `GEMINI.md` and other instructions for AI coding agents, dot files and dot folders (except `.well-known`), lock files, HTML pages, scripts, style sheets, fonts, source code and every other file type that is not in the next row | The project keeps them, and **Docs** shows them, but the site never serves them. |
| Published | Markdown and MDX pages, the docs config, images (`png`, `jpg`, `gif`, `webp`, `avif`, `svg`, `ico`), video and audio (`mp4`, `webm`, `mp3`, `wav`), PDF files, JSON and YAML files, and the OpenAPI document | A page that `docs.json` does not list is not in the sidebar, but it still has an address and is in search. |

Your own `robots.txt`, `sitemap.xml`, `llms.txt` or `llms-full.txt` at the root of the published folder replaces the file that Revdoku writes.

Never keep private files in the published folder of a repository: the site serves its JSON and YAML files. In **Docs**, the dashboard previews Markdown, text, code, images and HTML. Other files download.

## Docs for AI agents

Every docs website serves AI agents too: an MCP server at `/mcp`, `llms.txt` and the Markdown of each page. See [Docs for AI agents](/ai-agents).

## From code

The API and MCP connect a repository and publish the website with the same steps as the dashboard. Revdoku only reads your repository: an AI app or your code changes the docs there, and the push publishes them. Without a repository, they write the docs in Revdoku. See [Files](/api#files) in the API guide, [Connect a GitHub repository](/quickstart#4-connect-your-github-repository) in the API quickstart, and the [GitHub](/api-reference/github) and [Publications](/api-reference/publications) reference.
