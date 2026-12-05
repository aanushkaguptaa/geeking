# Project brief

An open-source visual workbench for building and benchmarking AI pipelines. Users drag configurable components onto a canvas, connect their typed ports, and run the resulting pipeline. They can inspect what each node received and produced, then evaluate how a change to a prompt, retrieval step, or agent affects quality, speed, and cost. The project is released under the MIT license.

## Canvas and execution

The canvas supports plain LLM pipelines, retrieval-augmented generation (RAG), and agents. Node inputs and outputs are described by Pydantic models, and connections are validated against those models. Graphs can branch, merge, run paths in parallel, evaluate conditions, and loop. The UI highlights active nodes and streams output where the provider supports it. Inputs and outputs presented to users are text in v1.

Ports carry one of these types:

| Port type | Carries |
|---|---|
| `text` | A string |
| `document` | Text extracted from an uploaded file, with its file name and metadata |
| `chunks` | A list of text chunks with metadata and, after retrieval, scores |
| `messages` | Conversation history or a summary |
| `structured` | A JSON object validated against a schema, such as an object with a `sql` field |

When the user runs a pipeline, the backend compiles the saved React Flow graph into a LangGraph `StateGraph` and executes it. Pipelines are saved on the server as the user edits them. Each run stores a snapshot of the graph it ran.

If any node fails, the whole run stops and is marked failed. Results from nodes that already finished are kept. Users cannot cancel a run in v1.

## Components

- **LLM.** A Groq-hosted GPT-OSS model (`openai/gpt-oss-120b` or `openai/gpt-oss-20b`) accessed through the OpenAI SDK. Each node has a prompt and system-prompt editor, with settings for temperature, output tokens, and reasoning effort (low, medium, high).
- **Agents and tools.** An agent is an LLM node with tools attached. Web search can be enabled per node. It uses DuckDuckGo through the free `ddgs` package, throttled to stay under DuckDuckGo's rate limits. Each search counts as a tool call, not an LLM call. One agent can call another as a tool or pass its output to the next agent.
- **Memory.** Nodes can pass conversation history or a summary to subsequent nodes.
- **Ingestion and retrieval.** Users can upload documents and build an ingestion pipeline that loads, chunks, embeds, and stores text. They can then build a query pipeline that retrieves relevant chunks and generates an answer. Both use the same canvas. Supported uploads are `.txt`, `.md`, and `.pdf`; PDFs must contain a text layer. Embeddings come from Nomic via LangChain or the Hugging Face API, and the user picks the embedding model.
- **Databases.** v1 integrates Supabase Postgres and Qdrant. MongoDB Atlas follows after v1. Agent database tools are read-only. For example, an LLM can produce a structured object with a `sql` field and pass that field to a Postgres read node. The backend parses the query with `sqlglot`, allows only a single `SELECT`, and runs it with a read-only database role against a sample schema. Ingestion writes and the workbench’s own persistence are separate from agent tools.

## Data isolation

All databases belong to the host; visitors cannot connect their own in v1.

- **Qdrant.** One collection per embedding model, because each model produces vectors of a different size. Every vector carries a `session_id` payload field indexed as the tenant key, and every query filters on it.
- **Postgres read tool.** Queries a shared sample schema through a read-only role. Visitors cannot write to it.
- **Workbench storage.** Every table carries `session_id`.
- **Retention.** A session's pipelines, uploads, vectors, and runs are deleted after 7 days without activity.

## API

The API is REST with JSON bodies. Live run output uses server-sent events (SSE). Every endpoint has typed Pydantic request and response models.

| Endpoint | Purpose |
|---|---|
| `GET /components` | Lists every node type with its settings and port types, generated from the Pydantic models |
| `POST`, `GET`, `PUT /pipelines` | Saves and loads pipelines. The backend validates the graph on save and returns errors |
| `POST /runs` | Starts a run of a saved pipeline, snapshots the graph, and returns a `run_id` |
| `GET /runs/{id}/events` | SSE stream of node start, tokens, node result, metrics, and run end. Supports `Last-Event-ID` for reconnecting |
| `GET /runs/{id}` | The stored run: per-node inputs, outputs, metrics, and rating |
| `POST /uploads` | Uploads a document for ingestion |
| `POST /datasets` | Creates a golden dataset |
| `GET /runs/export.xlsx` | Exports run history and golden-dataset results |

## Hosted limits

| Setting | Value |
|---|---:|
| Input ceiling, including system prompt, history, schema, and retrieved text | 8,000 tokens/call |
| Output allowance | 1,000 by default, adjustable up to 5,000 |
| LLM calls per browser session | 4/minute and 20/rolling 24 hours |
| LLM calls per pipeline run, including retries and agent follow-ups | 8 |
| Concurrent LLM calls per browser session | 1 |
| Upload size | 2 MB per file |
| Uploaded files per session | 10 |
| Stored chunks per session | 500 |
| Web searches per pipeline run | 5 |

Limits apply to actual requests, including retries and agent follow-ups. Calls are recorded in the database, and the rolling windows are counted from those records, so limits survive restarts and work across several workers. LangGraph's recursion limit also stops runaway loops. The host's Groq account quota can constrain a call further; the backend honours Groq's 429 responses and retry headers. When capacity is temporarily exhausted, the UI shows when the visitor can try again.

## Benchmarking and history

- Record input and output tokens, elapsed time, and cost per node and per run. Use provider-reported token counts where available and label estimates **(est.)**. Database costs are excluded.
- Calculate model cost from a pricing table. The table is pre-filled with Groq's published prices, and each session can override them.
- Store every node's input, output, metrics, and status for every run, along with the pipeline version, so users can inspect an earlier result after editing the graph.
- Quality is rated manually, 1 to 5, with free-text notes. Users can enter a small golden dataset with expected answers and review its outputs against them. Include sample datasets to get started.
- Export run history and golden-dataset results to Excel for manual verification.

## Stack and deployment

| Layer | Choice |
|---|---|
| Frontend | Next.js, React, React Flow |
| Backend | FastAPI, Python, Pydantic |
| Orchestration | LangChain and LangGraph |
| Internal storage | One `DATABASE_URL` setting for SQLite locally or Supabase Postgres when deployed |
| Vector storage | Qdrant (container locally, Qdrant Cloud when deployed) |
| CI | GitHub Actions on every pull request: `ruff` and `pytest` for the backend; lint, type check, and build for the frontend |

The repository is a monorepo with `frontend/` and `backend/`.

The public deployment should open with sample data so a visitor can try a pipeline within seconds. Each browser gets an anonymous session through a server-issued cookie. Pipelines, datasets, uploads, and runs are stored on the server and scoped to that session so they survive a page reload. API keys and connection strings live in environment variables.

The local setup target is to clone the repository, copy `.env.example` to `.env` and add a Groq key, then run `docker compose up`.

## Future scope

Potential extensions include MongoDB Atlas, MCP support, LLM-as-judge scoring, automatic answer matching against golden datasets, run cancellation, re-running a pipeline from a chosen node, A/B and multi-pipeline comparisons on a shared dataset, charts and leaderboards, and a component plugin SDK. Other possibilities include connecting visitors' own databases, additional database integrations, standalone pipeline API deployments, authentication, multi-user workspaces, and sharing. Advanced metrics include recall@k, precision, faithfulness, time to first token, and tool-call success rate.

Custom code nodes, non-text inputs and outputs other than text extracted from uploaded documents, and database cost tracking are outside the project scope.
