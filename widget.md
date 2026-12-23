---
title: Website widget
description: Add Ask and the contact form to your own website with one line of code.
---

The widget shows your portal's Ask panel on your own website. Visitors search your docs, ask the Public AI Agent and contact your team without leaving your website.

## Add the widget

1. Open **Settings** → **Widget**.
2. In step 1, **Your website**, enter each website, one per line. Select **Save**. The pencil changes the list later.
3. In step 2, **Add this code to your website**, choose **Button at the right**, **Button at the left** or **Bar at the bottom**.
4. Copy the code and paste it into the HTML of every page that shows the widget, before `</body>`. **Copy as prompt for AI** copies it with the steps for your AI app.
5. Select **Republish** at the top of the page. The widget works when the site is published.

The code looks like this:

```html
<script src="https://files.revdoku.net/_revdoku/published-site/widget-v1.min.js" data-site="https://acme.revdoku.net" async></script>
```

The **Links** group of the page has a link that opens the widget on **Contact us**. After the site is published, **Dedicated page with contact form** there shows the address of the support page of your portal, such as `https://acme.revdoku.net/contact-support/`, with a copy button. The support page is the Public AI Agent as a page of its own. Use its address for a link in an email, or on a website where you cannot add the code. See [The support page](/ask#the-support-page).

## Websites

The widget opens only on the websites that you list, at most 10. The setup after signup saves the website that you entered there, with its subdomains, as the first entry.

| Entry | Matches |
| --- | --- |
| `acme.com` | That host only. |
| `*.acme.com` | `acme.com` and all its subdomains. |
| `localhost` | Your computer, for testing. |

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
2. Under **Links**, check **Create widget demo page at /widget-demo**.
3. Select **Republish** at the top of the page. The address, such as `https://acme.revdoku.net/widget-demo/`, then shows under the option.

The page works without a website in the list, and for a portal without docs pages. No page of your portal links it, and search engines do not list it. Questions and messages from it are real: they use credits, and messages open tickets in **Support**.

To know when a client opens the page, use a [tracking link](/analytics#tracking-links): **Settings** → **Tracking links** shows the demo address of each link.

## Widget opens

**Analytics** → **Sources** has the table **Widget opens**: how many times visitors opened the widget panel, on each page of your websites. An open is a visitor who expands the panel, not a page that only shows the button. The page is its address without the query, such as `acme.com/pricing`. The count keeps nothing that identifies a visitor. Developers read it as `sources.humans.widget_opens` of the [analytics API](/api-reference/publications).
