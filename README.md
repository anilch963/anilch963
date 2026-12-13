### Hi, I'm Anil 👋

Senior AI Engineer in Bengaluru with about 8 years of experience, the last 3+ focused on **agentic AI and RAG**. I build multi-agent systems with LangGraph and MCP, retrieval pipelines that are measured rather than guessed at, and the FastAPI + React + PostgreSQL around them.

**Stack:** Python · FastAPI · LangGraph · LangChain · MCP · OpenAI · ChromaDB · pgvector · PostgreSQL · React · TypeScript · Docker

**Certifications:** Azure AI Engineer Associate · Google Cloud

---

### Featured projects

#### [Hypermarket AI Platform](https://github.com/anilch963/hypermarket-ai)

Operations assistant for a 20-store hypermarket chain. A LangGraph supervisor coordinates 13 specialist agents that reach every system through 5 MCP servers (SQL, internal APIs, external APIs, RAG, notifications).

Highlights: JWT + RBAC, four-eyes approvals with a LangGraph interrupt, PII masked by role, prompt-injection screening, live WebSocket trace, evaluation harness with CI quality gates, 164 tests.

`LangGraph` `MCP` `FastAPI` `PostgreSQL` `React` `RAG`

#### [Anil Bank – multi-agent banking assistant](https://github.com/anilch963/multi-agent-banking-assistant)

15-agent assistant for accounts, cards, deposits, loans, fraud and spending analytics, built with safety as the main design goal: the model never sees or chooses the customer ID, writes are proposals that only the customer can confirm, text-to-SQL runs on a per-customer sandbox, and all money arithmetic happens in code, not in the LLM.

`LangGraph` `MCP` `ChromaDB` `text-to-SQL` `FastAPI`

#### [Research Intelligence Platform](https://github.com/anilch963/Research-Intelligence-Platform)

Question answering over company documents with inline citations. Hybrid retrieval (BM25 + vector, fused with weighted Reciprocal Rank Fusion) so exact tokens like error codes and tickers aren't missed, and every retrieval change is scored with RAGAS (faithfulness, answer relevancy, context precision).

`RAG` `LangChain` `ChromaDB` `BM25` `RAGAS` `React`

#### [FastAPI Microservices Starter](https://github.com/anilch963/fastapi-microservices-starter)

Production-style FastAPI boilerplate: async SQLAlchemy + Alembic, Pydantic v2, JWT/OAuth2, rate limiting, structured logging, health checks, Celery background tasks and tests.

`FastAPI` `SQLAlchemy` `Celery` `Docker`

---

### Connect

[LinkedIn](https://www.linkedin.com/in/anilch001) · anilch963@gmail.com
