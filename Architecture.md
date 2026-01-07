# Architecture

Ingenious Studio follows a **local-first RAG + agent architecture**.

---

## High-Level Overview

User interacts via:
- GUI (Electron)
- CLI

Both feed into a shared core engine.

User
├── GUI
├── CLI
↓
Core Orchestrator
├── Document Loader
├── Vector Store
├── LLM Interface
└── GitHub Agent Engine


---

## Document Pipeline (RAG)

1. Load document
2. Split into chunks
3. Generate embeddings
4. Store in local vector database
5. Perform similarity search on query
6. Inject context into LLM prompt

---

## GitHub Agent Flow

1. Fetch issue data
2. Clone repository locally
3. Create feature branch
4. Generate code changes using LLM
5. Commit changes
6. Open Pull Request
7. Display diff for review

---

## Storage

- Vector data: Local vector DB (Chroma / Qdrant)
- Settings: Local config file
- Logs: Structured JSON logs on disk

---

## External Dependencies

- LLM APIs (user-provided keys)
- GitHub API

No backend servers.

