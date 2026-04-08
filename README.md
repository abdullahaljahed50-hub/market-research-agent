# 🔍 Market Research Agent

> An automated n8n workflow that researches local businesses via Google Maps, scrapes reviews, and delivers AI-powered market analysis reports to your inbox.

---

## 📌 Overview

**Market Research Agent** is a no-code/low-code automation workflow built with [n8n](https://n8n.io/). Given a business category and location via a form submission, it:

1. Searches Google Maps using SerpApi for relevant businesses
2. Extracts structured business data
3. Loops through each result and scrapes customer reviews
4. Aggregates and combines all review content
5. Passes everything to an AI Agent (powered by Google Gemini) for analysis
6. Sends a comprehensive market research report to your Gmail inbox

---

## 🧩 Workflow Architecture

```
Form Submission
    └── User Input Configuration
        └── Google Maps Search (SerpApi)
            └── Enhanced Extract Data
                └── Loop Over Items (×5)
                    ├── Get Reviews Content
                    └── Enhanced Combine Data
                        └── Aggregate
                            └── Code in JavaScript
                                └── AI Agent (Google Gemini)
                                    └── Send Gmail Report
```

---

## ✨ Features

- 📍 **Google Maps Integration** — Finds top local businesses by category and location
- 🔁 **Loop-based Review Scraping** — Iterates over each business to collect customer reviews
- 🤖 **AI-Powered Analysis** — Uses Google Gemini via n8n's AI Agent node for intelligent market insights
- 📧 **Automated Email Delivery** — Sends the final report directly to Gmail
- 🧹 **Data Aggregation** — Combines and cleans raw data before AI processing

---

## 🛠️ Prerequisites

- [n8n](https://n8n.io/) (self-hosted or cloud)
- [SerpApi](https://serpapi.com/) account and API key
- [Google AI Studio](https://aistudio.google.com/) API key (for Gemini)
- Gmail account with OAuth2 configured in n8n

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/your-username/market-research-agent.git
cd market-research-agent
```

### 2. Configure environment variables

```bash
cp .env.example .env
```

Edit `.env` and fill in your credentials (see [Environment Variables](#-environment-variables)).

### 3. Run with Docker

```bash
docker-compose up -d
```

n8n will be available at `http://localhost:5678`

### 4. Import the workflow

1. Open n8n at `http://localhost:5678`
2. Go to **Workflows → Import from file**
3. Upload `market-research-agent.json`
4. Configure the credentials (SerpApi, Google Gemini, Gmail) inside the workflow nodes
5. Activate the workflow

---

## 🔐 Environment Variables

| Variable | Description | Required |
|---|---|---|
| `N8N_BASIC_AUTH_USER` | n8n dashboard username | ✅ |
| `N8N_BASIC_AUTH_PASSWORD` | n8n dashboard password | ✅ |
| `SERPAPI_API_KEY` | Your SerpApi key for Google Maps search | ✅ |
| `GOOGLE_GEMINI_API_KEY` | Google AI Studio API key for Gemini model | ✅ |
| `GMAIL_CLIENT_ID` | Gmail OAuth2 Client ID | ✅ |
| `GMAIL_CLIENT_SECRET` | Gmail OAuth2 Client Secret | ✅ |
| `GMAIL_REFRESH_TOKEN` | Gmail OAuth2 Refresh Token | ✅ |
| `N8N_HOST` | Host for n8n (default: `localhost`) | ⚙️ |
| `N8N_PORT` | Port for n8n (default: `5678`) | ⚙️ |
| `N8N_PROTOCOL` | Protocol (`http` or `https`) | ⚙️ |
| `WEBHOOK_URL` | Public webhook URL (for form trigger) | ⚙️ |
| `DB_TYPE` | Database type (default: `sqlite`) | ⚙️ |
| `DB_POSTGRESDB_HOST` | Postgres host (if using Postgres) | ❌ |
| `DB_POSTGRESDB_PORT` | Postgres port | ❌ |
| `DB_POSTGRESDB_DATABASE` | Postgres database name | ❌ |
| `DB_POSTGRESDB_USER` | Postgres user | ❌ |
| `DB_POSTGRESDB_PASSWORD` | Postgres password | ❌ |

---

## 📁 Project Structure

```
market-research-agent/
├── market-research-agent.json   # n8n workflow export
├── docker-compose.yml           # Docker Compose configuration
├── Dockerfile                   # Custom Docker image (optional)
├── .env.example                 # Environment variable template
├── .env                         # Your local env config (git-ignored)
├── .gitignore                   # Git ignore rules
└── README.md                    # This file
```

---

## 📬 Output Example

The AI Agent generates a structured report containing:

- 📊 **Business Overview** — List of top businesses found
- ⭐ **Review Summary** — Aggregated customer sentiment per business
- 📈 **Market Insights** — Trends, gaps, and competitive analysis
- 💡 **Recommendations** — Actionable suggestions based on findings

The report is sent directly to your configured Gmail address.

---

## 🔧 Customization

- **Change the AI model** — Swap Google Gemini for OpenAI GPT or Claude inside the AI Agent node
- **Adjust loop count** — The workflow loops 5 items by default; edit the Loop node to increase coverage
- **Change the trigger** — Replace the form trigger with a webhook, schedule, or API call
- **Export format** — Modify the JavaScript node to output Markdown, HTML, or JSON

---

## 🤝 Contributing

Pull requests are welcome! For major changes, please open an issue first to discuss what you'd like to change.

---

## 📄 License

[MIT](LICENSE)

---

## 👤 Author

Built with ❤️ using [n8n](https://n8n.io/), [SerpApi](https://serpapi.com/), and [Google Gemini](https://deepmind.google/technologies/gemini/).
