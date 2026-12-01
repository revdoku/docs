---
title: Connect your own domain
sidebarTitle: Custom domain
description: Serve your portal from your own domain, such as docs.acme.com. Add three DNS records at your DNS provider, and Revdoku does the rest.
---

Your portal starts at `https://<name>.revdoku.net`. You can serve it from your own domain instead, such as `docs.acme.com` or `help.acme.com`. You need access to the DNS settings of the domain.

[Pricing](https://app.revdoku.com/pricing) shows how many custom domains each plan includes.

## Before you start

- Choose the address. A subdomain, such as `docs.acme.com`, is the usual choice: your main website stays where it is.
- Find out who can change the DNS records of the domain. It is the company where you manage the domain or its name servers, such as Cloudflare or GoDaddy.

## Step 1: Choose the address

1. Open your project and select **Settings** → **Domain**.
2. Enter the address, such as `docs.acme.com`, and select **Continue**.

For a root domain, such as `acme.com`, or a `www.` name, the page offers to add the `www.` address too. The `www.` address needs a plan that includes it.

## Step 2: Add the DNS records

The page shows every record at once, so you add them in one visit to your DNS provider. Each record is a card with its fields, and each field has a copy button.

| Record | What it is for |
| --- | --- |
| `TXT` | Proves that the domain is yours. |
| `CNAME` | Sends visitors to your site. |
| HTTPS record | Lets Revdoku get the HTTPS certificate for your domain. |

### Choose your DNS provider

Revdoku reads the name servers of your domain and selects your provider in **DNS provider**. If it is wrong, choose another one. The **Open** button beside it takes you to that provider.

| Provider | What the page shows |
| --- | --- |
| Cloudflare, GoDaddy, Namecheap, Squarespace Domains, Amazon Route 53, Vercel, Porkbun, Hostinger, Name.com | The menu path at that provider, the names of its form fields, and the short name of each record, such as `docs`. |
| **Other provider** | The full name of each record, with the part before your domain in bold. Some providers add the domain by themselves: then enter only the bold part. |

### Cloudflare: import a file

For Cloudflare the page has two tabs, **Import a file** and **Add by hand**.

1. On **Import a file**, select **Download file**.
2. In Cloudflare, open the DNS records of your domain and select **Import and Export**.
3. For **Import DNS records**, select the file.

If you add the records by hand in Cloudflare, set each `CNAME` to **DNS only** (proxy off). With the proxy on, the bot rules of your Cloudflare zone can block the AI agents that read your docs. The file sets this for you.

### Record states

| State | Meaning |
| --- | --- |
| Not found yet | The record is not visible yet. DNS changes can take some minutes. |
| Found | The record is correct. |
| Checked after the TXT record | Revdoku checks this record after it has found the `TXT` record. |
| Issuing certificate | Revdoku is getting the HTTPS certificate. |

Revdoku checks the records again every few minutes while the page is open. To check at once, select **Check now**.

## Step 3: The domain goes live

When the records are correct, the page shows that the domain is yours and that DNS points to Revdoku. Then Revdoku gets the HTTPS certificate and turns the domain on. You do nothing in this step.

If the page says that the domain could not be activated, check the records at your DNS provider, then select **Check now**.

## After the domain is live

1. **Website address** shows your domain with the state **Live**, and "Also at" with the `revdoku.net` address, which keeps working.
2. Select **Republish** at the top of the page once. The sitemap and the links of your pages then use the new domain.
3. Keep the DNS records. HTTPS renewal needs them. The page keeps them in one closed row.
4. Add a captcha for Ask on your domain: open **Captcha for** your domain on the same page. See [Captcha on your own domain](/guides/ask-security-check).

Your support email address does not change: it stays `support@<name>.revdoku.net`.

## Change or remove the domain

- To use another domain, select the pencil beside the address and enter the new one. The setup starts again for it.
- To stop using your domain, select **Remove domain…** at the bottom of the page and confirm. Your portal stays at its `revdoku.net` address. Then remove the records at your DNS provider.

## Get help

Select **Get help** on the Domain page to ask a question, or email [support@revdoku.com](mailto:support@revdoku.com) with your domain and the name of your DNS provider.

The custom domain changes only in the dashboard: the API, MCP and the CLI do not set it.
