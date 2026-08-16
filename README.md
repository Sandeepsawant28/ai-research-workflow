# AI Research Workflow

An automated multi-agent research pipeline built with [n8n](https://n8n.io), combining web search and AI synthesis to generate daily research summaries — delivered by email and logged to a spreadsheet.

## How It Works

1. **Schedule Trigger** — Runs the workflow automatically on a set schedule.
2. **Edit Fields** — Defines the research topic to search for.
3. **Research Agent** (Tavily API) — Searches the web for recent, relevant results on the topic.
4. **Synthesis Agent** (Groq + LLaMA) — Analyzes the search results and produces a structured summary with key findings and cited sources.
5. **Gmail** — Sends the generated summary as an email.
6. **Google Sheets** — Logs the date, topic, and summary as a new row for record-keeping.

## Workflow Diagram
