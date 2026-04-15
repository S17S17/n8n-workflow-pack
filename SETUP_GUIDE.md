# RESISTENZA N8N Workflow Pack — Setup Guide

> Complete setup guide for all n8n workflows in this pack.
> All workflows use the **Twitter & Reddit Scraper API** as their data source.

---

## Table of Contents

1. [Quick Start](#quick-start)
2. [Prerequisites](#prerequisites)
3. [Workflows Overview](#workflows-overview)
4. [Individual Workflow Setup](#individual-workflow-setup)
5. [API Configuration](#api-configuration)
6. [Troubleshooting](#troubleshooting)

---

## Quick Start

### Step 1: Import a Workflow

1. Open n8n
2. Click **+ Add Workflow** (or **Menu → Import from File**)
3. Select the `.json` file you want
4. The workflow appears on your canvas

### Step 2: Set Up Credentials

1. Go to **Credentials** → **Add Credential**
2. Create the credentials needed (see sections below)
3. For each HTTP Request node, assign the credential

### Step 3: Configure Environment Variables

1. Go to **Settings → Variables**
2. Add these environment variables:

| Variable | Value |
|----------|-------|
| `API_BASE_URL` | `https://your-api-url.up.railway.app` |
| `API_KEY` | Your API key from the dashboard |

---

## Prerequisites

### Required Accounts

1. **n8n** (self-hosted or cloud)
2. **Twitter & Reddit Scraper API** — Get your key at `https://api.minimax.io`
3. **OpenAI API** — For AI agent workflows (optional but recommended)
4. **Telegram Bot** — For notifications (optional)

### Required n8n Version

- **n8n v1.50.0+** for LangChain nodes
- **n8n v1.40.0+** for HTTP Request v4

---

## Workflows Overview

| Workflow | Nodes | Trigger | Purpose |
|----------|-------|---------|---------|
| `AI_Agent_Twitter_Intelligence.json` | 6 | Chat | AI agent that fetches real Twitter data |
| `Social_Media_Content_Generator.json` | 6 | Schedule | Auto-generates content from trending topics |
| `Competitor_Intelligence_Dashboard.json` | 7 | Schedule | Daily competitor analysis reports |
| `Daily_AI_Intelligence_Feed_clean.json` | 37 | Schedule | Complete intelligence pipeline |
| `Twitter_Reddit_Scraper_MCP_clean.json` | 23 | Manual | MCP tools for Twitter/Reddit |

---

## Individual Workflow Setup

### Workflow 1: AI Agent with Twitter Intelligence

**File:** `AI_Agent_Twitter_Intelligence.json`

#### What It Does
Creates an AI chatbot that can fetch real Twitter user profiles and tweets on demand. Ask it anything about Twitter accounts and it will fetch the data live.

#### Credentials Needed

| Credential | Type | Fields |
|------------|------|--------|
| OpenAI API | OpenAiApi | API Key |
| Twitter API Key | Header Auth | Header Name: `X-API-Key`, Header Value: `YOUR_API_KEY` |

#### Setup Steps

1. Import `AI_Agent_Twitter_Intelligence.json`
2. Create **OpenAI API** credential:
   - Name: `OpenAI API`
   - API Key: `sk-...` from OpenAI dashboard
3. Create **Header Auth** credential:
   - Name: `Twitter API Key`
   - Header Name: `X-API-Key`
   - Header Value: Your scraper API key
4. Assign credentials to nodes:
   - `GPT-4o Mini` → OpenAI API
   - `Get Twitter User` → Twitter API Key
   - `Get User Tweets` → Twitter API Key
5. Set environment variables in n8n:
   - `API_BASE_URL` = Your API base URL
   - `API_KEY` = Your API key

#### Usage

1. Activate the workflow
2. Open the chat webhook URL
3. Ask: "Tell me about @elonmusk"
4. The agent will fetch and analyze the data

---

### Workflow 2: Social Media Content Generator

**File:** `Social_Media_Content_Generator.json`

#### What It Does
Every hour, fetches trending Twitter topics and generates AI-powered tweet drafts, sending them to Telegram for review.

#### Credentials Needed

| Credential | Type | Fields |
|------------|------|--------|
| OpenAI API | OpenAiApi | API Key |
| Twitter API Key | Header Auth | Header Name: `X-API-Key`, Header Value: `YOUR_API_KEY` |
| Telegram Bot | Telegram Api | Bot Token |

#### Setup Steps

1. Import `Social_Media_Content_Generator.json`
2. Create credentials as listed above
3. Assign credentials to nodes
4. Configure Telegram channel:
   - Set `channelId` in `Send to Telegram` node to your chat ID
5. Activate the workflow

#### Customization

Change the schedule by editing the **Every hour** trigger node:
- Interval: 60 = every hour
- To run every 30 minutes: change to `30`

---

### Workflow 3: Competitor Intelligence Dashboard

**File:** `Competitor_Intelligence_Dashboard.json`

#### What It Does
Daily analysis of competitor Twitter accounts, delivering engagement metrics and rankings to Telegram.

#### Credentials Needed

| Credential | Type | Fields |
|------------|------|--------|
| OpenAI API | OpenAiApi | API Key (optional) |
| Twitter API Key | Header Auth | Header Name: `X-API-Key` |
| Telegram Bot | Telegram Api | Bot Token |

#### Setup Steps

1. Import `Competitor_Intelligence_Dashboard.json`
2. Create credentials
3. Edit **Set Competitors** node:
   - Change `competitors` field to comma-separated list of usernames
   - Example: `AnthropicAI,OpenAIAI,GoogleAI`
4. Assign credentials to nodes
5. Activate

#### What You Get

Daily Telegram report with:
- Follower count
- Average engagement (likes, RTs, replies, views)
- Engagement rate percentage
- Trend analysis

---

## API Configuration

### Twitter & Reddit Scraper API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/user/{username}` | GET | Get user profile |
| `/user/{username}/tweets` | GET | Get user's tweets |
| `/trending/topics` | GET | Get trending topics |
| `/search/tweets` | GET | Search tweets |

### Full API Documentation

See the complete API guide at:
- `n8n-http-request-guide.md` in this directory

---

## Troubleshooting

### "Invalid API Key" Error

1. Check your API key is correct
2. Verify the Header Auth credential is assigned to the HTTP Request node
3. Make sure `API_KEY` environment variable is set

### "Connection Timeout" Error

1. Check the API service is running
2. Verify `API_BASE_URL` is correct
3. Try increasing the timeout in HTTP Request node settings

### "Invalid JSON" Error

1. The response might be HTML, not JSON
2. Check if the API endpoint requires authentication
3. Verify the API key has access to that endpoint

### Workflow Not Triggering

1. Check the trigger node is active
2. For schedule triggers, verify the time zone
3. For webhook triggers, check the URL is correct

---

## Need Help?

- **API Documentation:** Check `n8n-http-request-guide.md`
- **Full Pipeline:** See `Daily_AI_Intelligence_Feed_clean.json` for complete example
- **Competitor Analysis:** See `n8n-competitor-spy-guide.md`

---

## Changelog

**2026-04-15:**
- Added `AI_Agent_Twitter_Intelligence.json`
- Added `Social_Media_Content_Generator.json`
- Added `Competitor_Intelligence_Dashboard.json`
- Cleaned credentials from all workflows
- Added proper tags to all workflows
