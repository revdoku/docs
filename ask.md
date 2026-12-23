---
title: Ask and the Public AI Agent
sidebarTitle: Ask
description: Visitors search your portal and ask questions. The Public AI Agent answers from your docs and your notes, and sends the rest to your team.
---

Every page of your portal has **Search or ask**. A visitor types a question, sees the matching pages, and presses Enter to ask. The Public AI Agent answers from your docs and your notes, and links the pages that it used.

## What a visitor sees

1. **Search or ask** opens from the bar at the bottom of the page, from the search field in the header, or with ⌘K (Ctrl K).
2. While the visitor types, the matching pages show. A click opens a page. Enter asks the question.
3. The answer shows its sources and asks "Was this helpful?".
4. When the answer does not help, the visitor selects **Contact us**, enters an email address and sends the message. A No vote opens the same form. The message becomes a [support ticket](/tickets).

Each code block of a page also has **Ask about this code**. The **Support** button in the header of every page opens **Contact us** at once.

## What the AI reads

The Public AI Agent reads the published pages of your docs and your [notes](#notes). It never reads support tickets, the internal note of a ticket or a note for private replies. When your pages and your notes do not answer a question, it says so and offers **Contact us**.

To improve the answers, add the missing facts to your [docs](/docs-sites) or to your notes. **Analytics** → **Ask** shows every question, and which ones got no answer.

## Notes

A note is a fact sheet for the Public AI Agent: a title and a text, such as your prices, delivery times and return rules. Use notes for facts that are not in your docs. A note is not a page of your portal: no address shows it, and the search, `llms.txt` and the MCP server of your portal do not have it. Visitors get its facts only in the answers of the agent, so write only public facts in a note.

1. Open **Support** → **Notes**.
2. To write a note, select **New note**, enter a title and the text, and select **Save**. Leave **Use only for replies to support tickets** not checked: with that option, only the drafts of your team use the note, and the agent never gets it.
3. To get notes from your website, enter the website on the page while it has no notes with facts, and select **Scan website**. With notes, select **Scan website…**. To read only some pages, enter the addresses of those pages in the field. Revdoku reads the public pages and writes one note for each page that helps a customer. Read each note and correct it.
4. Open **Overview** and select **Republish**. The agent answers from the notes of the last publish. Until then, the page shows "The notes changed. Republish to use them on the live site.".

To change a note, open it. To remove it, open it and select **Delete…**.

| Fact | Detail |
| --- | --- |
| Who changes notes | People who can publish the project. Other members read them. A note for private replies needs only write access to the project. |
| Scan again | After a scan, the page shows your website with **Scan again**. It looks for new pages, and it reads the pages of your notes again, up to 8 notes in one scan. A page never gets a second note. |
| Suggested update | When a page states another fact than its note, the note gets the tag **Update suggested**. Open the note to see the lines that change. Select a line, or **Edit**, to change the suggested text. Then select **Accept update**, or **Keep current text**. A scan never changes a note by itself. |
| Update from website | A note from a website page has **Update from website**. It reads that one page again and gives the note a suggested update when a fact changed. |
| Which websites | You can scan any public website. Scan only pages whose facts every visitor may get. |
| Limits | A project has at most 200 notes. |
| Credits | A new note of a scan and a suggested update use credits. See [Pricing](https://app.revdoku.com/pricing). |

The [Private AI Drafter](/tickets#the-private-ai-drafter) reads the notes with facts too, when it drafts a reply to a ticket. For a fact or a rule that is for the replies of your team only, such as a refund policy, check **Use only for replies to support tickets** on the note: visitors never get such a note. See [Notes for private replies](/tickets#notes-for-private-replies).

When you check that option on a note that your live portal has, the portal keeps the note until its next publish. The note shows **Republish to hide** until then.

To make a note from a reply that your team wrote, use **Save as note…** in the menu of the reply. See [Support tickets](/tickets#save-a-reply-as-a-note). **Scan sent replies…** suggests notes from many replies at once: see [Scan sent replies](/tickets#scan-sent-replies).

An AI app or your code reads and writes notes too: see [Notes](/api#notes) in the API guide and the `project_notes` tool of [MCP](/mcp).

## Turn the AI off

You can turn the Public AI Agent off for your portal, for the widget on your website, or for both. In **Settings** → **Search & Ask**, step 1 has a switch for each: **On the docs website** and **In the floating widget**. Republish to use the change.

With the AI off, the panel shows up to five topics: pages of your docs, then the titles of your notes. A page topic opens its page. A note topic opens **Contact us**, because visitors never see the text of a note. A visitor who types sees the matching pages, and the last row sends the text to your team. A portal without docs and notes opens **Contact us** at once. No question uses credits.

## The support page

Every portal with Ask has a support page at `/contact-support/`, such as `https://acme.revdoku.net/contact-support/`. It shows the Public AI Agent and the way to contact you, in the layout of your docs. The page list of your portal links it. Use its address for a link in an email or on your website. **Settings** → **Widget** shows the address.

A project without docs pages publishes only the support page, and the address of the portal opens it. The agent then answers from your notes. A docs page with the address `/contact-support/` replaces the support page.

To publish a portal without the support page, open **Settings** → **Contact form**, clear **Create dedicated support page with contact form at /contact-support**, and republish. The Ask panel of your docs pages and the widget on your website stay. A project without docs pages always keeps its support page, because it is the home page of the portal.

## Settings

Open **Settings** → **Search & Ask**. It has two tabs.

| Tab | Setting | Choices |
| --- | --- | --- |
| Workflow | Public AI Agent | On or off. Off: Ask shows the matching pages and **Contact us**, without AI answers. |
| Workflow | Show Contact us | Under every answer, from the 2nd question, from the 3rd question, or only after No or no answer. |
| Workflow | Character, rules and notes › | Opens **Support** → **Notes**, where the note `support-agent-soul` sets the character and the rules of the answers. See below. |
| Workflow | Human Support Agent | How a visitor reaches your team. Select **Contact form ›** to change it. See [Support tickets](/tickets#contact-form). |
| Ask panel layout | Open Ask from | A bar at the bottom of the page, or a button at the right or the left. |
| Ask panel layout | Title | The title of the Ask panel: Support, Questions or Ask. |

A change shows on your portal after the next publish. Select **Republish** at the top of the page.

## Character, rules and starter questions

The Public AI Agent finds a note by search, as it finds a page of your docs, and uses it only for a question that it matches. Two notes with a fixed title are not facts. They say how the agent meets a visitor, and the note `support-agent-soul` is the one instruction: the agent follows it in every answer. A project has one note of each, and a new project starts with both.

1. Open **Support** → **Notes**.
2. Open the note `support-agent-soul` or `support-chat-starters`. In the list, `support-agent-soul` has the badge **Instruction**. When the project does not have the note, select **New note** and give it exactly the title of the table below.
3. Write the text, and select **Save**.

The option **Use only for replies to support tickets** is off for these two notes, and you cannot check it.

| Title of the note | What it sets | Detail |
| --- | --- | --- |
| `support-agent-soul` | The character and the rules of every answer | The tone and the persona, such as "You are Sam. Warm and brief.", and rules, such as "Send refund questions to a person.". At most 2,000 characters. `{{site}}` in the text is the name of your project. A new project starts with the character of Revdoku in this note. Change it, or delete it to use that character. Your own text needs a plan with advanced customization. |
| `support-chat-starters` | The questions that the Ask panel shows first | One question in each line, at most 8. The panel shows the first three. `{{site}}` in a question is the name of your project. A new project starts with two general questions in this note. Change them, or delete the note: without it, the panel lists the first pages of your docs. |

The note `support-chat-starters` has **Generate questions**. It writes new questions from your docs and your notes into the text of the note. Read them, change them, and select **Save**.

A rule in `support-agent-soul` can keep a topic for a person. When a visitor asks about that topic, the agent gives no answer and shows **Contact us**. A rule is an instruction to an AI model: check its answers in **Analytics** → **Ask**, and do not rely on it for a legal or a safety promise.

As every note, these two notes are on your portal after the next publish.

## Credits

Each question that the AI answers uses credits. Without enough credits, Ask shows the matching pages and **Contact us**. See [Pricing](https://app.revdoku.com/pricing).

## On your own domain

On your own domain, Ask needs your own captcha keys to check that a visitor is a person. See [Captcha on your own domain](/guides/ask-security-check).

## On your website

To show Ask on your own website, add the [website widget](/widget).
