---
title: Set up your support portal
sidebarTitle: Set up your portal
description: Sign up, give Revdoku your website, try the support widget and add it to your website, then connect the GitHub repository with your docs.
---

You need your company's website, the GitHub repository with your docs, or both. The setup takes about ten minutes. It sets up the support widget first and your docs second, and you can skip each part.

## Create the portal

<Steps>

<Step title="Sign up">

Open the [sign-up page](https://app.revdoku.com/users/sign_up) and sign up.

</Step>
<Step title="Enter your website">

Enter the address of your website, such as `acme.com`, and select **Continue**. Revdoku reads a few of its public pages and writes [notes](/ask#notes) from them. The AI Support Agent answers your visitors from these notes. No website? Select **No, skip it**.

</Step>
<Step title="Try your support widget">

Revdoku publishes your portal and shows the support widget in a small browser. Ask it a question about your product, then select **Continue**.

</Step>
<Step title="Add the widget to your website">

Select **Copy as prompt for AI** and paste the prompt into your AI app, or select **Show code** and paste the code into the HTML of your website, before `</body>`. The widget works on the website that you entered and on its subdomains. The screen also shows the address of your portal and your support email address. To change the address, select the pen beside it.

</Step>
<Step title="Connect your docs">

Select **Connect GitHub**, enter the repository with your docs, such as `github.com/acme/docs`, and select **Continue**. Give Revdoku access on GitHub and choose the repository. Revdoku copies your docs and publishes them on your portal. No docs yet? Select **Later**.

</Step>
<Step title="Open the dashboard">

The last screen shows the address of your portal and what is ready. Select **Go to the dashboard…**.

</Step>

</Steps>

<Note>

In place of a website, you can enter the address of a public GitHub repository, such as `github.com/acme/app`. The setup then makes the notes from its README, and your portal has a [support page](/ask#the-support-page). The code of the widget is in **Settings** → **Widget**, for when you have a website.

Without a repository for your docs, select **I don't have GitHub**: your docs start with a welcome page that you edit in **Docs**. When you skip both parts, the setup creates nothing, and it opens again at your next sign-in.

</Note>

## Connect your AI app

The last screen of the setup has **Connect Claude or ChatGPT**. Select **Copy setup prompt** and paste the prompt into your AI app. The app can then edit your docs, read your analytics and answer support tickets. You can also do this later with **Connect** in the header. See [MCP](/mcp).

## Add the widget to your website

The widget puts Ask and the contact form on your own website, so customers get help without leaving it. The setup gives you its code and saves your website for it. To get the code again, or to add another website:

1. Open **Settings** → **Widget**.
2. Under **Websites that show the widget**, enter your website, such as `acme.com`. Use `*.acme.com` to include its subdomains. Select **Save**.
3. Under **Show on your website as**, choose a button or a bar.
4. Copy the code and paste it into the HTML of your website, before `</body>`.
5. Select **Republish** at the top of the page. The widget works when the site is published.

See [Website widget](/widget) for the options.

## Next steps

| Task | Guide |
| --- | --- |
| Answer requests from customers | [Support tickets](/tickets) |
| Give the AI Support Agent more facts | [Notes](/ask#notes) |
| Write and edit your docs | [Docs](/docs-sites) |
| Use your own domain | [Connect your own domain](/guides/custom-domain) |
| Change colors, links and the layout | [Design and settings](/customize) |
| Choose when visitors see **Contact us** | [Ask](/ask) |
| Manage the portal from ChatGPT or Claude | [MCP](/mcp) |

The website scan and each publish use credits. See [Pricing](https://app.revdoku.com/pricing).
