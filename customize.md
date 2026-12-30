---
title: Design and settings
description: Change the layout, colors, header and footer of your website, and its general settings.
---

Changes of the appearance, the header and footer, and the general settings show on your website after the next publish. Select **Republish** at the top of the page.

## Custom domain

Your website starts at `https://<name>.revdoku.net`. You can serve it from your own domain instead, such as `help.acme.com`. Open **Settings** → **Domain** and follow its three steps: see [Connect your own domain](/guides/custom-domain).

To change the `revdoku.net` address, select the pencil beside **Website address** on the same page. The support email address moves to the new name too.

## Appearance

**Settings** → **Appearance** has five tabs.

| Tab | What you set |
| --- | --- |
| Layout | **Sidebar** (pages on the left, contents on the right), **Notebook** (one tab per section) or **Minimal** (one column, pages in a menu). |
| Colors | The primary color, and its color in the dark theme. See [Colors](#colors). |
| Icon | The icon of the site: upload one, or name `favicon` in `docs.json`. |
| Copy options | The items of the **Copy page** button beside the title of each page, such as **View as Markdown** or **Open in ChatGPT**. |
| Tweaks | Small additions to your pages: **Open images on click in a popup** and **Show a Chat button on selected text**. |

`layout`, `logo`, `favicon` and `colors` in `docs.json` work too. A setting that you save in the dashboard wins over `docs.json`.

### Colors

Your website has one primary color for its links and buttons. You can set it in two places.

| Where | What you set |
| --- | --- |
| `docs.json` | `colors.primary`: the primary color. `colors.light`: the color of links in the dark theme. `colors.dark`: the color of buttons. These are the keys of Mintlify. |
| **Settings** → **Appearance** → **Colors** | **Primary color** and **Color in the dark theme**. A color that you save here wins over `docs.json`. |

- Use `docs.json` when your docs are in a GitHub repository: the colors change with a commit, as the pages do.
- Use the dashboard when you have no repository, or to change a color without a commit. **Use the color of docs.json** puts the colors of `docs.json` back.
- Leave **Automatic** on for the dark theme, and Revdoku makes a lighter color from your primary color, so links stay easy to read on the dark page.
- A color must be easy to read: white text on the primary color, and the color of the dark theme on the dark page. The dashboard shows both themes before you save.
- A page follows the theme of the visitor's device, light or dark. The visitor can switch the theme on the page.

## Header and footer

**Settings** → **Navigation** shows the header and the footer of your website as a preview.

- With **Use custom links instead of docs.json** off, the links come from `navbar` and `footer` in your `docs.json`.
- Turn the switch on to edit them in the dashboard. The **Header** tab has the links and one button, such as **Sign up**. The **Footer** tab has up to 4 columns of links. Drag a row to change the order.
- Revdoku adds the **Contact Us** button to the header itself.
- **Privacy link** and **Terms link** are the links at the end of each page. Without a privacy link, your website links a built-in page that says what it keeps about a visitor. Without a terms link, it shows none.

## General settings

**Settings** → **Docs Website** → **General**. The pencil beside a setting opens it.

| Setting | What it does |
| --- | --- |
| Name | The name of your website. It is also a part of the sender name of your replies. |
| Description | One public sentence about your website. Link previews show it for a page without its own description. |
| Top announcement | One line of Markdown at the top of every page, such as news or a sale. The checkbox shows or hides it and keeps the text. While it is off, the next publish leaves it out of every page. |
| Protect with password | One shared password for your visitors. See [Protect a site with a password](/docs-sites#protect-a-site-with-a-password). |
| Show separate floating chat button (widget) | The chat button at the right or the left of your docs pages. Without it, the chat works inside the search bar. See [On your docs pages](/widget#on-your-docs-pages). |
| Unpublish site… | Takes the website offline. Your files, settings and domain stay. |

**Settings** → **Docs Website** → **Ref Links** makes an address of your website for one person, and tells you when it is opened. See [Ref links](/analytics#ref-links).

**Settings** → **Docs Website** → **AI Agents** lists what your website offers to AI agents, with the address of each part. You cannot change these parts yet. See [Docs for AI agents](/ai-agents).

**Settings** → **Docs Website** → **Search Engines**:

| Setting | What it does |
| --- | --- |
| Hide this site from search engines | Asks search engines not to list your website. The dashboard asks you first. |
| Notify search engines of changes | After each publish, Revdoku tells Bing and other search engines which pages are new, changed or removed. It is off while the site is hidden from search engines. |

**Settings** → **Misc** has **Show Revdoku branding**: the small "powered by Revdoku" link on every page and the name Revdoku in the chat. On the Standard and Agency plans you can turn it off. The change shows after the next publish.

## From code

`GET` and `PATCH /v1/projects/{project_id}/site_settings` read and change the layout, the chat, the contact form, the header, the footer, the colors, the announcement and the search engine settings. See [Change the site settings](/api-reference/publications#change-the-site-settings). The custom domain and the website address change only in the dashboard.
