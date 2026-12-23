---
title: Captcha on your own domain
sidebarTitle: Captcha on your domain
description: Add your Cloudflare Turnstile keys, so that the chat on your own domain checks that a visitor is a person.
---

Before the first question, the chat checks that the visitor is a person. This captcha is Cloudflare Turnstile, and most visitors never see it.

| Address of your website | Captcha |
| --- | --- |
| The `revdoku.net` address, such as `acme.revdoku.net` | Revdoku's own captcha. It needs no setup. |
| Your own domain, such as `help.acme.com` | Your own Turnstile widget. Add its keys as this page says. |

A Turnstile widget works only on the hostnames that its owner lists, so Revdoku's widget cannot run on your domain. Without your keys, the chat on your domain works without the captcha, with limits on the number of questions.

## Create the Turnstile widget

You need a website whose custom domain is live, and a Cloudflare account. Your DNS can stay at another provider. To connect a domain, see [Connect your own domain](/guides/custom-domain).

1. Open the [Cloudflare dashboard](https://dash.cloudflare.com/) and select **Turnstile**.
2. Select **Add widget** and enter a name, such as `Help center chat`.
3. Add the hostname of your website, such as `help.acme.com`.
4. Choose the widget mode **Managed**, and create the widget.
5. Copy the **Site key** and the **Secret key**.

## Add the keys to your website

1. Open your project and select **Settings** → **Domain**.
2. Open **Captcha for** your domain, such as **Captcha for help.acme.com**. The row shows **Off**.
3. Paste both keys and select **Save**. The row shows **On**.

The captcha works at once: you need no publish. Revdoku stores the secret key encrypted and shows only its last 4 characters.

To check it, open your website in a private browser window and ask a question. The Turnstile page of the Cloudflare dashboard counts each check.

## Change or remove the keys

To use another widget, paste its keys and select **Save**. To stop the captcha, select **Remove** and confirm.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| The chat shows the captcha and no answer | Add the hostname of your website to the widget in Cloudflare. |
| Save shows "Enter the site key and the secret key of your Turnstile widget." | Copy both keys again from the page of the widget. |
| **Settings** → **Domain** has no **Captcha for** row | Finish the setup of your custom domain first. The row shows when the domain is live. |
| **Settings** → **Search & Chat** says "No captcha on" your domain | Select **Add**. It opens the row on the Domain page. |
