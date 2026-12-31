---
title: Publish your docs as a website and a widget
sidebarTitle: Getting started
description: Publish your docs as a website and a support widget, with search, AI chat and private support tickets. The setup takes about ten minutes.
---

Revdoku publishes your docs in two places: as a website, and as a widget on your own website. Both have search, AI chat and private support tickets. It is made for small teams and one-person companies.

You need a GitHub repository with your docs, your company's website, or both. You start with a 7-day trial and need no card.

## Create your docs website

The setup makes the support widget first and the docs second. You can skip each part and do it later.

<Steps>

<Step title="Sign up">

Open the [sign-up page](https://app.revdoku.com/users/sign_up) and sign up.

</Step>
<Step title="Enter your company's website">

Enter its address, such as `acme.com`, and select **Continue**. Revdoku reads a few of its public pages and writes [notes](/chat#notes) from them, so that the AI can answer questions about your product. No website? Select **No, skip it**.

</Step>
<Step title="Try your support widget">

Revdoku publishes your new website and shows the widget. Ask it a question about your product, then select **Continue**.

</Step>
<Step title="Connect your docs">

Enter the GitHub repository with your docs, such as `github.com/acme/docs`, and select **Continue**. Give Revdoku access on GitHub. Revdoku copies your docs and publishes them. No docs yet? Select **No, skip it**: your AI app can [write them from your website](/guides/docs-from-your-website) later.

</Step>
<Step title="Open your docs website">

The last screen shows its address, such as `acme.revdoku.net`. To change it, select the pen beside it. You can use [your own domain](/guides/custom-domain) too.

</Step>

</Steps>

<Note>

In place of your company's website, you can enter a public GitHub repository, such as `github.com/acme/app`. The setup then makes the notes from its README.

When you skip both parts, the setup creates an empty project. Later, add notes in **Support** → **Notes** or connect your docs in **Settings** → **GitHub**, and select **Publish**.

</Note>

## Add the widget to your own website

1. On the last screen of the setup, select **Show widget code**. Later, the code is in **Settings** → **Widget & Chat** → **Widget Code**.
2. Paste the code into the HTML of your own website, before `</body>`.
3. Open that website and ask the widget a question.

The widget works on every website that has the code. See [Website widget](/widget) for the options.

## Connect Claude or ChatGPT

On the last screen of the setup, select **Copy setup prompt** and paste the prompt into your AI app. Later, it is under **Connect** in the header. The app can then edit your docs, read your analytics and answer support tickets. See [Connect an AI app](/mcp).

## Answer your first ticket

When the AI cannot answer a question, it offers **Contact us**. The visitor's message becomes a private ticket, and you get a notification.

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
