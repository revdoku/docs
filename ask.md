---
title: Ask and the AI Support Agent
sidebarTitle: Ask
description: Visitors search your portal and ask questions. The AI Support Agent answers from your docs, and sends the rest to your team.
---

Every page of your portal has **Search or ask**. A visitor types a question, sees the matching pages, and presses Enter to ask. The AI Support Agent answers from your docs and links the pages that it used.

## What a visitor sees

1. **Search or ask** opens from the bar at the bottom of the page, from the search field in the header, or with ⌘K (Ctrl K).
2. While the visitor types, the matching pages show. A click opens a page. Enter asks the question.
3. The answer shows its sources and asks "Was this helpful?".
4. When the answer does not help, the visitor selects **Contact us**, enters an email address and sends the message. A No vote opens the same form. The message becomes a [support ticket](/tickets).

Each code block of a page also has **Ask about this code**. The **Support** button in the header of every page opens **Contact us** at once.

## What the AI reads

The AI Support Agent reads the published pages of your docs. It never reads support tickets, internal notes or the instructions of the AI reply drafter. When your pages do not answer a question, it says so and offers **Contact us**.

To improve the answers, add the missing facts to your [docs](/docs-sites). **Analytics** → **Ask** shows every question, and which ones got no answer.

## Settings

Open **Settings** → **Search & Ask**. It has three tabs.

| Tab | Setting | Choices |
| --- | --- | --- |
| Workflow | AI Support Agent | On or off. Off: Ask shows the matching pages and **Contact us**, without AI answers. |
| Workflow | Show Contact us | Under every answer, from the 2nd question, from the 3rd question, or only after No or no answer. |
| Workflow | Character of AI answers | The tone and the persona of the answers, in your words, such as "You are Sam. Warm and brief.". |
| Workflow | Human Support Agent | How a visitor reaches your team. Select **Contact form ›** to change it. See [Support tickets](/tickets#contact-form). |
| Ask panel layout | Open Ask from | A bar at the bottom of the page, or a button at the right or the left. |
| Ask panel layout | Title | The title of the Ask panel: Support, Questions or Ask. |
| Starter questions | — | The questions that the panel shows first. See below. |

The character and the title are part of advanced customization: see [Pricing](https://app.revdoku.com/pricing). A change shows on your portal after the next publish. Select **Republish** at the top of the page.

## Starter questions

The Ask panel shows up to three questions to start with. Revdoku writes them from your docs. To choose them yourself, add `revdoku.json` to the docs folder:

```json
{
  "ask": {
    "welcome": "Hi! Ask anything about Acme.",
    "questions": ["How do I get an API key?", "How do I invite my team?", "Where are my invoices?"]
  }
}
```

## Credits

Each question that the AI answers uses credits. Without enough credits, Ask shows the matching pages and **Contact us**. See [Pricing](https://app.revdoku.com/pricing).

## On your own domain

On your own domain, Ask needs your own captcha keys to check that a visitor is a person. See [Captcha on your own domain](/guides/ask-security-check).

## On your website

To show Ask on your own website, add the [website widget](/widget).
