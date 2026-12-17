---
title: How this site works
description: The pages of this site are Markdown files in a public GitHub repository. Each push publishes the site again.
---

This site is a Revdoku portal. We publish our own docs with the product that these docs describe. You can publish your docs the same way.

## The source is a GitHub repository

The pages are Markdown and MDX files in the public repository [revdoku/docs](https://github.com/revdoku/docs). Open it to see the source of every page that you read here.

| File | What it gives the site |
| --- | --- |
| `docs.json` | The sidebar, the links of the header and the footer, and the redirects. It has the format of Mintlify. |
| `index.mdx`, `get-started.md` and the other pages | One page each. The file `guides/custom-domain.md` is the page [/guides/custom-domain](/guides/custom-domain). |
| `openapi.json` | **Try it** on each operation of the [API reference](/api-reference). |
| `logo-light.svg`, `logo-dark.svg`, `favicon.svg` | The logo and the icon of the site. |

## How a change gets to the site

1. We edit a page in a branch and open a pull request.
2. To check the change, we make a preview of the branch in the dashboard. The preview has its own address and lasts 24 hours.
3. We merge the pull request. Revdoku copies the changed files from `main` and publishes the site again.

We run no build, and we have no hosting to manage. See [Updates and previews](/docs-sites#updates-and-previews).

## What Revdoku adds

We wrote only the pages. Revdoku adds the rest at each publish.

| On this site | What it is |
| --- | --- |
| **Search or ask** in the header | The search of every page, and the [AI Support Agent](/ask), which answers from these pages. |
| **Support** in the header | The contact form. Each request becomes a [support ticket](/tickets), and our team answers it by email. |
| **Copy page** beside each title | The page as Markdown, and links that open it in ChatGPT or Claude. |
| The links for AI agents at the bottom of each page | An MCP server, `llms.txt` and a Markdown copy of each page. See [Docs for AI agents](/ai-agents). |
| The address `support.revdoku.com` | Our [own domain](/guides/custom-domain). Without it, the site has a `revdoku.net` address. |

## What we learn from it

[Analytics](/analytics) shows who reads this site: people, AI agents and bots. It also lists the searches that found nothing and the questions that the AI could not answer. Those lists tell us which page to write next.

## Publish your own docs

You need a GitHub repository with your docs, or your company's website. The setup takes about ten minutes. [Set up your portal](/get-started) has the steps.

<Card title="Publish your docs like this" href="https://app.revdoku.com/users/sign_up?utm_source=support.revdoku.com&utm_medium=docs&utm_campaign=how-this-site-works">
  Start a 30-day free trial: sign up, enter your website and connect your GitHub repository. You need no card.
</Card>
