---
title: Analytics
description: See who reads your portal, what they search and ask, and what your docs are missing.
---

Revdoku counts three audiences: **AI agents** (AI apps, such as ChatGPT or Claude, that read your docs for a person), **Humans** (people who open a page in a browser) and **Bots** (crawlers that index or train, and other programs that load your web pages).

A program that only borrows the name of a browser counts as a bot. A page that a browser loads ahead of time does not count. A reader without a known name shows as **Unknown bot**, or as **Unknown agent** when it reads your Markdown pages, `llms.txt` or the MCP server.

## Overview

The **Overview** of a project shows the traffic of each audience against the period before, then three lists: **Support Tickets**, **Chats** and **Searches**. An amber count marks what needs a person, such as open tickets and questions without an answer.

**Support Tickets** lists the tickets that are open now first, whatever period you select. The pending tickets of the selected period follow. Solved tickets are not listed.

## How a change is counted

A change, such as ↓ 20%, compares completed days only. A period in progress leaves today out: on a Saturday, This Week compares Monday to Friday with Monday to Friday of the week before. The number beside the change is the whole period, with today. Today, and the first day of a week or a month, show no change.

Every day and every date in Analytics is in the time zone of your account. You set it in Account Settings.

A day is the smallest unit of Analytics. **Today** and **Yesterday** show the numbers of that day, and the chart shows the 7 days that end on it, with the day marked. **Activity** lists each search and each page that an AI agent reads, with its day, not its time. A new line can take a few minutes to show.

### The stricter bot check of December 2026

Until December 23, 2026, programs that used the name of a browser counted as humans. Since then your **Humans** number is lower and your **Bots** number is higher. A change between a period before that day and a period after it uses the earlier way of counting on both sides, so it still compares like with like. Lists show no change until both periods are after that day.

## Analytics pages

| Page | What it shows |
| --- | --- |
| Overview | The traffic and the three lists of the project's **Overview**, for the period that you select. **Analytics** opens this page. |
| Pages | Each page with its views and reads by each audience. |
| Sources | Who reads your portal: AI agents and bots by name, browsers, countries, referrers, devices and operating systems. Browsers, devices and operating systems are separate daily counts, and Revdoku stores none of them with a visitor. **Widget opens** counts each time a visitor opens your Ask widget on another website, by page. **Tracking links** counts the opens of each [tracking link](#tracking-links). |
| Search | What AI agents and people search. **No results** in each list shows only the searches that found nothing. |
| Ask | Every chat with the Public AI Agent, the most asked questions first. A chat that went to your team links its ticket. |
| Feedback | The answers to "Was this page helpful?", with the comments. |
| Errors | The addresses that people and bots asked for and that do not exist. |

The buttons above a page turn each audience on or off. **CSV** downloads a table, also every chat question of **Ask** and every event of the **Search** activity. For the length of the history, see [Pricing](https://app.revdoku.com/pricing).

## Tracking links

A tracking link is an address of your portal for one person or one place, such as `https://acme.revdoku.net/?r=k3x9`. Use it to see that somebody opened a demo that you sent. Tracking links are a part of the Agency plan. See [Pricing](https://app.revdoku.com/pricing).

1. In **Settings** → **Tracking links**, create a link and give it a name, such as "Demo for Maria". Only your team sees the name.
2. Copy the address and send it. You can add the same `?r=` code to any page of the portal.
3. You get a notice for the first open of each day. **Settings** → **Tracking links** shows all opens and the last one, and **Analytics** → **Sources** shows the opens by day.

A tracking link gives no access: a [portal with a password](/docs-sites#protect-a-site-with-a-password) still asks for the password. For such a portal you also get a notice when a visitor types the password. Bots, link previews and visitors with Do Not Track or Global Privacy Control do not count as opens. With a link, Revdoku keeps the number of opens for each day and the time of the last open. It keeps no IP address, country or browser. A link that you name after a person shows when that person opened it, so treat it as personal data. The Privacy page of your portal tells visitors about tracking links.

## Find what your docs miss

Three lists tell you what to write next:

- questions that the Public AI Agent could not answer (**Ask**),
- searches without results (**Search**),
- pages that readers marked as not helpful (**Feedback**).

Write the answer in your [docs](/docs-sites), then publish.

## Emails

You get an email for each new support request. You can also get a daily recap of what needs a look and a weekly recap of the traffic. Turn them on or off in **Account Settings** → **Notifications**.

## From code

`GET /v1/projects/{project_id}/analytics` returns the same numbers, one `section` for each page. With `section=gaps` it lists what the docs miss, with the source file of each page, so that an AI coding agent can fix it. See [Get the site's analytics](/api-reference/publications#get-the-sites-analytics).
