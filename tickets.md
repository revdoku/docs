---
title: Support tickets
description: Requests from the contact form and from email become tickets. Your team replies in the dashboard, and the reply goes out by email.
---

Each request from a customer is a support ticket. You answer it in **Support**, and the customer gets your reply by email. When the customer answers, the answer joins the same ticket.

## Where tickets come from

| Channel | How it works |
| --- | --- |
| Contact form | **Contact us** in Ask, the **Support** button in the header of your portal, and the [website widget](/widget). The visitor enters an email address and a message. |
| Email | An email to your support address, such as `support@acme.revdoku.net`. On a plan without the email inbox, an email comes in only when it answers one of your replies. |
| Forwarded email | A member of your team forwards a customer's email to the support address. The ticket is from the customer. On plans with forwarded emails. |

[Pricing](https://app.revdoku.com/pricing) shows what each plan includes.

## Contact form

**Settings** → **Contact form** chooses what a visitor sees after **Support** or **Contact us**. The page shows a preview of each choice.

| When a visitor asks for a person, show | What the visitor sees |
| --- | --- |
| Contact form | A form for an email address and a message. |
| Contact form and email | The form, and your support address on every page. |
| Email address only | Your support address. |
| Link to another website | A link to a page where you already answer questions, such as your GitHub Discussions. No ticket is made. |
| Nothing | No **Contact us** and no **Support** button. |

Some choices need a paid plan: see [Pricing](https://app.revdoku.com/pricing). A change shows on your portal after the next publish. Select **Republish** at the top of the page.

## Answer a ticket

1. Open **Support**. The list shows open tickets. Choose **Pending**, **Solved** or **All** to see the others.
2. Open a ticket. The reply box is under the subject.
3. Write your reply, or select **Generate reply** to let the AI reply drafter write one from your docs. Check the draft.
4. Select **Send**. The ticket becomes **Pending**. To choose another status, open the menu beside **Send**: **Send and mark as solved** or **Send and keep open**.

| Status | Meaning |
| --- | --- |
| Open | The ticket waits for your team. |
| Pending | You replied. The ticket waits for the customer. |
| Solved | Done. A new message from the customer opens it again. |

Your reply comes from your support address, with the project's name as the sender. Its subject starts with the ticket number, such as `[#12]`. On some plans, each reply ends with a line that names Revdoku. Each sent reply uses credits.

## The AI reply drafter

The AI reply drafter writes a draft from your docs and your instructions. It never sends anything: a person reads each draft and sends it.

- **Generate reply** in the reply box asks for a draft of the open ticket. When it can write none, it says why, such as "no answer found in the docs".
- On plans with automatic drafts, turn on **Automatic** in **Settings** → **Tickets**. A draft then waits in each new ticket.

Each draft uses credits. The ticket shows which pages and instructions the draft used.

### Instructions for the drafter

An instruction is a short rule or fact of your team that the drafter follows: the tone, the signature, a policy, or when a person must answer.

1. Open **Support** → **Instructions**.
2. Select **New instruction**, and enter a title and the text.
3. Select **Save**.

Only the AI reply drafter reads the instructions. Visitors and the AI Support Agent of your portal never see them. Your plan limits their number and their length: see [Pricing](https://app.revdoku.com/pricing). To set the tone of the answers on your portal, use the character in [Ask](/ask#settings).

## Support email

**Settings** → **Support email** shows the support address of the project, such as `support@acme.revdoku.net`, and whether it receives email. The address follows the name of your portal: when you change the `revdoku.net` address of the portal, the support address moves with it, and the earlier address keeps receiving.

- **Pause receiving…** stops new email for the project. Your tickets stay.
- **Forwarding** lets your team forward customer emails to the support address, on plans with forwarded emails.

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
| API, MCP and CLI | Read, draft, reply and solve from your own code or AI app. See [Tickets](/api-reference/tickets) and [Webhooks and events](/guides/email-events). |
