# Karen — Personal AI Assistant

> **Note:** This is the public documentation repository for Karen. The source code is private. Architecture, design decisions, and demos are all here.

---

## What is Karen?

Karen is a personal AI assistant I built for myself — something that actually does things rather than just answering questions.

You can tell Karen to set a reminder, send an email, play music on Spotify, or research a topic — and it handles it end-to-end. It runs on your machine, talks back (voice output), listens to you (voice input), and remembers past conversations.

Under the hood it's a multi-agent system built on LangGraph, with each capability handled by a dedicated agent that decides what tools to call, in what order, and whether to ask for confirmation before acting.

---

## What it can do

| Capability | How it works |
|---|---|
| **Reminders** | Natural language scheduling — "remind me in 2 hours" or "at 10 PM tonight". Fires via Celery + Redis even if Karen is idle. |
| **Email** | Compose and send via Gmail (through an MCP server). Asks for confirmation before sending — always. |
| **Music** | Controls Spotify — search, play, pause, skip, queue tracks. No confirmation gate; wrong track is cheap to fix conversationally. |
| **Research** | Plan-and-execute agent that breaks a query into steps, researches each, and synthesizes an answer. |
| **Conversation + RAG** | Talks to you using hybrid retrieval (BM25 + vector search) over your personal documents. |
| **Memory** | Remembers every conversation — short-term window + long-term semantic memory extracted per exchange. |
| **Voice I/O** | Speak or type your input — mic capture via Whisper / Google STT, responses via TTS. |
| **Multi-persona** | Three personas: Karen (formal), Friday (warm), Eve (expressive). |

---

## Architecture

### How a request flows

```
User Input (voice or text)
        ↓
  [RouterAgent]          Binary classification: "conversation" or "action"
        ↓
  [SupervisorAgent]      Classifies action type → reminder / email / music / research / ...
        ↓                               ↓
  [conversation_graph]        [action_handler]
  similarity_search               Routes to the right agent subgraph
  → generate_response             (each runs its own ReAct loop or plan-execute)
        ↓                               ↓
        └──────→ [MemoryAgent] ←────────┘
                 store_memory (every exchange, every route)
                        ↓
                       END
```

### Agent subgraphs

**ReAct agents** (Reminder, Music, Email):
```
agent (LLM + tools) → should_continue → tools → agent (loop)
                                       → extract → END
```

**Email adds human-in-the-loop gates:**
```
agent → should_continue ─ "ask"    → ask_node     [interrupt: clarifying question]
                        ─ "tools"  → confirm_node  [interrupt: approve before send]
                        ─ "end"    → extract → END
```

**Research uses plan-and-execute:**
```
plan → execute steps → synthesize → END
```

**Conversation uses hybrid RAG:**
```
similarity_search (BM25 + Qdrant via RRF) → generate_response → speak/return
```

### System components

```
Karen (this project)
  ├── LangGraph orchestration
  ├── LLM server (FastAPI, Groq API or local HuggingFace)
  ├── Memory engine (short-term deque + Qdrant episodic + semantic)
  ├── Hybrid retriever (BM25 + Qdrant, fused via RRF)
  ├── Celery + Redis (reminder scheduling)
  ├── SQLite (reminder persistence)
  ├── MCP client (connects to Veronica)
  └── Interfaces: CLI, Discord bot, REST API

Veronica (separate project, separate deployment)
  └── MCP server exposing Gmail, Spotify, and future integrations
```

Karen is an MCP *client*. Veronica is the infrastructure layer — any project can connect to it. Karen never calls Gmail or Spotify directly.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Agent orchestration | LangGraph |
| LLM providers | Groq API (default), local HuggingFace models |
| Vector store | Qdrant (local file-based) |
| Keyword search | BM25 (in-memory, rebuilt on startup) |
| Retrieval fusion | Reciprocal Rank Fusion (RRF) |
| Task queue | Celery + Redis |
| Database | SQLite (SQLAlchemy) |
| LLM server | FastAPI |
| External integrations | MCP (Model Context Protocol) via SSE |
| Voice input | SpeechRecognition + Whisper (Groq) |
| Voice output | TTS (pyttsx3) |
| Deployment | GCP Compute Engine, Docker, GitHub Actions CI/CD |

---

## Known Limitations

- No production checkpointer — uses `InMemorySaver`, so conversation state doesn't survive a restart
- No Alembic migrations — schema changes require deleting the DB
- Celery task deduplication not implemented — duplicate fire tasks possible if Karen restarts before a reminder fires (harmless due to `is_done` check, but wasteful)
- Cross-encoder reranking not yet added to the RAG pipeline
- API webhook for reminder notifications not implemented

---

## Demo

> Demo videos coming soon.

---

*Source code is private.*
