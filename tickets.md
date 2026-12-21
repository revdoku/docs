---
title: Support tickets
description: Requests from the contact form and from email become tickets. Your team replies in the dashboard, and the reply goes out by email.
---

Each request from a customer is a support ticket. You answer it in **Support**, and the customer gets your reply by email. When the customer answers, the answer joins the same ticket.

## Where tickets come from

| Channel | How it works |
| --- | --- |
| Contact form | **Contact us** in Ask, the **Support** button in the header of your portal, and the [website widget](/widget). The visitor enters an email address and a message. |
| Email | An email to your support address, such as `support@acme.revdoku.net`. |
| Forwarded email | A member of your team forwards a customer's email to the support address. The ticket is from the customer. |
| Created by your team | A member of your team enters a request that came another way, such as a phone call. See [Create a ticket](#create-a-ticket). |

For what your account includes, see [Pricing](https://app.revdoku.com/pricing).

## Contact form

**Settings** → **Contact form** chooses what a visitor sees after **Support** or **Contact us**. The page shows a preview of each choice.

| When a visitor asks for a person, show | What the visitor sees |
| --- | --- |
| Contact form | A form for an email address and a message. |
| Contact form and email | The form, and your support address on every page. |
| Email address only | Your support address. |
| Link to another website | A link to a page where you already answer questions, such as your GitHub Discussions. No ticket is made. |
| Nothing | No **Contact us** and no **Support** button. |

A change shows on your portal after the next publish. Select **Republish** at the top of the page.

## Create a ticket

When a customer asks for help in another way, such as by phone, enter the request yourself:

1. Open **Support** → **Inbox**, and select **New ticket**. In an empty Inbox, select **Create new ticket…**.
2. Enter the customer's email address and the message. The name and the subject are optional: without a subject, the start of the message is the subject.
3. Select **Create**. The new ticket opens, and you answer it as every ticket.

The other members of your team get the notice of a new request. The address must be able to receive email, and the limits of the contact form apply.

## Answer a ticket

1. Open **Support**. The list shows open tickets. Choose **Pending**, **Solved** or **All** to see the others.
2. Open a ticket. The reply box is under the subject.
3. Write your reply, or select **Generate reply** to let the Private AI Drafter write one from your docs. Check the draft.
4. Select **Send**. The ticket becomes **Pending**. To choose another status, open the menu beside **Send**: **Send and mark as solved** or **Send and keep open**.

| Status | Meaning |
| --- | --- |
| Open | The ticket waits for your team. |
| Pending | You replied. The ticket waits for the customer. |
| Solved | Done. A new message from the customer opens it again. |

Your reply comes from your support address, with the project's name as the sender. Its subject starts with the ticket number, such as `[#12]`. A reply can end with a line that names Revdoku. Each sent reply uses credits.

## The Private AI Drafter

The Private AI Drafter writes a draft from your docs, your [notes](/ask#notes) and your instructions. It never sends anything: a person reads each draft and sends it.

- **Generate reply** in the reply box asks for a draft of the open ticket. When it can write none, it says why, such as "no answer found in the docs".
- For a draft in each new ticket, turn on **Automatic** in **Settings** → **Tickets**.

Each draft uses credits. The ticket shows which pages and instructions the draft used.

### Instructions for the drafter

An instruction is a short rule or fact of your team that the drafter follows: the tone, the signature, a policy, or when a person must answer.

1. Open **Support** → **Private AI Instructions**.
2. Select **New instruction**, and enter a title and the text.
3. Select **Save**.

Only the Private AI Drafter reads the instructions. Visitors and the Public AI Agent of your portal never see them. Their number and their length have limits: see [Pricing](https://app.revdoku.com/pricing). To set the tone and the rules of the answers on your portal, use the note `support-agent-soul` of the [Public AI Agent](/ask#character-rules-and-starter-questions). For facts that the Public AI Agent gives to visitors, use [Notes](/ask#notes).

### Save a reply as an instruction

A reply that your team wrote can be the start of a new instruction of the drafter or of a new note of the Public AI Agent. The menu of a reply has two entries, which name the two pages of **Support**:

| Entry | What it opens |
| --- | --- |
| **Save to Private AI Instructions** | A new instruction with the text of the reply. Only the drafter reads it. |
| **Save to Public AI Instructions** | A new note with the text of the reply. A note is a fact: the agent finds it by search and tells visitors what it says. For a rule of the agent, use the note `support-agent-soul`. |

1. While you write a reply, select the button with three dots in the reply box. On a sent reply, open its ⋯ menu.
2. Select an entry. The new item opens with the subject of the ticket as its name and the text of the reply.
3. Remove names and other personal data, make the text a general rule or fact, and select **Save**.

### Scan sent replies

Revdoku can read the replies that your team sent and suggest what the two AI agents can learn from them: how your team answers, and the facts that your replies tell every customer.

1. Open **Support** → **Private AI Instructions**.
2. Select **Scan sent replies…**, then **Scan replies**. The scan reads your newest sent replies, each with the message that it answers.
3. Read each suggestion. You can change its title and its text.
4. Add the suggestion to one of the two pages, or select **Next** to leave it out.

| Button | What it adds |
| --- | --- |
| **Add to Private AI Instructions** | An instruction. Only your draft replies use it. Use it for a rule of your team: the tone, the signature, an internal policy, a voucher or a discount. |
| **Add to Public AI Instructions** | A note. The Public AI Agent tells visitors what it says, after the next publish, and the drafter reads it too. Use it for a fact that every customer may know. |

A frame around one button says which page fits the suggestion: "Recommended: a rule for your replies" or "Recommended: a fact for customers". You decide.

- Nothing is saved until you add a suggestion.
- Read each suggestion before you add it. The scan leaves out details of one customer, such as names and order numbers, but it can make mistakes.
- A scan needs a few sent replies. It suggests nothing that your instructions and notes say already.
- A scan that gives suggestions uses credits: see [Pricing](https://app.revdoku.com/pricing).

Nothing is saved before you select **Save**.

## Support email

**Settings** → **Support email** shows the support address of the project, such as `support@acme.revdoku.net`, and whether it receives email. The address follows the name of your portal: when you change the `revdoku.net` address of the portal, the support address moves with it, and the earlier address keeps receiving.

- **Pause receiving…** stops new email for the project. Your tickets stay.
- **Forwarding** lets your team forward customer emails to the support address.

## Keep your inbox clean

The **AI junk filter** adds the `Junk` label to a message that looks like phishing or an attack on an AI. Junk messages go to the **Junk** folder, and AI apps cannot read them. The filter can make mistakes: check the **Junk** folder from time to time. Turn it on or off in **Settings** → **Tickets**.

Email with a virus or spam is refused before it reaches **Support**.

## More tools

- **Internal note**: a note on a ticket for your team. Customers never see it.
- **Notifications**: you get an email for each new request. Turn it off, or turn on the daily and weekly recaps, in **Account Settings** → **Notifications**.
- **Ticket numbers**: **Settings** → **Tickets** → **Misc** sets the next ticket number.
- **Delete request…** in the menu of a ticket deletes the ticket with all its messages.

## Connect other tools

| Tool | Use |
| --- | --- |
| [Zapier](https://github.com/revdoku/revdoku-zapier/blob/main/TUTORIAL.md) | Send each new request to another app, and reply or solve from a Zap. Email [support@revdoku.com](mailto:support@revdoku.com) for access. |
| [n8n](https://github.com/revdoku/revdoku-n8n/blob/main/USAGE.md) | The same steps on self-hosted n8n. |
| API and MCP | Read, draft, reply and solve from your own code or AI app. See [Tickets](/api-reference/tickets) and [Webhooks and events](/guides/email-events). |
