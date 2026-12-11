# AI Research Assistant

A multi-agent system that searches the web, summarizes the findings and writes a cited research report, with a Gradio interface.

## How it works

```mermaid
flowchart LR
    A[Topic] --> B[Search agent]
    B --> C[Summarizer agent]
    C --> D[Report agent]
    D --> E[Markdown report]
```

| Agent | Job |
|---|---|
| Search | Plans 3 search queries and collects unique results |
| Summarizer | Extracts key findings with source numbers |
| Report | Writes a structured report; references are added by code |

## Tech stack

Python, Gradio, Google Gemini API (`google-genai`), DuckDuckGo search (`ddgs`)

## Setup

Requires Python 3.10 or newer.

```bash
git clone https://github.com/YOUR_USERNAME/ai-research-assistant.git
cd ai-research-assistant
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env           # Windows: copy .env.example .env
```

Add your Gemini API key to `.env`, then run `python app.py` and open the link it prints.

## Features

- Live progress for each agent
- Findings and report in separate tabs
- Report download as Markdown
- Retry on failed model calls

## Limitations

- Reads search snippets only, not full web pages
- Citations can be attached to the wrong claim, so verify important ones
- Web content may contain prompt injection; the prompt guard only reduces the risk

## Future improvements

- Fetch and read full pages
- Add a fact-checking agent
- Export to PDF
