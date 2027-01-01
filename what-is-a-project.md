---
title: What is a project
description: A project is the documentation website of one product, with AI search and answers, analytics and a support desk.
---

A project is the documentation website of one product, with its support.

| Part | What it is | Where you manage it |
| --- | --- | --- |
| Docs | Your documentation: a copy of your GitHub repository, or pages that you write in Revdoku. | **Docs**, and **Settings** → **GitHub** |
| Site | The website that people visit: your docs with search, chat and a way to reach your team. | **Overview** and **Settings** |
| Chat | The Public AI Agent. It answers questions from your docs and your notes. | **Settings** → **Widget & Chat** |
| Notes | Facts for the Public AI Agent that are not in your docs, and notes for the replies of your team only. See [Notes](/chat#notes). | **Support** → **Notes** |
| Support tickets | Requests from the contact form and from email. You reply by email. | **Support** |
| Analytics | Who reads your website (people, AI agents and bots) and what they search and ask. | **Analytics** |

## How the parts work together

![Diagram: your docs website docs.myapp.com and your own website myapp.com with the chat widget. AI apps, people, AI agents and crawlers use them. Revdoku joins them with GitHub, support tickets and analytics.](/images/how-revdoku-works.png)

1. **Chat widget.** A small panel on your own website, such as `myapp.com`. Visitors search, ask questions and write to you there. See [Website widget](/widget).
2. **Docs website.** Your docs at their own address, such as `docs.myapp.com`. See [Docs](/docs-sites).
3. **Support tickets.** A question that needs a person becomes a private ticket for your team. See [Support tickets](/tickets).
4. **Analytics.** Who reads your docs, what they search and what they ask. See [Analytics](/analytics).
5. **AI apps.** You manage all of this from Claude, ChatGPT or another AI app. See [Connect an AI app](/mcp).

The website and the widget use the same docs, so you change a fact in one place.

## How a visitor gets help

A visitor searches your docs, or asks the Public AI Agent, which answers from your pages and your notes and links the pages. When the answer does not help, the visitor selects **Contact us** and sends a message with an email address. The message becomes a support ticket. You reply in the dashboard, and the visitor gets the reply by email.

## One name for the website and its email

A project has one name. For the project `acme`:

- The website is at `https://acme.revdoku.net`, or at [your own domain](/guides/custom-domain), such as `help.acme.com`.
- The support email address is `support@acme.revdoku.net`. Your replies to visitors come from it.

## Addresses of a website

Your docs are at the root of the website.

| Address | What it shows |
| --- | --- |
| `/` | The first page of your docs. Without docs pages, the support page. |
| `/guides/setup/` | The page of the file `guides/setup.md`. |
| `/guides/setup.md` | The Markdown of that page, for AI agents. |
| `/llms.txt` and `/mcp` | Your docs for AI agents. See [Docs for AI agents](/ai-agents). |
| `/contact-support/` | The [support page](/chat#the-support-page): the Public AI Agent as a page of its own. |

Every page has **Search or chat**, and a **Contact Us** button in the header when your website has a way to reach your team.

## Transfer a project

An agency can move a project between its own account and its client accounts, or transfer it to another person. This is a part of the Agency plan: see [Pricing](https://app.revdoku.com/pricing).

In the project, open **Settings** → **Misc** → **Danger Zone**, select **Transfer Project**, and choose the account in **Transfer to**.

### To one of your accounts

Choose the account and select **Transfer**. The website stays online, and only the members of that account have access. To undo it, transfer the project back.

### To an external account

Use this for another person, such as a customer who wants the demo that you made.

1. Choose **External account**.
2. Select **Create link**, and send or publish the link: it gives no access.
3. The person opens the link, signs in or creates an account, and selects **Request transfer**. You get an email and a notice with their name and email address.
4. Check who asks. Then select **Transfer** or **Decline**.

The project moves to the account of that person, with its website, tickets, files and settings. Your accounts and your other projects stay as they are. The website stays online. You and your agency lose access to the project, and you cannot undo a transfer.

- The link works while the website of the project is live.
- **New link** replaces the link, and **Turn off** ends it.
- The person needs a plan with room for the project. A new account starts its free trial with it.

An AI app can create the link with [`project_transfer`](/mcp-tools#project_transfer), but only you can confirm the person. An AI app and the [API](/api-reference/projects#transfer-a-project) can also move a project between your agency and its client accounts.

## Projects in the API

The API and MCP use the same word: `/v1/projects` and the `project_*` tools. A project ID starts with `prj_`. The API calls the published website a `publication`.

Your plan limits the number of projects: see [Pricing](https://app.revdoku.com/pricing).
