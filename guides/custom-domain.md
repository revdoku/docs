---
title: Connect your own domain
sidebarTitle: Custom domain
description: Serve your website from your own domain, such as docs.acme.com. Add three DNS records at your DNS provider, and Revdoku does the rest.
---

Your website starts at `https://<name>.revdoku.net`. You can serve it from your own domain instead, such as `docs.acme.com` or `help.acme.com`. You need access to the DNS settings of the domain.

Your plan limits the number of custom domains: see [Pricing](https://app.revdoku.com/pricing).

## Before you start

- Choose the address. A subdomain, such as `docs.acme.com`, is the usual choice: your main website stays where it is.
- Find out who can change the DNS records: the company where you manage the domain or its name servers, such as Cloudflare or GoDaddy.

## Step 1: Set custom domain

1. Open your project and select **Settings** → **Domain**.
2. Enter the address, such as `docs.acme.com`, and select **Continue**.

For a root domain, such as `acme.com`, or a `www.` name, the page offers to add the `www.` address too.

## Step 2: Add the DNS records

The page shows every record at once, with a copy button for each field.

| Record | What it is for |
| --- | --- |
| `TXT` | Proves that the domain is yours. |
| `CNAME` | Sends visitors to your site. |
| HTTPS record | Lets Revdoku get the HTTPS certificate for your domain. |

### Choose your DNS provider

Revdoku selects your provider from the name servers of your domain. If it is wrong, choose another one in **DNS provider**. **Open** takes you to that provider.

| Provider | What the page shows |
| --- | --- |
| Cloudflare, GoDaddy, Namecheap, Squarespace Domains, Amazon Route 53, Vercel, Porkbun, Hostinger, Name.com | The menu path at that provider, the names of its form fields, and the short name of each record, such as `docs`. |
| **Other provider** | The full name of each record, with the part before your domain in bold. Some providers add the domain by themselves: then enter only the bold part. |

### Cloudflare: import a file

1. On the tab **Import a file**, select **Download file**.
2. In Cloudflare, open the DNS records of your domain and select **Import and Export**.
3. For **Import DNS records**, select the file.

If you add the records by hand, set each `CNAME` to **DNS only** (proxy off), as the file does. With the proxy on, the bot rules of your Cloudflare zone can block the AI agents that read your docs.

### Record states

| State | Meaning |
| --- | --- |
| Not found yet | The record is not visible yet. DNS changes can take some minutes. |
| Found | The record is correct. |
| Checked after the TXT record | Revdoku checks this record after the `TXT` record. |
| Issuing certificate | Revdoku is getting the HTTPS certificate. |

The page checks the records every few minutes. To check at once, select **Check now**.

## Step 3: The domain goes live

When the records are correct, Revdoku gets the HTTPS certificate and turns the domain on. You do nothing in this step.

If the domain could not be activated, check the records at your DNS provider, then select **Check now**.

## After the domain is live

1. **Website address** shows your domain with the state **Live**. The `revdoku.net` address keeps working.
2. Select **Republish** once. The sitemap and the links of your pages then use the new domain.
3. Keep the DNS records: the HTTPS certificate needs them.
4. Add a [captcha for the chat](/guides/chat-security-check) on your domain.

Your support email address does not change: it stays `support@<name>.revdoku.net`.

## Change or remove the domain

- To use another domain, select the pencil beside the address and enter the new one. The setup starts again.
- To stop using your domain, select **Remove domain…** at the bottom of the page. Your website stays at its `revdoku.net` address. Then remove the records at your DNS provider.

## Get help

Select **Get help** on the Domain page to ask a question, or email [support@revdoku.com](mailto:support@revdoku.com) with your domain and the name of your DNS provider.

Only the dashboard changes the custom domain: the API and MCP do not set it.
