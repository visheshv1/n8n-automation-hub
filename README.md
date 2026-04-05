# 🤖 n8n Automation Hub

AI-powered automation workflows built with n8n — self-hosted, extensible, and production-ready.

![n8n](https://img.shields.io/badge/n8n-Automation-FF6D5A) ![AI](https://img.shields.io/badge/AI-Powered-6c63ff) ![License](https://img.shields.io/badge/License-MIT-yellow)

## Workflows

### 1. 📰 AI Daily Digest
Automatically curates and summarizes the latest AI/ML and software engineering news every morning.

**Flow:** Schedule (8AM daily) → Fetch RSS feeds → Merge & limit → AI summarization → Email digest

**Features:**
- Pulls from multiple RSS sources (AI news, SWE news)
- AI-powered summarization grouped by topic
- Key takeaways section
- Delivered to your inbox every morning

### 2. 🤖 AI Agent — Search & Summarize
A webhook-triggered AI agent that searches the web, processes results, and returns structured summaries.

**Flow:** Webhook POST → Parse query → Route (search vs direct) → Web search → AI summarize → JSON response

**Features:**
- REST API interface (POST /ai-agent)
- Intelligent routing (search vs direct answer)
- Structured JSON responses with timestamps
- Extensible action system

**Usage:**
```bash
curl -X POST http://localhost:5678/webhook/ai-agent \
  -H "Content-Type: application/json" \
  -d '{"query": "latest advances in RAG systems", "action": "search_and_summarize"}'
```

### 3. 🔍 Auto GitHub PR Reviewer
Automatically reviews pull requests using CodeReviewBot when a PR is opened.

**Flow:** GitHub webhook → Check if PR opened → Fetch diff → Parse code → Call CodeReviewBot API → Post review comment on PR

**Features:**
- Auto-detects programming language from diff
- Calls local CodeReviewBot for analysis
- Posts formatted review as PR comment with severity table
- Score-based assessment (0-100)
- Integrates with [CodeReviewBot](https://github.com/visheshv1/CodeReviewBot)

## Setup

### Prerequisites
- Node.js 18+
- n8n (`npm install -g n8n`)

### Quick Start
```bash
# Start n8n
n8n start

# Open browser
# http://localhost:5678

# Import workflows:
# Settings → Import from File → select workflow JSON files
```

### Import Workflows
1. Open n8n at `http://localhost:5678`
2. Click **Add workflow** → **Import from file**
3. Import each JSON file from the `workflows/` folder

### Configure Credentials
- **Email (Daily Digest):** Add SMTP credentials in n8n
- **GitHub (PR Reviewer):** Add GitHub personal access token
- **AI Model:** Configure OpenAI API key OR point to local LLM endpoint

## Architecture

```
┌─────────────────────────────────────────────┐
│                 n8n Engine                    │
├──────────┬──────────────┬───────────────────┤
│ Schedule │   Webhooks   │   Manual Trigger  │
├──────────┴──────────────┴───────────────────┤
│                                              │
│  ┌──────────┐  ┌───────────┐  ┌──────────┐ │
│  │ AI Daily │  │ AI Agent  │  │ Auto PR  │ │
│  │ Digest   │  │ Search &  │  │ Reviewer │ │
│  │          │  │ Summarize │  │          │ │
│  └────┬─────┘  └─────┬─────┘  └────┬─────┘ │
│       │              │              │        │
├───────┴──────────────┴──────────────┴────────┤
│           External Services                   │
│  RSS Feeds · GitHub API · Email · LLM API    │
│  CodeReviewBot (localhost:8000)               │
└──────────────────────────────────────────────┘
```

## Tech Stack

- **Automation:** n8n (self-hosted)
- **AI:** OpenAI / Local LLM via HTTP
- **Integrations:** GitHub API, RSS, SMTP Email
- **Code Review:** CodeReviewBot (FastAPI)

## Author

**Vishesh Verma** — [LinkedIn](https://www.linkedin.com/in/vishesh-verma-498b4b129) · [GitHub](https://github.com/visheshv1)
