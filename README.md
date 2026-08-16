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

Schedule Trigger → Edit Fields → Research Agent (Tavily) → Synthesis Agent (Groq) → Gmail → Google Sheets

## Tools & Services Used

- **n8n** — workflow automation platform
- **Tavily API** — web search
- **Groq API** — LLM inference (LLaMA models)
- **Gmail API** — email delivery
- **Google Sheets API** — logging

## Setup

1. Import `Research Workflow.json` into your n8n instance.
2. Add credentials for:
   - Tavily API key
   - Groq API key
   - Gmail OAuth2
   - Google Sheets OAuth2
3. Update the `topic` field in the Edit Fields node to your desired research subject.
4. Activate the workflow to run on your chosen schedule.

## Author

Sandeep Sawant
