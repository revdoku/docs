---
title: Analytics
description: See who reads your website, what they search and ask, and what your docs are missing.
---

Revdoku counts three audiences: **AI agents** (AI apps, such as ChatGPT or Claude, that read your docs for a person), **Humans** (people who open a page in a browser) and **Bots** (crawlers that index or train, and other programs that load your web pages).

A program that only borrows the name of a browser counts as a bot. A program shows with the name that it gives itself, or as **No name**. A page that a browser loads ahead of time does not count.

![An example week in Analytics: 44% AI agents, 40% humans and 16% bots, one bar for each day, and a list of the AI agents: ChatGPT-User, Claude-User and Perplexity-User.](/images/analytics-week.png)

The picture shows an example week. The numbers at the top are the share of each audience and its change against the week before. The chart has one bar for each day, and the list names the AI agents with their share of the requests.

## Overview

The **Overview** of a project shows the traffic of each audience, then three lists: **Support Tickets**, **Chats** and **Searches**. An amber count marks what needs a person, such as open tickets and questions without an answer. Select the chart to open **Analytics** for the same period. The button on the chart changes its bars to lines.

**Support Tickets** shows up to five tickets: the open ones first, from any period, then the pending ones of the selected period.

## How a change is counted

A change, such as ↓ 20%, compares completed days only: on a Saturday, This Week compares Monday to Friday with Monday to Friday of the week before. The number beside the change is the whole period, with today. Today, and the first day of a week or a month, show no change.

All days are in the time zone of your account, which you set in Account Settings. A day is the smallest unit: searches and page reads have a day, not a time. A new line can take a few minutes to show.

The chart of **Today** and **Yesterday** shows the 7 days that end on that day, with the day marked.

Since December 23, 2026, programs that use the name of a browser count as bots, so your **Humans** number is lower and your **Bots** number is higher. A change across that day uses the earlier way of counting on both sides. Lists show no change until both periods are after that day.

## Analytics pages

| Page | What it shows |
| --- | --- |
| Overview | The traffic and the three lists of the project's **Overview**, for the period that you select. |
| Pages | Each page with its views and reads by each audience. |
| Sources | Where people come from, and who reads your website. **Referrers** lists websites, AI apps, [ref links](#ref-links) and unlocks with your password. **AI agents and bots** lists the programs by name. The other tabs are **Countries**, **Devices**, **Links** (the links and downloads that people select) and [**Widget opens**](/widget#widget-opens). Revdoku stores no browser or device with a visitor. |
| Search | Every search on your website, one row for each text, with who searched it. The buttons choose the searches of AI agents or of people, and the chips narrow the list to one AI agent, one country or **No results**. **Try** opens your website with a search. Below, **AI agents and bots** lists the programs with the company of their network and their country. |
| Chat | Every chat with the Public AI Agent, the most asked questions first. A check mark means that the AI answered, and a cross that it found no answer. An arrow, **Passed to a person**, means that it showed your contact form or address, for example for "Can I book a demo?": such a question counts neither as answered nor as unanswered. **Answers** says how many questions got an answer. Select one or more chats to read them, or to copy them as Markdown for your AI app. **Created a ticket** lists the chats with a ticket. |
| Feedback | The answers to "Was this page helpful?", with the comments. |
| Not found | Each address that somebody asked for and that does not exist, with the number of requests. The buttons choose whose requests count. **Source** is the page or website that the request came from, when the request names it. |

The buttons above a page show the total of each audience with its change, and turn the audience on or off. When a number does not cover the whole period, the button names the day from which it counts. **CSV** downloads a table. For the length of the history, see [Pricing](https://app.revdoku.com/pricing).

The analytics show every search, question and address as it came, also text that a program sends to test your website.

## Ref links

A ref link is an address of your website for one person or one place, such as `https://acme.revdoku.net/?ref=demo`. It shows you that somebody opened a demo that you sent. Ref links are a part of the Agency plan. See [Pricing](https://app.revdoku.com/pricing).

1. In **Settings** → **Docs Website** → **Ref Links**, create a link and give it a name, such as "Demo for Maria". Only your team sees the name.
2. Optional: type a **Code**, the text after `?ref=`, such as `demo`. Without it, Revdoku makes a random one, such as `k3x9`.
3. Copy the address and send it. The same `?ref=` code works on every page of the website. A new link starts to count after about two minutes, without a publish.
4. You get a notice for the first open of each day. **Ref Links** shows all opens and the last one, and **Analytics** → **Sources** → **Referrers** shows the opens in a period, such as `ref:demo:Demo for Maria`.

A code has letters, numbers and single hyphens between them, at most 16 characters. It works for one link of a website, and you cannot change it later. Visitors see it, so do not use the name of a person.

A ref link gives no access: a [website with a password](/docs-sites#protect-a-site-with-a-password) still asks for the password. For such a website you also get a notice when a visitor types the password, and **Referrers** counts it as `access:password`.

An open counts in every browser, also with Do Not Track or Global Privacy Control. Bots, link previews and visitors who select **Disable analytics** on the Privacy page of your website do not count. With a link, Revdoku keeps the number of opens for each day and the time of the last open, but no IP address, country or browser. A link that you name after a person shows when that person opened it, so treat it as personal data. The Privacy page tells visitors about ref links.

A `?ref=` code that is not from your links counts as an ordinary visit.

You can delete a link that nobody opened, and use its code again. A link that somebody opened stays, so that your analytics can name its opens. To remove the name of a person, rename the link.

## Find what your docs miss

Three lists tell you what to write next:

- questions that the Public AI Agent could not answer (**Chat**),
- searches without results (**Search**),
- pages that readers marked as not helpful (**Feedback**).

Write the answer in your [docs](/docs-sites), then publish.

## Emails

You get an email for each new support request. You can also get a daily and a weekly recap. Choose them in **Account Settings** → **Notifications**.

## From code

`GET /v1/projects/{project_id}/analytics` returns the same data as tables, for an AI app or a program. Each page has its source file, so that an AI coding agent can change it. See [Get the site's analytics](/api-reference/publications#get-the-sites-analytics).
