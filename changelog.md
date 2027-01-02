# Revdoku Changelog

New features, improvements and fixes in Revdoku, newest first.

## 1.0.824 — 2027-01-02

### Added

- Choose what the AI agent answers from: your docs, your notes, or both. Open **Settings** → **Widget & Chat** → **Chat**, and find **Sources**. See [Chat](/chat#settings).

### Improved

- A password locks only your docs website. The chat widget on your other websites keeps answering. See [Protect a site with a password](/docs-sites#protect-a-site-with-a-password).
- The tab **Workflow** is shorter: each step has its switches at the left, and **Contact Us** is a step with its own options.
- **Settings** → **Widget & Chat** has fewer tabs. **Chat** has the sources, the AI agent and your team, in place of **Public Team**. **Widget** has the code and its options, in place of **Widget Code**.

## 1.0.823 — 2027-01-01

### Fixed

- A link to a project that moved to another of your accounts opens the project there. Before, it said "Project not found".

## 1.0.822 — 2027-01-01

### Fixed

- Ask your AI app to remove the password of your website, also when you connected the app before the password setting existed.

## 1.0.821 — 2027-01-01

### Added

- Ask your AI app to protect your website with a password, and to give you the link and the password to share. Connect the app again to get this. See [Protect a site with a password](/docs-sites#protect-a-site-with-a-password).
- Developers can read and set the password too. See [Change the site settings](/api-reference/publications#change-the-site-settings).

### Improved

- Your website and your chat show no Revdoku branding, on every plan and in the trial. Publish your website again to remove it. To show it, use **Settings** → **Misc**.

## 1.0.819 — 2027-01-01

### Added

- Move one project between your agency and its client accounts, from the API and from AI apps. The website stays online at its address. See [Transfer a project](/what-is-a-project#transfer-a-project).

### Improved

- A transfer to another person now moves one project, never the client account with all its projects. The project goes to the account of the person who asked, after you confirm. A link that you sent before keeps working, for one project.
- In the API, `/transfer` replaces `/transfer_link`. In AI apps, `project_transfer` replaces `project_transfer_link`: connect the app again to get it. See the [Projects reference](/api-reference/projects#transfer-a-project).

## 1.0.818 — 2026-12-31

### Improved

- Read an answer in the chat from its start, while it is written at a pace you can follow.
- See the follow-up questions also after a question without an answer. See [Chat](/chat).

Publish your website again to get this.

## 1.0.817 — 2026-12-31

### Added

- Choose the code of a ref link, so its address ends with `?ref=demo`. The code is optional: leave it empty, and you get a random one. See [Ref links](/analytics#ref-links).
- Set the code from the API and from AI apps too. See the [API guide](/api#ref-links).

## 1.0.816 — 2026-12-31

### Added

- Transfer a project of a client account to another person, such as a customer who wants your demo. Create a link in **Settings** → **Misc** → **Danger Zone** and send it: you see who asks, and you decide. See [Transfer a project](/what-is-a-project#transfer-a-project).
- Let your AI app create the transfer link. Connect the app again to get the new tool. Developers find it in the [Projects reference](/api-reference/projects#transfer-a-project).

## 1.0.815 — 2026-12-31

### Improved

- Ask your AI agent for a docs website, also before you have an account: it gives you one link, you sign up and approve, and it writes and publishes the docs. See [Sign up with an AI agent](/auth).

## 1.0.809 — 2026-12-30

### Improved

- Find the settings of your docs website in **Settings** → **Docs Website**, the new name of **General**. The switch of the floating chat button is there too. See [On your docs pages](/widget#on-your-docs-pages).
- Your docs pages show the floating chat button without the greeting. The widget on other websites keeps it. Publish your website again to get this and the fix below.

### Fixed

- The check that a visitor is a person stays visible in the chat while the visitor types.

## 1.0.808 — 2026-12-30

### Improved

- Get answers in the chat much faster.
- Ask the next question while an answer is on its way: it goes when that answer is complete. Publish your website again to get it.

### Fixed

- Lists and long answers in the chat show as they should.

## 1.0.806 — 2026-12-30

### Improved

- See how far the credits of each plan go: select **How credits are used** on a plan card of the [Pricing](https://app.revdoku.com/pricing) page.
- Select a question under **FAQ** on the Pricing page, and the chat answers it. See also [Plans and credits](/faq#plans-and-credits).

## 1.0.805 — 2026-12-30

### Improved

- See who answers at the first look: each name in the chat now has its picture before it, and the picture of the AI agent has the letters AI. Publish your website again to get it. See [The people and the AI agent in the chat](/chat#the-people-and-the-ai-agent-in-the-chat).

## 1.0.804 — 2026-12-30

### Improved

- The chat answers a repeated question at once and without credits, also after you publish your website again, while the pages behind the answer stay the same. See [Chat](/chat#credits).

## 1.0.802 — 2026-12-29

### Added

- Show the chat inside a page of your website, for example beside the text of your start page: choose the position **Inside the page** in **Settings** → **Widget & Chat** → **Widget Code**. See [Inside the page](/widget#inside-the-page).
- Ask one of up to three follow-up questions under the newest answer in the chat. See [Chat](/chat).

### Improved

- Links that ask a question use the chat of the page that has the link. From an email or another website, the question waits in the chat until the visitor sends it. See [Links that ask a question](/widget#links-that-ask-a-question).
- Show the first screen of the widget faster. Publish your website and copy the widget code again to get it.
- The credits of some actions and of the Agency plan changed. AI drafts of replies and notes from sent replies use fewer credits. AI answers in the chat and publishing use more. See [Pricing](https://app.revdoku.com/pricing).
- New accounts start with a 7-day free trial. A trial that already runs keeps its end date.

## 1.0.801 — 2026-12-29

### Added

- Choose how many AI answers your website gives in a day, in **Settings** → **Widget & Chat** → **Limits**. See [Limit the AI answers](/chat#limit-the-ai-answers).
- See what uses your credits and how far they go: select **How credits are used** in **Account Settings** → **Subscription**.
- Share a link that opens the chat and asks a question. See [Links that ask a question](/widget#links-that-ask-a-question).
- Send visitors who select **Contact us** to your booking page, with a caption of your own. See [Link to a booking page or another website](/tickets#link-to-a-booking-page-or-another-website).
- Copy a prompt that helps your AI app write notes for unanswered questions, in **Support** → **Notes**. See [Notes](/chat#notes).

### Improved

- AI answers in the chat and notes from a website scan use fewer credits. See [Pricing](https://app.revdoku.com/pricing).
- The note with the character and the rules of your AI agent is now `support-chat-soul`. Your text stays. See [Character, rules and starter questions](/chat#character-rules-and-starter-questions).

## 1.0.798 — 2026-12-29

### Added

- Choose your public avatar from eight new smiling faces in **Account Settings** → **Public Profile**. Everyone now has an avatar.
- Get your public name and your avatar from your Google or GitHub account when you sign up with it.
- See how visitors see your team and your AI agent, with a preview in **Settings** → **Widget & Chat** → **Public Team**. See [The people and the AI agent in the chat](/chat#the-people-and-the-ai-agent-in-the-chat).
- Choose from six new pictures for your AI agent. They show after the next publish.

### Improved

- Tell visitors at the start of a chat who answers: your AI agent at any time, and your team by email when the AI can't help. This shows after the next publish.
- Find your public name and avatar in a tab of their own: **Account Settings** → **Public Profile**.
- Open **Public Team** in **Settings** → **Widget & Chat**. The tab was **Team** before.

## 1.0.797 — 2026-12-28

### Added

- Write an internal note for your team in the thread of a ticket with **Add note**. Your team gets a notice in the dashboard, and the customer never sees the note. See [Tickets](/tickets).
- Keep a note about a customer. It shows on all tickets of this customer.
- Link your own privacy page and terms page at the end of each page of your website, in **Settings** → **Navigation**. They show after the next publish.
- Move your docs from Revdoku to a GitHub repository with your AI app. Copy the prompt in **Settings** → **GitHub**. See [Move your docs to GitHub](/guides/move-docs-to-github).
- Get the daily recap only with activity, always or never, in **Account Settings** → **Notifications**.

### Improved

- Your answer to the email of a new request is now an internal note. To send it to the customer, choose **Send as reply to ticket** in **Account Settings** → **Notifications**.
- See the name, the address and the note of the customer at the top of a ticket, and who wrote each message.
- The chat on your website stays beside the page in a narrow window, and the search bar uses the full width up to the **Chat** button. This shows after the next publish.
- Everyone who can read a project now reads its internal note, also the people of a client account.
- **Show Revdoku badge** is now **Show Revdoku branding**: one switch for the badge and the name Revdoku in the chat. See [Pricing](https://app.revdoku.com/pricing) for the plans that can turn it off.
- Copy a link that opens the chat on your website from **Settings** → **Widget & Chat** → **Links**.
- Internal notes of tickets and customers have new names in the API and in MCP. See [Tickets](/api-reference/tickets#change-a-ticket-status-internal-notes-or-labels).

## 1.0.795 — 2026-12-26

### Added

- Switch the chart in the **Overview** of a project and in **Analytics** between bars and lines, with the button on the chart.
- Pin a project from its **⋮** menu. Pinned projects are first in the project menu of the sidebar.
- Open a ref link from **Analytics** → **Sources** to see its address and all its opens.

### Improved

- Ref links now have `?ref=` in their address, so a visitor can see what it is. Copy the new address from **Settings** → **General** → **Ref Links**: opens of an address with `?r=` no longer count. See [Ref links](/analytics#ref-links).
- The notice of an opened ref link names the link, the website and the total opens.
- A ref link that somebody opened can no longer be deleted by mistake.
- **Errors** in **Analytics** is now **Not found**, with the source of each request in a column of its own.
- **Activity** → **Logs** is a table with the values as they were recorded.
- The hash of a file has one name in the API and in MCP: `file_hash`. Send it back as `expected_file_hash` when you change the file. The names `sha256`, `sha` and `expected_sha` no longer work. See [Write docs files](/api-reference/files#write-docs-files).

## 1.0.794 — 2026-12-25

### Added

- Read your traffic as one bar for each day. **Settings** → **Analytics** changes the bars to lines for you.
- Read a chat from start to end in **Analytics** → **Chat**, and copy it as Markdown.
- See in **Analytics** → **Chat** which questions became a ticket, and open the ticket from there.

### Improved

- Read **Search**, **Pages** and **Errors** in **Analytics** as one table each. The buttons for AI agents, humans and bots show the totals and filter the table.
- Select the chart in the **Overview** of a project to open **Analytics** for the same period.
- Find the AI agents and bots that read your website in **Analytics** → **Sources**, and the opens of the widget in a tab of their own.
- **Errors** shows only what was recorded. It no longer names a page that could replace a missing address.
- Your AI app gets the same data as the dashboard, and some names changed. See [Get the site's analytics](/api-reference/publications#get-the-sites-analytics).

## 1.0.791 — 2026-12-24

### Added

- See which AI agents and bots read your website, by program, network company and country, in **Analytics** → **Search** → **Readers**.
- Find out what happened to an address that no longer exists: **Analytics** → **Errors** shows the address of the page today, the last day that a person got a page there, and where the request came from.
- Select **Try** beside a search in **Analytics** → **Search** to open your website with that search. It works after the next publish of your website.
- Go from the Overview to all numbers of the same period with **Detailed analytics**.

### Improved

- Let your AI app work with your analytics. The API and MCP now answer them as tables that explain each column. The earlier form of the answer no longer works. See [Get the site's analytics](/api-reference/publications#get-the-sites-analytics).
- Read on the password page of a website how long your access lasts.

### Fixed

- Pages and countries in **Analytics** show the true count of every audience. Some of them showed 0 before.

## 1.0.790 — 2026-12-24

### Added

- Show your team in the chat: visitors see the names and pictures of the people who answer. Nobody shows until you turn a person on in **Settings** → **Widget & Chat** → **Team**.
- Give the AI agent of your website a name and a picture, on the same page.
- Set your public name and avatar in **Account Settings** → **Profile**. Your replies then come from you and your project, such as "Dana from Acme".
- Turn off the search results in the chat. The search field in the header of your website stays.
- See what your website offers to AI agents, with each address, in **Settings** → **General** → **AI Agents**.

### Improved

- Set up the chat, the widget and the contact form on one page. **Settings** → **Widget & Chat** shows what happens step by step when a visitor types a message. See [Chat and the Public AI Agent](/chat).
- Find the settings for search engines in **Settings** → **General** → **Search Engines**.
- Answers in the chat show faster.
- A website that is live already gets the changes of the chat with its next publish.

## 1.0.788 — 2026-12-24

### Improved

- Find the AI answers under one clear name, **Chat**. Your website shows "Search or chat…" and a **Chat** button, and the dashboard has **Search & Chat** in **Settings** and **Chat** in **Analytics**. "Ask" is now only one of the titles that you can choose for the panel. A website that is live already gets all the new words with its next publish. See [Chat and the Public AI Agent](/chat).
- Read "website" for what Revdoku publishes, in the dashboard and in these docs. It was called a portal before.
- Use the new names in the API and in MCP: they say chat too, and the earlier names no longer work. See the [API guide](/api).

## 1.0.787 — 2026-12-24

### Added

- Your docs pages show the floating widget beside the "Search or ask…" bar. A portal that is live already gets it with its next publish. Turn it off in **Settings** → **Widget**. See [On your docs pages](/widget#on-your-docs-pages).

### Improved

- Add the widget to any website: paste the code, and it works. You no longer list your websites first. You can still limit the widget to some domains. See [Limit the widget to your websites](/widget#limit-the-widget-to-your-websites).
- Find everything about how Ask looks in **Settings** → **Widget**, in three tabs: the code with its options, links, and more. **Search & Ask** is one short page about what happens when a visitor asks.

## 1.0.785 — 2026-12-23

### Added

- Comment on a whole block or on an area of a page when you edit your portal in the browser.
- Turn the top announcement off and on without deleting its text. It is in **Settings** → **General** now.
- See at the top of every page of a preview that it is a preview, and when it expires.

### Improved

- See where people come from in one list. **Referrers** in **Analytics** → **Sources** now has websites, AI apps, ref links and unlocks with your password, with a filter for each. The other lists of **Sources** are tabs.
- Read the full name of each country in **Analytics**.
- Find your tracking links under their new name, **ref links**, in **Settings** → **General**. The API and the MCP tool use the new name too. See [Ref links](/analytics#ref-links).
- Change a project faster: **Settings** → **General** is one short list, and a pencil opens each setting.
- Set up the widget in two steps: your website, then the code.
- See the state of each project, such as live or archived, in the list of projects.
- Delete a project only as an administrator of the account.

## 1.0.784 — 2026-12-23

### Added

- Turn the AI chat off for your portal, for the widget on your website, or for both. Visitors then pick a topic, search or write to your team. See [Turn the AI off](/chat#turn-the-ai-off).
- Show the floating widget to a client on a demo page of your portal, before anybody adds the code to a website. See [Show the widget to a client](/widget#show-the-widget-to-a-client).

### Improved

- The greeting of the widget now says "👋 Hey! How can we help?".
- The address of a **tracking link** is shorter.

## 1.0.783 — 2026-12-23

### Added

- See the people who come to your portal from an AI app, such as ChatGPT, Claude or an AI answer of Google. The **Referrers** of **Sources** in **Analytics** mark them with **AI**.
- Get one notice and one email in a month when only a small part of your credits is left.

### Improved

- The tags and the internal note of a project are beside its name. Select one of them to change it there. Point at the note to read all of it.
- **Subscription** shows how many AI answers your credits are. See [Pricing](https://app.revdoku.com/pricing).
- Each message from the contact form opens its own ticket.
- The first sign-in with Google or GitHub to an account that you have already asks for a code from your email.

## 1.0.781 — 2026-12-23

### Improved

- Only the owner and the administrators of an account can change its settings, such as the name and the time zone. Other members still see them.
- Improve account security.

## 1.0.777 — 2026-12-22

### Added

- Send a demo with a **tracking link**: a short address of your portal for one person. You get a notice when it is opened, and **Analytics** counts the opens. See [Tracking links](/analytics#ref-links).
- Give a project tags and an internal note, and find projects by tag in the project list. Only the owner and the administrators of your account see them.
- Write a public description of your portal in **Settings** → **General**. Link previews show it.
- AI agents can search your portal with a simple web address and get the answer as Markdown. Every page tells them about it. See [Docs for AI agents](/ai-agents).
- Work with tracking links, tags and the internal note from the API and from AI apps. See the [API guide](/api#ref-links).

### Improved

- **Activity** in **Analytics** also lists each page that an AI agent reads.

## 1.0.775 — 2026-12-22

### Improved

- **Analytics** counts by day. **Today** and **Yesterday** show the week that ends on that day, with the day marked, and a search or a visit of an AI agent shows its day. The API answers the same days. See [Analytics](/analytics).

## 1.0.773 — 2026-12-22

### Improved

- The searches in **Analytics** show only what is known for sure: whether a search found nothing, and whether the visitor asked the AI agent. The **Result** column is gone.

## 1.0.772 — 2026-12-22

### Added

- See the browsers, devices and operating systems of the people who read your portal, on the **Sources** page of **Analytics**. See [Analytics](/analytics).

### Improved

- **Humans** in **Analytics** counts only people who open a page in a browser. Programs that use the name of a browser are now under **Bots**, so your **Humans** number can be lower than before. The chart marks the day of the change, and comparisons with earlier periods stay fair.
- A reader without a known name shows as **Unknown bot** or **Unknown agent**.
- Opening your portal from the dashboard no longer counts as a visit.

### Fixed

- Visitors see a republished page within minutes.

## 1.0.771 — 2026-12-22

### Improved

- The support page of your portal has the layout of your docs, with the header, the page list and the footer. A portal gets it at its next publish. See [The support page](/chat#the-support-page).
- The email field of the contact form says **Enter your email for the reply**.
- A website scan always writes a note about what your product is, from your start page. It also finds more icons and colors of websites.
- The Public AI Agent answers questions that spell the name of your product in another way.

### Fixed

- The docs editor keeps your unsaved text when the files of the project refresh.

## 1.0.770 — 2026-12-22

### Added

- Docs pages show Mermaid diagrams. A `mermaid` code block is drawn as its diagram, and a click opens it larger.
- Visitors can ask about a part of a page: text that they select shows an **Ask** button. Turn it off in **Settings** → **Appearance** → **Tweaks**.

### Improved

- A long code block shows its first lines, with a button for the rest.
- Lines that each start with a bold label show as a list.
- The page list of a portal links the support page. When you send visitors to a link or an email address, that page shows it at once.
- A folder without a start page opens its first page.
- The last step of the setup has a button for the code of your support widget.
- Your portals are updated for you. You do not need to publish them again.

### Fixed

- Short code in a table no longer breaks into pieces.
- A link to a repository file that your portal does not have shows as text, so visitors no longer reach a page that is not found.
- **Site Index** no longer shows code or tables as the summary of a page.
- **Esc** closes the Ask panel and the widget also after a click on an answer.

## 1.0.769 — 2026-12-21

### Added

- Keep a note for the replies of your team only: check **Use only for replies to support tickets** on a note. Your draft replies use it, and visitors never get it.
- Write the first page of your docs with **Create page** in an empty **Docs** view.

### Improved

- **Support** has one page, **Notes**, in place of the two AI instruction pages. A note for private replies has a lock, and the note `support-agent-soul` has the badge **Instruction**.
- When you make a note of your live portal private, the page tells you to republish, so that the portal stops using it.
- A new project starts with two notes that you can change: `support-agent-soul` sets the character and the rules of the AI agent, and `support-chat-starters` sets the first questions of the chat. They were named `soul` and `starters`. The chat of every portal now starts with the same first line.
- The menu of a reply has one entry, **Save as note…**, and **Scan sent replies** has one **Add** button.
- The daily and the weekly recap emails are clearer: sections with headings, support tickets first, and the time since the last update of each open ticket.
- The top of a project shows your support email under its name.
- A preview of a docs page in the dashboard shows the images of the page.
- The Starter plan covers more projects and websites. See [Pricing](https://app.revdoku.com/pricing).
- For developers: notes for private replies are a part of the notes of the API and of MCP, and they replace the support instructions. See [Notes](/api#notes). Reconnect or restart your MCP client to get the new tools.

### Fixed

- A website scan sets the icon of your site again.

## 1.0.768 — 2026-12-21

### Improved

- After you buy a plan, a thank-you page confirms the purchase.

## 1.0.767 — 2026-12-20

### Added

- Get the code of your Ask widget after the setup of a project: a bar at the top of the dashboard and one email show it, with a link to **Widget settings**.
- See your docs website address, your support email and the widget code in one place: select the **Project information** button beside the name of a project.
- Create an empty project in the setup: skip the website and the GitHub repository, then name the project.

### Improved

- The top of a project shows only its name. The site address and the support email are in **Project information**.
- **Settings → Widget** shows the code first. A **Links** group has the link that opens the widget and the address of your **Dedicated page with contact form**.

## 1.0.766 — 2026-12-20

### Added

- Open the code of your Ask widget with **Install widget** at the top of a project. **Settings → Widget** also copies it as a prompt for your AI app.
- Create a support ticket from the **Overview** with **New ticket**.

### Improved

- The setup of a new project is shorter: numbered steps, more room to try your support widget, and a last screen with your website address.
- Correct a website address that the setup did not accept, without starting again.
- The top of a project shows your site address and your support email as links.
- The support page of your site shows **Privacy** beside the question box.
- The **Connect** menu starts with **Connect your AI app**, and **Invite Human** is now **Add Account Member**.
- The greeting beside the widget button now always says "👋 Hey! Ask me anything!". To turn it off, remove `data-greeting` from the widget code.

## 1.0.765 — 2026-12-19

### Added

- Download a CSV of every Analytics table, also of every chat question in **Ask** and of the **Search** activity. See [Analytics](/analytics).
- Your AI app and the API read every Analytics page of a project, also **Feedback** and **Errors**. See [Analytics](/analytics).
- Name a new site from the API or your AI app when you publish it the first time. See [API](/api).

### Improved

- **Search** in Analytics marks the searches that found nothing with a **No results** button in each list.
- A new account starts without a project: the setup names your first project.
- The **Site Index** of your portal (`/all`) also lists its support page.
- "Was this page helpful?" starts fresh each time a page opens.
- The Ask widget on your website shows "Loading…" while it opens, and a short message when it cannot connect.

## 1.0.764 — 2026-12-19

### Improved

- The dashboard opens your lists of projects and sites faster, especially for agencies with client accounts.

## 1.0.763 — 2026-12-19

### Added

- **Analytics** opens on a new **Overview** page: the traffic and the Support Tickets, Chats and Searches lists of your project, for the period that you choose. See [Analytics pages](/analytics#analytics-pages).
- Enter a support request yourself, such as one that came by phone: **New ticket** in **Support** → **Inbox**. See [Support tickets](/tickets).
- For agencies: the **Projects** page shows your account and your client accounts together when you choose **Your account and clients** above the traffic.

### Improved

- The support page of your portal is now at `/contact-support/`. Your live portals move to the new address by themselves. See [The support page](/chat#the-support-page).
- Docs pages open images in a popup, and **Copy page** offers every option, until you change them in **Settings** → **Appearance**.
- The **Support Tickets** list of the Overview no longer shows solved tickets.
- In the account switcher, a click on an account opens its projects. The arrow beside it shows them in the menu.
- **Support** opens Inbox and lists your folders first, then the two AI instruction pages. Their editor is simpler and colors Markdown, and **Public AI Instructions** has links that set up the character, the starter questions and the welcome line.
- A time shows as "17d ago". Point at it to see the date.

## 1.0.762 — 2026-12-19

### Added

- Turn off the support page of your portal at `/support/` in **Settings** → **Contact form**, then republish. See [The support page](/chat#the-support-page).

### Fixed

- The first docs pages of a portal that had only its support page now go live with the next publish.

## 1.0.761 — 2026-12-19

### Improved

- The sign-up and sign-in pages have no Ask button. **Need help?** there shows our support email.

## 1.0.760 — 2026-12-18

### Added

- **Analytics → Sources** shows how many times visitors opened your Ask widget on your website, on each page. See [Widget opens](/widget#widget-opens).
- For developers: copy the README of a public GitHub repository into a project without a repository, and it becomes the docs of your site, with the README as the home page. See [Copy a public GitHub repository](/api#copy-a-public-github-repository).

### Improved

- Revdoku only reads your GitHub repository, and asks for read access only. To change the docs of a project with a repository, change the files in the repository: each push updates your site. See [GitHub repositories](/api#github-repositories).
- Large docs sites load faster.
- A long README becomes several notes, and no part of it is lost.
- The Ask button of the dashboard looks and works like the widget on your website.
- Developers: reconnect or restart your MCP client to load the changed tools.

### Fixed

- Images of your repository that are outside the connected folder show on your site.
- Centered text and pictures at the side of a page keep their place, and a picture with a set size keeps its shape on a phone.
- Long words, paths and addresses wrap on a phone, so a page does not scroll sideways.
- Links that name a file from the root of your repository open the right page of your site.
- A folder without an index page opens its introduction or overview page first.
- The support page of your portal shows the Revdoku name once.
- More portals show starter questions in the Ask panel.

Revdoku published every live portal again for this release, so your portal has these changes now. A setting or a note that you saved and did not publish went live with it.

## 1.0.759 — 2026-12-18

### Added

- **Scan sent replies…** reads the replies that your team sent and suggests instructions and notes for your AI agents. You add the ones that you want. See [Scan sent replies](/tickets#scan-sent-replies).
- Save a reply for your AI agents: the menu of a reply has **Save to Private AI Instructions** and **Save to Public AI Instructions**.
- Set the character and the rules of the AI answers on your portal with the note `soul`, the starter questions with the note `starters`, and the first line of the panel with the note `welcome-line`. See [Ask](/chat#character-rules-and-starter-questions).
- **Generate questions** writes starter questions from your docs and your notes.

### Improved

- **Support** has one page for each AI agent: **Public AI Instructions** (named Notes before) holds what the Public AI Agent tells visitors, and **Private AI Instructions** (named Instructions before) holds what the Private AI Drafter follows in its drafts.
- A rule in the note `soul` can keep a topic for a person: the Public AI Agent then sends the visitor to your team.
- Developers: the character of the AI answers is a note now, not a site setting. Reconnect or restart your MCP client to load the changed tools. See [Notes](/api#notes).

## 1.0.758 — 2026-12-17

### Added

- In **Edit and suggest**, you can change the text of a code block and the title of a card or a step. Shift with Return makes a new line in a block.
- In **Edit and suggest**, select a picture to comment on it or to remove it, and paste a picture to add one. **Add text** puts a new text at a point of the page.

### Improved

- The Ask widget on your website opens faster. Its panel shows complete at once, with its starter questions.

Your portal gets these changes at its next publish.

## 1.0.754 — 2026-12-16

### Added

- The setup of a new project starts with customer support. Enter your website, and Revdoku reads it and creates notes for the AI Support Agent. You try the support widget in the setup, then copy its code for your website. Docs from a GitHub repository are the second step, and you can skip it.
- **Support → Notes** holds the facts that the AI Support Agent answers from. A note is not a public page. Write a note yourself, or create notes from your website with **Scan website…**.
- **Scan again** reads the pages of your notes again. When a page has a new fact, its note gets a suggested update: you see the lines that change, edit them if you want, then accept the update or keep your text.
- A project without docs publishes its support page alone, so the support widget works before you have docs.
- In **Edit and suggest**, **Copy as prompt** copies the changes of the open page, and **Copy as prompt (all)** copies the changes of every page. Cmd or Ctrl with Return makes a new line in a block.
- The dashboard shows the days that are left of your trial.
- For developers: the API and the MCP server read and write notes, and the account limits say the plan of the account and the state of its trial. See [the API](/api).

### Improved

- When a payment fails, the dashboard shows **Fix payment**, which opens the page where you change your card.
- A website scan creates notes for the AI Support Agent. It no longer writes docs pages. Every account can scan a public website.
- The pricing page shows the plans side by side. See [Pricing](https://app.revdoku.com/pricing).

Your portal gets the changes of Edit and suggest at its next publish.

## 1.0.753 — 2026-12-15

### Added

- Every new account starts with a 30-day free trial, without a card. See [Pricing](https://app.revdoku.com/pricing).
- Every portal with Ask has a support page at `/support/`: Ask as a page of its own, for a link in an email or on your website.
- In **Edit and suggest**, **Show changes** marks what you changed: removed words are struck out, and new words are highlighted.
- The Ask widget on your website can show a short greeting above its button. The code in **Settings → Widget** has it.

### Improved

- Plans changed: the Free plan is no longer offered. An account that was on it moves to the 30-day trial. See [Pricing](https://app.revdoku.com/pricing).
- In Ask, a visitor who asks for a demo, a call or sales gets **Contact us** at once.
- In Ask, the note that AI answers may contain mistakes is on the **AI** tag of an answer, not in the answer.

Your portal gets the support page and the changes of Ask at its next publish.

## 1.0.752 — 2026-12-11

### Added

- When you open your site from the dashboard, the site shows a bar with **Edit and suggest**, **Overview** and **Settings**. Only people who can publish the project get the bar. Visitors do not see it.

### Improved

- The email of a new support request is easier to answer from your mail app: the reply address is short, the app shows it as **Reply to Ticket** with the ticket number, and a line at the top marks where to write.
- A reply that you send to a customer shows the earlier messages as a folded quote in Gmail and Apple Mail.
- A project receives email only at its support address, `support@<your site>.revdoku.net`. Addresses that end with `@revdokumail.com` no longer receive.

Your portal gets the bar at its next publish.

## 1.0.751 — 2026-12-10

### Improved

- In Ask, **Contact us** opens a short form in place of the chat input: the visitor's email above the message, sent with one **Send**. After a chat, the message starts with the visitor's question.

### Fixed

- Tip, Note and Warning boxes, cards and accordions on a docs page no longer show an empty band above or below their text.

Your portal gets these changes at its next publish.

## 1.0.749 — 2026-12-10

### Improved

- Each code block on a docs page has a bar above the code with its title or language, **Ask about this code** and **Copy**. The buttons no longer cover the code.

### Fixed

- Steps, tabs and other components in a Markdown page show their indented text as text, not as code.

Your portal gets these changes at its next publish.

## 1.0.748 — 2026-12-10

### Improved

- Connect your AI app through the [MCP server](/mcp) or the [API](/api). The Revdoku command-line tool is retired: **Connect your AI app** offers the setup prompt and the MCP server, and an AI app in a terminal adds the MCP server itself.

## 1.0.747 — 2026-12-09

### Improved

- In Ask, the email field is easier to find when a visitor asks for a person: it is highlighted, an arrow points to it, and its button says **Send**. A chat in the middle of the page is only as tall as its content.
- **Connect your AI app** copies a short setup prompt at once. You sign in from your AI app.
- The Pricing page shows the monthly prices first.

Your portal gets the Ask changes at its next publish.

## 1.0.746 — 2026-12-09

### Added

- Protect a site with a password. Turn on **Protect with password** in **Settings** → **General**, then republish: visitors and AI agents need the password, and the files of the site move to private storage. It needs a paid plan. See [Protect a site with a password](/docs-sites#protect-a-site-with-a-password).
- A version menu for docs that list their versions in `docs.json` (`navigation.versions`). The search and Ask answer from the version of the page.
- On a page that syncs from GitHub, **Edit** gives you a prompt for your AI app, or asks you to connect one.

### Improved

- New plans and prices: every paid plan is monthly or annual, and the plans include more members and AI app connections. See [Pricing](https://app.revdoku.com/pricing).
- The search box of every site searches the full text of its pages.
- In Ask, **Contact us** asks for your email in the chat box.

Your portal gets the changes of its pages at its next publish.

## 1.0.743 — 2026-12-08

### Added

- Answer a ticket from your mail app. Reply to the email of a new request, and write above the quoted message: your reply goes to the customer from your support address, and the ticket becomes pending. It needs a paid plan.
- **Settings** → **Support email** has **Reply to tickets by email**. Choose whether such a reply is sent to the customer or added to the ticket as an internal note.

## 1.0.741 — 2026-12-08

### Improved

- An agency reads the analytics of its account and its client accounts together. On **Analytics** of all projects, choose **Your account and clients**: the table has one row for each account, which opens to its projects.
- Every column of that table sorts, also on a phone.

### Fixed

- **Notify search engines of changes** sends the pages of a publish. In 1.0.740 the notifications were not sent.

## 1.0.740 — 2026-12-08

### Added

- Publish a MkDocs or a Docusaurus repository as it is. Revdoku reads its config, its navigation and its Markdown syntax, and the pages keep their addresses. See [What Revdoku publishes](/docs-sites#what-revdoku-publishes).
- Tell search engines about your changes. After each publish, Revdoku notifies Bing and other search engines of new, changed and removed pages. Find **Notify search engines of changes** in **Settings** → **Misc**. It needs a paid plan.

### Improved

- A portal is a docs site: Revdoku publishes Markdown and MDX pages with their images and files. It no longer publishes the HTML pages, scripts and style sheets of a repository. See [Files that sync and publish](/docs-sites#files-that-sync-and-publish).
- The sitemap of a portal gives each page the date of its last change.
- A relative link in a page starts at the folder of its file, as on GitHub, and a link to the file of another page opens that page. See [Links in a page](/docs-sites#links-in-a-page).
- **Support** in the last row of each page opens the same form, address or link as the **Support** button of the header.
- The links for AI agents in the last row of each page start with `llms.txt`.
- **Settings** → **Contact form** takes a link to a page on GitHub, such as your Discussions or Issues. A link to another website needs a paid plan.
- The API, MCP and the CLI change the search engine setting too. See [Change the site settings](/api-reference/publications#change-the-site-settings).

Your portal gets the changes of its pages at its next publish.

## 1.0.739 — 2026-12-07

### Improved

- The setup of a new portal copies the README of a public GitHub repository as it is, with the pages that it links. No AI rewrites them.
- An AI app or your code starts the same copy. See [Docs from a public GitHub repository](/api#copy-a-public-github-repository).
- To use another custom domain, remove the current one first in **Settings** → **Domain**. The dashboard asks you to type the domain.
- The Revdoku docs are at [support.revdoku.com](/). Links to `docs.revdoku.com` still open them.

## 1.0.737 — 2026-12-05

### Added

- Subscribe to a paid plan on the Pricing page before you have an account: create the account, and the payment opens next.

### Improved

- Plans changed: Standard and Agency include more websites, members and AI app connections. See [Pricing](https://app.revdoku.com/pricing).
- A change in Analytics compares completed days only, so a week in progress compares the same weekdays as the week before. Dates show in the time zone of your account. See [Analytics](/analytics).
- The Overview of a project lists **Support Tickets** first, with the open tickets at the top, then **Chats** and **Searches**.
- Ask links the pages that it used in the words of its answer, and **Previous chat** brings back the chat before **New chat**. When Ask is not available, it offers a way to a person. Your portal gets these changes at its next publish.
- The Ask widget shows the outline of its panel at once while it loads.
- A pause of incoming email in **Settings** → **Support email** stops only email: the contact form and the widget of your portal still open tickets.
- The analytics of the API give both sides of each change. See [Site analytics](/api#site-analytics).

## 1.0.736 — 2026-12-04

### Improved

- Hand off a client account to your client in one step. **Hand off account…** makes a person of the client the owner and removes your agency from the account. The account keeps its GitHub repositories and publishes as before.
- Find **Hide this site from search engines** and **Show Revdoku badge** on the page **Settings** → **Misc**. **Settings** → **General** has the name of the portal and **Unpublish site…**.

## 1.0.734 — 2026-12-04

### Improved

- An AI app that is connected to your agency account builds a portal in a client account: it creates the client account and the project, connects a repository of a GitHub account that the agency connected, and publishes. The connection needs access to your client accounts. See [Client accounts](/api#client-accounts).
- An error about a GitHub account that is not connected, or about client accounts, says what to do next.

## 1.0.733 — 2026-12-03

### Added

- Turn the email inbox of a project on or off in **Settings** → **Support email**. The page has a switch each for incoming emails, replies and forwarded emails. The contact form and the widget of your portal still open tickets while the email inbox is off.
- Create docs pages from the README of a public GitHub repository in the setup of a new portal, without a connection to GitHub.

### Improved

- Plans changed: the built-in support mailbox is part of the paid plans. On the Free plan, a request starts on your portal or widget, and **Send** opens your own email app with the reply. See [Pricing](https://app.revdoku.com/pricing).
- Set up a new portal faster: enter a GitHub repository or your website in one field, and see each docs page when Revdoku creates it.
- See the state of a site that is not live in one line above the project, on every view.
- Find **Docs** before **Support** in the sidebar.
- Every date range starts on **This Week**, and the Analytics pages show their tables also when a range has no data.
- **Contact support** opens the support widget in the dashboard and on the sign-up, sign-in and Pricing pages. **Settings** → **Widget** gives a link that opens the widget on **Contact us** on your own website. See [Widget](/widget).
- A docs page that a website scan creates gets a short file name.
- The AI junk filter is off for a new account. Turn it on in **Settings** → **Tickets**. Existing accounts keep their setting.
- The email of several new support requests is shorter, and each request opens its ticket.
- The Pricing page shows the Free plan as six lines with their details. See [Pricing](https://app.revdoku.com/pricing).

## 1.0.732 — 2026-12-02

### Improved

- **Connect via API** shows one HTTP request and the instructions for your coding assistant. Developers call the REST API with plain HTTP requests: Revdoku has no SDK to install. See [API](/api).
- **Logs** name the steps of your tickets in plain words: **Generated reply**, **Changed automatic drafts** and **Cleared saved AI answers**.

## 1.0.731 — 2026-12-01

### Added

- Connect your own domain with a guided setup: choose the address, add the records in the words of your DNS provider, and see the domain go live. See [Connect your own domain](/guides/custom-domain).

### Improved

- A portal with only one page publishes as a docs site.
- Emails are simpler: a new support request, a published site, and the daily and weekly recaps show less and start with what needs you.
- In Support, **Generate reply** is a button with its name, the draft is the text of the reply box, and a ticket says why when it has no draft or no reply box.
- The captcha of Ask for your own domain is **Captcha for your domain** in **Settings** → **Domain**. See [Captcha on your own domain](/guides/chat-security-check).
- The link attribute that opens the Ask panel on your website has a new name. See [Widget](/widget).
- All your projects show in one simple list.
- **Docs** previews Markdown, text, images and HTML. Other files download.
- Every portal is public. Password and email-code access to a site are removed.
- A project receives support email at its built-in address. Own email domains, extra addresses and the list of allowed senders are removed.
- The copy of a project and its move to another account are removed.
- The API, the MCP server and the CLI are simpler, with fewer operations and options. Reconnect or restart your AI app so that it loads the new tool list. See [API](/api) and [MCP](/mcp).

## 1.0.729 — 2026-11-28

### Added

- Review your docs site in place. Open **Edit** next to **Republish**, change any text on the page or select text and add a comment, then use **Copy as prompt** and paste it into your AI app to apply the changes. A preview opens in the same way, and you can copy the link for other people.

## 1.0.726 — 2026-11-28

### Added

- Set the character of the AI answers in Ask: the tone of the AI Support Agent on your site. Open it from the first step in **Settings** → **Search & Ask**.
- Select chats in **Analytics** → **Ask** and copy them as Markdown for an AI app.

### Improved

- **Settings** → **Search & Ask** has three tabs: **Workflow**, **Ask panel layout** and **Starter questions**. The workflow is one short card with two steps.
- **Settings** → **Contact form** says what a visitor sees when they ask for a person, with a preview.
- **Settings** → **Navigation** has one switch: the links of your docs.json, or your own links.
- **Settings** → **Email** is now **Support email**. Notifications, Webhooks and Logs are under **Activity** in the sidebar.
- A support instruction is a title and a text, and every draft reads all of them. Each instruction shows who created it and who changed it last.
- A greeting or a thanks in Ask gets a short reply at once.
- When Ask cannot answer with AI, a visitor can reach a person at once.

## 1.0.716 — 2026-11-27

### Added

- Create starter Help Center articles from a GitHub repository that has no docs folder.

### Improved

- Set up a portal in the same steps from your website or from a GitHub repository. Enter either address in the first step. See [Set up your support portal](/get-started).

## 1.0.714 — 2026-11-26

### Improved

- When you unpublish a site, the dashboard says **Unpublishing…** until the site is offline, then tells you.
- Visitors of a site that is offline see one short, quiet page.

## 1.0.713 — 2026-11-26

### Added

- Give your portal an icon: a website scan takes it from your website, and **Settings** → **Appearance** uploads or removes it. The site shows it after the next publish.
- Update a scanned article from its page on your website in the article editor, and compare your changes with the saved text with **View diff**.
- Developers: write articles and private notes with their own operations, find a ticket by its number or its requester, list the previews of each branch, read analytics for a range of days, and get an event when your team changes the status of a ticket. See the [API guide](/api).

### Improved

- A website scan writes articles on new topics only, and never turns a legal page into an article.
- The project switcher and the project row say when a site is not live, for example **Not published** or **Publish failed**.
- On a portal, the help articles are named **Articles**, and a line break inside a paragraph no longer starts a new line.
- Developers: the knowledge base is no longer written through the file operations. Use the articles operations and version 9 of the TypeScript and Python SDKs, and reconnect or restart your MCP client to load the new tools.

## 1.0.709 — 2026-11-25

### Improved

- Use one layout for the whole portal: the layout of **Settings** → **Appearance** now applies to the main page, the list of articles and the support page too. A portal gets the change at its next publish.
- See your docs by group on the main page of a portal: each group is a card with its first pages.
- Go back with the row of links above a page: it starts with **Home**, and the group in it opens the first page of the group.

## 1.0.707 — 2026-11-25

### Improved

- Plans changed: your own domain for a portal, an email inbox for support requests and support tickets from forwarded emails are part of the paid plans. On the Free plan, a request starts on your portal or widget, and email continues it. See [Pricing](https://app.revdoku.com/pricing).
- Send more replies each month. A sent reply uses credits. See [Pricing](https://app.revdoku.com/pricing).
- Developers: the answer of a reply to a ticket names the credits that it used. See the [API guide](/api#reply-to-a-ticket).

## 1.0.705 — 2026-11-25

### Added

- Developers: an AI app or a script can build and run a portal without the dashboard. It connects a GitHub repository with the docs folder that Revdoku finds, changes the site settings, publishes the site, and answers tickets with a draft from the AI reply drafter. See [Build a portal with an AI app](/coding-agents#build-a-docs-website-with-an-ai-app).

### Improved

- The Pricing page has a new layout, and the Business plan is now named **Agency**. See [Pricing](https://app.revdoku.com/pricing).
- Developers: the API, the MCP server and the CLI use the same names and the same response shapes, so one client reads all three. Some fields have new names: use version 7 of the TypeScript and Python SDKs. See the [API guide](/api#requests-and-responses).

## 1.0.703 — 2026-11-24

### Improved

- Settings has three pages for support: **Contact form** (how a visitor reaches a person), **Email** (the support address) and **Tickets** (what happens to a new ticket).
- Settings → **Navigation** has **Header** and **Footer** tabs, each with a preview of that part of your site. Drag a link to move it, or copy the links from your GitHub repository.
- The AI reply drafter writes a draft when you select **Generate reply** in a ticket. Plans with automatic drafts have a switch for them in Settings → **Tickets**.
- The built-in AI steps are named **AI junk filter** and **AI reply drafter**.
- Plans and credits changed. See [Pricing](https://app.revdoku.com/pricing).
- Developers: the answer of a reply to a ticket always has the account's credits. See the [API guide](/api#reply-to-a-ticket).

## 1.0.702 — 2026-11-24

### Improved

- The Revdoku docs are at [docs.revdoku.com](/). Links in the dashboard and the CLI open them there.
- Developers: the API guide and the examples show the support address that every project gets, `support@<project name>.revdoku.net`. See the [API guide](/api).

### Fixed

- The **Ask** button of the dashboard opens the help panel again.

## 1.0.700 — 2026-11-24

### Improved

- **Search & Ask** in Settings shows how a visitor gets help as steps. Choose the way to a person in Step 2, and see where the visitor ends.
- Choose where Ask opens on your site with picture cards.
- Settings → **Support** shows what happens to a new request on one page.
- A notification about a site links the site.
- Tickets uses more of the width of the screen.
- Settings → **General** says when a site has no articles yet, and links the address of the articles when it has them.
- The page list of a docs site no longer shows the main page and the support page. The header links them.

## 1.0.699 — 2026-11-24

### Improved

- An article of the Help Center opens in the page, with the sidebar beside it. The browser's Back returns to the list, and unsaved text is never lost without a question.
- Move an article between Articles and Private notes with one link in the editor.
- The header shows your credits when the balance is low.
- A site without articles shows the home page of its docs at its main page, also when it has a contact form.

## 1.0.698 — 2026-11-23

### Improved

- A site that has only docs shows the home page of its docs at its main page.
- The main page, the list of articles and the support page of a site are one centered column in every layout.
- Replies that the support agent drafts link the published pages of your docs.
- The first Publish of a site shows its address and asks only for the layout.

## 1.0.696 — 2026-11-23

### Improved

- A bucket is now named a **project**, in the dashboard, in emails and for developers. A site is the published website of a project. See [What is a project](/what-is-a-project).
- Developers: the API, MCP, the CLI and the SDKs use the project names, and IDs changed. Update your clients; see the [API guide](/api).
- One switcher at the top of the sidebar opens your projects. Agencies open their client accounts there too.
- Settings has a **Navigation** page for the header and footer links, and **Appearance** has the primary color of the site. The Ask panel settings are on **Search & Ask**.
- The traffic chart shows the period before as a dashed line for each audience.

## 1.0.695 — 2026-11-23

### Added

- API playground: each endpoint of your API reference has **Try it**. Visitors send a real request from the page and see the answer and a code sample. It replaces the API console page. See [Docs sites](/docs-sites).
- Developers can call the Revdoku API from a web page with an API key. See the [API guide](/api).

## 1.0.694 — 2026-11-23

### Improved

- Every site has a main page that links its docs, its articles and its support page. The pages of your repository are now under `/docs/`. A site gets the new addresses at its next publish. See [Docs sites](/docs-sites#site-addresses).

## 1.0.693 — 2026-11-23

### Added

- Ask about this code: on a site with Ask, each code block opens Ask with a question about that code.
- The header of a site links its sections: Docs, your articles and Support.

### Improved

- The support page shows pages that may help while a visitor types a message.
- Copy page is beside the title of a page, and page feedback has **Yes** and **No** buttons.
- The setup of a new site starts with its name and its subdomain.

## 1.0.692 — 2026-11-22

### Added

- Support page: a site that has a way to reach a person has a page at `/support/` with the contact form, your email address or a link to your own support page.
- Edit the header links, the header button and the footer columns of your site in Settings.

## 1.0.690 — 2026-11-21

### Added

- Announcement: show one line at the top of every page of your site. Set it in Settings → Appearance. The [pricing page](https://app.revdoku.com/pricing) lists the plans that include it.

### Improved

- The ticket list shows the requester, the subject and the start of the newest message in one row, and a new request shows without a refresh.

### Fixed

- The contact form stays in view when the keyboard of a phone opens.

## 1.0.688 — 2026-11-21

### Added

- Developers can set how visitors reach a person when they publish a site, and read it back. See the [API guide](/api).

## 1.0.687 — 2026-11-21

### Added

- Send visitors who want a person to your own support page, for example your GitHub Discussions, in place of the contact form. Choose **Link to your support page** in Settings → Search & Ask.

## 1.0.686 — 2026-11-21

### Improved

- An Articles page without an article shows your docs from GitHub, with the repository and the folder they come from. Without a repository, connect GitHub from there.

## 1.0.685 — 2026-11-21

### Improved

- The sidebar of a site has new names: **Tickets** (was Support) and **Help Center** (was Files), with **Articles**, **Private notes** and **GitHub docs**.

## 1.0.684 — 2026-11-20

### Improved

- Replies keep their request also when the subject changes.

## 1.0.683 — 2026-11-20

### Improved

- Sites are now at `<name>.revdoku.net`. Publish a site again to move it to the new address.
- Each site has its own support address, `support@<name>.revdoku.net`. Earlier support addresses keep receiving.

## 1.0.680 — 2026-11-19

### Added

- Name the requester of a support request with the pencil on the name in the Requester block. The name shows in the list, the request and your replies.
- Analytics → **Feedback** shows "Was this page helpful?" by page, with the comments. Analytics → **Errors** lists every missing page (404) of the range, sortable, with a CSV download.
- Settings → **Widget** holds the Ask widget for your other websites, and Settings → **Search & Ask** the way visitors get help.
- Copy a prompt for your AI app that sets the icon or the starter questions of your site, in Settings → Appearance.
- Settings → Support starts with an Overview of how requests reach your team, then the Workflow.

### Improved

- Support fills the page and comes second in the sidebar.
- In a request, Send comes first, then **Generate reply**. While the AI writes a draft, a highlighted line above the reply box says so.
- Filter requests by Open, Pending, Solved or All from the top row, and see all requests from a requester's address with one click.
- Analytics → Pages is one table of every page, with a filter for HTML or Markdown pages.
- Analytics → Ask is a table: sort by its headers, and narrow it with one Filter menu.
- Settings → General is shorter: the name and the knowledge base address are one line each, and the website address is on Domain.
- Publish and Republish stand out in the primary color.
- A file that the GitHub sync updated says so.

### Fixed

- The knowledge base folders open empty before their first article, with New article.
- The missing pages (404) of a range are all listed, not only the top 10.

## 1.0.679 — 2026-11-19

### Added

- Name the AI Support Agent of your site in Settings → Ask. Visitors see the name with an **AI** tag above every answer. Without a name it is the site's name and "Support".
- Choose how visitors open Ask: the bar at the bottom of the page, or a floating button at the right or the left.

### Improved

- Reach a person faster: Contact us opens the request form at once, with the email and the message only, and the form stays open when you move to another page.
- Ask with one Return in the search dialog, also while the results are still loading.
- On a phone, a tap on the bar opens the search first; Return asks the question.
- The Ask widget on your website shows the matching pages above its bar as a visitor types, and only Enter opens the panel.
- Move the answer dialog to the corner of the page with one button.

### Fixed

- An answer that comes only from an unpublished article no longer lists unrelated pages as its sources.
- Write several knowledge base files in a row.

## 1.0.678 — 2026-11-18

### Added

- Write a knowledge base in Revdoku: public help articles that are published with your site, and private notes for your support team. See [Knowledge base](/knowledge-base).
- Keep a public article off your site and still let the AI on your site answer from it, with **Do not publish**.
- Add an internal note to a support ticket. It is never sent to the requester.
- See on a support ticket which articles and notes a drafted reply used.
- Write, move, restore and delete knowledge base articles with the API, MCP and the CLI. See the [Files reference](/api-reference/files).

### Improved

- Find the copy of your GitHub repository in the folder `_repo/` of a site's files. File paths in the API, MCP and the CLI now start with `_repo/`.
- Read the name of your site at the start of email subjects.
- Filter tickets by the pending status, and list the files of one folder, in the CLI.

## 1.0.676 — 2026-11-17

### Added

- Mark a support ticket as pending while you wait for the requester. A reply makes the ticket pending, and a new message from the requester opens it again.
- Set the number of the next support request in Email Settings.

### Improved

- Change your docs on GitHub: a site's files are a read-only copy of its repository, and each push updates the site.
- Connect GitHub with read-only access. Revdoku never changes your repository.
- Choose your GitHub repository first when you create a site.
- Browse docs sites in a new layout, ask from a floating panel, and get answers in the search dialog.
- Let visitors reach your team with Contact us in the Ask panel, also when they ask for a call or a demo.
- Read a support request in a clearer view, with the requester and their other requests beside the conversation.
- Get the daily recap as a short checklist: open tickets, questions without an answer and searches that found nothing.
- See the subject of a request first in support notification emails.
- Read a site's files through the API, MCP server, CLI and SDKs. They no longer upload or change files. See [Files](/api#files).

## 1.0.668 — 2026-11-15

### Added

- Choose in Settings → Ask whether visitors reach a person through a message form or an email link.

### Fixed

- Publish a docs site from GitHub again.

## 1.0.656 — 2026-11-13

### Fixed

- Receive email at a bucket's support address again.
- Keep an unsent reply in view when you open another message of the same ticket.
- Show an error when a new bucket name cannot be saved.

## 1.0.655 — 2026-11-13

### Added

- Show the Analytics tables as numbers, as shares or as both. Sort a table with a click on a column, and open more rows when you need them.
- See the countries of AI agents and bots next to the countries of humans. The analytics API has them too. See [Site analytics](/api#site-analytics).
- Ask for a draft reply to a support ticket with one button.
- Filter the Ask conversations by ticket status.

### Improved

- Read your traffic as one chart on the Overview and in Analytics, with a line for each day and the period before as a dashed line.
- Compare AI agents, humans and bots in every Analytics table: one bar and one column for each. Turn an audience on or off with its button next to the date range.
- See what needs you on the Overview: open tickets, unanswered questions and searches without results.
- Work on support tickets as in an email app: one list of tickets, and a ticket opens with its messages and its draft at the top.
- Change a bucket's name in Settings, and unpublish a site from a link there.
- Email Settings is one short page.

### Fixed

- The Settings list stays complete on a bucket's Logs, Notifications and Webhooks.

## 1.0.654 — 2026-11-13

### Added

- Filter every Analytics page by audience: AI agents, humans and bots. The checkboxes on the numbers show or hide an audience in the chart and in the lists.
- See which pages AI agents read as Markdown, which pages AI apps load for a person and which pages bots request, on the new Pages page of Analytics.
- See the change against the period before next to every number and every row of Analytics.
- See your credits in the account menu. The Logs show what each reply, AI label and agent run spent, and the credits used in a range.
- Read the credits of a reply or a publish in the API answer, and the balance in the account limits. The analytics API answers each number with its previous value and its trend. See [Site analytics](/api#site-analytics).

### Improved

- Find your way around a bucket with the sidebar: Overview, Analytics, Support, Files and Settings. The Overview shows the traffic, the open tickets, the latest chats and the previews. Analytics has the pages Pages, Sources, Search and Ask.
- Read the Ask conversations as a table with one filter. A conversation shows only the states that mean something.
- Rename a bucket with a click on its name.
- Make a preview of a branch when you need one, from the Overview or the API. A push to a branch no longer builds a preview by itself.

## 1.0.652 — 2026-11-12

### Added

- Get an email as soon as a visitor leaves a message or emails your support address.
- Get a daily recap of your docs site: the questions without an answer, the searches without results and the feedback comments.
- Choose your emails in Account Settings → Notifications: New support requests, Daily recap and Weekly recap.
- See page feedback comments in Support → AI chats.

### Improved

- Get the weekly recap while you have a live site. It now shows AI agents, Ask, support requests, searches and feedback.
- See the page where a visitor asked a question or left a message.
- Start a new account with the built-in AI filter on. Administrators can turn it off in the Agents view of a bucket.

## 1.0.651 — 2026-11-12

### Added

- Choose the layout of a docs site on the new Appearance page.
- See what the search of a docs site covers on the new Search page.
- Set up Ask on its own page: turn the AI Support Agent and the Human Support Agent on or off, and choose when visitors can leave a message. The page shows the chats, questions and answers of the last 30 days.
- Filter the chats of a site: All, Answered, Unanswered, Not helpful and Open.
- See the country of a visitor who asked a question without leaving a message.
- Add the security check for Ask on a custom domain with the new guide: [Security check for Ask](/guides/chat-security-check).

### Improved

- Save a layout or an Ask change without publishing the site again. The page says when to republish.
- Find the address, the badge, search engines and Unpublish on a shorter Settings page. Auto-publish and Edits in Revdoku are on the GitHub page.
- See all DNS records of a custom domain at once during setup. A live domain keeps them in one closed row.
- See your custom domain in the site link of the bucket row as soon as it is live.
- Give a visitor who marks an answer as not helpful the message form with the question already in it.
- See in each chat how long ago it started, its state, links to the pages on your site, and formatted answers.
- Find Ask AI under its new name, Ask, in the dashboard, on docs sites and on the pricing page.

### Fixed

- Show a republish note on the Domain page after a custom domain goes live, so that the links of the site use the new domain.

## 1.0.650 — 2026-11-11

### Added

- Read every page of a site's Analytics from the API and MCP, including what your docs do not answer, so that an AI agent can update the docs. See the [API guide](/api).

### Improved

- Open the Analytics of a site as pages in the sidebar: Overview, AI agents, Humans, Pages, Search and Ask AI. A list without data is not shown.
- Open the conversations of visitors from their numbers in the traffic widget.
- Find AI chats right after Inbox in Support.

### Fixed

- Open Analytics, not Logs, from a link to the Analytics of a site.

## 1.0.649 — 2026-11-11

### Added

- Read each AI chat of your docs site as a support ticket with its own number in the new AI chats folder of Support. Solve or reopen it there.
- Find a message that a visitor leaves after an AI chat in the ticket of that chat, with the questions, the answers and your reply.

## 1.0.648 — 2026-11-11

### Added

- See the search history of your docs site in Analytics: each search, and whether the visitor opened a page, found nothing or opened no page.
- See the activity of AI agents on your docs site in Analytics: each search with its number of results, and each page that an agent read through the site's MCP server.
- Read a site's analytics from the API and MCP. See the [API guide](/api).

### Improved

- Switch buckets from the top of the sidebar, and see the site address in bucket lists.
- Compare AI agents, humans and bots in one chart of the traffic widget, with the period before.
- See critical notifications as a dialog.
- Count a search that a visitor sends as a question as an AI chat, not as a search.

## 1.0.647 — 2026-11-11

### Added

- Create a bucket that starts with a docs site from the API, MCP and the CLI. See the [API guide](/api).
- Start from a new template for the docs of a web, mobile or desktop app.
- Describe your product when you start, and the docs site begins with its name and a short summary.
- Give search engines and link previews the address, title and description of each docs page.

### Improved

- Rate an answer on a docs site with Yes or No, open its sources from one line, and get a clearer answer when the docs do not cover a question.
- Ask questions on a docs site with fewer interruptions while you move between pages.
- Read docs pages with a header that lines up with the page list on wide screens, and a clearer Pages menu on phones.
- Help search engines find every page of a site of uploaded HTML pages.
- Hide a site from search engines with a new switch in its settings. Previews are always hidden from search engines.
- Follow the API and MCP guides in the order of a first integration: see the [API guide](/api) and the [MCP guide](/mcp).

## 1.0.646 — 2026-11-11

### Added

- Start a docs site from a template: name it, and it is live in one step. Then connect your AI app to change the pages, or connect a GitHub repository later.
- Connect a GitHub repository to a bucket that already has files, in the dashboard or from the API, MCP and the CLI. The site and its address stay, and you confirm first what happens to the files.

### Improved

- Publish a bucket's files without a GitHub repository. See https://app.revdoku.com/pricing.
- Change files with your AI app or through GitHub. The file viewer shows Edit with AI in place of the editor.
- See an AI answer on a docs site write itself out like a chat reply, with its sources after it.
- See that your question is being answered from the moment you send it on a docs site, also with reduced motion on your device.
- Use the full width of the page for the site overview and its Analytics, with AI agents and people in the traffic widget.

### Fixed

- Match a redirect rule of a site with and without the trailing slash of its path.
- Finish a GitHub sync that adds and removes files at the same time.

## 1.0.645 — 2026-11-10

### Improved

- Connect a GitHub repository with less setup: Revdoku finds the folder that holds your docs and names its format before the first sync. You can change the folder and the branch.
- See and change the address of your site when you connect GitHub. You can add your own domain later.
- Choose when a newly connected repository is published.
- Read and answer support tickets, follow ticket events and preview a branch of a connected repository from the CLI.

## 1.0.644 — 2026-11-10

### Added

- Preview a branch of your GitHub repository from the API and MCP. See the [API guide](/api).

### Improved

- See your site right after you connect GitHub: Import and sync publishes the site after the first sync. Uncheck "Publish the site after the first sync" to publish later.

## 1.0.643 — 2026-11-10

### Improved

- Keep the AI conversations of visitors and their feedback comments as long as your site's analytics.
- Send only replies from a bucket: each reply answers a received message and goes to the person who sent it. AI agents reply to the sender too, and their Email members action is gone.
- Choose Send at once or Review first in the Replies tab of Email Settings. The Send only to tab is gone.
- Read and answer support requests as tickets from the API and MCP: a ticket is one conversation that came by email, as a message left on your docs site or as page feedback. Get ticket events for every channel from one webhook and one live subscription per bucket: see the [API guide](/api).
- Use clearer names in the API for sign-in, GitHub, uploads and a bucket's email: see the [API reference](/api-reference). Change a bucket's address, aliases, allowed senders and email domains in the dashboard, not through the API.
- Use credits to publish and preview sites and for AI answers on docs sites. See https://app.revdoku.com/pricing.
- See a clear error when an account has too few credits to publish or preview, with an upgrade link for people who manage billing. A GitHub push that could not publish shows "Publishing paused: not enough credits" on the Site page, and the site keeps its version.
- Name a new bucket with the address of its first site, so that the bucket, its site and its email have one name.
- Change the docs layout of a live site, and turn the questions of visitors on or off, on its Settings page.

## 1.0.642 — 2026-11-10

### Improved

- Build a 24-hour preview of any branch of your GitHub repository from New preview on the site's Previews page.
- Publish a new, public site from a shorter dialog, and republish a site in one click. Choose a docs layout from a dropdown with a small preview, also on the site's Settings page.
- Read what visitors were looking for when a docs page did not help them. Their comment arrives in Support, without an AI answer, and the site's Analytics lists it with its page.
- See the site's address at the top right of every bucket page, next to the page's own actions.
- Reply to support requests from Support, which has no Compose button and no Drafts folder. A draft that waits for your approval is in its conversation, and links to the Drafts folder open the draft.
- Open Email Settings from the gear button at the top right of Support.
- Reach the visitors of your docs sites with Leave a message, and email your reply to them at once. The website chat button for other websites and its Email Settings tab are gone.
- Open public sites faster.
- Get analytics for every site without a switch in its settings. Choose Last 12 Months, and see more of the referrers, bots and AI agents that reach your sites.
- Compare this week with last week at the top of Manage buckets, for all your sites, and at the top of a Site page, for one site. Click the comparison of a site to open its Analytics.
- Read the transcript of every AI conversation of a visitor in the site's Analytics, answered or not. Show only the conversations that got no answer, and open the support ticket of a visitor who left a message.

### Fixed

- See every site setting on the Settings page again, including the Revdoku badge and the GitHub options.
- Get AI answers on docs sites to short questions and to questions with typos.

## 1.0.641 — 2026-11-10

### Improved

- Choose a bucket's GitHub repository from a dropdown with a search field. The branch and the folder sit in one row with Import and sync.
- See a connected repository and the progress of its sync in one short block on the GitHub page.
- Choose how edits made in Revdoku reach GitHub on the site's Settings page, next to Auto-publish GitHub updates.

## 1.0.640 — 2026-11-09

### Added

- Connect a GitHub repository to a bucket from the API, the SDKs, the CLI and MCP, so that your AI agent can set up GitHub for you. The agent gives you a link to add a GitHub account, and you approve it on GitHub: see the [API guide](/api).
- See how many searches visitors made in your site's search box in the site's Analytics.
- See the request number at the end of each reply's subject, so that the answers stay in the same request.
- Search or ask from a small bar at the bottom of every docs page. It shows the matching pages as you type, and asks the AI only when you choose to ask.
- Rate an AI answer on a docs site with Helpful or Not helpful. The site's Analytics shows the vote next to the question.

### Improved

- Give a bucket one name for its site and its email, with no random characters. When you change a site's address, the bucket's built-in email address follows it, and the earlier address keeps receiving.
- Use your account's earlier names again: the name of a deleted bucket, an earlier site address or a removed alias.
- Set up GitHub on one page: your GitHub accounts first, each with its own Connect button and Manage access, then the repositories with a search field, then Import and sync. Every connection starts from the repository, and one Refresh button updates the accounts and their repositories.
- Open a docs site's search from the icon in the header, with Cmd+K or Ctrl+K, or with /. Each result shows its section, page and group.
- Read AI answers on a docs site as a chat that stays while you move between pages, with code blocks, lists and links to the pages that they cite. Copy an answer, ask again, or open a matching page while you type a question.
- Copy a docs page, or open it in an AI app, from one button next to the page title. Each menu item says what it does.
- Switch a docs site's language from the menu next to the logo, and its theme from the top right of the header. See the section that you read in On this page, the page's group above its title, and the method of each API endpoint page in the page list.
- See exact counts of people's views, bot requests, AI agent requests and searches in a site's Analytics, with lists that add up to them. See today's visitors so far.
- Open Buckets, Activity and Settings from the sidebar of Manage buckets and Account Settings, and read each bucket's name in the Grid view. Lists, Logs and error messages say bucket, not mailbox.

### Fixed

- Receive messages and send replies while the bucket's site publishes.

## 1.0.639 — 2026-11-09

### Added

- Ask readers "Was this page helpful?" at the end of every docs page. A reader who answers No can say what they were looking for and get an AI answer.

### Improved

- See notifications named by what needs you: "Draft of reply awaiting approval" and "Needs a reply". A message left on a docs site arrives as "Question: …".
- See a shorter line at the end of emails sent from the Free plan: "Sent with Revdoku".
- Pick the date range of a site's analytics from one dropdown.
- See the totals of all your buckets at the top of the Buckets page.
- Open a bucket's Logs, Notifications and Webhooks under Activity in the bucket's sidebar, and go back to its site, support or files from there.
- Create a bucket from New bucket at the bottom of the sidebar.

## 1.0.638 — 2026-11-09

### Added

- Press Cmd+K (Ctrl+K on Windows and Linux) on a docs site to search.
- Ask your search as a question from the last search result of a docs site, also when no page matches.
- Use the header links and button, the footer links and the banner of a Mintlify site on docs sites. Visitors can close the banner.
- Copy a docs page as Markdown, or open it in an AI app, from the page menu.

### Improved

- Leave a message on a docs site with a name, an email address and the message. A person reviews and sends every reply.
- Get an answer to a question about the page that you read on a docs site, such as "what is that?".
- See a docs page's own card components, such as hero cards, as cards.
- See the security check of a docs site right above the question box.
- Find the theme switch of a docs site at the bottom of the page list. A switch back to your system theme makes the site follow the system again.

## 1.0.637 — 2026-11-09

### Improved

- Open any docs page as Markdown. See [Docs sites](/docs-sites).
- See AI agents and bots first in a site's analytics, then people, with one chart of all three per day.
- Find every action in Logs. The Timeline view of Analytics is gone.

### Fixed

- Open a site's analytics from "View analytics" in the weekly report and in notifications.

## 1.0.636 — 2026-11-09

### Improved

- See matching pages as you type in a docs site's search box and in its question box. The search box opens faster on large sites.
- Read a docs site's header on one row on phones. The page no longer zooms in when you tap the search box or the question box.
- Copy code with an icon button. A code block shows its title, and the tabs of a code group show the file names.
- See a docs site's own logo alone in the header, and its dark logo in the dark theme.
- Open a page's Markdown as plain text, with the page title and description at its start.
- See a smaller and lighter Revdoku badge on sites.

### Fixed

- Show the text and code inside Mintlify components such as Steps correctly when they are indented. Code examples that contain code blocks also show correctly.
- Keep braces in their place in highlighted code on docs sites. Show the tabs of a Tabs component above their content.

## 1.0.635 — 2026-11-09

### Fixed

- Get improvements to docs sites on your site at its next publish.

## 1.0.634 — 2026-11-09

### Fixed

- Show no extra API reference on a Mintlify site that names no OpenAPI document. Its links led to missing pages.

## 1.0.632 — 2026-11-08

### Fixed

- Keep a site online while it publishes again.

## 1.0.631 — 2026-11-08

### Improved

- Read docs sites on phones: the list of pages folds behind a Pages button, and the search has its own row.

### Fixed

- Show the Visibility blocks of Mintlify pages to the right readers: content for AI agents appears only in the Markdown of a page, and content for people only on the page.

## 1.0.630 — 2026-11-08

### Improved

- Open the pages of docs sites faster, and publish large docs sites faster.

### Fixed

- Publish docs sites that have their own redirects.

## 1.0.629 — 2026-11-08

### Added

- Add a chat to any website from Email Settings → Website chat. Each message arrives in the bucket's Support, and the replies show in the chat.

### Improved

- Publish more Mintlify repositories as they are: included files, languages with a language menu, tab menus, hidden tabs, redirects and endpoint pages.
- Connect a large GitHub repository faster, and publish large docs sites faster.
- Ask questions on public docs sites with the Ask button, now on by default: turn it off in the Publish dialog. See https://app.revdoku.com/pricing.
- See the Revdoku badge of a site as a line in the page footer, not as a floating icon over the page.
- Turn off the Revdoku badge in the Settings of a site on a paid plan. See https://app.revdoku.com/pricing.
- Use one balance of credits for messages and AI. See https://app.revdoku.com/pricing.
- See the credits that are left, and when they refill, in Account Settings → Subscription.
- Review the emails that apps and AI agents send before they go out. See https://app.revdoku.com/pricing.
- Start a new account with the built-in AI filter off. Administrators turn it on in the Agents view of a bucket.

### Fixed

- Show docs sites with their styles.
- Get AI answers on docs sites.

## 1.0.626 — 2026-11-08

### Improved

- Get AI answers on docs sites also when a question uses other words than your docs. Each answer links the section that it comes from.
- See links to the exact sections of your docs in the support agent's draft replies.

## 1.0.625 — 2026-11-08

### Added

- Start a docs site from the docs template on GitHub: GitHub makes your own copy, then you connect it to a bucket.

### Improved

- Publish large docs sites faster.
- Publish sites from a connected GitHub repository. See https://app.revdoku.com/pricing.
- Read the Website Publishing Policy at https://revdoku.com/website-publishing-policy/. The Terms of Use now cover docs sites.

## 1.0.624 — 2026-11-07

### Improved

- Publish docs sites with many pages.
- See the title and description of each docs page at its top.

### Fixed

- Publish docs sites whose pages are MDX files, and repositories with text files that have no extension.

## 1.0.623 — 2026-11-07

### Improved

- Republish a site faster after a small change.

### Fixed

- Keep automatic publishing of your site going when a file is too large. The file is left out, and the GitHub panel lists it.
- See files stored in Git LFS as skipped in the GitHub panel.

## 1.0.622 — 2026-11-07

### Improved

- Find a site's pages in the sidebar under **Site**: Previews, GitHub, Domain, Access and Settings. They replace the Website settings dialog.
- See your site and its GitHub repository at a glance on the Site page: the address, when it was published and synced, and how many pages and files it has.
- See what needs you in one line on the Site page: a failed sync with **Try again**, or edits that are not on GitHub with **Review**.
- See every 24-hour preview on the **Previews** page, also the previews of your GitHub branches.
- See the commits that Revdoku sends to GitHub as **Verified**.

### Fixed

- Sync GitHub repositories again.
- See no request to connect GitHub or add docs while the first sync of a connected bucket runs.
- Read a clear message when a GitHub sync fails.

## 1.0.621 — 2026-11-06

### Added

- Publish edits to GitHub when they are ready. Edits in a bucket linked to GitHub wait as pending changes: **Publish** commits them to your branch, and **Open pull request** sends them for review.
- Merge Revdoku's pull request from the GitHub panel with **Merge and publish**. While the pull request is open, new edits go to it.
- Choose how edits reach GitHub in **Edits in Revdoku**: Publish manually, Commit at once or Read-only.
- See who reads your docs in the bucket's **Analytics**: AI agents and their requests, bots, countries, what visitors and agents searched, and the questions that visitors asked.
- Let visitors leave a message when the docs do not answer their question. It opens a support ticket, and your reply goes to their email.
- Set the name, address, access and docs layout of a site in one **Publish** dialog.
- Add your own security check for the questions of visitors on a custom domain in Website settings. See [Security check for Ask](/guides/chat-security-check).

### Improved

- See only your GitHub branch on your live docs site: edits that wait for Publish or for review never go live. The changes for a protected branch go through a pull request.
- Ask questions on a docs site in a panel beside the page, with a security check for visitors.
- Give AI agents links to the Markdown of a page and to the site's MCP server on every docs page.
- Find Site, Analytics, Support and Files in the sidebar of a bucket with a site. Compose, the folders and Agents are in Support.
- Name a new bucket when you create it. A bucket without a chosen name takes the name of its first GitHub repository.
- Keep your support email address private: a site never shows it to visitors or AI agents.

### Fixed

- Start a bucket from the docs template again.
- Read a clearer message when a publish fails, and try the publish again.
- Get the email about a failed publish again.

## 1.0.620 — 2026-11-06

### Added

- Add AI agents to any bucket from its Agents view. An agent runs on new email with your instructions and uses the account's credits: it can draft replies, email your team, write files and add labels.

## 1.0.619 — 2026-11-06

### Added

- Answer support email from your docs: the built-in support agent drafts a reply to each support email from the bucket's docs pages, and a person sends it.
- Connect a GitHub repository from the new GitHub tab in Website settings.
- Track support requests as tickets: each conversation in Support has a number. Filter open or solved tickets, and solve or reopen one from the email.
- Let the visitors of public docs sites ask a question with Ask AI: they get an answer from your docs with links to its pages, and can contact support.
- Connect AI agents to the MCP server of a public docs site without sign-in, and search a docs site from code. See [Docs sites](/docs-sites).
- Show the bucket's email address to AI agents from the Site tab, so that they send questions and requests by email.
- Try API requests from the API console of a public docs site.
- See each publish from GitHub on its commit: the Revdoku check shows the build while it runs, then links the published site, or the bucket when publishing failed.
- Preview every branch of a published site: a push to another branch of the connected repository gets a 24-hour preview, linked from its commit on GitHub.

### Improved

- Set up a new account by adding your docs: connect a GitHub repository, upload files or start from the docs template, then publish.
- Read bucket, not mailbox, in the dashboard, notifications and messages, and find the Mailbox tab under its new name, Support. Notifications name a bucket by its title.
- See docs sites first on the pricing page: https://app.revdoku.com/pricing.
- Give AI agents a list of the pages of a docs site by navigation group, each with a summary. Help search engines find every page of a docs site that allows search indexing.
- Search the whole text of the pages from the search box of a docs site.

## 1.0.618 — 2026-11-05

### Added

- Publish a bucket as a website or a docs site. A Mintlify repository works as it is: its navigation, pages with snippets and components, an OpenAPI document and endpoint pages.
- Connect a GitHub repository to a bucket. The bucket's files follow the repository, and each push publishes the site.
- Start a new account by connecting a GitHub repository. Connect GitHub… is the first choice in the Connect menu and in an empty bucket.

## 1.0.616 — 2026-11-05

### Improved

- Work with buckets: a bucket has files, a site, a mailbox and agents. The API, MCP, the CLI and the SDKs use the new name: see the [API guide](/api).

## 1.0.614 — 2026-11-03

### Improved

- Filter Logs by the built-in AI filter, separately from connected apps and people.
- See more action names in Logs, such as Viewed email list and Opened email.

### Fixed

- Improve the reliability of the built-in AI filter.
- See a notice on an email that the built-in AI filter could not check.

## 1.0.613 — 2026-11-03

### Improved

- See Compose, the folders and the labels in the mailbox sidebar in Mail, Files and Agents.
- See the title and the address of each mailbox on two lines in the mailbox switcher.
- See agents as numbered steps, each with a Settings button. Change their order by dragging, with the arrow keys or with Move up and Move down, then select Save order.
- Open the built-in AI filter from the Agents view, like other agents. Account Settings no longer has an AI Agents tab.
- Try an agent on an email in a panel beside its settings. The result shows what the agent would do, or why it skipped the email.
- Find agent settings in the groups When it runs, What it reads, What it does and Instructions.
- Go back one step with Back at the top right of Set up this mailbox.

### Fixed

- Save the new order after you drag an agent down.
- See the full focus outline of form fields in dialogs.

## 1.0.548 — 2026-10-08

### Improved

- Create new accounts in the browser at app.revdoku.com. Signup through the API and MCP is unavailable, and the API documentation, the SDKs and the Skill say so.
- Sign in before an AI app connects to MCP.

## 1.0.547 — 2026-10-08

### Improved

- Connect Claude on the web and on the desktop to your account.
- Open reconnect instructions from Account → Access when a saved Claude connector fails.

### Fixed

- See a sign-in request when an AI app has no valid connection.
- Improve the security of AI app connections.

## 1.0.540 — 2026-10-06

### Improved

- Sign up in fewer steps on the web and through the API. The first mailbox gets its address automatically.
- Read a shorter API guide: see the [API guide](/api).

## 1.0.538 — 2026-10-06

### Improved

- Get a new mailbox address that starts with a readable name. See https://app.revdoku.com/pricing.
- See links to custom-domain or upgrade settings when an email name is unavailable.
- Open archived mailboxes from the bottom of the mailbox sidebar.
- Manage labels without the automatic-source marker.

### Fixed

- Keep account switching available in client accounts, so that people can return to their agency account and its mailboxes.
- Read notification emails more easily: the content lines up with the footer, long addresses wrap on phones, and a deleted mailbox shows its name and deletion time.
- Read error text more easily in dark mode. The dashboard follows your system theme by default and keeps a theme that you chose.
- See subjects across the full width of the message list.
- Keep Select mode in the mailbox directory, and go back to the view that you came from.
- See the test-email link only until a mailbox receives its first email.
- Fix an error when an AI app connects.

## 1.0.535 — 2026-10-05

### Improved

- Identify mailboxes by their email address throughout the dashboard, the API, MCP, the CLI, the SDKs and integrations.
- Open a mailbox by selecting its address in mailbox lists. Use separate controls to copy the address or compose an email.
- Browse notification history in Analytics. Choose Short or Details in logs.
- See connection icons, counts, action reasons and mailbox links in activity logs.
- Open large mailboxes and Analytics faster, with simpler mailbox settings and menus.

## 1.0.519 — 2026-09-30

### Improved

- Create a mailbox with a ready receiving address in one API request, and read your account's limits from the API, the CLI or MCP. See the [API guide](/api).
- Complete API signup in fewer steps.
- Follow reorganized API and developer guides, with examples for JavaScript, TypeScript and Python.

### Fixed

- Hide the GitHub Sync controls while GitHub Sync is unavailable.
- Correct the developer examples, the CLI and MCP so that they match the API.

## 1.0.518 — 2026-09-30

### Added

- Choose a mailbox username in the API, MCP, the CLI and at signup, or get a generated address.
- List the accounts that a connection can use, and delete single emails with their attachments, through the API and agent tools.

### Improved

- Read email through the API without a change to its shared read status.
- Use direct HTTP examples for JavaScript, TypeScript and Python, without a Revdoku SDK.
- Verify your email when you sign up through the API.

### Fixed

- Fix downloads of email attachments through the API.

## 1.0.516 — 2026-09-30

- Read emails, conversations, originals and attachments through the API, MCP and the CLI.
- Use consistent responses and retry guidance in the API, with runnable JavaScript and TypeScript examples.
- Navigate with Mailboxes and Analytics in the header and switch accounts from the sidebar. API connections come first in the Connect menu.
- Find billing and usage in a separate Subscription tab of Account settings.

## 1.0.513 — 2026-09-29

- Install the CLI on its own from GitHub Releases. The skill and plugin installs still work.
- Run JavaScript or TypeScript examples that create a mailbox, read mail, download attachments, upload files and read quotas.

## 1.0.508 — 2026-09-29

- Read in the skill and plugin descriptions what they can do: upload and change files, delete mailboxes and create client accounts, as well as receive email.
- Improve the safety of uploads from the CLI.

## 1.0.507 — 2026-09-28

- Find Revdoku as an email mailbox with shared file storage for people and AI agents.
- Start with examples for summarizing mail, collecting invoices and attachments, and monitoring submission replies.
- Read in the skill and plugin descriptions that email support is incoming only.

## 1.0.506 — 2026-09-28

- Name the path that you upload from the CLI, and check the selection before you upload.
- Confirm a permanent deletion in the CLI after a preview of what it deletes.
- Improve the security of the CLI.
- Fix CLI uploads on macOS. Deletion previews show complete counts.

## 1.0.499 — 2026-09-25

- Filter messages by read status or attachments, and sort newest, oldest, or unread first.
- Choose a mailbox name before you create it. The name stays when you try again after an error.
- Review clearer activity totals and relative email arrival times, with exact timestamps on hover.
- Install the agent skills with their resources in one package.

## 1.0.492 — 2026-09-23

- Store, share, and version files in private cloud mailboxes.
- Use each mailbox as a mailbox for messages and attachments.
- Read decoded message bodies and originals through the CLI, API, or hosted MCP.
- Coordinate authorized agents with account selection, locks, and revision checks.
