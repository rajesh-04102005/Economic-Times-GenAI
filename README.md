# ET GenAI Platform

A real-time financial intelligence platform that combines live business news, market signals, multi-agent personalization, topic briefings, and culturally adapted multilingual translation.

[![Live Demo](https://img.shields.io/badge/Live-Demo-0A66C2?style=for-the-badge)](https://et-genai-platform.vercel.app/)
[![Frontend](https://img.shields.io/badge/Frontend-React%2019%20%2B%20Vite-1f6feb?style=for-the-badge)](https://et-genai-platform.vercel.app/)
[![Backend](https://img.shields.io/badge/Backend-FastAPI-009688?style=for-the-badge)](https://fastapi.tiangolo.com/)
[![AI Orchestration](https://img.shields.io/badge/AI-LangGraph%20%2B%20Groq-7A3EF0?style=for-the-badge)](https://www.langchain.com/langgraph)

## Live Preview

[Open Live Application](https://et-genai-platform.vercel.app/)

![ET GenAI Platform Preview](https://image.thum.io/get/width/1200/noanimate/https://et-genai-platform.vercel.app/)

## Why This Project Stands Out

- Processes up to 50 live headlines per personalization run and ranks up to 12 high-relevance stories.
- Uses a 3-node multi-agent graph for personalization: Fetch, Filter, Format.
- Supports translation in 3 Indian languages (Hindi, Tamil, Telugu) with cultural adaptation.
- Supports batch translation up to 60 article snippets in a single call.
- Streams real-time agent status to the UI via SSE for transparent user feedback.
- Includes deterministic fallback logic for data-source failures and model-response failures.

## Core Features

| Module | What It Does | Quantitative Detail |
|---|---|---|
| My ET Personalized Feed | User-interest-based autonomous feed generation | Up to 50 raw headlines -> up to 12 final stories |
| News Navigator | Topic briefing + grounded Q&A | 4-block structured briefing: what happened, players, impact, what next |
| Vernacular Engine | Cultural translation for business news | 3 supported languages + 3-5 glossary terms per story |
| Batch Translate | Fast translation for feed cards | Up to 60 items per request |
| Market Widget | Live ticker signals | Multi-symbol yFinance ingestion with short TTL cache |
| Story Arc | Clusters related events into story threads | Keyword and category-linked grouping |

## Architecture Overview

```mermaid
flowchart LR
    U[User] --> FE[React Frontend]
    FE -->|REST| API[FastAPI Backend]

    API -->|Live News| RSS[ET and Regional RSS Feeds]
    API -->|Market Data| YF[Yahoo Finance via yFinance]

    FE -->|SSE /api/my-et/stream| AG[LangGraph Agent Graph]
    AG --> F1[Fetch Node]
    F1 --> F2[Filter Node]
    F2 --> F3[Format Node]
    F3 --> FE

    API --> LLM[Groq Llama-3.3-70B]
    API --> CACHE[In-Memory Cache]
    API --> FALLBACK[Static JSON and Lexical Fallbacks]
```

## Multi-Agent Personalization Flow (My ET)

```mermaid
sequenceDiagram
    participant User
    participant UI as My ET UI
    participant API as FastAPI
    participant Graph as LangGraph
    participant LLM as Groq LLM

    User->>UI: Enter interests + click Generate
    UI->>API: Open SSE stream
    API->>API: Fetch up to 50 live headlines
    API->>Graph: Initialize agent state
    Graph->>UI: status: Fetch started/completed
    Graph->>LLM: Structured relevance filtering
    LLM-->>Graph: Match decisions + reasons
    Graph->>UI: status: Filter completed
    Graph->>UI: status: Format completed
    Graph-->>UI: complete event with ranked feed
    UI-->>User: Render personalized cards
```

## News Navigator Flow

```mermaid
flowchart TD
    A[User Topic Input] --> B[Fetch Related Articles]
    B --> C[Topic Relevance Scoring]
    C --> D[LLM Structured Briefing]
    D --> E[Return Briefing + Sources + Matched Articles]
    E --> F[Follow-up Q and A Endpoint]
    F --> G[Grounded Answer with Citations]
```

## Translation Pipeline

```mermaid
flowchart TD
    I[Article Title, Summary, Content] --> P[Prompt Builder by Language]
    P --> L[Groq Llama-3.3-70B]
    L --> O[JSON Output Validation]
    O --> R[Regional Context + Glossary]
    R --> C[Cache Store]
    C --> U[Translated UI Payload]
```

## Tech Stack

### Frontend
- React 19
- Vite
- React Router
- Vitest + Testing Library

### Backend
- FastAPI
- Pydantic
- LangGraph
- LangChain + langchain-groq
- SSE-Starlette
- feedparser
- yfinance

## Project Structure

```text
et-base/
  backend/
    main.py
    my_et_agent.py
    requirements.txt
    data/
  src/
    api.js
    App.jsx
    pages/
    components/
  public/
  package.json
  vite.config.js
```

## Local Setup

### 1) Frontend

```bash
npm install
npm run dev
```

### 2) Backend

```bash
cd backend
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

## Environment Variables

Create a local `.env` file (never commit this):

```env
GROQ_API_KEY=your_groq_key
```

## API Snapshot

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/articles` | GET | Live articles with category/language support |
| `/api/articles/{article_id}` | GET | Fetch single article |
| `/api/market-data` | GET | Live market ticker data |
| `/api/story-arc` | GET | Clustered story threads |
| `/api/news-navigator` | POST | Generate structured topic briefing |
| `/api/news-navigator/ask` | POST | Ask grounded follow-up question |
| `/api/translate` | POST | Translate one article with adaptation |
| `/api/translate-batch` | POST | Translate batch article snippets |
| `/api/my-et/stream` | GET (SSE) | Stream multi-agent personalization |
| `/api/ui-translations` | GET | UI language dictionary |
| `/api/health` | GET | Service and datasource health |

## Testing

### Frontend tests

```bash
npm run test
```

### Backend tests

```bash
cd backend
pytest -q
```

## Performance and Reliability Notes

- Parallel feed/ticker retrieval using thread pools.
- In-memory cache with different TTL values for articles, market data, and translation output.
- Lexical fallback when personalization LLM cannot produce relevance matches.
- Structured JSON validation and fallback summaries for robust navigator output.
- SSE channel emits status + completion events for predictable UI state transitions.

## Live Demo

- https://et-genai-platform.vercel.app/

## Team Contribution Focus

This implementation includes major ownership on:
- News Navigator (briefing and grounded Q&A)
- Full translation engine (single + batch, cultural adaptation, glossary)
- Personalized feed with multi-agent architecture and SSE status streaming

## License

For hackathon and educational usage.
