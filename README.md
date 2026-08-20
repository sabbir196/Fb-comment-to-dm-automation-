# Facebook Comment-to-DM AI Automation

An n8n workflow that automatically detects Facebook comments asking for a resource, replies publicly, and sends a personalized DM — powered by an AI agent for intent detection.

## 🎯 Overview

When someone comments on a Facebook Page post:
1. The webhook payload is **signature-verified** (`X-Hub-Signature-256` with your App Secret) so nobody can trigger the bot with forged requests.
2. An **AI Agent** analyzes the comment to understand the user's intent.
3. If the user is genuinely asking for a resource/link, they automatically receive a **personalized Facebook DM**.
4. A **public reply** is also posted under their comment.
5. The comment ID is **logged in Google Sheets**, so webhook retries or repeated comments never cause duplicate DMs.
6. If the comment is irrelevant, spam, or negative, the bot does nothing.

## 🧩 Tech Stack

- **[n8n](https://n8n.io/)** — workflow automation engine
- **Facebook Graph API v25.0** — webhooks, messaging, comment replies (v19.0 expired in May 2026)
- **Google Sheets** — lightweight campaign database + duplicate-protection log
- **AI Agent (LangChain node in n8n)** — intent detection, powered by an OpenRouter-compatible LLM
- **Structured Output Parser** — enforces predictable JSON from the AI

## 🗺️ Workflow Diagram

```
Facebook Page Comment
        │
        ▼
   Webhook (POST) ──► Respond 200 "EVENT_RECEIVED" immediately (prevents FB retries)
        │
        ▼
  Code: Verify X-Hub-Signature-256 (HMAC-SHA256, FB_APP_SECRET)
        │
        ▼
  If: valid signature? ──false──► (dropped)
        │ true
        ▼
If: event is "comment" on "feed"? ──false──► (ignored)
        │ true
        ▼
  Extract Comment Data
        │
        ▼
 Google Sheets: Read Campaigns
        │
        ▼
 Code: Prepare Agent Input (all campaign rows → one item)
        │
        ▼
   AI Agent (Intent Detection) ── Structured Output Parser
        │
        ▼
     If: isValid? ──false──► (ignored)
        │ true
        ▼
 Google Sheets: Read "Sent DMs" ─► Merge ─► Code: Duplicate Check
        │
        ▼
 If: already sent? ──true──► (dropped — no duplicate DM)
        │ false
        ├──► Send DM (Graph API v25.0, Bearer token)
        ├──► Send Public Reply (Graph API v25.0, Bearer token)
        └──► Google Sheets: Log Sent DM
```

A second, parallel branch (Webhook GET) handles Facebook's one-time webhook **verification handshake** (`hub.mode`, `hub.verify_token`, `hub.challenge`).

## 📋 Prerequisites

- n8n instance (Cloud or self-hosted)
- Facebook Page (test page is fine)
- Meta Developer App with **Webhooks** and **Messenger** products configured
- Your app's **App Secret** (Meta App Dashboard → Settings → Basic)
- An LLM API key compatible with n8n's Chat Model nodes (e.g., OpenRouter)
- Google account (for the Campaigns sheet)

## ⚙️ Setup

### 1. Import the workflow
Import `fb-comment-to-dm-automation.json` into your n8n instance (**Workflows → Import from File**).

### 2. Create the Google Sheet
Create a spreadsheet with **two tabs**:

**Tab 1 — `Campaigns`**

| Campaign Name | Post ID | Trigger Keyword | Resource Link |
|---|---|---|---|
| Just For Fun | `{page_id}_{post_id}` | magic, wand, fun | https://example.com/resource |

**Tab 2 — `Sent DMs`** (header row only — the workflow fills it in automatically)

| Comment ID | Post ID | User Name | Sent At |
|---|---|---|---|

> **Finding the Post ID:** Right-click the timestamp on a Facebook post → *Copy link address*. The number in the URL is the Post ID. The Graph API webhook payload typically sends it as `{page_id}_{post_id}`.

### 3. Set environment variables in n8n
| Variable | Description |
|---|---|
| `FB_VERIFY_TOKEN` | A secret string you choose, used to verify the webhook handshake |
| `FB_PAGE_ACCESS_TOKEN` | A Page Access Token generated via [Graph API Explorer](https://developers.facebook.com/tools/explorer/) with `pages_messaging`, `pages_read_engagement`, `pages_manage_metadata`, `pages_manage_posts` permissions |
| `FB_APP_SECRET` | Your app secret from the Meta App Dashboard (Settings → Basic), used to verify webhook signatures |

### 4. Configure credentials and node settings
- In **all three Google Sheets nodes** (*Read Campaigns*, *Read Sent DMs*, *Log Sent DM*): connect your Google account and select your spreadsheet (replace the `YOUR_GOOGLE_SHEET_ID` placeholder).
- Connect your **OpenRouter** (or other LLM) credential in the Chat Model node.

### 5. Configure the Facebook Webhook
In your Meta App Dashboard → **Webhooks**:
- **Callback URL:** `https://YOUR_N8N_DOMAIN/webhook/fb-comment-webhook`
- **Verify Token:** must match `FB_VERIFY_TOKEN`
- Subscribe to the **`feed`** field under the **Page** product (not User).
- Subscribe your Page to the app via a `POST /{page-id}/subscribed_apps?subscribed_fields=feed` call in Graph API Explorer.

### 6. Activate the workflow
Toggle the workflow to **Active** in n8n so the production webhook URL is listening.

## 🧪 Testing

**Positive test case:** Comment on the configured post with a trigger keyword, e.g.:
> "Can you share the magic wand resource link?"

Expected: a DM is sent, a public reply appears under the comment, and a new row shows up in the `Sent DMs` tab.

**Negative test case:** Comment something irrelevant, e.g.:
> "This page is useless."

Expected: no DM, no public reply, workflow completes without errors.

**Duplicate test case:** Comment the same trigger phrase twice (or replay the webhook).

Expected: only ONE DM ever goes out for a given comment ID.

**Forged-request test case:** Send a POST to the webhook URL with a missing/invalid `X-Hub-Signature-256` header (e.g. via curl).

Expected: the event is dropped before any processing.

## 🤖 Role of AI in this Automation

The AI's primary responsibility is understanding user intent from natural language — determining whether a comment is genuinely requesting the campaign resource, and generating appropriate DM/public reply text (in Bengali by default — edit the system message in the AI Agent node to change the language). All other tasks (receiving webhook events, verifying signatures, reading Google Sheets, deduplication, evaluating conditions, calling the Graph API) are standard deterministic automation steps that don't require AI. This keeps AI usage scoped to where it adds real value: language understanding.

## ⚠️ Security Notes

- Never commit real access tokens, verify tokens, app secrets, or Google Sheet IDs to version control.
- This repo uses `{{ $env.* }}` placeholders — set these in your n8n instance's environment variables, not in the workflow file itself.
- **Signature verification** is mandatory: every incoming event is checked against `X-Hub-Signature-256` using `FB_APP_SECRET`. If the env variable is missing, the workflow fails loudly instead of silently skipping the check.
- The Page Access Token is sent as an **`Authorization: Bearer` header**, never in the URL query string (so it doesn't end up in logs).
- The Facebook Page Access Token used here is short-lived by default; for long-term production use, exchange it for a long-lived token.

## 🛡️ Reliability Notes

- **Duplicate protection:** every handled comment ID is appended to the `Sent DMs` tab and checked before sending — Facebook webhook retries or users commenting repeatedly will never trigger a second DM.
- **Fast webhook response:** the workflow answers Facebook with `200 EVENT_RECEIVED` immediately and processes in parallel, so Facebook never times out and retries aggressively.
- **DM failure fallback:** private replies fail when a user has disabled messages from Pages. The Send DM node uses *continue on error*, so the public reply is still posted and the execution doesn't crash. Check the `Sent DMs` tab and n8n execution log to spot failed DMs.

## 📄 License

This project was built as a learning exercise. Feel free to fork and adapt.
