[README (1).md](https://github.com/user-attachments/files/21544731/README.1.md)
# 🧠 Research Paper Finder & Summarizer (Multiagent Multiworkflow in N8N)

A workflow that automates the end-to-end process of discovering and summarizing the latest research papers from [arXiv.org](https://arxiv.org) using **N8N**, **OpenAI**, and **Notion**. Just input a topic—get a list of the most relevant research papers with AI-generated structured summaries.

---

## 🚀 Features

- 🔍 **Topic Input**: User provides a research topic of interest.
- 📚 **Paper Discovery**: Fetches the top 5 relevant research papers from ArXiv using its public API.
- 🤖 **AI Summarization**: Uses OpenAI GPT to summarize the paper abstract into:
  - a one-paragraph summary
  - top 3 key findings
  - real-world applications
- 📝 **Notion Integration**: Automatically logs all paper metadata and generated summaries into a Notion database.
- ⚙️ **Modular Multiagent Workflows**:
  - Paper discovery handled by one workflow (Agent 1).
  - Summarization and storage handled by another workflow (Agent 2).

---

## 🛠️ Tools Used

| Tool      | Purpose                                  |
|-----------|-------------------------------------------|
| N8N       | Workflow automation & multiagent logic    |
| ArXiv API | Paper discovery via search query          |
| OpenAI API| Abstract summarization using GPT-4o-mini  |
| Notion API| Storing results in a structured database  |
| XML/Code  | Parsing ArXiv API XML and transforming it |

---

## 🧩 Workflow Overview

**Workflow 1: Analyst**
- Trigger: Manual or scheduled
- Input: Topic (e.g., "machine learning")
- Step 1: Use ArXiv API to fetch top 5 relevant papers
- Step 2: Parse XML response
- Step 3: Send paper metadata (title, abstract, authors) to a webhook

**Workflow 2: Research Paper Summarizer**
- Trigger: Webhook (receives paper data)
- Step 1: Use OpenAI to summarize abstract in structured JSON format
- Step 2: Reformat the output
- Step 3: Push to Notion database

---

## 📂 Suggested Folder Structure

```
.
├── analyst.json                     # N8N workflow 1 (ArXiv search)
├── research paper finder and summarizer.json  # N8N workflow 2 (summarization & Notion)
├── README.md                        # Project documentation
```

---

## ⚡ Getting Started

1. **Clone the Repository**
2. **Import Workflows into N8N**
   - Go to [n8n.io](https://n8n.io)
   - Import both `.json` files using "Import from File"
3. **Configure API Keys**
   - OpenAI API Key
   - Notion API Integration & database URL
4. **Test the Workflow**
   - Manually trigger Workflow 1 or set a cron scheduler
   - Check your Notion database for outputs

---

## 📌 Use Case Examples

- Students or researchers discovering literature in new domains
- Academic assistants building bibliographies
- Automating research paper reviews in newsletters or blogs

---

## 🧠 Future Improvements

- Add PDF extraction and deeper summarization
- Integrate other academic sources (Semantic Scholar, PubMed, etc.)
- Slack/Telegram alerts for daily summaries

---

## 📜 License

MIT License – feel free to use, modify, and share.
