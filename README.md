# 🤖 AI Content Creation Automation

An n8n workflow that automatically researches topics and generates multi-platform social media content using AI — all saved back to a Google Sheet.

---

## 📌 Overview

This workflow reads content topics from a Google Sheet, searches the web for up-to-date research using Tavily, and then uses GPT-4o-mini to simultaneously generate:

- ✅ A **LinkedIn post** (~200 words, professional tone with hashtags)
- ✅ A **Twitter/X post** (under 280 characters, conversational)
- ✅ A **Blog summary** (~150 words, informative)

All generated content is written back to the same Google Sheet row, making it a fully automated content pipeline.

---

## 🔁 Workflow Architecture

```
Start
  └─► Read Pending Topics (Google Sheets)
        └─► Tavily Search (Web Research)
              └─► Combine Research (Code Node)
                    ├─► Generate LinkedIn Post (GPT-4o-mini)
                    ├─► Generate Twitter Post (GPT-4o-mini)
                    └─► Generate Blog Summary (GPT-4o-mini)
                              └─► Merge Content
                                    └─► Update Sheet (Google Sheets)
```

---

## 🧩 Node Breakdown

| Step | Node | Description |
|------|------|-------------|
| 1 | **Start** | Manual trigger to kick off the workflow |
| 2 | **Read Pending Topics** | Reads all rows from the Google Sheet (Sheet1) |
| 3 | **Tavily Search** | Performs advanced web search using the topic as a query (max 5 results) |
| 4 | **Combine Research** | JavaScript code node that formats Tavily results into a clean research summary |
| 5 | **Generate LinkedIn Post** | GPT-4o-mini generates a ~200 word professional LinkedIn post |
| 6 | **Generate Twitter Post** | GPT-4o-mini generates a concise tweet under 280 characters |
| 7 | **Generate Blog Summary** | GPT-4o-mini generates a ~150 word blog-ready summary |
| 8 | **Merge Content** | Combines all three AI outputs by position |
| 9 | **Update Sheet** | Writes LinkedIn_Post, X_Post, Blog_Summary, and Status back to the Sheet |

---

## 📋 Google Sheet Structure

The workflow reads from and writes to a sheet named **Sheet1** with the following columns:

| Column | Description |
|--------|-------------|
| `Topic` | The content topic to research and write about *(used as the match key)* |
| `Status` | Track whether content has been generated |
| `LinkedIn_Post` | Auto-generated LinkedIn content |
| `X_Post` | Auto-generated Twitter/X content |
| `Blog_Summary` | Auto-generated blog summary |
| `Published_Date` | Date the content was published |

> **Note:** The `row_number` column is read-only and used internally for row matching.

---

## 🔑 Prerequisites & Credentials

You need the following credentials configured in n8n before importing this workflow:

### 1. Google Sheets OAuth2
- Go to **n8n Credentials → Google Sheets OAuth2 API**
- Authenticate with the Google account that owns the spreadsheet
- The workflow uses credential ID `pVWN2zqxZ5O0g47X`

### 2. Tavily API Key
- Sign up at [tavily.com](https://tavily.com) to get an API key
- The workflow sends the key in the request body — replace the placeholder in the **Tavily Search** node's JSON body:
  ```json
  "api_key": "YOUR_TAVILY_API_KEY"
  ```

### 3. OpenAI API (via n8n AI Gateway)
- The three AI generation nodes use `gpt-4o-mini` via n8n's built-in AI Gateway
- Configure your OpenAI API key under **n8n Settings → AI** or attach credentials directly to the OpenAI nodes

---

## 🚀 Setup Instructions

1. **Import the workflow**
   - In your n8n instance, go to **Workflows → Import**
   - Upload `AI_Content_Creation_Automation.json`

2. **Set up the Google Sheet**
   - Create a new Google Sheet with the columns listed above
   - Copy the Sheet ID from the URL and update the `documentId` field in both Google Sheets nodes

3. **Configure credentials**
   - Add your Google Sheets OAuth2 credentials
   - Replace the Tavily API key in the HTTP Request node
   - Connect your OpenAI credentials to the three AI generation nodes

4. **Add topics to the sheet**
   - Fill in the `Topic` column with subjects you want content for
   - Leave other columns blank — they'll be filled by the workflow

5. **Run the workflow**
   - Click **Execute Workflow** (or the ▶ button)
   - The workflow will process all rows in the sheet

---

## ⚙️ Configuration & Customization

### Changing AI Models
All three generation nodes use `gpt-4o-mini` by default. To switch models, edit the `modelId` field in each OpenAI node.

### Adjusting Content Length
Each generation node has `maxTokens` configured:

| Node | Max Tokens | Approx. Length |
|------|-----------|----------------|
| LinkedIn Post | 500 | ~200 words |
| Twitter Post | 100 | ~280 chars |
| Blog Summary | 300 | ~150 words |

### Modifying Prompts
Edit the `content` field inside each OpenAI node's `responses.values` array to change tone, format, or requirements.

### Adding a Schedule Trigger
Replace the **Start (Manual Trigger)** node with a **Schedule Trigger** to run the workflow automatically (e.g., daily at 9 AM).

### Filtering Only Pending Topics
To process only rows where `Status` is empty or set to "Pending", add an **IF** node after **Read Pending Topics** to filter rows before the Tavily search.

---

## 🛠️ Troubleshooting

| Issue | Solution |
|-------|----------|
| Google Sheets auth fails | Re-authenticate the OAuth2 credential in n8n |
| Tavily returns no results | Check API key validity; ensure the topic is specific enough |
| OpenAI node errors | Verify API key and check token/rate limits |
| Merge node outputs wrong data | Ensure all three AI nodes are connected to the correct Merge inputs (0, 1, 2) |
| Sheet not updating | Confirm the `Topic` column is set as the matching key in the Update Sheet node |

---

## 📁 Files

```
├── AI_Content_Creation_Automation.json   # n8n workflow export
└── README.md                             # This file
```

---

## 📄 License

This workflow is provided as-is for personal and commercial use. Modify freely to suit your content needs.
