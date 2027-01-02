---
title: Chat and the Public AI Agent
sidebarTitle: Chat
description: Visitors search your website and chat with the Public AI Agent. It answers from your docs and your notes, and sends the rest to your team.
---

Every page of your website has **Search or chat**. The Public AI Agent answers from your docs and your notes, and links the pages that it used.

## What a visitor sees

1. **Search or chat** opens from the bar at the bottom of the page, from the search field in the header, or with ⌘K (Ctrl K).
2. While the visitor types, the matching pages show. A click opens a page. Enter sends the question to the chat.
3. The answer shows its sources and asks "Was this helpful?". Under the newest answer, up to three follow-up questions show. A click asks one. They stay when the next question gets no answer.
4. When the answer does not help, the visitor selects **Contact us**, enters an email address and sends the message. It becomes a [support ticket](/tickets).

Each code block has **Chat about this code**. The **Contact Us** button in the header opens the contact form at once.

## What the AI reads

The Public AI Agent reads the published pages of your docs and your [notes](#notes). It never reads support tickets, their internal notes or a note for private replies. When it finds no answer, it says so and offers **Contact us**.

The agent answers from the last publish. With a connected GitHub repository, every push publishes your website, so the agent updates its knowledge automatically.

To improve the answers, add the missing facts to your [docs](/docs-sites) or your notes. **Analytics** → **Chat** shows the questions that got no answer.

## Notes

A note is a title and a text with facts that are not in your docs, such as prices, delivery times and return rules. It is not a page: no address shows it, and the search, `llms.txt` and the MCP server of your website do not have it. The agent tells its facts to visitors, so write only public facts.

1. Open **Support** → **Notes**.
2. To write a note, select **New note**, enter a title and the text, and select **Save**. Leave **Use only for replies to support tickets** unchecked: that option is for [private replies](/tickets#notes-for-private-replies).
3. To get notes from your company's website, enter its address and select **Scan website**. If the page shows no address field, select **Scan website…** first. To read only some pages, enter the addresses of those pages. Revdoku writes one note for each page that helps a customer. Read each note and correct it.
4. Open **Overview** and select **Republish**. The agent answers from the notes of the last publish.

To change or delete a note, open it.

| Fact | Detail |
| --- | --- |
| Who changes notes | People who can publish the project. Other members read them. A note for private replies needs only write access to the project. |
| Scan again | **Scan again** looks for new pages and reads the pages of your notes again, up to 8 notes in one scan. A page never gets a second note. |
| Suggested update | When a page states another fact than its note, the note gets the tag **Update suggested**. Open it to see the lines that change, and edit the suggested text if you want. Then select **Accept update** or **Keep current text**. A scan never changes a note by itself. |
| Update from website | Reads the page of one note again, and suggests an update when a fact changed. |
| Which websites | Any public website. Scan only pages whose facts every visitor may get. |
| Limits | A project has at most 200 notes. |
| Credits | A new note of a scan and a suggested update use credits. See [Pricing](https://app.revdoku.com/pricing). |

The [Private AI Drafter](/tickets#the-private-ai-drafter) reads these notes too, when it drafts a reply to a ticket.

A reply that your team wrote can become a note: see [Save a reply as a note](/tickets#save-a-reply-as-a-note) and [Scan sent replies](/tickets#scan-sent-replies).

For questions that the agent could not answer, open **Support** → **Notes**, select **Copy prompt for … unanswered questions** and paste the prompt into Claude, ChatGPT or Codex. It has up to 50 questions of the last 30 days. Your AI app finds the facts, asks you for the missing ones, and then writes the notes. The button shows only while there are such questions.

An AI app or your code reads and writes notes too: see [Notes](/api#notes) in the API guide and the tool [`project_notes`](/mcp-tools#project_notes).

## Turn the AI off

You can turn the Public AI Agent off for your docs website, for the widget on your own website, or for both. In **Settings** → **Widget & Chat**, the step **Chat with AI agent** has a switch for each: **Enable on** your address and **Enable in embeddable widget**.

With the AI off, the panel shows up to five topics: pages of your docs, then the titles of your notes. A page topic opens its page. A note topic opens **Contact us**, because visitors never see the text of a note. When a visitor types, the matching pages show, and the last row sends the text to your team.

## The support page

Every docs website with the chat has a support page at `/contact-support/`, such as `https://acme.revdoku.net/contact-support/`. It shows the Public AI Agent and the way to contact you, in the layout of your docs. Use its address for a link in an email or on another website.

A project without docs pages publishes only the support page, as its home page. The agent then answers from your notes. A docs page with the address `/contact-support/` replaces the support page.

To publish a website without it, open **Settings** → **Widget & Chat** → **Links**, clear **Create dedicated support page with contact form at /contact-support**, and republish. A project without docs pages always keeps its support page.

## Settings

Open **Settings** → **Widget & Chat**. The tab **Workflow** shows what happens when a visitor types a message, from top to bottom:

| Step | What you choose |
| --- | --- |
| Show Search Results | On or off. Off: the chat, the bar at the bottom of your docs pages and the widget show no matching pages. The search field in the header stays. |
| Chat with AI agent | On or off, for your docs website and for the widget. **Get code ›** opens the [code of the widget](/widget#add-the-widget). **Character and rules ›** opens the note [`support-chat-soul`](#character-rules-and-starter-questions). |
| Contact Us | On or off. **Show Contact Us when**: any answer shows, the visitor asks a 2nd question, the visitor asks a 3rd question, or an answer does not help. **Visitors get**: a contact form, your email address, or a link. See [Contact form](/tickets#contact-form). |
| When a visitor asks for a call or a demo | The same as **Contact Us**, or a link to your booking page. |

At least one step is on. For the floating button on your docs pages and the title of the panel, see [Website widget](/widget#on-your-docs-pages).

In the tab **Chat**, **Sources** sets what the AI agent answers from. Both are on by default, and at least one stays on:

- **Docs**: all information in your docs.
- **Notes from Support**: your [notes](#notes), except the notes that are only for replies to support tickets.

A change shows after the next publish: select **Republish** at the top of the page. Only the [limit of AI answers](#limit-the-ai-answers) applies at once.

## The people and the AI agent in the chat

Visitors see who answers. Open **Settings** → **Widget & Chat** → **Chat**:

- **AI agent**: a picture and a name for the Public AI Agent. The default name is the name of your website followed by "Agent".
- **Your team**: check the people whom visitors see. The first three show. A person needs a public name first. Each person sets it, and an optional avatar, in **Account Settings** → **Public Profile**.

Nobody shows while visitors cannot reach a person, or while they get a link to another website.

## Character, rules and starter questions

Two notes with a fixed title are not facts. They say how the agent meets a visitor. A new project starts with both, and a project has one of each.

1. Open **Support** → **Notes**, and open the note. When the project does not have it, select **New note** and give it exactly the title of the table below.
2. Write the text, and select **Save**.
3. Open **Overview** and select **Republish**.

| Title of the note | What it sets | Detail |
| --- | --- | --- |
| `support-chat-soul` | The character and the rules of every answer | The tone, such as "Be warm and brief.", and rules, such as "Send refund questions to a person.". At most 2,000 characters. `{{site}}` in the text is the name of your project, and `{{agent}}` is the name of the AI agent from [Chat](#the-people-and-the-ai-agent-in-the-chat). Without the note, the agent has the character of Revdoku. Your own text needs a plan with advanced customization. |
| `support-chat-starters` | The questions that the chat panel shows first | One question in each line, at most 8, each with at most 90 characters. The panel shows the first three. `{{site}}` works here too. **Generate questions** writes new ones from your docs and your notes. Without the note, the panel lists the first pages of your docs. |

A rule in `support-chat-soul` can keep a topic for a person: the agent then gives no answer about it and shows **Contact us**. A rule is an instruction to an AI model. Check its answers in **Analytics** → **Chat**, and do not rely on it for a legal or a safety promise.

Your AI app can change both notes too: [connect it](/mcp) and say, for example, "Make the AI agent of my website more formal."

## Credits

Each question that the AI answers uses credits. A question that it cannot answer uses none. Without enough credits, the chat shows the matching pages and **Contact us**. See [Pricing](https://app.revdoku.com/pricing).

**Account Settings** → **Subscription** → **How credits are used** shows your credits and what each action uses, to the person who manages billing.

## Limit the AI answers

A daily limit keeps your website from using too many credits in one day. To change it, open **Settings** → **Widget & Chat** → **Limits**, and select the pencil at **AI answers a day**. It applies at once.

At the limit, visitors still see the matching pages and **Contact us**. The count starts again each day at 00:00 UTC.

Until you set a number, the websites of your account share one daily limit, which follows the credits of your plan. A client account of an agency can only lower its number.

## On your own domain

On your own domain, the chat needs your own captcha keys, to check that a visitor is a person. See [Captcha on your own domain](/guides/chat-security-check).

## On your own website

Add the [website widget](/widget). A link in an email, on your website or in your docs can open the chat with a question: see [Links that ask a question](/widget#links-that-ask-a-question).
