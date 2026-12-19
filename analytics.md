---
title: Analytics
description: See who reads your portal, what they search and ask, and what your docs are missing.
---

Revdoku counts three audiences: **AI agents** (AI apps, such as ChatGPT or Claude, that read your docs for a person), **Humans** (people in a browser) and **Bots** (crawlers that index or train).

## Overview

The **Overview** of a project shows the traffic of each audience against the period before, then three lists: **Support Tickets**, **Chats** and **Searches**. An amber count marks what needs a person, such as open tickets and questions without an answer.

**Support Tickets** lists the tickets that are open now first, whatever period you select. The pending tickets of the selected period follow. Solved tickets are not listed.

## How a change is counted

A change, such as ↓ 20%, compares completed days only. A period in progress leaves today out: on a Saturday, This Week compares Monday to Friday with Monday to Friday of the week before. The number beside the change is the whole period, with today. Today, and the first day of a week or a month, show no change.

Every day and every date in Analytics is in the time zone of your account. You set it in Account Settings.

## Analytics pages

| Page | What it shows |
| --- | --- |
| Overview | The traffic and the three lists of the project's **Overview**, for the period that you select. **Analytics** opens this page. |
| Pages | Each page with its views and reads by each audience. |
| Sources | Who reads your portal: AI agents and bots by name, browsers, countries, referrers and devices. **Widget opens** counts each time a visitor opens your Ask widget on another website, by page. |
| Search | What AI agents and people search. **No results** in each list shows only the searches that found nothing. |
| Ask | Every chat with the Public AI Agent, the most asked questions first. A chat that went to your team links its ticket. |
| Feedback | The answers to "Was this page helpful?", with the comments. |
| Errors | The addresses that people and bots asked for and that do not exist. |

The buttons above a page turn each audience on or off. **CSV** downloads a table, also every chat question of **Ask** and every event of the **Search** activity. For the length of the history, see [Pricing](https://app.revdoku.com/pricing).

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
