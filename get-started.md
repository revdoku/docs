---
title: Publish your docs as a website and a widget
sidebarTitle: Getting started
description: Publish your docs as a website and a support widget, with search, AI chat and private support tickets. The setup takes about ten minutes.
---

Revdoku publishes your docs in two places: as a website, and as a widget on your own website. Both have search, AI chat and private support tickets. It is made for small teams and one-person companies.

| You get | What it does |
| --- | --- |
| [Documentation website](/docs-sites) | Your docs from simple Markdown files, Mintlify, MkDocs or Docusaurus. Connect your GitHub repository, and every push updates the website. |
| [Search and chat](/chat) | People and AI agents search your docs and get answers. This is included, with no setup. |
| [Support widget](/widget) | A small button on your app or your main website. It opens a panel that knows your docs and your company's website. There, a visitor chats, searches or writes to you. |
| [Private support tickets](/tickets) | When the AI cannot answer, the visitor creates a ticket. AI drafts the reply, and you edit it and send it. |
| [Analytics](/analytics) | Who reads your docs (humans, AI agents and bots), what they search and what they ask. |
| [Revdoku MCP](/mcp) | Manage all of this from Claude or ChatGPT. |

You need a GitHub repository with your docs, your company's website, or both. You start with a 30-day trial and need no card.

## Create your docs website

The setup makes the support widget first and the docs second. You can skip each part and do it later.

<Steps>

<Step title="Sign up">

Open the [sign-up page](https://app.revdoku.com/users/sign_up) and sign up.

</Step>
<Step title="Enter your company's website">

Enter the address of your company's website, such as `acme.com`, and select **Continue**. Revdoku reads a few of its public pages and writes [notes](/chat#notes) from them, so the AI can answer questions about your product. No website? Select **No, skip it**.

</Step>
<Step title="Try your support widget">

Revdoku publishes your new website and shows the widget. Ask it a question about your product, then select **Continue**.

</Step>
<Step title="Connect your docs">

Enter the GitHub repository with your docs, such as `github.com/acme/docs`, and select **Continue**. Give Revdoku access on GitHub and choose the repository. Revdoku copies your docs and publishes them. No docs yet? Select **No, skip it**. Your AI app can write them later: see [Create a docs website from your company website](/guides/docs-from-your-website).

</Step>
<Step title="Open your docs website">

The last screen shows the address of your docs website, such as `acme.revdoku.net`. To change it, select the pen beside it. You can use [your own domain](/guides/custom-domain) too.

</Step>

</Steps>

<Note>

In place of your company's website, you can enter the address of a public GitHub repository, such as `github.com/acme/app`. The setup then makes the notes from its README, and your new website has a [support page](/chat#the-support-page).

When you skip both parts, the setup asks for a name and creates an empty project. Add notes later in **Support** → **Notes**, connect your docs in **Settings** → **GitHub**, and select **Publish** at the top of the project.

</Note>

## Add the widget to your own website

1. On the last screen of the setup, select **Show widget code**. Later, you find the code in **Settings** → **Widget & Chat** → **Widget Code**.
2. Paste the code into the HTML of your own website, before `</body>`.
3. Open that website and ask the widget a question.

The widget works on every website that has the code. In **Settings** → **Widget & Chat** → **Widget Code**, you can limit it to some websites, and **Copy as prompt for AI** copies the code with the steps for your AI app. See [Website widget](/widget) for the options.

## Connect Claude or ChatGPT

On the last screen of the setup, select **Copy setup prompt** and paste the prompt into your AI app. Later, you find it under **Connect** in the header. The app can then edit your docs, read your analytics and answer support tickets. See [Connect an AI app](/mcp).

## Answer your first ticket

When the AI cannot answer a question, it offers **Contact us**, and the visitor's message becomes a private ticket. You get a notification for each new request.

1. Open **Support** and select the ticket.
2. Select **Generate reply**. AI writes a draft from your docs and your notes.
3. Edit the draft and select **Send**. The visitor gets your reply by email.

## Next steps

| Task | Guide |
| --- | --- |
| Give the AI more facts, such as prices and return rules | [Notes](/chat#notes) |
| Write and edit your docs, or preview a branch | [Docs](/docs-sites) |
| Use your own domain, such as `docs.acme.com` | [Connect your own domain](/guides/custom-domain) |
| Change colors, links and the layout | [Design and settings](/customize) |
| See what visitors ask and what your docs miss | [Analytics](/analytics) |
| Build with the REST API | [API quickstart](/quickstart) |

The website scan and each publish use credits. See [Pricing](https://app.revdoku.com/pricing).
