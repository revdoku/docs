---
title: Analytics
description: See who reads your website, what they search and ask, and what your docs are missing.
---

Revdoku counts three audiences: **AI agents** (AI apps, such as ChatGPT or Claude, that read your docs for a person), **Humans** (people who open a page in a browser) and **Bots** (crawlers that index or train, and other programs that load your web pages).

A program that only borrows the name of a browser counts as a bot. A page that a browser loads ahead of time does not count. A program shows with the name that it gives itself, or as **No name**. Until December 24, 2026, a program that Revdoku did not know showed as **Unknown bot** or **Unknown agent**.

![An example week in Analytics: 44% AI agents, 40% humans and 16% bots, one bar for each day, and a list of the AI agents: ChatGPT-User, Claude-User and Perplexity-User.](/images/analytics-week.png)

The picture shows an example week. The three numbers at the top are the share of each audience and its change against the week before. The chart has one bar for each day, with a color for each audience. The list names the AI agents that read the docs, with their share of the requests.

## Overview

The **Overview** of a project shows the traffic of each audience against the period before, then three lists: **Support Tickets**, **Chats** and **Searches**. An amber count marks what needs a person, such as open tickets and questions without an answer. Select the chart to open **Analytics** for the same period. The chart has one bar for each day; **Settings** → **Analytics** changes it to lines for you.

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
| Sources | Where people come from, and who reads your website. **Referrers** is one list of websites, AI apps, [ref links](#ref-links) and unlocks with your password. The other tabs are **AI agents and bots**, **Countries**, **Devices**, **Links** and **Widget opens**. Browsers, devices and operating systems are separate daily counts, and Revdoku stores none of them with a visitor. **Links** has the links and the downloads that people select. **Widget opens** has each time a visitor opens your chat widget on another website, by page. |
| Search | Every search on your website, one row for each text, with who searched it. The buttons above the page have the number of searches of AI agents and of people and choose which to list, and the chips narrow the list to one AI agent, one country or **No results**. **Try** opens your website with a search; it shows when you point at a row, or tap a search on a phone. **AI agents and bots** lists the programs that read your website, with the company of their network and their country. A program that gives no name shows as its network and country. |
| Chat | Every chat with the Public AI Agent, the most asked questions first. A check mark means that the AI answered, and a cross that it found no answer. **Answers** says how many questions of the chat got an answer. Select a question to read the chat. Select several chats and then **Read** to read them one after the other. **Markdown** shows the same chats as Markdown text, and **Copy as Markdown** copies it, for example for your AI app. An arrow, **Passed to a person**, means that the AI did not answer and showed your contact form or address, for example for "Can I book a demo?": such a question counts neither as answered nor as unanswered. When the visitor sends the contact form, the chat creates a ticket: its link is beside the question, and **Created a ticket** lists these chats. |
| Feedback | The answers to "Was this page helpful?", with the comments. |
| Not found | Each address that somebody asked for and that does not exist, with the number of requests. The buttons above the page choose whose requests count: AI agents, people or bots. **Source** is the page or website that the request came from, when the request names it. The CSV also has the last day that an address worked. |

The buttons above a page show the total of each audience with its change, and turn the audience on or off. When a number does not cover the whole period, the button names the day from which it counts. **CSV** downloads a table, also every question of **Chat** and every search and page read of **AI agents and bots**. For the length of the history, see [Pricing](https://app.revdoku.com/pricing).

The analytics show every search, question and address as it came, also text that a program sends to test your website. Revdoku leaves nothing out and marks nothing.

## Ref links

A ref link is an address of your website for one person or one place, such as `https://acme.revdoku.net/?ref=demo`. Use it to see that somebody opened a demo that you sent. Ref links are a part of the Agency plan. See [Pricing](https://app.revdoku.com/pricing).

1. In **Settings** → **Docs Website** → **Ref Links**, create a link and give it a name, such as "Demo for Maria". Only your team sees the name.
2. The **Code** is optional. It is the text after `?ref=`. Leave it empty, and Revdoku makes a random one, such as `k3x9`. Or type your own, such as `demo`.
3. Copy the address and send it. You can add the same `?ref=` code to any page of the website. A new link starts to count after about two minutes. You do not need to publish the website again.
4. You get a notice for the first open of each day, with the name of the link and its total opens. **Settings** → **Docs Website** → **Ref Links** shows all opens and the last one. **Analytics** → **Sources** → **Referrers** shows the opens in a period as `ref:demo:Demo for Maria`, beside the websites and AI apps. Select **Ref links** above the list to see only them.

Your own code can have letters, numbers and single hyphens between them, at most 16 characters. Each code works for one link of a website, and you cannot change it later. Visitors see the code, so do not use the name of a person.

A ref link gives no access: a [website with a password](/docs-sites#protect-a-site-with-a-password) still asks for the password. For such a website you also get a notice when a visitor types the password, and **Referrers** counts it as `access:password`. An open counts in every browser, also with Do Not Track or Global Privacy Control. Bots, link previews and visitors who select **Disable analytics** on the Privacy page of your website do not count. With a link, Revdoku keeps the number of opens for each day and the time of the last open. It keeps no IP address, country or browser. A link that you name after a person shows when that person opened it, so treat it as personal data. The Privacy page of your website tells visitors about ref links.

Only the codes of your own links count. Any other `?ref=` in an address is an ordinary visit.

You can delete a link that nobody opened. Its address still opens the website, but it does not count, and you can use its code again. A link that somebody opened stays, so that your analytics can name its opens. To remove the name of a person, rename the link.

## Find what your docs miss

Three lists tell you what to write next:

- questions that the Public AI Agent could not answer (**Chat**),
- searches without results (**Search**),
- pages that readers marked as not helpful (**Feedback**).

Write the answer in your [docs](/docs-sites), then publish.

## Emails

You get an email for each new support request. You can also get a daily recap of what needs a look and a weekly recap of the traffic. Turn them on or off in **Account Settings** → **Notifications**.

## From code

`GET /v1/projects/{project_id}/analytics` returns the same data as tables, for an AI app or a program: pages, searches, chat questions, votes, missing pages, readers and more. Each page has its source file, so that an AI coding agent can change it. See [Get the site's analytics](/api-reference/publications#get-the-sites-analytics).
