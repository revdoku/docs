---
title: Ask and the AI Support Agent
sidebarTitle: Ask
description: Visitors search your portal and ask questions. The AI Support Agent answers from your docs and your notes, and sends the rest to your team.
---

Every page of your portal has **Search or ask**. A visitor types a question, sees the matching pages, and presses Enter to ask. The AI Support Agent answers from your docs and your notes, and links the pages that it used.

## What a visitor sees

1. **Search or ask** opens from the bar at the bottom of the page, from the search field in the header, or with ⌘K (Ctrl K).
2. While the visitor types, the matching pages show. A click opens a page. Enter asks the question.
3. The answer shows its sources and asks "Was this helpful?".
4. When the answer does not help, the visitor selects **Contact us**, enters an email address and sends the message. A No vote opens the same form. The message becomes a [support ticket](/tickets).

Each code block of a page also has **Ask about this code**. The **Support** button in the header of every page opens **Contact us** at once.

## What the AI reads

The AI Support Agent reads the published pages of your docs and your [notes](#notes). It never reads support tickets, the internal note of a ticket or the instructions of the AI reply drafter. When your pages and your notes do not answer a question, it says so and offers **Contact us**.

To improve the answers, add the missing facts to your [docs](/docs-sites) or to your notes. **Analytics** → **Ask** shows every question, and which ones got no answer.

## Notes

A note is a fact sheet for the AI Support Agent: a title and a text, such as your prices, delivery times and return rules. Use notes for facts that are not in your docs. A note is not a page of your portal: no address shows it, and the search, `llms.txt` and the MCP server of your portal do not have it. Visitors get its facts only in the answers of the agent, so write only public facts in a note.

1. Open **Support** → **Notes**.
2. To write a note, select **New note**, enter a title and the text, and select **Save**.
3. To get notes from your website, enter the website on the empty **Notes** page and select **Scan website**. With notes, select **Scan website…**. To read only some pages, enter the addresses of those pages in the field. Revdoku reads the public pages and writes one note for each page that helps a customer. Read each note and correct it.
4. Open **Overview** and select **Republish**. The agent answers from the notes of the last publish. Until then, **Notes** shows "The notes changed. Republish to use them on the live site.".

To change a note, open it. To remove it, open it and select **Delete…**.

| Fact | Detail |
| --- | --- |
| Who changes notes | People who can publish the project. Other members read them. |
| Scan again | After a scan, **Notes** shows your website with **Scan again**. It looks for new pages, and it reads the pages of your notes again, up to 8 notes in one scan. A page never gets a second note. |
| Suggested update | When a page states another fact than its note, the note gets the tag **Update suggested**. Open the note to see the lines that change. Select a line, or **Edit**, to change the suggested text. Then select **Accept update**, or **Keep current text**. A scan never changes a note by itself. |
| Update from website | A note from a website page has **Update from website**. It reads that one page again and gives the note a suggested update when a fact changed. |
| Which websites | You can scan any public website. Scan only pages whose facts every visitor may get. |
| Limits | A project has at most 200 notes. |
| Credits | A new note of a scan and a suggested update use credits. See [Pricing](https://app.revdoku.com/pricing). |

The [AI reply drafter](/tickets#the-ai-reply-drafter) reads the notes too, when it drafts a reply to a ticket. Notes are not [instructions](/tickets#instructions-for-the-drafter): an instruction is a rule for the drafts of your team, and visitors never get it.

An AI app or your code reads and writes notes too: see [Notes](/api#notes) in the API guide and the `project_notes` tool of [MCP](/mcp).

## The support page

Every portal with Ask has a support page at `/support/`, such as `https://acme.revdoku.net/support/`. It shows the AI Support Agent as a page of its own, without your docs around it. Use its address for a link in an email or on your website. **Settings** → **Widget** shows the address.

A project without docs pages publishes only the support page, and the address of the portal opens it. The agent then answers from your notes. A docs page with the address `/support/` replaces the support page.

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

A change shows on your portal after the next publish. Select **Republish** at the top of the page.

## Starter questions

The Ask panel shows up to three questions to start with. Revdoku writes them from your docs and your notes. To choose them yourself, add `revdoku.json` to the docs folder:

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
