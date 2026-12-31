---
title: Chat and the Public AI Agent
sidebarTitle: Chat
description: Visitors search your website and chat with the Public AI Agent. It answers from your docs and your notes, and sends the rest to your team.
---

Every page of your website has **Search or chat**. A visitor types a question, sees the matching pages, and presses Enter to send it to the chat. The Public AI Agent answers from your docs and your notes, and links the pages that it used.

## What a visitor sees

1. **Search or chat** opens from the bar at the bottom of the page, from the search field in the header, or with ⌘K (Ctrl K).
2. While the visitor types, the matching pages show. A click opens a page. Enter sends the question to the chat.
3. The answer shows its sources and asks "Was this helpful?". Under the newest answer, up to three follow-up questions show. A click asks one. They stay when the next question gets no answer.
4. When the answer does not help, the visitor selects **Contact us**, enters an email address and sends the message. A No vote opens the same form. The message becomes a [support ticket](/tickets).

Each code block of a page also has **Chat about this code**. The **Contact Us** button in the header of every page opens the contact form at once.

## What the AI reads

The Public AI Agent reads the published pages of your docs and your [notes](#notes). It never reads support tickets, their internal notes or a note for private replies. When your pages and your notes do not answer a question, it says so and offers **Contact us**.

The agent answers from the last publish. With a connected GitHub repository, every push publishes your website, so the agent updates its knowledge automatically.

To improve the answers, add the missing facts to your [docs](/docs-sites) or to your notes. **Analytics** → **Chat** shows every question, and which ones got no answer.

## Notes

A note is a fact sheet for the Public AI Agent: a title and a text, such as your prices, delivery times and return rules. Use notes for facts that are not in your docs. A note is not a page of your website: no address shows it, and the search, `llms.txt` and the MCP server of your website do not have it. Visitors get its facts only in the answers of the agent, so write only public facts in a note.

1. Open **Support** → **Notes**.
2. To write a note, select **New note**, enter a title and the text, and select **Save**. Leave **Use only for replies to support tickets** not checked: with that option, only the drafts of your team use the note, and the agent never gets it.
3. To get notes from your company's website, enter its address on the page while it has no notes with facts, and select **Scan website**. With notes, select **Scan website…**. To read only some pages, enter the addresses of those pages in the field. Revdoku reads the public pages and writes one note for each page that helps a customer. Read each note and correct it.
4. Open **Overview** and select **Republish**. The agent answers from the notes of the last publish. Until then, the page shows "The notes changed. Republish to use them on the live site.".

To change a note, open it. To remove it, open it and select **Delete…**.

| Fact | Detail |
| --- | --- |
| Who changes notes | People who can publish the project. Other members read them. A note for private replies needs only write access to the project. |
| Scan again | After a scan, the page shows the scanned website with **Scan again**. It looks for new pages, and it reads the pages of your notes again, up to 8 notes in one scan. A page never gets a second note. |
| Suggested update | When a page states another fact than its note, the note gets the tag **Update suggested**. Open the note to see the lines that change. Select a line, or **Edit**, to change the suggested text. Then select **Accept update**, or **Keep current text**. A scan never changes a note by itself. |
| Update from website | A note from a website page has **Update from website**. It reads that one page again and gives the note a suggested update when a fact changed. |
| Which websites | You can scan any public website. Scan only pages whose facts every visitor may get. |
| Limits | A project has at most 200 notes. |
| Credits | A new note of a scan and a suggested update use credits. See [Pricing](https://app.revdoku.com/pricing). |

The [Private AI Drafter](/tickets#the-private-ai-drafter) reads the notes with facts too, when it drafts a reply to a ticket. For a fact or a rule that is for the replies of your team only, such as a refund policy, check **Use only for replies to support tickets** on the note: visitors never get such a note. See [Notes for private replies](/tickets#notes-for-private-replies).

When you check that option on a note that your live website has, the website keeps the note until its next publish. The note shows **Republish to hide** until then.

To make a note from a reply that your team wrote, use **Save as note…** in the menu of the reply. See [Support tickets](/tickets#save-a-reply-as-a-note). **Scan sent replies…** suggests notes from many replies at once: see [Scan sent replies](/tickets#scan-sent-replies).

To add notes for questions that your agent could not answer, select **Copy prompt for … unanswered questions** in **Support** → **Notes**, and paste the prompt into Claude, ChatGPT or Codex. The prompt has the questions of the last 30 days that got no answer, 50 at most. Your AI app shows you the facts that it found, asks you for the missing ones, and then writes the notes. The button shows only while there are such questions, and only for people who can publish the project.

An AI app or your code reads and writes notes too: see [Notes](/api#notes) in the API guide and the `project_notes` tool of [MCP](/mcp).

## Turn the AI off

You can turn the Public AI Agent off for your docs website, for the widget on your own website, or for both. In **Settings** → **Widget & Chat**, the step **Chat with AI agent** has a switch for each: **Enable on** your address and **Enable in embeddable widget**. Republish to use the change.

With the AI off, the panel shows up to five topics: pages of your docs, then the titles of your notes. A page topic opens its page. A note topic opens **Contact us**, because visitors never see the text of a note. A visitor who types sees the matching pages, and the last row sends the text to your team. A website without docs and notes opens **Contact us** at once.

## The support page

Every docs website with the chat has a support page at `/contact-support/`, such as `https://acme.revdoku.net/contact-support/`. It shows the Public AI Agent and the way to contact you, in the layout of your docs. The page list of your website links it. Use its address for a link in an email or on another website. **Settings** → **Widget & Chat** → **Links** shows the address.

A project without docs pages publishes only the support page, and the address of the website opens it. The agent then answers from your notes. A docs page with the address `/contact-support/` replaces the support page.

To publish a website without the support page, open **Settings** → **Widget & Chat** → **Links**, clear **Create dedicated support page with contact form at /contact-support**, and republish. The chat of your docs pages and the widget on your own website stay. A project without docs pages always keeps its support page, because it is the home page of the website.

## Settings

Open **Settings** → **Widget & Chat**. The tab **Workflow** shows what happens when a visitor types a message, from top to bottom:

| Step | What you choose |
| --- | --- |
| Show Search Results | On or off. Off: the chat, the bar at the bottom of your docs pages and the widget show no matching pages. The search field in the header stays. |
| Chat with AI agent | On or off, for your docs website and for the widget. **Contact Us shows** is under every answer, from the 2nd question, from the 3rd question, or only after No or no answer. **Character and rules ›** opens the note `support-chat-soul`. See below. |
| When Contact Us is selected | On or off, and what the visitor gets: a contact form, your email address, or a link. **Preview** shows it. See [Support tickets](/tickets#contact-form). |

At least one step is on. The other tabs are **Public Team**, **Widget Code**, **Links** and **Limits**. For the floating button on your docs pages and the title of the panel, see [Website widget](/widget#on-your-docs-pages).

A change shows on your website after the next publish. Select **Republish** at the top of the page. Only the [limit of AI answers](#limit-the-ai-answers) applies at once.

## The people and the AI agent in the chat

Visitors see who answers. Open **Settings** → **Widget & Chat** → **Public Team**:

- **AI agent**: choose a picture and a name for the Public AI Agent. The name of your website followed by "Agent" is the default.
- **Your team**: check the people whom visitors see. Nobody shows until you check a person. A person needs a public name first: each person sets it, and an avatar, in **Account Settings** → **Public Profile**. Visitors see the first three people.

Your team answers by email. So nobody shows while visitors cannot reach a person, or while they get a link to another website. Republish to use a change.

## Character, rules and starter questions

The Public AI Agent finds a note by search, as it finds a page of your docs, and uses it only for a question that it matches. Two notes with a fixed title are not facts. They say how the agent meets a visitor, and the note `support-chat-soul` is the one instruction: the agent follows it in every answer. A project has one note of each, and a new project starts with both.

1. Open **Support** → **Notes**.
2. Open the note `support-chat-soul` or `support-chat-starters`. In the list, `support-chat-soul` has the badge **Instruction**. When the project does not have the note, select **New note** and give it exactly the title of the table below.
3. Write the text, and select **Save**.

The option **Use only for replies to support tickets** is off for these two notes, and you cannot check it.

| Title of the note | What it sets | Detail |
| --- | --- | --- |
| `support-chat-soul` | The character and the rules of every answer | The tone and the persona, such as "Be warm and brief.", and rules, such as "Send refund questions to a person.". At most 2,000 characters. `{{site}}` in the text is the name of your project, and `{{agent}}` is the name of the AI agent. To change that name, open [Public Team](#the-people-and-the-ai-agent-in-the-chat). A new project starts with the character of Revdoku in this note. Change it, or delete it to use that character. Your own text needs a plan with advanced customization. |
| `support-chat-starters` | The questions that the chat panel shows first | One question in each line, at most 8, each with at most 90 characters. The panel shows the first three. `{{site}}` in a question is the name of your project. A new project starts with two general questions in this note. Change them, or delete the note: without it, the panel lists the first pages of your docs. |

The note `support-chat-starters` has **Generate questions**. It writes new questions from your docs and your notes into the text of the note. Read them, change them, and select **Save**.

A rule in `support-chat-soul` can keep a topic for a person. When a visitor asks about that topic, the agent gives no answer and shows **Contact us**. A rule is an instruction to an AI model: check its answers in **Analytics** → **Chat**, and do not rely on it for a legal or a safety promise.

As every note, these two notes are on your website after the next publish.

Your AI app can change both notes too: [connect it](/mcp) and say, for example, "Make the AI agent of my website more formal, and add the question 'How do I cancel?' to the chat."

## Credits

Each question that the AI answers uses credits. A question that it cannot answer uses none. Without enough credits, the chat shows the matching pages and **Contact us**. See [Pricing](https://app.revdoku.com/pricing).

To see the credits that you have and what each action uses, select **How credits are used** in **Account Settings** → **Subscription**. Only the person who manages billing sees it.

## Limit the AI answers

A daily limit keeps your website from using too many credits in one day. To change it:

1. Open **Settings** → **Widget & Chat** → **Limits**.
2. Select the pencil at **AI answers a day**.
3. Enter a number and select **Save**. It applies at once.

At the limit, visitors still see the matching pages and **Contact us**. The count starts again each day at 00:00 UTC.

Until you set a number, the websites of your account share one daily limit, which follows the credits of your plan. A client account of an agency can only lower its number.

## On your own domain

On your own domain, the chat needs your own captcha keys to check that a visitor is a person. See [Captcha on your own domain](/guides/chat-security-check).

## On your own website

To show the chat on your own website, add the [website widget](/widget).

A link in an email, on your website or in your docs can open the chat with a question. See [Links that ask a question](/widget#links-that-ask-a-question).
