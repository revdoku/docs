---
title: Design and settings
description: Change the layout, colors, header and footer of your portal, and its general settings.
---

Changes of the appearance, the header and footer, and the general settings show on your portal after the next publish. Select **Republish** at the top of the page.

## Custom domain

Your portal starts at `https://<name>.revdoku.net`. You can serve it from your own domain instead, such as `help.acme.com`. Open **Settings** → **Domain** and follow its three steps: see [Connect your own domain](/guides/custom-domain).

To change the `revdoku.net` address, select the pencil beside **Website address** on the same page. The support email address moves to the new name too.

## Appearance

**Settings** → **Appearance** has four tabs.

| Tab | What you set |
| --- | --- |
| Website | The layout: **Sidebar** (pages on the left, contents on the right), **Notebook** (one tab per section) or **Minimal** (one column, pages in a menu). The primary color of links and buttons: white text must be easy to read on it. The icon of the site. |
| Top announcement | One line at the top of every page, such as news or a sale. |
| Copy options | The items of the **Copy page** button beside the title of each page, such as **View as Markdown** or **Open in ChatGPT**. |
| Tweaks | Small additions to your pages, such as **Open images on click in a popup**. |

`layout`, `logo`, `favicon` and `colors` in `docs.json` work too. A setting that you save in the dashboard wins over `docs.json`.

## Header and footer

**Settings** → **Navigation** shows the header and the footer of your portal as a preview.

- With **Use custom links instead of docs.json** off, the links come from `navbar` and `footer` in your `docs.json`.
- Turn the switch on to edit them in the dashboard. The **Header** tab has the links and one button, such as **Sign up**. The **Footer** tab has up to 4 columns of links. Drag a row to change the order.
- Revdoku adds the **Support** button to the header itself.

## General settings

**Settings** → **General**:

| Setting | What it does |
| --- | --- |
| Name | The name of your portal. It is also the sender name of your replies. |
| Unpublish site… | Takes the portal offline. Your files, settings and domain stay. |

**Settings** → **Misc**:

| Setting | What it does |
| --- | --- |
| Hide this site from search engines | Asks search engines not to list your portal. The dashboard asks you first. |
| Notify search engines of changes | After each publish, Revdoku tells Bing and other search engines which pages are new, changed or removed. It needs a paid plan, and it is off while the site is hidden from search engines. |
| Show Revdoku badge | The small "published with Revdoku" link. |

## From code

`GET` and `PATCH /v1/projects/{project_id}/site_settings` read and change the layout, Ask, the contact form, the header, the footer, the color, the announcement and the search engine settings. See [Change the site settings](/api-reference/publications#change-the-site-settings). The custom domain and the website address change only in the dashboard.
