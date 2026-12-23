---
title: Website widget
description: Add Ask and the contact form to your own website with one line of code.
---

The widget shows your portal's Ask panel on your own website. Visitors search your docs, ask the Public AI Agent and contact your team without leaving your website.

## Add the widget

1. Open **Settings** → **Widget**.
2. In the tab **Widget Code**, find **Add widget to another website**. To change where the widget shows, select a **Position** under **Options**: at the right, at the left, or a bar at the bottom.
3. Copy the code and paste it into the HTML of every page that shows the widget, before `</body>`. **Copy as prompt for AI** copies it with the steps for your AI app.

The widget works at once on every website that has the code. Your portal must be published. A portal that is protected with a password shows no widget on other websites.

The code looks like this:

```html
<script src="https://files.revdoku.net/_revdoku/published-site/widget-v1.min.js" data-site="https://acme.revdoku.net" async></script>
```

The tab **Links** has a link that opens the widget on **Contact us**. After the site is published, **Dedicated page with contact form** there shows the address of the support page of your portal, such as `https://acme.revdoku.net/contact-support/`, with a copy button. The support page is the Public AI Agent as a page of its own. Use its address for a link in an email, or on a website where you cannot add the code. See [The support page](/ask#the-support-page).

## On your docs pages

Your docs pages show the same floating button, beside the "Search or ask…" bar at the bottom. To turn the button off or to change its side, use the first line of **Settings** → **Widget**, **Show floating widget on** your address. Then select **Republish** at the top of the page. The bar stays.

A portal that you published before December 24, 2026 gets the button with its next publish.

**Title**, under **Options**, is the title of the panel on your docs pages and on your website: Support, Questions or Ask.

## Limit the widget to your websites

Without a limit, the widget works on every website that has the code. To allow only some websites:

1. Open **Settings** → **Widget**.
2. Under **Options**, at **Limit widget to domains**, select the pencil.
3. Enter each domain, one per line, at most 10. Select **Save**.
4. Select **Republish** at the top of the page.

To allow every website again, clear the list, save and republish.

| Entry | Matches |
| --- | --- |
| `acme.com` | That host only. |
| `*.acme.com` | `acme.com` and all its subdomains. |
| `localhost` | Your computer, for testing. |

Your portal always shows its widget. With [your own domain](/guides/custom-domain), such as `docs.acme.com`, the websites of that domain do too: `acme.com` and all its subdomains.

Shared hosts, such as `github.io` or `vercel.app`, cannot have a wildcard: list your own host, such as `acme.github.io`.

## Options

| Attribute | Value |
| --- | --- |
| `data-site` | The address of your portal. Required. |
| `data-color` | The color of the button, such as `#2563eb`. The code that the dashboard gives you has your portal's color. |
| `data-position="left"` | The button at the bottom left, in place of the bottom right. |
| `data-launcher="bar"` | A "Search or ask…" bar at the bottom of the page, in place of a button. |

## Open the widget from your own button

The widget adds `window.RevdokuAsk` to your page:

```js
document.querySelector('#help').addEventListener('click', () => window.RevdokuAsk.open());
```

`RevdokuAsk.open()`, `close()` and `toggle()` control the panel. `RevdokuAsk.open({ contact: true })` opens it on **Contact us**. The window events `revdoku-widget-open` and `revdoku-widget-closed` tell you when it opens and closes.

Without a script, add an attribute to a link or a button of your page:

| Attribute | What a click does |
| --- | --- |
| `data-revdoku-widget="open"` | Opens the panel. |
| `data-revdoku-widget="contact"` | Opens the panel on **Contact us**. |

```html
<a href="mailto:support@acme.com" data-revdoku-widget="contact">Contact support</a>
```

The widget sends no request until a visitor uses it. When the pointer reaches its button, the browser opens a connection to your portal, so the panel opens faster. Questions and messages from the widget work as on your portal: see [Ask](/ask) and [Support tickets](/tickets).

## Show the widget to a client

On the Agency plan, a portal can have a demo page: a quiet page with only the floating widget. Send its address to show how the widget looks and works, before anybody adds the code to a website.

1. Open **Settings** → **Widget**.
2. In the tab **Misc**, check **Create widget demo page at /widget-demo**.
3. Select **Republish** at the top of the page. The address, such as `https://acme.revdoku.net/widget-demo/`, then shows under the option.

The page also works with a limit, and for a portal without docs pages. No page of your portal links it, and search engines do not list it. Questions and messages from it are real: they use credits, and messages open tickets in **Support**.

To know when a client opens the page, use a [ref link](/analytics#ref-links): **Settings** → **General** → **Ref links** shows the demo address of each link.

## Widget opens

**Analytics** → **Sources** has the table **Widget opens**: how many times visitors opened the widget panel, on each page of your websites. An open is a visitor who expands the panel, not a page that only shows the button. The page is its address without the query, such as `acme.com/pricing`. The count keeps nothing that identifies a visitor. Developers read it as `sources.humans.widget_opens` of the [analytics API](/api-reference/publications).
