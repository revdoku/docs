---
title: Support tickets
description: Requests from the contact form and from email become tickets. Your team replies in the dashboard, and the reply goes out by email.
---

Each request from a customer is a support ticket. You answer it in **Support**, and the customer gets your reply by email. When the customer answers, the answer joins the same ticket.

## From a chat to a ticket

![The chat widget. A visitor asks for a demo, the AI agent says that a human can help with that, and the visitor enters an email address for the reply.](/images/chat-to-ticket.png)

1. A visitor asks something that needs a person, such as "Can I get a demo?". The AI agent says that a human can help, and the contact form opens in the chat. When the AI agent only finds no answer, it offers **Contact us**.
2. The visitor enters an email address and sends the question.
3. It becomes a private ticket in **Support**, and your team gets a notice.
4. You reply in the dashboard, and the visitor gets the reply by email.

## Where tickets come from

| Channel | How it works |
| --- | --- |
| Contact form | **Contact us** in the chat, the **Contact Us** button of your docs website, and the [website widget](/widget). |
| Email | An email to your support address, such as `support@acme.revdoku.net`. |
| Forwarded email | A member of your team forwards a customer's email to the support address. The ticket is from the customer. |
| Created by your team | Your team enters a request that came another way, such as a phone call. See [Create a ticket](#create-a-ticket). |

## Contact form

In **Settings** → **Widget & Chat**, the step **When Contact Us is selected** chooses what a visitor gets after **Contact us**. **Preview** shows it.

| Show | What the visitor sees |
| --- | --- |
| Contact form | A form for an email address and a message. |
| Contact form and email | The form, and your support address on every page. |
| Email address only | Your support address. |
| Link to another website | A link to a page where you answer questions, such as your GitHub Discussions, or to your booking page. No ticket is made. |

To show no **Contact us** and no button in the header, turn the step off. A change shows after the next publish.

### Link to a booking page or another website

1. In **Show**, select **Link to another website**.
2. Enter the **Page address**. These pages work:
   - A page on GitHub, on every plan.
   - A page on your own website, when its domain is the custom domain of your docs website.
   - A booking page on Cal.com, Calendly, Google Calendar, HubSpot, Microsoft Bookings, SavvyCal or TidyCal.
   - A page on Discord, Slack and other community websites.
3. Optional: enter a **Caption**, such as `Book a call`. Visitors then see "Book a call · cal.com".
4. Select **Save**, and republish.

A link to a website other than GitHub needs a paid plan: see [Pricing](https://app.revdoku.com/pricing). For Google Calendar, use the link of your appointment schedule.

## Create a ticket

When a customer asks in another way, such as by phone, enter the request yourself:

1. Open **Support** → **Inbox**, and select **New ticket**, or **Create new ticket…** in an empty Inbox.
2. Enter the customer's email address and the message. The name and the subject are optional.
3. Select **Create**, and answer the ticket as every other one.

The address must be able to receive email, and the limits of the contact form apply.

## Answer a ticket

1. Open **Support**. The list shows open tickets. Choose **Pending**, **Solved** or **All** to see the others.
2. Open a ticket and write your reply, or select **Generate reply** to let the Private AI Drafter write one from your docs. Check the draft.
3. Select **Send**. The ticket becomes **Pending**. The menu beside **Send** has **Send and mark as solved** and **Send and keep open**.

| Status | Meaning |
| --- | --- |
| Open | The ticket waits for your team. |
| Pending | You replied. The ticket waits for the customer. |
| Solved | Done. A new message from the customer opens it again. |

Your reply comes from your support address. The sender is your public name and the project's name, such as "Dana from Acme". Set your public name in **Account Settings** → **Public Profile**. Without it, the sender is the project's name. The subject starts with the ticket number, such as `[#1012]`. A reply can end with a line that names Revdoku.

## The Private AI Drafter

The Private AI Drafter writes a draft from your docs and your [notes](/chat#notes). It never sends anything: a person checks each draft and sends it.

- **Generate reply** in the reply box writes a draft for the open ticket, or says why it cannot.
- For a draft in each new ticket, turn on **Automatic** in **Settings** → **Tickets**.

Each draft uses credits. The ticket shows which pages and notes the draft used.

### Notes for private replies

A note with the option **Use only for replies to support tickets** is for the replies of your team only: a refund policy, the tone, the signature, or when a person must answer. The drafter reads every such note on every draft, without a publish. Visitors and the Public AI Agent never get it.

1. Open **Support** → **Notes** and select **New note**.
2. Enter a title and the text.
3. Check **Use only for replies to support tickets**, and select **Save**.

In the list, such a note has the tag **For private replies only**. The plan limits the number and the length of these notes: see [Pricing](https://app.revdoku.com/pricing).

A note without the option is a fact that the Public AI Agent also tells visitors, and the drafter finds it by search. For the tone and the rules of the answers on your website, use the note `support-chat-soul`: see [Character, rules and starter questions](/chat#character-rules-and-starter-questions).

When you check the option on a note that your live website has, visitors can get the note until the next publish. It shows **Republish to hide** until then.

### Save a reply as a note

1. While you write a reply, select the button with three dots in the reply box. On a sent reply, open its ⋯ menu.
2. Select **Save as note…**. A new note opens with the subject and the text of the reply. **Use only for replies to support tickets** is checked, because a reply can name a customer.
3. Remove names and other personal data, and make the text a general rule or fact. Uncheck the option only when visitors may get the text.
4. Select **Save**.

### Scan sent replies

Revdoku can read the replies that your team sent and suggest notes: how your team answers, and facts for every customer.

1. Open **Support** → **Notes**, select **Scan sent replies…**, then **Scan replies**. The scan reads your newest sent replies, each with the message that it answers.
2. Read each suggestion, and correct its title and its text.
3. Check **Use only for replies to support tickets** for a rule of your team, such as an internal policy or a discount. Uncheck it for a fact that visitors may get.
4. Select **Add**, or **Next** to leave the suggestion out.

- The scan leaves out details of one customer, such as names and order numbers, but it can make mistakes.
- It needs a few sent replies, and suggests nothing that your notes say already.
- A scan that gives suggestions uses credits: see [Pricing](https://app.revdoku.com/pricing).

## Support email

**Settings** → **Support email** shows the support address of the project, such as `support@acme.revdoku.net`, and whether it receives email. When you change the `revdoku.net` address of the website, the support address moves with it, and the earlier address keeps receiving.

- Turn off **Allow incoming emails** to stop new email for the project. Your tickets stay.
- **Forwarded emails become new tickets** lets your team forward customer emails to the support address.

## Keep your inbox clean

The **AI junk filter** adds the `Junk` label to a message that looks like phishing or an attack on an AI, and moves it to the **Junk** folder. AI apps cannot read it. The filter can make mistakes: check the folder from time to time. Turn the filter on or off in **Settings** → **Tickets**.

Email with a virus or spam is refused before it reaches **Support**.

## More tools

- **Internal note**: **Add note** in the reply box writes a note for your team in the thread, and the other members get a notice in the dashboard. **Add customer note** writes a note about the customer, which your team sees on all their tickets. Customers never see these notes.
- **Reply to tickets by email**: your answer to the email of a new request becomes an internal note. To send it to the customer instead, choose **Send as reply to ticket** in **Account Settings** → **Notifications**. Each member chooses for themselves.
- **Notifications**: you get an email for each new request. Change it in the same place, with the daily and the weekly recap.
- **Ticket numbers**: they start at 1000 in each project. Set a higher next number in **Settings** → **Tickets** → **Misc**.
- **Delete request…** in the menu of a ticket deletes the ticket with all its messages.

## Connect other tools

| Tool | Use |
| --- | --- |
| [Zapier](https://github.com/revdoku/revdoku-zapier/blob/main/TUTORIAL.md) | Send each new request to another app, and reply or solve from a Zap. Email [support@revdoku.com](mailto:support@revdoku.com) for access. |
| [n8n](https://github.com/revdoku/revdoku-n8n/blob/main/USAGE.md) | The same steps on self-hosted n8n. |
| API and MCP | Read, draft, reply and solve from your own code or AI app. See [Tickets](/api-reference/tickets) and [Webhooks and events](/guides/email-events). |
