# LinkedIn AI Agent - Lessons Learned & Replication Guide

## What We Built
An n8n workflow that:
- Searches News, Reddit, and Twitter for trending topics (last 7 days)
- Uses AI to analyze and select the best topic
- Generates a LinkedIn post draft
- Runs automatically twice weekly (Tuesday & Thursday at 9am)

---

## Prerequisites

### Required Accounts & API Keys
| Service | Purpose | Cost | Get It From |
|---------|---------|------|-------------|
| n8n | Workflow automation | Free (self-hosted) | `npm install -g n8n` |
| OpenAI | AI processing (GPT-4o-mini) | Pay-per-use (~$0.01/run) | platform.openai.com |
| Tavily | Web search API | Free tier (1000 searches/month) | tavily.com |

### Optional (We Skipped These)
| Service | Why We Skipped |
|---------|----------------|
| Slack | Workspace had 10 app limit |
| Gmail | OAuth setup too complex |
| SerpAPI | Native n8n node doesn't expose query field properly |

---

## What TO DO (Best Practices)

### 1. Use HTTP Request Node for Tavily (NOT the Tool Node)
```
GOOD: n8n-nodes-base.httpRequest → Direct API call
BAD:  @n8n/n8n-nodes-langchain.toolHttpRequest → Buggy, placeholder issues
```
The HTTP Request Tool node for AI agents has persistent bugs with URL and placeholder parameters.

### 2. Use Pre-fetch Architecture (NOT Tool-calling)
```
GOOD: Search FIRST → Pass results to AI Agent as input
BAD:  AI Agent calls search tool dynamically
```
Pre-fetch is more reliable. Tool-calling in n8n has configuration issues.

### 3. Always Use `"days": 7` in Tavily API
```json
{
  "api_key": "your-key",
  "query": "AI tech news",
  "days": 7,           // ACTUAL filter - only last 7 days
  "topic": "news"      // Prioritize news content
}
```
Don't rely on keywords like "this week" - use the actual API parameter.

### 4. Use Dynamic Dates
```
GOOD: {{ $now.format('MMMM yyyy') }}  → Automatically "December 2025"
BAD:  "December 2024" (hardcoded)     → Will be wrong next month
```

### 5. Use Merge Node with "Append" Mode
```
GOOD: { "mode": "append" }     → Simply combines all inputs
BAD:  { "mode": "multiplex" }  → Requires field matching, causes errors
```

### 6. Parallel Searches for Better Results
```
Set Topics
    ├──→ Search News
    ├──→ Search Reddit (site:reddit.com)
    └──→ Search Twitter (site:twitter.com OR site:x.com)
              ↓
         Merge Results
```
Three parallel searches give more comprehensive trending data.

### 7. Credential IDs Must Match
When updating workflows via API, always use the EXACT credential IDs from your n8n instance:
```json
"credentials": {
  "openAiApi": {
    "id": "GY0L8RHrHEN6SG4y",  // Your actual ID
    "name": "OpenAi account"
  }
}
```

---

## What NOT TO DO (Pitfalls)

### 1. Don't Use SerpAPI Native Node for AI Agents
The `@n8n/n8n-nodes-langchain.toolSerpApi` node doesn't expose the `q` (query) parameter in a way the AI Agent can fill. We spent hours on this.

### 2. Don't Use HTTP Request Tool Node
`@n8n/n8n-nodes-langchain.toolHttpRequest` has bugs:
- URL field gets cleared randomly
- Placeholder definitions get deleted
- `$fromAI()` expressions don't work reliably

### 3. Don't Hardcode Dates
```
BAD: "trending December 2024"
```
The workflow will be outdated immediately.

### 4. Don't Trust "Keywords" for Time Filtering
```
BAD: "news this week" (just keywords, not actual filter)
GOOD: "days": 7 (Tavily API parameter)
```

### 5. Don't Use Gmail Without Planning
Gmail OAuth requires:
- Google Cloud Project
- OAuth consent screen setup
- Authorized redirect URIs
- Test user configuration

If you need email, plan 30+ minutes for setup.

### 6. Don't Use Slack on Free Workspace with 10 Apps
Free Slack workspaces are limited to 10 apps. Check your limit first:
Slack → Settings → Manage Apps

### 7. Don't Use MCP to Update Workflows
Updating workflows via n8n-MCP server often overwrites/deletes existing configurations. Use direct n8n API instead:
```bash
curl -X PUT "http://localhost:5678/api/v1/workflows/{id}" \
  -H "X-N8N-API-KEY: your-key" \
  -H "Content-Type: application/json" \
  -d @workflow.json
```

---

## Quick Start: Replicate From Scratch

### Step 1: Install n8n
```bash
npm install -g n8n
n8n start
```
Access at: http://localhost:5678

### Step 2: Get API Keys
1. **OpenAI**: platform.openai.com → API Keys → Create
2. **Tavily**: tavily.com → Sign up → Get API key

### Step 3: Create Credentials in n8n
1. Go to n8n → Credentials → Add Credential
2. Add "OpenAI API" with your key
3. Note the credential IDs for later

### Step 4: Import Workflow
Use the n8n API to create the workflow, or import the JSON file from this project's `workflows/` folder.

### Step 5: Update Credential IDs
Replace credential IDs in the workflow JSON with your actual IDs.

### Step 6: Test
1. Open workflow in n8n
2. Click "Execute workflow"
3. Check AI Agent - Writer node for output

### Step 7: Activate Schedule
Toggle "Inactive" to "Active" to enable automatic runs.

---

## Final Architecture

```
Schedule Trigger (Tue/Thu 9am)
         ↓
   Set Topic Areas
         ↓
    ┌────┼────┐
    ↓    ↓    ↓
  News Reddit Twitter  (3 parallel Tavily searches, days: 7)
    ↓    ↓    ↓
    └────┼────┘
         ↓
   Merge Results (append mode)
         ↓
   Combine All Data
         ↓
   AI Agent - Researcher (GPT-4o-mini)
         ↓
   AI Agent - Selector
         ↓
   AI Agent - Writer
         ↓
      OUTPUT (copy to LinkedIn)
```

---

## Costs

| Service | Usage | Monthly Cost |
|---------|-------|--------------|
| n8n | Self-hosted | $0 |
| OpenAI | ~8 runs/month | ~$0.10 |
| Tavily | ~24 searches/month | $0 (free tier) |
| **Total** | | **~$0.10/month** |

---

## Troubleshooting

| Error | Solution |
|-------|----------|
| "Invalid URL" in HTTP Request Tool | Don't use Tool node, use regular HTTP Request |
| "Missing query q parameter" | Use HTTP Request (not tool), or pre-fetch approach |
| "token_expired" (Slack) | Re-authenticate in n8n Credentials |
| "Missing OAuth scopes" | Add scopes in Slack/Google app settings |
| Merge node errors | Use mode: "append" instead of "multiplex" |
| Outdated search results | Add "days": 7 to Tavily API call |

---

## Files in This Project

```
linkedin-agent-project/
├── .mcp.json              # MCP server config (not used for updates)
├── CLAUDE.md              # Original project instructions
├── LESSONS_LEARNED.md     # This file
└── workflows/
    └── linkedin-agent.json  # Exportable workflow
```

---

*Document created: December 12, 2025*
*After many iterations and lessons learned!*
