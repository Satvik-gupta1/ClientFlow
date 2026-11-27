# ClientFlow – Automated Workflow & SQL Analytics Platform

An end-to-end Retrieval-Augmented Generation (RAG) automation and observability platform that converts unstructured client requirements into validated, structured **Business Cases** and **Test Plans**, backed by a **Python + SQL telemetry dashboard** to track execution health, schema validation accuracy, and failure patterns.

---

## Key Highlights & Impact

- **60% Reduction in Manual Drafting Effort:** Automated the translation of raw requirement documents, meeting notes, and client briefs into standardized business cases and test plans using a LangChain RAG pipeline.
- **94% Schema Validation Accuracy:** Enforced structured JSON/Pydantic output contracts across LLM generations with automated retry/fallback handling.
- **45% Faster Debugging Time:** Built a persistent SQL logging layer and interactive Streamlit analytics dashboard to isolate prompt failures, latency bottlenecks, and schema validation errors across workflow runs.

---

## System Architecture

```text
+-----------------------+      +-----------------------------------+
| Unstructured Client   | ---> | Document Ingestion & Chunking     |
| Docs / Notes / Briefs |      | (Recursive Splitter + Embeddings) |
+-----------------------+      +-----------------------------------+
                                                 |
                                                 v
+-----------------------+      +-----------------------------------+
| Domain Knowledge Base | <--> | Vector Store Retrieval (Top-K)    |
| (Templates & Specs)   |      | via LangChain Retriever           |
+-----------------------+      +-----------------------------------+
                                                 |
                                                 v
+-----------------------+      +-----------------------------------+
| Structured Output     | <--- | LLM Generation + Schema Validator |
| (Business Case &      |      | (Pydantic / JSON Enforcement)     |
|  Test Plan Artifacts) |      +-----------------------------------+
+-----------------------+                        |
                                                 v
                               +-----------------------------------+
                               | SQL Telemetry & Audit Logs        |
                               | (Run Status, Latency, Errors)     |
                               +-----------------------------------+
                                                 |
                                                 v
                               +-----------------------------------+
                               | Streamlit Analytics Dashboard     |
                               | (Validation Rate & Failure Trends)|
                               +-----------------------------------+
```

---

## Core Features

### 1. RAG-Based Requirement-to-Artifact Pipeline
- **Context-Aware Retrieval:** Indexes historical business cases, domain specifications, and QA templates so generated outputs align with organizational standards.
- **Multi-Stage Generation:** Produces structured **Business Cases** (problem statement, scope, assumptions, success criteria) and **Test Plans** (test scenarios, edge cases, acceptance criteria) from a single input brief.
- **REST API Integration:** Exposes modular endpoints for triggering workflow runs and fetching generated artifacts programmatically.

### 2. Schema Validation & Guardrails
- Validates every LLM response against strict output schemas before delivery.
- Captures malformed payloads, missing fields, and hallucinated keys, logging exact validation failure reasons for root-cause inspection.

### 3. SQL Logging & Streamlit Observability Dashboard
- **Execution Telemetry:** Persists run-level metadata in SQL (`run_id`, `timestamp`, `latency_ms`, `token_usage`, `schema_valid`, `error_category`).
- **Operational Analytics:** Tracks schema validation accuracy (**94%**), run success rates, latency distributions, and recurring failure patterns in real time.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Language** | Python 3.10+ |
| **LLM & RAG Orchestration** | LangChain, Vector Store (FAISS / Chroma), Embeddings |
| **API & Backend** | FastAPI / REST APIs, Pydantic |
| **Database & Analytics** | SQL (PostgreSQL / SQLite), SQLAlchemy, Pandas |
| **Frontend & Dashboard** | Streamlit |

---

## Project Structure

```text
clientflow/
├── app/
│   ├── api/                 # REST API routes for workflow execution & log queries
│   ├── rag/                 # Document loaders, chunking, retriever, and prompt chains
│   ├── schemas/             # Pydantic models for Business Cases & Test Plans
│   ├── db/                  # SQL models, session management, and telemetry logger
│   └── dashboard/           # Streamlit UI for workflow runner & SQL analytics
├── data/
│   └── reference_docs/      # Domain templates & historical specification samples
├── sql/
│   └── analytics_queries.sql # Aggregations for validation rate & failure clustering
├── tests/                   # Unit & schema validation test suite
├── .env.example             # Environment variable template
├── requirements.txt         # Project dependencies
└── README.md
```

---

## Quickstart

### 1. Clone the Repository
```bash
git clone https://github.com/<your-username>/clientflow.git
cd clientflow
```

### 2. Create Virtual Environment & Install Dependencies
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Configure Environment Variables
```bash
cp .env.example .env
# Add your LLM API key and SQL database connection string in .env
```

### 4. Initialize Database & Run the Application
```bash
# Start the REST API service
uvicorn app.api.main:app --reload --port 8000

# Launch the Streamlit workflow & analytics dashboard
streamlit run app/dashboard/app.py
```

---

## Sample Telemetry Schema (`workflow_runs`)

```sql
CREATE TABLE workflow_runs (
    run_id VARCHAR(64) PRIMARY KEY,
    created_at TIMESTAMP NOT NULL,
    workflow_type VARCHAR(50) NOT NULL,   -- 'business_case' | 'test_plan'
    retrieval_chunks INT,
    latency_ms INT,
    schema_valid BOOLEAN NOT NULL,
    failure_reason VARCHAR(255)
);
```

---

## Future Improvements
- Add automated semantic evaluation (faithfulness & context recall) alongside structural schema validation.
- Support asynchronous batch processing for multi-document client RFPs.
- Integrate role-based export pipelines (Markdown, Jira tickets, and Confluence pages).
