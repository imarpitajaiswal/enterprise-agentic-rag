# Enterprise Agentic RAG

A FastAPI prototype for answering questions over an existing Pinecone index. A two-step LangGraph workflow retrieves relevant text and then asks a language model to answer from that context.

## Request flow

| Stage | Implementation |
| --- | --- |
| Connect | [FastAPI](app/main.py) accepts text over `/ws/chat`. The root endpoint returns a basic health response. |
| Retrieve | [The retrieval module](app/vector_store/pinecone_db.py) calls Hugging Face for all-MiniLM-L6-v2 embeddings and searches Pinecone for up to three matches. The index must use compatible vectors and a `text` metadata field. |
| Generate | [The graph](app/agent/graph.py) passes the question and context to Groq using openai/gpt-oss-120b by default (override GROQ_MODEL). The prompt asks the model to acknowledge insufficient evidence. |
| Respond | The server sends the answer as a text message over the same socket. |

The graph follows a fixed sequence. It has no autonomous tool selection, multi-agent routing or long-term chat memory.

## Local development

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

## Limits and evaluation

The health check alone does not test retrieval or generation. Validate the embedding endpoint, model access and populated index separately. The server logs questions, uses synchronous calls in the socket handler and can surface provider errors. Use non-sensitive samples in a controlled environment.

A useful evaluation separates three questions. Did retrieval find the right document? Did the answer follow the retrieved text? Did the application distinguish missing evidence from a failed service call?

For single-PDF upload and local FAISS indexing, see [Enterprise Document Intelligence](https://github.com/imarpitajaiswal/enterprise-doc-intelligence).
