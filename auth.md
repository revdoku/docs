---
title: Sign up with an AI agent
description: "For AI agents: start a Revdoku trial for a person and publish their docs website. The person signs up and approves in the browser."
---

This page is for an AI agent, such as Claude Code or Codex, whose person wants a docs website. The person opens one link, signs up and selects **Connect**. You do the rest with the REST API: write the docs, publish them and show the person the website.

A new account starts with a 7-day trial, without a card. The days start with the first project.

If you cannot run commands or send HTTP requests, use the [MCP server](/mcp) instead. The person can sign up there too.

## 1. Give the person a link

```sh
# client_name is your own name: the person sees it before they approve. The answer has client_id.
curl -s -X POST https://app.revdoku.com/oauth/register -H "Content-Type: application/json" \
  -d '{"client_name": "Claude Code", "redirect_uris": [], "grant_types": ["urn:ietf:params:oauth:grant-type:device_code", "refresh_token"], "response_types": [], "token_endpoint_auth_method": "none"}'

# The answer has verification_uri_complete (the link), user_code and device_code.
curl -s -X POST https://app.revdoku.com/oauth/device_authorization -H "Content-Type: application/json" \
  -d '{"client_id": "mcp_client_...", "scope": "revdoku:mcp", "prompt": "create"}'
```

Send the person the link, and `user_code` as the **Connection ID**. Ask them to sign up, to check that the browser shows the same Connection ID, and to select **Connect**. The link works for 30 minutes.

- With `"prompt": "create"`, the link opens the sign-up page. A person who has an account can sign in there too. Leave `prompt` out when you know that they have one.
- Never fill in the sign-up page yourself: the person accepts the Terms of Use. The mailbox of an AI agent cannot own an account.
- Never ask the person to paste a password, a code or an API key into the chat.

## 2. Wait for the API key

Check that `.env` is in `.gitignore`. Then run this in the background. It writes the key into `.env` as `REVDOKU_API_KEY` and never prints it.

```sh
while :; do
  answer=$(curl -s -X POST https://app.revdoku.com/oauth/token \
    -d "grant_type=urn:ietf:params:oauth:grant-type:device_code" -d "client_id=mcp_client_..." -d "device_code=mcp_dc_...")
  case "$answer" in
    *'"revdoku_api_key"'*)
      printf '\nREVDOKU_API_KEY=%s\n' "$(printf '%s' "$answer" | sed 's/.*"revdoku_api_key":"\([^"]*\)".*/\1/')" >> .env
      echo "Approved"; break ;;
    *authorization_pending*|*slow_down*) sleep 6 ;;
    *'"error"'*) echo "$answer"; break ;;
    *) sleep 6 ;;
  esac
done
```

`access_denied` means that the person canceled, and `expired_token` that the link is too old: ask them, then start again at step 1. Keep the key for later work. Each sign-in makes a new connection, and the plan limits their number.

While you wait, write the docs in Markdown from the code and the README of the app: `index.md`, then a page for each task. Start each page with a `title` and a `description` in the front matter. Link other pages with their path, such as `/quickstart`. A `docs.json` in the Mintlify format, beside `index.md`, sets the navigation. See [What Revdoku publishes](/docs-sites#what-revdoku-publishes).

## 3. Create the project and publish

```sh
set -a; . ./.env; set +a

# A person with an account can have a project for this app already: use it, and do not create another one.
curl -s https://api.revdoku.com/v1/projects -H "Authorization: Bearer $REVDOKU_API_KEY"

# username is the address of the website: acme.revdoku.net. A name in use answers 409: choose another one.
# The answer has the id of the project.
curl -s -X POST https://api.revdoku.com/v1/projects \
  -H "Authorization: Bearer $REVDOKU_API_KEY" -H "Content-Type: application/json" \
  -d '{"title": "Acme", "email": {"username": "acme"}}'

# Send the docs into the folder _docs/, at most 50 files in one request.
curl -s -X POST https://api.revdoku.com/v1/projects/prj_.../files \
  -H "Authorization: Bearer $REVDOKU_API_KEY" -H "Content-Type: application/json" \
  -d '{"files": [{"path": "_docs/index.md", "content": "---\ntitle: Acme\n---\n\nAcme sends your orders."}]}'

# Publish, then read the website every few seconds until status is ready or failed.
curl -s -X POST https://api.revdoku.com/v1/projects/prj_.../publication \
  -H "Authorization: Bearer $REVDOKU_API_KEY" -H "Content-Type: application/json" -d '{}'
curl -s https://api.revdoku.com/v1/projects/prj_.../publication -H "Authorization: Bearer $REVDOKU_API_KEY"
```

- The website is public: write nothing secret into the docs.
- Never repeat a create, a write or a publish after an unknown result. Read the resource first.
- When a limit stops a request, give the person `error.details.upgrade_url`.
- Are the docs in a GitHub repository? [Connect the repository](/quickstart#4-connect-your-github-repository) in place of the files. The person then installs the Revdoku GitHub App.

## 4. Show the person the website

| Tell the person | Where you find it |
| --- | --- |
| The address of the website | `publication.url` |
| The link to review it. They mark changes in the browser, select **Copy as prompt** and paste the prompt to you | `publication.edit_url` |
| The last day of the trial | `limits.plan.trial_ends_at` of `https://api.revdoku.com/v1/account/limits` |
| To keep the plan, they subscribe in the browser. You cannot pay for them | [Pricing](https://app.revdoku.com/pricing) |
| Their own domain, such as `docs.acme.com`. They set it in the dashboard | `dashboard_url` of the project, and [Custom domain](/guides/custom-domain) |

After that, you can add [notes for the AI chat](/api#notes), answer [support tickets](/api#tickets) and read the [analytics](/api#site-analytics) for the person. See the [API guide](/api).
