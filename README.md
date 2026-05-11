# 🔍 Job Search Automation Agent

> An intelligent job search agent built with **n8n** that automatically finds, filters, and delivers relevant job listings — fully automated, no manual searching needed.

---

## 🚀 What It Does

This agent runs on a schedule and handles the entire job search pipeline end-to-end:

1. **Fetches** live job listings from real APIs based on role and skills
2. **Filters** results by job title, location, and tech stack
3. **Deduplicates** listings to avoid repeat notifications
4. **Formats** structured output with job title, company, link, and salary
5. **Delivers** results via webhook or email notification

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| n8n | Workflow automation engine |
| REST APIs | Live job data fetching |
| HTTP Request Node | API calls & response parsing |
| Filter Node | Role & skill-based filtering |
| Webhook / Gmail Node | Output delivery |

---

## 📸 Workflow Preview

> *(Add a screenshot of your n8n workflow here)*

```
[Cron Trigger] → [HTTP Request: Fetch Jobs] → [Filter by Role] → [Deduplicate] → [Format Output] → [Send via Webhook]
```

---

## ⚙️ How to Run

1. Import `workflow.json` into your n8n instance
   - Open n8n → Click **+** → **Import from file**
2. Set your API credentials in the HTTP Request node
3. Update the Filter node with your target role/skills
4. Activate the workflow

---

## 📂 Project Structure

```
job-search-agent/
├── workflow.json       # n8n workflow export
├── README.md           # Project documentation
└── sample_output.json  # Example job listing output
```

---

## 💡 Key Concepts Demonstrated

- **Multi-stage agentic pipeline** — data acquisition → reasoning → structured output
- **Live, non-mocked environment** — real API calls, real job data
- **Modular workflow design** — each node has a single responsibility
- **Error handling** — malformed responses and empty results handled gracefully

---

## 👤 Author

**Sudharshan MS**
🔗 [github.com/sudhu485](https://github.com/sudhu485)
📍 Bengaluru, India
