# 🚀 Enterprise Agentic RAG Platform

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"/>
  <img src="https://img.shields.io/badge/LangGraph-Agentic_AI-blueviolet?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/LangChain-121D33?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Groq-GPT--OSS-orange?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Pinecone-Vector_DB-0066FF?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>
</p>

> **Agentic Retrieval-Augmented Generation (RAG) for Context-Grounded Knowledge Discovery**

A FastAPI prototype that retrieves relevant text from an existing Pinecone index and generates answers through a two-step LangGraph workflow.

---

# 📖 Overview

Enterprise knowledge discovery often requires finding relevant evidence before generating an answer. This prototype demonstrates retrieval-augmented question answering using an existing compatible vector index and Groq-hosted GPT-OSS.

The graph follows a fixed retrieve-then-generate sequence rather than autonomous tool routing. It does not implement multi-agent routing, durable chat memory or hybrid keyword/vector search.

---

# 🎯 Business Objectives

- Explore semantic retrieval over indexed document excerpts.
- Ground answers in retrieved context instead of relying on model recall alone.
- Test how questions without relevant evidence are handled.
- Separate retrieval quality from model answer quality.

---

# 🏗 System Architecture

```text
User Question
      │
      ▼
FastAPI WebSocket (/ws/chat)
      │
      ▼
LangGraph Retrieval Node
      │  Hugging Face all-MiniLM-L6-v2
      ▼
Pinecone (up to 3 matching excerpts)
      │
      ▼
LangGraph Generation Node
      │  Groq GPT-OSS
      ▼
Text Answer over WebSocket
```

---

# 🤖 Agentic Workflow

### Query Lifecycle

| Stage | Implementation |
| --- | --- |
| Connect | [FastAPI](app/main.py) accepts text over `/ws/chat`. The root endpoint returns a basic health response. |
| Retrieve | [The retrieval module](app/vector_store/pinecone_db.py) calls Hugging Face for all-MiniLM-L6-v2 embeddings and searches Pinecone for up to three matches. The index must use compatible vectors and a `text` metadata field. |
| Generate | [The graph](app/agent/graph.py) passes the question and context to Groq using openai/gpt-oss-120b by default (override GROQ_MODEL). The prompt asks the model to acknowledge insufficient evidence. |
| Respond | The server sends the answer as a text message over the same socket. |

The graph follows a fixed sequence. It has no autonomous tool selection, multi-agent routing or long-term chat memory.

---

# 🔍 Core Features

## Fixed Graph Query Flow

Two-stage retrieval and generation workflow with a clear context handoff.

## Retrieval-Augmented Generation

Hugging Face embeddings and Pinecone vector similarity search against compatible indexed vectors.

## Context-Grounded Generation

The prompt asks the model to acknowledge insufficient evidence; correctness is not guaranteed.

## WebSocket Response

FastAPI accepts a question and returns a text response over the same socket (not token streaming).

---

# ⚙️ Technology Stack

| Component | Technology |
| --- | --- |
| Backend | FastAPI |
| Orchestration | LangGraph / LangChain |
| Embeddings | Hugging Face all-MiniLM-L6-v2 |
| Vector store | Pinecone |
| LLM | Groq GPT-OSS 120B (configurable) |
| Transport | WebSockets |
| Packaging | Dockerfile |

---

# 🚀 Getting Started

```bash
git clone https://github.com/imarpitajaiswal/enterprise-agentic-rag.git
cd enterprise-agentic-rag
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Configure the variables read by [app/config.py](app/config.py) in your local environment. Keep credentials out of version control.

- `GROQ_API_KEY`
- `GROQ_MODEL` (optional)
- `PINECONE_API_KEY`
- `PINECONE_INDEX_NAME`
- `HF_TOKEN`

Start the development server with `python -m uvicorn app.main:app --host 127.0.0.1 --port 8000`. A [Dockerfile](Dockerfile) is included for the API.

Check `http://127.0.0.1:8000/`, then connect a WebSocket client to `ws://127.0.0.1:8000/ws/chat`. Send a plain-text question whose answer appears in your indexed samples. Repeat with an unrelated question to test the fallback.

---

# ✨ Engineering Highlights

- Modular connection, retrieval and generation stages.
- Configurable Groq model via GROQ_MODEL.
- Uses existing Pinecone metadata rather than inventing document context.
- Health endpoint and separate WebSocket testing.

---

# 💼 Business Applications

- Document knowledge assistance on a curated index.
- Exploring internal knowledge discovery and evidence retrieval.
- Comparing retrieval and answer quality with synthetic test samples.

---

# 📈 Future Roadmap

- Verify Hugging Face, Groq and Pinecone together with a populated test index.
- Improve asynchronous provider handling, exception reporting and logging.
- Add authentication, deployment controls, retrieval evaluation and citations.
- Evaluate hybrid search and chat memory separately if implemented.

---

# 🔍 Limits and Evaluation

The health check alone does not test retrieval or generation. Validate the embedding endpoint, model access and populated index separately. The server logs questions, uses synchronous calls in the socket handler and can surface provider errors. Use non-sensitive samples in a controlled environment.

A useful evaluation separates three questions. Did retrieval find the right document? Did the answer follow the retrieved text? Did the application distinguish missing evidence from a failed service call?

For single-PDF upload and local FAISS indexing, see [Enterprise Document Intelligence](https://github.com/imarpitajaiswal/enterprise-doc-intelligence).

---

# 🎓 Skills Demonstrated

- RAG design and semantic similarity search.
- LangGraph orchestration and FastAPI WebSocket integration.
- Configuration of external embedding, database and LLM services.
- Evidence-grounded prompt design and retrieval evaluation.

---

# 👩‍💻 Author

## Arpita Jaiswal

AI/ML Engineer • Generative AI • Agentic AI • RAG

### Connect

- 🌐 [Portfolio](https://arpita-portfolio-puce.vercel.app/)
- 💻 [GitHub](https://github.com/imarpitajaiswal)
- 💼 [LinkedIn](https://www.linkedin.com/in/imarpitajaiswal/)
- ✍️ [Medium](https://medium.com/@imarpitajaiswal)
- 𝕏 [X](https://x.com/imarpitajaiswal)
