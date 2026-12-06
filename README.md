# n8n Workflows JSON Sample Dataset (Top 500 by Views — 2026-12-04)

A clean, structured sample of the **top 500 most-viewed public n8n workflows** (out of **14,138+** total templates on n8n.io), including **15 full importable n8n canvas JSON files**, app/node stacks, categories, view counts, and creator metadata.

Ideal for **AI Text-to-Workflow builders, RAG pipelines (Supabase / Pinecone / Qdrant), LLM fine-tuning experiments, and n8n automation agencies**.

> **Need the full live 14,138+ catalog or scheduled `onlyNew` weekly updates?**
> This GitHub repository is a static 500-workflow snapshot from **2026-12-04**.
> Extract any keyword, app stack, paid template, or **full importable workflow JSON** on demand (or directly inside Claude / Cursor via **MCP**):
>
> **[Run n8n Workflow JSON Extractor on Apify Store →](https://apify.com/gridline-labs/n8n-workflows-scraper)**

---

## Snapshot Insights (Top 500 Workflows on 2026-12-04)

- **AI Adoption:** **69.8%** (349 / 500) of the top 500 most-viewed n8n workflows contain AI / LangChain / LLM nodes.
- **Verified Creators:** **85.4%** are published by verified n8n creators.
- **Median Views (Top 500):** **17,160** views per template.

### Top 10 Apps / Nodes in the Most-Viewed Workflows

| Rank | App / Node | Workflows in Top 500 |
| :---: | :--- | :---: |
| 1 | HTTP Request | 259 (51.8%) |
| 2 | AI Agent | 209 (41.8%) |
| 3 | Code | 198 (39.6%) |
| 4 | OpenAI Chat Model | 196 (39.2%) |
| 5 | Google Sheets | 120 (24.0%) |
| 6 | Simple Memory | 99 (19.8%) |
| 7 | OpenAI | 97 (19.4%) |
| 8 | Telegram | 79 (15.8%) |
| 9 | Basic LLM Chain | 74 (14.8%) |
| 10 | Google Drive | 73 (14.6%) |

### Most Common AI Stack Pairings

| Rank | App / Node Pairing | Co-occurrences |
| :---: | :--- | :---: |
| 1 | AI Agent + OpenAI Chat Model | 135 |
| 2 | AI Agent + Simple Memory | 86 |
| 3 | AI Agent + HTTP Request | 86 |
| 4 | HTTP Request + OpenAI Chat Model | 79 |
| 5 | OpenAI Chat Model + Simple Memory | 61 |
| 6 | Google Sheets + HTTP Request | 59 |
| 7 | HTTP Request + OpenAI | 43 |
| 8 | AI Agent + Google Sheets | 42 |

---

## Files Included

| File | Description |
| :--- | :--- |
| [`data/n8n-workflows-top-500.json`](./data/n8n-workflows-top-500.json) | 500 normalized workflow records (IDs, titles, descriptions, views, apps, `nodeNames[]`, categories, creators, URLs) |
| [`data/n8n-workflows-top-500.csv`](./data/n8n-workflows-top-500.csv) | Flat spreadsheet-ready CSV version for instant analysis in Excel / Google Sheets |
| [`data/n8n-workflows-top-15-full-json.json`](./data/n8n-workflows-top-15-full-json.json) | Top 15 workflows enriched with **complete importable `workflowJson`** graphs & `nodeTypeCounts` |
| [`data/summary-stats.json`](./data/summary-stats.json) | Pre-computed ecosystem metrics for charts & research |

---

## Fetch the Full 14,138+ Live Dataset (API or MCP)

Run the pure-HTTP Apify Actor (**$2 / 1,000 metadata records**, **+$3 / 1,000 full importable JSON**, 256 MB RAM):

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("gridline-labs/n8n-workflows-scraper").call(run_input={
    "searchQueries": ["AI Agent", "RAG"],
    "sortBy": "views",
    "includeWorkflowJson": True,
    "maxResults": 1000,
})
items = list(client.dataset(run["defaultDatasetId"]).iterate_items())
```

Or attach directly to **Claude Desktop / Cursor** via Apify MCP:
```json
{
  "mcpServers": {
    "apify-n8n-workflows": {
      "url": "https://mcp.apify.com/?tools=gridline-labs/n8n-workflows-scraper",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    }
  }
}
```

---

Built by **[Gridline Labs](https://gridlinelabshq.com)** · Also see **[LangSmith Prompt Hub 500-Prompt Eval Sample](https://github.com/kasparlam/langsmith-prompts-eval-sample)** and **[GridSnap for Chrome](https://gridlinelabshq.com/gridsnap)**.

<!-- GRIDLINE_FUNNEL_FOOTER -->
undefined
