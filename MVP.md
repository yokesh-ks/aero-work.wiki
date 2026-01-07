# MVP Scope

The MVP focuses on **two high-impact developer workflows**, intentionally scoped to ensure quality, speed, and clarity.

---

## 1. AI Document Assistant (Notebook-Style)

Allows developers to upload documents and query them using AI.

### Features

- Upload PDFs, text files, and code files
- Chunk and embed content
- Store embeddings locally
- Ask questions via chat interface
- Generate concise summaries

### How It Works

1. Documents are parsed and split into chunks
2. Each chunk is embedded using an LLM embedding model
3. Embeddings are stored in a local vector database
4. On query, relevant chunks are retrieved
5. Retrieved context is injected into the LLM prompt

### RAG Pipeline Diagram

```mermaid
sequenceDiagram
    participant User
    participant UI as Desktop GUI
    participant Loader as Document Loader
    participant Vector as Vector Store
    participant LLM as LLM API

    User->>UI: Upload documents
    UI->>Loader: Parse & chunk documents
    Loader->>LLM: Generate embeddings
    LLM-->>Loader: Embeddings
    Loader->>Vector: Store embeddings

    User->>UI: Ask question
    UI->>Vector: Similarity search
    Vector-->>UI: Relevant chunks
    UI->>LLM: Prompt + retrieved context
    LLM-->>UI: Answer
    UI-->>User: Display response
```

### Included in MVP

- Local ingestion
- RAG-based Q&A
- Basic summarization

### Explicitly Out of Scope

- Podcast or audio generation
- Cross-document relationship graphs
- Collaboration features

---

## 2. AI GitHub Automation

Enables AI agents to assist with GitHub workflows.

### MVP Capabilities

- Connect GitHub via Personal Access Token
- List issues
- Assign an issue to an AI agent
- Agent workflow:
  1. Create feature branch
  2. Modify code using LLM
  3. Commit changes
  4. Open Pull Request
- Display Git diff for review

### Design Rule

> AI never merges. Humans approve everything.

---

## 3. Bring Your Own Model (BYOM)

- Users supply their own API keys
- Supported initially:
  - OpenAI
  - Anthropic (Claude)
- Used for:
  - Embeddings
  - Chat completion
  - Agent reasoning

No hosted models. No forced subscriptions.

---

## 4. Desktop & Developer Tooling

- Cross-platform desktop app (Electron)
- Full CLI support
- Verbose logging
- Prompt and response visibility
- Diff-based code review
