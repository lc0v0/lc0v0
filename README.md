# Hi, I'm lc0v0

Backend-focused developer building **AI applications, agent workflows, and practical full-stack systems**.

I like turning ambiguous ideas into working software with clear boundaries: LLM tools, shared backend actions, durable data, observable failures, and verification that goes beyond "it compiles."

## Focus

- **Backend engineering**: Python, FastAPI, TypeScript, Node.js
- **Agent systems**: LangGraph, LangChain, tool calling, agent context, shared action layers
- **Data and retrieval**: PostgreSQL, Drizzle ORM, PGlite, Milvus, hybrid RAG
- **Delivery**: REST/HTTP APIs, database migrations, Docker Compose, automated tests, production builds

## Representative Work

### [Agent Native Decision Log](https://github.com/lc0v0/agent-native-decision-log)

A compact Agent-Native application where the UI, agent, CLI, and HTTP API share the same actions and SQL-backed data.

Backend details:

- Owner-scoped CRUD actions and server-side input/output contracts
- Drizzle schema with named, append-only migrations
- Local PGlite by default, PostgreSQL-ready
- Agent tools and page context wired to the same domain operations
- Unit tests, HTTP lifecycle verification, and production build checks

### [Policy Copilot](https://github.com/lc0v0/policy-copilot)

An AI insurance advisor focused on tool calling, clause retrieval, conversation persistence, and backend infrastructure.

Backend details:

- FastAPI + LangGraph agent with product, clause, and plan tools
- PostgreSQL-backed conversation checkpoints
- Hybrid RAG pipeline with Milvus dense/sparse retrieval and reranking
- Service/repository layering and lazy RAG initialization
- Docker Compose infrastructure for PostgreSQL, Milvus, etcd, MinIO, and Attu

## How I Work With Agents

I use coding agents to accelerate implementation, but I keep responsibility for the result:

1. Frame the problem and split it into small, testable changes.
2. Give the agent enough context, constraints, and source material.
3. Review critical code paths, security boundaries, and data migrations.
4. Verify with type checks, tests, builds, API calls, and real browser checks.
5. Treat failures as useful feedback and keep iterating until the deliverable works.

## Contact

- GitHub: [@lc0v0](https://github.com/lc0v0)
