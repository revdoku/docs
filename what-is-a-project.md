---
title: What is a project
description: A project is the documentation website of one product, with AI search and answers, analytics and a support desk.
---

A project is the documentation website of one product, with its support. It holds what your customers and their AI agents need to help themselves, and what your team needs to help them.

| Part | What it is | Where you manage it |
| --- | --- | --- |
| Docs | Your documentation: a copy of your GitHub repository, or pages that you write in Revdoku. | **Docs**, and **Settings** → **GitHub** |
| Site | The website that people visit: your docs with search, chat and a way to reach your team. | **Overview** and **Settings** |
| Chat | The Public AI Agent. It answers questions from your docs and your notes. | **Settings** → **Widget & Chat** |
| Notes | Facts for the Public AI Agent that are not in your docs, such as prices and return rules, and notes for the replies of your team only. A note is not a page of your website. See [Notes](/chat#notes). | **Support** → **Notes** |
| Support tickets | Requests from the contact form and from email. You reply by email. | **Support** |
| Analytics | Who reads your website (people, AI agents and bots) and what they search and ask. | **Analytics** |

## How the parts work together

![Diagram: your docs website docs.myapp.com and your own website myapp.com with the chat widget. AI apps, people, AI agents and crawlers use them. Revdoku joins them with GitHub, support tickets and analytics.](/images/how-revdoku-works.png)

1. **Chat widget.** A small panel on your own website, such as `myapp.com`. Visitors search, ask questions and write to you there. See [Website widget](/widget#what-a-visitor-sees).
2. **Docs website.** Your docs at their own address, such as `docs.myapp.com`. People, AI agents and crawlers read them. See [Docs](/docs-sites#humans-and-ai-agents-read-the-same-docs).
3. **Support tickets.** A question that needs a person becomes a private ticket for your team. See [Support tickets](/tickets#from-a-chat-to-a-ticket).
4. **Analytics.** You see who reads your docs, what they search and what they ask. See [Analytics](/analytics).
5. **AI apps.** You manage all of this from Claude, ChatGPT or another AI app. See [Connect an AI app](/mcp).

The docs come from your GitHub repository, or you write them in Revdoku. The website and the widget use the same docs, so you change a fact in one place.

## How a visitor gets help

<Steps>

<Step title="Search and read">

A visitor opens your website and searches your docs.

</Step>
<Step title="Chat">

The visitor asks a question. The Public AI Agent answers from your pages and your notes, and links the pages.

</Step>
<Step title="Contact a person">

When the answer does not help, the visitor selects **Contact us** and sends a message with an email address.

</Step>
<Step title="Your team replies">

The message becomes a support ticket. You reply in the dashboard, and the visitor gets the reply by email.

</Step>

</Steps>

## One name for the website and its email

A project has one name. For the project `acme`:

- The website is at `https://acme.revdoku.net`. You can connect your own domain, such as `help.acme.com`. See [Connect your own domain](/guides/custom-domain).
- The support email address is `support@acme.revdoku.net`. Your replies to visitors come from this address.

## Addresses of a website

Your docs are at the root of the website.

| Address | What it shows |
| --- | --- |
| `/` | The first page of your docs. Without docs pages, it opens the support page. |
| `/guides/setup/` | The page of the file `guides/setup.md`. |
| `/guides/setup.md` | The Markdown of that page, for AI agents. |
| `/llms.txt` and `/mcp` | Your docs for AI agents. See [Docs for AI agents](/ai-agents). |
| `/contact-support/` | The support page: the Public AI Agent as a page of its own. See [The support page](/chat#the-support-page). |

Every page has **Search or chat** and, when your website has a way to reach your team, a **Contact Us** button in the header.

## Transfer a project

An agency can transfer a project of a client account to another person, such as a customer who wants the demo that you made. Client accounts are a part of the Agency plan. See [Pricing](https://app.revdoku.com/pricing).

1. In the project, open **Settings** → **Misc** → **Danger Zone** and select **Transfer Project**.
2. Select **Create link**, and send the link. You can also publish it: the link gives no access.
3. The person opens the link, signs in or creates an account, and selects **Request transfer**. You get an email and a notice with the name and the email address of the person.
4. Check who asks. Then select **Transfer** or **Decline**.

The new owner gets the website, the tickets and the files. All projects of the client account move together, and the account starts its own free trial. You and your agency lose access, and you cannot undo a transfer.

- The link works while a website of the client account is live.
- **New link** replaces the link, and **Turn off** ends it.
- An Administrator of the client account needs no link: select **Transfer** beside the name.

An AI app can create the link with [`project_transfer_link`](/mcp-tools#project_transfer_link). Only you can transfer the project, in the dashboard.

## Projects in the API

The API and MCP use the same word: `/v1/projects` and the `project_*` tools. A project ID starts with `prj_`. The published website of a project is its site, which the API calls a `publication`.

The number of projects is a limit of your account: see [Pricing](https://app.revdoku.com/pricing).
