# N8N Workflow Pack — 8 Production-Ready Workflows

> Download 8 battle-tested n8n workflows from the most starred n8n template repo on GitHub (21k+ stars), cleaned up and ready to import.

---

## What's Included

| # | Workflow | Nodes | APIs Needed | Complexity |
|---|----------|-------|-------------|------------|
| 1 | AI Agent Chat | 5 | OpenAI + SerpAPI | Beginner |
| 2 | AI Web Researcher | 22 | OpenAI + Google + SerpAPI | Advanced |
| 3 | Discord AI Bot | 9 | OpenAI + Discord | Beginner |
| 4 | Discord Daily Comics | 8 | OpenAI + Discord | Beginner |
| 5 | Telegram Recipe Bot | 15 | OpenAI + Airtable + Spoonacular | Intermediate |
| 6 | Telegram Toxic Detector | 5 | Google Perspective + Telegram | Beginner |
| 7 | RSS Telegram Poster | 3 | Telegram + RSS | Beginner |
| 8 | Daily News Digest | 5 | Telegram + RSS | Beginner |

---

## API Requirements (What You Need to Buy)

All workflows require **n8n** (free, self-hosted or cloud).

For AI features, you need an **OpenAI API key** — or use the n8n's built-in OpenAI node.

| API | Cost | Purpose |
|-----|------|---------|
| OpenAI API | ~$0.001/1K tokens | AI chat, analysis, generation |
| Telegram Bot | FREE | Send/receive Telegram messages |
| Discord Webhook | FREE | Post to Discord channels |
| SerpAPI | $15/month | Google search results |
| Google Perspective | FREE | Toxic language detection |
| Airtable | FREE tier | Store recipes, data |
| Spoonacular API | FREE tier | Recipe data |
| RSS Feeds | FREE | News, blog content |

**Note:** The AI features in workflows 1-5 use OpenAI. You'll need an OpenAI API key ($5-20/month depending on usage). For free alternatives, see the free workflows section.

---

## Workflow Details

### 1. AI Agent Chat (5 nodes)
**File:** `ai_agent_chat.json`
**APIs:** OpenAI + SerpAPI

An AI chatbot that can search the web and remember conversation history. Ask it anything and it will search Google and give you answers.

**What you need:**
- OpenAI API key (for GPT-4o-mini)
- SerpAPI key ($15/mo) OR use n8n's built-in search tool

---

### 2. AI Web Researcher (22 nodes)
**File:** `ai_web_researcher.json`
**APIs:** OpenAI + Google Sheets + SerpAPI

Automatically researches companies, finds their info, and saves it to Google Sheets. Great for sales leads.

**What you need:**
- OpenAI API key
- Google account with Sheets
- SerpAPI key (or replace with free alternatives)

---

### 3. Discord AI Bot (9 nodes)
**File:** `discord_ai_bot.json`
**APIs:** OpenAI + Discord

A Discord bot that analyzes user requests and routes them to the right department using AI.

**What you need:**
- OpenAI API key
- Discord webhook URL (free)

---

### 4. Discord Daily Comics (8 nodes)
**File:** `discord_comics.json`
**APIs:** OpenAI + Discord

Every day, fetches Calvin and Hobbes comics, translates them, and posts to Discord.

**What you need:**
- OpenAI API key (for translation)
- Discord webhook URL (free)

---

### 5. Telegram Recipe Bot (15 nodes)
**File:** `telegram_recipe_bot.json`
**APIs:** OpenAI + Airtable + Spoonacular + Telegram

Daily recipe sender. Every morning, sends a random vegetarian recipe to your Telegram.

**What you need:**
- Telegram Bot token (free from @BotFather)
- Spoonacular API key (free tier: 150 requests/day)
- Airtable account (free tier: 1200 records)
- OpenAI API key

---

### 6. Telegram Toxic Detector (5 nodes)
**File:** `telegram_toxic_detector.json`
**APIs:** Google Perspective + Telegram

Monitors Telegram group messages for toxic language and auto-warns offenders.

**What you need:**
- Telegram Bot token (free)
- Google Perspective API key (free)

---

### 7. RSS Telegram Poster (3 nodes)
**File:** `rss_telegram_poster.json`
**APIs:** Telegram + RSS

Posts content from any RSS feed to your Telegram channel automatically.

**What you need:**
- Telegram Bot token (free)
- Any RSS feed URL (free)

---

### 8. Daily News Digest (5 nodes)
**File:** `daily_news_digest.json`
**APIs:** Telegram + RSS

Compiles news from multiple RSS feeds and sends a daily digest to Telegram.

**What you need:**
- Telegram Bot token (free)
- RSS feed URLs (free)

---

## Quick Setup Guide

### For Telegram Workflows (5, 6, 7, 8)

**Step 1: Create Telegram Bot (2 minutes)**
1. Open Telegram, search **@BotFather**
2. Send `/newbot`
3. Give it a name and username
4. Copy the bot token (format: `123456789:ABCdef...`)

**Step 2: Get Chat ID (for private chat)**
1. Open a chat with your bot
2. Visit: `https://api.telegram.org/YOUR_TOKEN/getUpdates`
3. Find `"chat":{"id":-123456789,...}` — copy that number

**Step 3: For Channels**
1. Create a channel and add your bot as admin
2. Get channel ID from @userinfobot or forward a message to @channel_id_bot

**Step 4: Import Workflow**
1. Open n8n → Import the JSON file
2. Double-click Telegram node
3. Paste your bot token and chat ID
4. Activate

---

### For Discord Workflows (3, 4)

**Step 1: Create Discord Webhook**
1. Open Discord → Channel Settings → Integrations → Webhooks
2. Create webhook, copy URL

**Step 2: Import and Configure**
1. Import JSON to n8n
2. Replace webhook URL in Discord nodes
3. Add OpenAI credentials
4. Activate

---

### For OpenAI Workflows (1, 2, 3, 4, 5)

**Get OpenAI API Key:**
1. Go to https://platform.openai.com/api-keys
2. Create new secret key
3. Copy it

**In n8n:**
1. Credentials → Add → OpenAI API
2. Paste your API key

**Cost estimate:** ~$0.01-0.50 per conversation, depending on message length.

---

## Free vs Paid Workflows

**100% FREE (no OpenAI needed):**
- 6. Telegram Toxic Detector
- 7. RSS Telegram Poster
- 8. Daily News Digest

**Needs OpenAI (~$5-20/month):**
- 1. AI Agent Chat
- 2. AI Web Researcher
- 3. Discord AI Bot
- 4. Discord Daily Comics
- 5. Telegram Recipe Bot

---

## Troubleshooting

**"Invalid credentials"**
- Double-check your API keys are correct
- Make sure keys have permission to access the service

**"Bot not responding"**
- For Telegram: Did you send `/start` to the bot?
- For Discord: Is the webhook URL correct?
- Check n8n execution logs for errors

**"Rate limit exceeded"**
- You're hitting API rate limits
- Slow down the schedule trigger
- Upgrade your API plan

**Workflow doesn't import**
- Make sure you're on n8n v1.40.0 or higher
- Some nodes require specific n8n versions

---

## Popular RSS Feeds to Use

- Hacker News: `https://hnrss.org/frontpage`
- The Verge: `https://www.theverge.com/rss/index.xml`
- Ars Technica: `https://feeds.arstechnica.com/arstechnica/index`
- TechCrunch: `https://techcrunch.com/feed/`
- BBC News: `https://feeds.bbci.co.uk/news/rss.xml`

---

## Requirements

- n8n v1.40.0+ (free, self-hosted or cloud)
- Telegram account (free)
- Discord account (free)
- API keys as listed above

---

## Where to Get API Keys

| API | URL | Cost |
|-----|-----|------|
| OpenAI | platform.openai.com/api-keys | $5-20/mo |
| Telegram Bot | @BotFather (in Telegram) | FREE |
| Discord Webhook | Discord channel settings | FREE |
| SerpAPI | serpapi.com | $15/mo |
| Google Perspective | perspectiveapi.com | FREE |
| Airtable | airtable.com | FREE tier |
| Spoonacular | spoonacular.com/food-api | FREE tier |

---

## License

MIT — Use, modify, sell, don't blame us.

---

## Source

These workflows are from [enescingoz/awesome-n8n-templates](https://github.com/enescingoz/awesome-n8n-templates) — the most starred n8n template repository on GitHub (21k+ stars).

Cleaned up, credentials removed, tags added, ready to import.
