---
title: Set up your support portal
sidebarTitle: Set up your portal
description: Sign up with your work email, give Revdoku your docs from GitHub or your website, publish the portal, then add the widget to your website.
---

You need the GitHub repository with your docs, or your company's website. The setup takes about ten minutes and ends with a published portal.

## Create the portal

<Steps>

<Step title="Sign up with your work email">

Open the [sign-up page](https://app.revdoku.com/users/sign_up) and use your work email, such as `you@acme.com`.

</Step>
<Step title="Enter your GitHub repository with docs">

Enter the address of the repository, such as `github.com/acme/docs`, and select **Continue**. No repository? Select **I don't have GitHub**: the setup then asks for your website, such as `acme.com`.

</Step>
<Step title="Name your portal">

Check the **Name** and the **Subdomain**. The subdomain is the address of your portal, such as `acme.revdoku.net`, and of its support email. You can connect your own domain later. Select **Continue**.

</Step>
<Step title="Revdoku gets your docs">

With a repository: give Revdoku access on GitHub, choose the repository and select **Use this repository**. Revdoku copies your docs. With a website: Revdoku reads its public pages and writes a few starter pages. You can change them later in **Docs**.

</Step>
<Step title="Open your portal">

Revdoku publishes the portal and shows its address. Select **Go to the dashboard…**.

</Step>

</Steps>

<Note>

For a repository without a docs folder, the setup can copy its README and its Markdown pages as they are. Without a repository and without a website, the portal starts with a welcome page that you edit in **Docs**.

With a personal email address, such as Gmail, the setup has no website step. To get pages from your website, sign up with an email of that website.

</Note>

## Connect your AI app

The last screen of the setup has **Connect Claude or ChatGPT**. Select **Copy setup prompt** and paste the prompt into your AI app. The app can then edit your docs, read your analytics and answer support tickets. You can also do this later with **Connect** in the header. See [MCP](/mcp).

## Add the widget to your website

The widget puts Ask and the contact form on your own website, so customers get help without leaving it.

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
| Write and edit your docs | [Docs](/docs-sites) |
| Use your own domain | [Connect your own domain](/guides/custom-domain) |
| Change colors, links and the layout | [Design and settings](/customize) |
| Choose when visitors see **Contact us** | [Ask](/ask) |
| Manage the portal from ChatGPT or Claude | [MCP](/mcp) |

The website scan and each publish use credits. See [Pricing](https://app.revdoku.com/pricing).
