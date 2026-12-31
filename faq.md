---
title: Frequently asked questions
sidebarTitle: FAQ
description: Short answers about the docs website, the widget, the AI chat, support tickets, analytics, AI apps, plans, credits and data protection.
---

## Docs website

### How do I start?

Sign up and enter the address of your company's website, so that the AI can answer questions about your product. Then connect the GitHub repository with your docs, and Revdoku publishes them as a website. The setup takes about ten minutes. See [Getting started](/get-started).

### How do I publish a docs website for AI agents and humans?

Connect a GitHub repository with your docs, or write the pages in Revdoku, and publish. Your docs get their own address, such as `acme.revdoku.net`. People read, search and chat there. AI agents read the same pages as Markdown or search them with MCP, with no setup. See [Your docs](/docs-sites).

### How do humans and AI agents use my docs?

Humans read your docs website and ask the AI chat, there or in the widget on your own website. AI agents, such as ChatGPT and Claude, read each page as Markdown, or search your docs with MCP. You publish once, and both get the same facts. See [Humans and AI agents read the same docs](/docs-sites#humans-and-ai-agents-read-the-same-docs).

### Which docs formats can I publish, and can my docs have several languages?

Revdoku publishes plain Markdown and MDX, and the formats of Mintlify, MkDocs and Docusaurus. A repository of another docs tool publishes as plain Markdown. See [What Revdoku publishes](/docs-sites#what-revdoku-publishes).

Yes, your docs can have several languages. List the pages of each language under `navigation.languages` in `docs.json`, as in Mintlify. The website then has a language menu.

### How do I connect my GitHub repository so that my docs update automatically?

Open **Settings** → **GitHub**, select **Connect GitHub repository with docs**, choose the repository, and select **Import and publish**. After that, each push to the connected branch publishes your website again. Revdoku only reads the repository. See [Connect a GitHub repository](/docs-sites#connect-a-github-repository).

### What can visitors do with the built-in search, AI chat and API playground?

- **Search:** find a page while they type, on every page of the website.
- **AI chat:** get an answer with links to your pages, rate it, or contact your team. See [Chat](/chat).
- **API playground:** select **Try it** on an endpoint of your API reference to send a real request. It needs an OpenAPI document in your docs, and an API that allows browser requests (CORS).

### How are my docs optimized for SEO, AI search and AI bots?

Each website has a `sitemap.xml` with every page and the date of its last change. AI agents get `llms.txt`, the Markdown of each page and a public MCP server that only reads your docs. Revdoku can also tell Bing and other search engines about changed pages. See [Docs for AI agents](/ai-agents).

### What is the address of my website, and can I use my own domain?

Your website starts at `https://<name>.revdoku.net`, and you choose the name. To use your own domain, such as `docs.acme.com`, add the DNS records that Revdoku shows you. See [Connect your own domain](/guides/custom-domain).

## Widget and AI chat

### What is the widget, and how does it work?

The widget is a small button on your app or your main website. It opens a panel where visitors search your docs, ask the AI questions or write to your team, without leaving your website. The answers come from your docs and your notes. See [Website widget](/widget#what-a-visitor-sees).

### How do I add the support widget to my website?

Publish your docs website first. Then copy the code from **Settings** → **Widget & Chat** → **Widget Code**, and paste it before `</body>` on each page that shows the widget. **Copy as prompt for AI** gives the same steps to your AI app. See [Add the widget](/widget#add-the-widget).

### What does the AI use to answer the questions of my visitors?

The Public AI Agent uses the published pages of your docs and your [notes](/chat#notes): facts that you write, or that Revdoku writes from the public pages of your company's website. Your own [rules for the chat](/chat#character-rules-and-starter-questions) set the tone. The agent never reads your support tickets.

### Does the AI update its knowledge automatically?

Yes. With a connected GitHub repository, every push publishes your website, and the AI learns the new text of your docs. When you write your docs in Revdoku, select **Republish** after a change.

The AI also knows facts from your company's website, which Revdoku keeps as notes. When that website changes, select **Scan again** in **Support** → **Notes**. Revdoku suggests the updates, you accept them, and the AI uses them after the next publish. See [Notes](/chat#notes).

### What happens when the AI cannot answer a question?

The AI says that it found no answer and offers **Contact us**. The visitor enters an email address and sends the question, which becomes a private support ticket. Your reply goes to the visitor by email. See [From a chat to a ticket](/tickets#from-a-chat-to-a-ticket).

## Support tickets

### How does the built-in support email inbox work?

Your project has its own support address, such as `support@acme.revdoku.net`. Each email to it becomes a private ticket in **Support**, beside the tickets of the contact form. You reply in the dashboard, and the customer gets the reply by email. See [Support email](/tickets#support-email).

### How does AI help me reply to private support requests faster?

Select **Generate reply** in a ticket. The Private AI Drafter writes a draft from your docs and your notes, and you edit it and send it. The AI never sends a reply by itself. For a draft in each new ticket, turn on **Automatic** in **Settings** → **Tickets**. See [The Private AI Drafter](/tickets#the-private-ai-drafter).

## Analytics and AI apps

### What do the built-in analytics show?

They show who uses your docs: people, AI agents and bots. You see the pages that they open, their searches, and the questions in the chat, also those that got no answer. See [Analytics](/analytics).

### Can I see what AI agents read in my docs?

Yes. **Analytics** → **Pages** shows how often AI agents read each page, and **Sources** → **AI agents and bots** lists the programs by name, such as ChatGPT-User or Claude-User.

### How do I connect Claude or ChatGPT to Revdoku?

Add the MCP server `https://mcp.revdoku.com` as a connector in your AI app, sign in to Revdoku, and choose which projects the app can use. Codex and other apps with MCP work too. See [Connect your AI app](/mcp#connect-your-ai-app) for the steps of each app.

### What can I manage from Claude or ChatGPT with the Revdoku MCP server?

You can publish your website, edit your docs, write notes for the AI, read your analytics and answer support tickets. When your docs are in a GitHub repository, the app changes them there. See [MCP tools](/mcp-tools) for every action.

## Plans and credits

### Do I need a card for the free trial?

No card is required for the 7-day free trial. See [Getting started](/get-started).

### What is an AI app connection?

An AI app or agent that you connect to Revdoku, such as ChatGPT, Claude or Codex. See [Connect your AI app](/mcp#connect-your-ai-app).

### What uses credits?

Publishing updates, generating AI answers and some other functions, such as website scans and drafts of replies, use credits. Receiving emails, sending replies and questions that the AI cannot answer use none.

There are no overage charges. Without credits, AI answers and publishing wait for the next refill or an upgrade. Your website stays online, visitors still search it and contact you, and you can still reply.

To see the credits of each action, open the credits line of a plan on [Pricing](https://app.revdoku.com/pricing) and select **How credits are used**.

### Can I change or cancel my plan?

Yes. An upgrade starts at once, and you pay the difference. If you cancel, your plan stays until the end of the billing period.

### Do you have an Enterprise plan?

Yes, Enterprise plans are available with advanced security, HIPAA support, and a high-security mode. Select **Contact us** for details.

## Data

### How is my data protected?

Your data is encrypted at rest with AES-256. Every transfer uses HTTPS (TLS). See [Security](https://revdoku.com/security/) for the storage region, the AI providers and the access to your GitHub repository.
