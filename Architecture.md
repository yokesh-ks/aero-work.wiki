# Architecture

Ingenious Studio follows a **local-first RAG + agent architecture**.

---

## High-Level Overview

Ingenious Studio is a **desktop-first application** where the user interacts through a graphical interface.

All actions are routed through a central orchestration layer that coordinates:
- document ingestion and retrieval (RAG),
- AI model interactions,
- GitHub automation workflows.

The system is designed to run **entirely on the local machine**, with external calls only to explicitly configured APIs.


### System Architecture Diagram

```mermaid
flowchart TD
    User[User]

    User --> GUI[Desktop GUI]

    GUI --> Core[Core Orchestrator]

    Core --> DocLoader[Document Loader]
    Core --> VectorDB[Local Vector Store]
    Core --> GHAgent[GitHub Agent Engine]
    Core --> LLM[LLM Interface]

    DocLoader --> VectorDB
    VectorDB --> Core

    LLM --> ExternalLLM[LLM APIs]
    GHAgent --> GitHub[GitHub API]

    subgraph Local Machine
        GUI
        Core
        DocLoader
        VectorDB
        GHAgent
    end
```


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

No backend servers are required.  
All application state and data remain local to the user’s machine.




