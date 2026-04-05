# n8n Automation Hub — Project Reference
## Status: BUILT ✅ | 3 workflows ready to import

---

## Files
```
n8n-automation-hub/
├── README.md
├── PROJECT_REFERENCE.md
└── workflows/
    ├── ai-daily-digest.json      # Daily AI/SWE news summary → email
    ├── ai-agent.json             # Webhook AI agent (search & summarize)
    └── auto-pr-reviewer.json     # Auto-review GitHub PRs via CodeReviewBot
```

---

## How to Run

### 1. Install n8n
```cmd
npm install -g n8n
```

### 2. Start n8n
```cmd
n8n start
```
Opens at: http://localhost:5678

### 3. Import Workflows
- In n8n UI → Add workflow → Import from file
- Import all 3 JSON files from workflows/ folder

### 4. Configure Credentials
In n8n Settings → Credentials:

**For AI Daily Digest:**
- SMTP email credentials (Gmail: use App Password)
- OpenAI API key (or swap AI node for local LLM HTTP request)

**For AI Agent:**
- OpenAI API key (or local LLM endpoint)

**For Auto PR Reviewer:**
- GitHub personal access token (HTTP Header Auth)
- CodeReviewBot must be running at localhost:8000
- Add webhook URL to GitHub repo settings

---

## Workflow Details

### 1. AI Daily Digest
- **Trigger:** Daily at 8 AM
- **Sources:** Google News RSS (AI/ML + SWE topics)
- **AI:** Summarizes top 15 articles, groups by topic
- **Output:** HTML email to visheshverma080@gmail.com

### 2. AI Agent
- **Trigger:** POST webhook at /webhook/ai-agent
- **Input:** { "query": "...", "action": "search_and_summarize" }
- **Routes:** search_and_summarize → web search + AI | other → direct answer
- **Output:** JSON response with summary, key findings, next steps

### 3. Auto PR Reviewer
- **Trigger:** GitHub webhook on PR opened
- **Flow:** Fetch diff → detect language → call CodeReviewBot → post comment
- **Output:** Formatted review comment on the PR with severity table
- **Requires:** CodeReviewBot running at localhost:8000

---

## Customization Notes
- All AI nodes default to OpenAI. To use local LLM:
  Replace the OpenAI node with an HTTP Request node pointing to localhost:8000 or your GGUF model endpoint
- RSS feeds can be swapped for any source (ArXiv, HackerNews, Reddit, etc.)
- Email can be replaced with Slack/Teams/Discord notifications
