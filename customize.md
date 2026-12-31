---
title: Design and settings
description: Change the layout, colors, header and footer of your website, and its general settings.
---

Most changes show after the next publish: select **Republish** at the top of the page. A password, **Unpublish site…** and a new domain apply at once.

## Custom domain

Your website starts at `https://<name>.revdoku.net`. To serve it from your own domain, such as `help.acme.com`, see [Connect your own domain](/guides/custom-domain).

To change the `revdoku.net` address, open **Settings** → **Domain** and select the pencil beside **Website address**. The support email address moves to the new name too.

## Appearance

**Settings** → **Appearance** has five tabs.

| Tab | What you set |
| --- | --- |
| Layout | **Sidebar** (pages on the left, contents on the right), **Notebook** (one tab per section) or **Minimal** (one column, pages in a menu). |
| Colors | The primary color, and its color in the dark theme. See [Colors](#colors). |
| Icon | The icon of the site: upload one, or name `favicon` in `docs.json`. |
| Copy options | The items of the **Copy page** button beside each title, such as **View as Markdown** or **Open in ChatGPT**. |
| Tweaks | **Open images on click in a popup** and **Show a Chat button on selected text**. |

`layout`, `logo`, `favicon` and `colors` in `docs.json` work too. A setting in the dashboard wins over `docs.json`.

### Colors

Your website has one primary color for its links and buttons. Set it in one of two places:

| Where | What you set |
| --- | --- |
| `docs.json` | The keys of Mintlify: `colors.primary`, `colors.light` (links in the dark theme) and `colors.dark` (buttons). A color changes with a commit, as the pages do. |
| **Settings** → **Appearance** → **Colors** | **Primary color** and **Color in the dark theme**. **Use the color of docs.json** goes back to the colors of `docs.json`. |

- **Automatic** for the dark theme makes a lighter color from your primary color, so that links stay easy to read.
- The dashboard accepts only colors that are easy to read: white text on the primary color, and the color of the dark theme on the dark page.
- A page follows the theme of the visitor's device, light or dark. The visitor can switch it.

## Header and footer

**Settings** → **Navigation** shows a preview of the header and the footer.

- With **Use custom links instead of docs.json** off, the links come from `navbar` and `footer` in your `docs.json`.
- Turn the switch on to edit them in the dashboard: links and one button in the header, and up to 4 columns of links in the footer. Drag a row to change the order.
- Revdoku adds the **Contact Us** button to the header itself.
- **Privacy link** and **Terms link** are at the end of each page. Without a privacy link, your website links a built-in page that says what it keeps about a visitor.

## General settings

Open **Settings** → **Docs Website** → **General**.

| Setting | What it does |
| --- | --- |
| Name | The name of your website, also in the sender name of your replies. |
| Description | One public sentence, for link previews of pages without their own description. |
| Top announcement | One line of Markdown at the top of every page, such as news or a sale. The checkbox hides it at the next publish and keeps the text. |
| Protect with password | One shared password for your visitors. See [Protect a site with a password](/docs-sites#protect-a-site-with-a-password). |
| Show separate floating chat button (widget) | The chat button on your docs pages. See [On your docs pages](/widget#on-your-docs-pages). |
| Unpublish site… | Takes the website offline. Your files, settings and domain stay. |

The other tabs of **Settings** → **Docs Website**:

- **Ref Links** makes an address of your website for one person, and tells you when it is opened. See [Ref links](/analytics#ref-links).
- **AI Agents** lists what your website offers to AI agents. See [Docs for AI agents](/ai-agents).
- **Search Engines** has two settings. **Hide this site from search engines** asks them not to list your website. **Notify search engines of changes** tells Bing and others after each publish which pages are new, changed or removed.

**Settings** → **Misc** → **Show Revdoku branding** is the small "powered by Revdoku" link on every page and the name Revdoku in the chat. On the Standard and Agency plans you can turn it off.

## From code

`GET` and `PATCH /v1/projects/{project_id}/site_settings` read and change most of these settings: see [Change the site settings](/api-reference/publications#change-the-site-settings). Only the dashboard changes the icon, the copy options, the tweaks, the password, the custom domain and the website address.
