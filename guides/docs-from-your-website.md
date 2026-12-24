---
title: Create a docs website from your company website
sidebarTitle: Docs from your website
description: No docs yet? Let Claude or ChatGPT read your company website and write the first pages of your docs. You review a preview before anything goes live.
---

You have a company website, but no docs. Your AI app can write the first version for you: it reads your website, writes the pages in Revdoku and shows you a preview. Nothing goes live before you agree.

## What you get

| Part | Where it comes from |
| --- | --- |
| Docs pages | Your AI app writes them from the facts on your website. |
| [Notes](/chat#notes) | A Revdoku scan of your website writes them. They are facts for the AI chat of your docs website, and no page shows them. |
| The look | The same scan takes the main color, the icon, and the links for sign-in, privacy and terms from your website. |

## Before you start

- [Sign up](https://app.revdoku.com/users/sign_up) for Revdoku.
- [Connect your AI app](/mcp). On the approval page, let it change all projects, so that it can create one.
- Use an AI app that can read web pages. If yours cannot, paste the text of your website into the chat.

## Copy this prompt

Paste the prompt into your AI app. Replace `https://acme.com` with the address of your website.

```text
Create a docs website in Revdoku from my company website: https://acme.com

1. List my Revdoku projects. If one is for this website, ask me if
   you should use it. If not, ask me for a name and an address, then
   create a project.
2. Scan the website with Revdoku, 5 notes at most, and wait until
   the scan is ready. Tell me which notes it wrote and what it set
   for the look of the site.
3. Read the website yourself. Propose 5 to 8 docs pages that help a
   customer, such as getting started, how-to guides, plans and
   common questions. Show me the list and wait for my answer.
4. Write the pages in Markdown in _docs/. Use only facts from the
   website. Leave out slogans and legal texts. If a fact is missing,
   ask me and do not guess.
5. Write _docs/docs.json with the name and the navigation. Leave out
   the colors and the favicon, so that the site keeps the look from
   the scan.
6. Make a preview. Give me its address and its edit link, then wait
   for my changes.
7. Publish only after I say yes, and give me the address of the
   site.
```

## Review the preview

A preview has its own address and lasts 24 hours.

1. Open the preview and read each page. Check prices, limits and steps: an AI app can make mistakes.
2. Open the edit link to correct the text in the browser. Select **Copy as prompt** and paste the prompt into your AI app. See [Review the live site and suggest changes](/docs-sites#review-the-live-site-and-suggest-changes).
3. When the pages are right, tell the app to publish.

## Change the look

| Part | How to change it |
| --- | --- |
| Color | **Settings** → **Appearance** → **Colors**, or ask the app for another primary color. |
| Icon | Upload one in **Settings** → **Appearance** → **Icon**. Or ask the app to write an SVG file into your docs and name it as `favicon` in `docs.json`. |
| Header and footer links | **Settings** → **Navigation**, or ask the app. |
| Layout | The scan does not copy the layout of your website. Choose one in **Settings** → **Appearance** → **Layout**, or ask the app. |

The scan sets a part only while your project has none, so it never replaces your own color, icon or links. The look needs a plan with advanced customization: see [Pricing](https://app.revdoku.com/pricing).

## Good to know

- The scan writes notes, never docs pages. The pages are the work of your AI app, so you can tell it what to write and what to leave out.
- The scan, the preview and the publish use credits. See [Pricing](https://app.revdoku.com/pricing).
- Do you have docs in a GitHub repository already? [Connect the repository](/docs-sites) instead, and every push updates your website.
