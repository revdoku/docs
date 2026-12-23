---
title: What is a project
description: A project is the documentation website of one product, with AI search and answers, analytics and a support desk.
---

A project is the documentation website of one product: your portal. It holds what your customers and their AI agents need to help themselves, and what your team needs to help them.

| Part | What it is | Where you manage it |
| --- | --- | --- |
| Docs | Your documentation: a copy of your GitHub repository, or pages that you write in Revdoku. | **Docs**, and **Settings** → **GitHub** |
| Site | The portal that people visit: your docs with search, Ask and a way to reach your team. | **Overview** and **Settings** |
| Ask | The Public AI Agent. It answers questions from your docs and your notes. | **Settings** → **Search & Ask** |
| Notes | Facts for the Public AI Agent that are not in your docs, such as prices and return rules, and notes for the replies of your team only. A note is not a page of your portal. See [Notes](/ask#notes). | **Support** → **Notes** |
| Support tickets | Requests from the contact form and from email. You reply by email. | **Support** |
| Analytics | Who reads your portal (people, AI agents and bots) and what they search and ask. | **Analytics** |

## How a visitor gets help

<Steps>

<Step title="Search and read">

A visitor opens your portal and searches your docs.

</Step>
<Step title="Ask">

The visitor asks a question. The Public AI Agent answers from your pages and your notes, and links the pages.

</Step>
<Step title="Contact a person">

When the answer does not help, the visitor selects **Contact us** and sends a message with an email address.

</Step>
<Step title="Your team replies">

The message becomes a support ticket. You reply in the dashboard, and the visitor gets the reply by email.

</Step>

</Steps>

## One name for the portal and its email

A project has one name. For the project `acme`:

- The portal is at `https://acme.revdoku.net`. You can connect your own domain, such as `help.acme.com`. See [Connect your own domain](/guides/custom-domain).
- The support email address is `support@acme.revdoku.net`. Your replies to visitors come from this address.

## Addresses of a portal

Your docs are at the root of the portal.

| Address | What it shows |
| --- | --- |
| `/` | The first page of your docs. Without docs pages, it opens the support page. |
| `/guides/setup/` | The page of the file `guides/setup.md`. |
| `/guides/setup.md` | The Markdown of that page, for AI agents. |
| `/llms.txt` and `/mcp` | Your docs for AI agents. See [Docs for AI agents](/ai-agents). |
| `/contact-support/` | The support page: the Public AI Agent as a page of its own. See [The support page](/ask#the-support-page). |

Every page has **Search or ask** and, when your portal has a way to reach your team, a **Contact Us** button in the header.

## Projects in the API

The API and MCP use the same word: `/v1/projects` and the `project_*` tools. A project ID starts with `prj_`. The published website of a project is its site, which the API calls a `publication`.

The number of projects is a limit of your account: see [Pricing](https://app.revdoku.com/pricing).
