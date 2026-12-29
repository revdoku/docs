---
title: Website widget
description: Add the chat and the contact form to your own website with one line of code.
---

The widget shows the chat of your docs website on your own website. Visitors search your docs, chat with the Public AI Agent and contact your team without leaving your own website.

## What a visitor sees

![The chat widget over the website myapp.com. A visitor asks about the rate limit, API keys and webhooks, and the AI agent answers each question with a link to the docs.](/images/widget-chat.png)

1. The visitor selects the button in the corner of your website, and the panel opens. Its first lines name your AI agent, and the people of your team when you [show them](/chat#the-people-and-the-ai-agent-in-the-chat).
2. The visitor asks a question. The AI agent answers from your docs and your [notes](/chat#notes), and links the page with the answer.
3. The visitor asks more questions in the same chat.
4. Under the last answer, the visitor can rate it, copy it, or select **contact us** to reach a person. See [From a chat to a ticket](/tickets#from-a-chat-to-a-ticket).

The names, the questions and the answers in the picture are an example.

## Add the widget

1. Open **Settings** → **Widget & Chat**.
2. In the tab **Widget Code**, find **Add widget to another website**. To change where the widget shows, select a **Position** under **Options**: at the right, at the left, or a bar at the bottom.
3. Copy the code and paste it into the HTML of every page that shows the widget, before `</body>`. **Copy as prompt for AI** copies it with the steps for your AI app.

The widget works at once on every website that has the code. Your docs website must be published. A docs website that is protected with a password shows no widget on other websites.

The code looks like this:

```html
<script src="https://files.revdoku.net/_revdoku/published-site/widget-v1.min.js" data-site="https://acme.revdoku.net" async></script>
```

The tab **Links** has three links for a website with the widget code: one opens the widget, one opens it on **Contact us**, and one asks a question. See [Open the widget from your own button](#open-the-widget-from-your-own-button). It also has an address that asks a question on your docs website: see [Links that ask a question](#links-that-ask-a-question). After the site is published, it also shows the address of the support page of your docs website, such as `https://acme.revdoku.net/contact-support/`, with a copy button. The support page is the Public AI Agent as a page of its own. Use its address for a link in an email, or on a website where you cannot add the code. See [The support page](/chat#the-support-page).

## On your docs pages

Your docs pages show the same floating button, beside the "Search or chat…" bar at the bottom. To turn the button off or to change its side, open **Settings** → **Widget & Chat** → **Widget Code** and use the first line, **Show floating widget on** your address. Then select **Republish** at the top of the page. The bar stays.

A docs website that you published before December 24, 2026 gets the button with its next publish.

**Title**, under **Options**, is the title of the panel on your docs pages and on your own website: Support, Questions or Ask.

## Limit the widget to your websites

Without a limit, the widget works on every website that has the code. To allow only some websites:

1. Open **Settings** → **Widget & Chat**.
2. In the tab **Widget Code**, under **Options**, select the pencil at **Limit widget to domains**.
3. Enter each domain, one per line, at most 10. Select **Save**.
4. Select **Republish** at the top of the page.

To allow every website again, clear the list, save and republish.

| Entry | Matches |
| --- | --- |
| `acme.com` | That host only. |
| `*.acme.com` | `acme.com` and all its subdomains. |
| `localhost` | Your computer, for testing. |

Your docs website always shows its widget. With [your own domain](/guides/custom-domain), such as `docs.acme.com`, the websites of that domain do too: `acme.com` and all its subdomains.

Shared hosts, such as `github.io` or `vercel.app`, cannot have a wildcard: list your own host, such as `acme.github.io`.

## Options

| Attribute | Value |
| --- | --- |
| `data-site` | The address of your docs website. Required. |
| `data-color` | The color of the button, such as `#2563eb`. The code that the dashboard gives you has the color of your docs website. |
| `data-position="left"` | The button at the bottom left, in place of the bottom right. |
| `data-launcher="bar"` | A "Search or chat…" bar at the bottom of the page, in place of a button. |

## Open the widget from your own button

The widget adds `window.RevdokuChat` to your page:

```js
document.querySelector('#help').addEventListener('click', () => window.RevdokuChat.open());
```

`RevdokuChat.open()`, `close()` and `toggle()` control the panel. `RevdokuChat.open({ contact: true })` opens it on **Contact us**. The window events `revdoku-widget-open` and `revdoku-widget-closed` tell you when it opens and closes.

Without a script, add an attribute to a link or a button of your page:

| Attribute | What a click does |
| --- | --- |
| `data-revdoku-widget="open"` | Opens the panel. |
| `data-revdoku-widget="contact"` | Opens the panel on **Contact us**. |

```html
<a href="https://acme.revdoku.net/" data-revdoku-widget="open">Get help</a>
<a href="https://acme.revdoku.net/" data-revdoku-widget="contact">Contact support</a>
```

Copy these links from **Settings** → **Widget & Chat** → **Links**. The address in `href` opens only when the widget did not load. It can also be an email link, such as `mailto:support@acme.com`.

The widget sends no request until a visitor uses it. When the pointer reaches its button, the browser opens a connection to your docs website, so the panel opens faster. Questions and messages from the widget work as on your docs website: see [Chat](/chat) and [Support tickets](/tickets).

## Links that ask a question

A link can ask a question for the visitor. A click opens the chat and sends the question at once, as if the visitor typed it. Copy both kinds of link from **Settings** → **Widget & Chat** → **Links**, and write your own question in them.

### On a website with the widget

Add `data-revdoku-question` to a link or a button that opens the widget:

```html
<a href="https://acme.revdoku.net/" data-revdoku-widget="open" data-revdoku-question="How do I get started?">How do I get started?</a>
```

The answer shows in the widget, and the visitor stays on your page. In a script, use `RevdokuChat.open({ question: 'How do I get started?' })`.

### In an email or on a docs page

Add `?chat=` and the question to the address of any page of your docs website:

```text
https://acme.revdoku.net/?chat=How%20do%20I%20get%20started%3F
```

The page opens and asks the question in its chat. In the address, write a space as `%20`, a question mark as `%3F` and `&` as `%26`. `?chat` without a question only opens the chat.

A link in your docs can leave out the address, and then the visitor stays on the page:

```markdown
[How do I get started?](?chat=How%20do%20I%20get%20started%3F)
```

A question has 3 to 500 characters. It uses credits as a typed question does: see [Credits](/chat#credits). With the Public AI Agent off, the question becomes the message in **Contact us**, and the visitor sends it.

## Show the widget to a client

On the Agency plan, a docs website can have a demo page: a quiet page with only the floating widget. Send its address to show how the widget looks and works, before anybody adds the code to a website.

1. Open **Settings** → **Widget & Chat**.
2. In the tab **Links**, check **Create widget demo page at /widget-demo**.
3. Select **Republish** at the top of the page. The address, such as `https://acme.revdoku.net/widget-demo/`, then shows under the option.

The page also works with a limit, and for a website without docs pages. No page of your docs website links it, and search engines do not list it. Questions and messages from it are real: questions use credits, and messages open tickets in **Support**.

To know when a client opens the page, use a [ref link](/analytics#ref-links): **Settings** → **General** → **Ref links** shows the demo address of each link.

## Widget opens

**Analytics** → **Sources** has the tab **Widget opens**: how many times visitors opened the widget panel, on each page of your websites. An open is a visitor who expands the panel, not a page that only shows the button. The page is its address without the query, such as `acme.com/pricing`. The count keeps nothing that identifies a visitor. Developers read it in the table `breakdowns` of the [analytics API](/api-reference/publications#get-the-sites-analytics), in the rows with the kind `widget_page`.
