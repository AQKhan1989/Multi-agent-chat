# Simple Multi‑Agent Chat System (Professional Edition)

A complete, production‑quality reference project that implements a **Coordinator (Manager)** orchestrating three worker agents — **Research**, **Analysis**, and **Memory** — over a **structured memory** layer with **vector similarity + keyword search**, adaptive decision‑making, retry/fallbacks, rich tracing, tests, containerization, and pre‑generated scenario outputs.

> ✅ Runs locally or in Docker.  
> ✅ Clean architecture & interfaces.  
> ✅ Traceable decisions.  
> ✅ Optional LLM (Groq) planning with graceful fallback (off by default).

---

## Objectives & Scope

- **Accept natural‑language questions** via API or scenario runner.
- **Decompose tasks** and coordinate agents with explicit sequencing.
- **Persist context & knowledge** to a structured memory layer.
- **Produce traceable outputs** showing the collaboration and high‑level reasoning.

---

## System Components

### 1) Coordinator (Manager) — `src/coordinator.py`
- Receives the question, performs **complexity analysis**, and builds a **plan**:  
  `["memory"]` | `["research"]` | `["research", "analysis"]`
- Routes subtasks and **coordinates dependencies**.
- Maintains **conversation context** and writes **agent state** notes.
- **Fallbacks**: if data is missing, it gracefully degrades (e.g., use question tokens).

### 2) Worker Agents — `src/agents.py`
- **ResearchAgent**: mock information retrieval over `src/data/knowledge_base.json`; supports keyword + vector search. Returns snippets + provenance + confidence.
- **AnalysisAgent**: compares items, ranks them with a heuristic, provides rationale + confidence.
- **MemoryAgent**: structured persistence of findings and recall by topic/keywords/vector.

### 3) Enhanced Memory — `src/memory.py`
- **Stores** three logical areas:
  - Conversation Memory (dialogue history)
  - Knowledge Base (facts/findings with provenance)
  - Agent State (what each agent did/learned)
- **Schema** for every record:
  ```json
  {
    "timestamp": "YYYY-MM-DDTHH:MM:SSZ",
    "topic": "string",
    "source": "conversation|kb|agent|external",
    "agent": "Coordinator|ResearchAgent|AnalysisAgent|MemoryAgent",
    "content": "text",
    "confidence": 0.0,
    "extras": { "...": "..." }
  }
  ```
- **Vectorizer**: lightweight hash‑BOW embedding (dependency‑free) + cosine. Pluggable — swap with FAISS/Chroma later.

---

## Agent Communication & Coordination

- **Message passing**: Python dicts (JSON‑serializable).  
- **Coordinator sequences** calls based on **dependencies**.  
- **Cross‑agent requests**: Analysis gracefully **requests backfill** by allowing Coordinator to re‑invoke Research when items are missing (via degradation path).  
- **Traceability**: `outputs/trace.jsonl` captures each answer and context (append‑only).

---

## Decision‑Making & Fallbacks

- **Complexity detector** picks a plan; **memory questions** go to MemoryAgent.  
- **Missing data** → degrade, retry, or return a helpful partial with lower confidence.  
- **Confidence scoring**: each agent returns a confidence; Coordinator synthesizes.

---

## Optional LLM (Groq)

- `config.yaml` → `use_llm: true|false` (default `false`).  
- Set `GROQ_API_KEY` as an environment variable.  
- The Coordinator flips `use_llm` **only** if the key is present; otherwise it **auto‑falls back** to rule‑based planning.  
- Docs: https://console.groq.com/docs/overview

> This template is LLM‑ready while remaining fully functional offline.

---

## Architecture Diagrams

```mermaid
flowchart LR
    U[User] -->|question| C(Coordinator)
    C -->|plan| R(Research Agent)
    C -->|plan| A(Analysis Agent)
    C -->|update/findings| M(Memory Agent)
    R -->|snippets + provenance| C
    A -->|ranking + rationale| C
    M -->|recall| C
    C -->|final answer + confidence| U
```

```mermaid
sequenceDiagram
    participant U as User
    participant C as Coordinator
    participant R as Research
    participant A as Analysis
    participant M as Memory

    U->>C: Ask Question
    C->>C: Complexity analysis & plan
    alt Memory-type query
        C->>M: Recall prior findings
        M-->>C: Findings
        C-->>U: Summarized memory answer
    else Research→Analysis
        C->>R: Retrieve facts
        R-->>C: Snippets + sources
        C->>A: Compare/Reason
        A-->>C: Ranking + rationale
        C->>M: Store conversation + findings
        C-->>U: Final answer + confidence
    end
```

---

## Memory Design & Retrieval

- **Keyword + vector similarity** across all three stores.
- **Agent State Memory** keeps a durable audit trail (“Analysis compared 4 items for X …”).  
- **Avoid redundant work** by preferring stored findings in Memory before re‑querying.

---

## Logging / Tracing

- `outputs/trace.jsonl` (one JSON per line) records answers and errors.  
- Scenario runs write human‑readable files into `outputs/`.

---

## Test Scenarios (All Included)

1. **Simple** — “What are the main types of neural networks?”  
2. **Complex** — “Research transformer architectures, analyze their computational efficiency, and summarize key trade‑offs.”  
3. **Memory** — “What did we discuss about neural networks earlier?”  
4. **Multi‑step** — “Find recent papers on reinforcement learning, analyze their methodologies, and identify common challenges.”  
5. **Collaborative** — “Compare two machine‑learning approaches and recommend which is better for our use case.”

Run with: `python scripts/run_scenarios.py` (outputs go to `outputs/`).

---

## Quickstart (Local)

```bash
python -m venv .venv
# Windows:
# .venv\\Scripts\\activate
# Linux/macOS:
# source .venv/bin/activate
pip install -r requirements.txt
uvicorn src.api:app --host 0.0.0.0 --port 8000 --reload
```

Ask:
```bash
curl -X POST http://localhost:8000/ask \
  -H "Content-Type: application/json" \
  -d '{"question":"What are the main types of neural networks?"}'
```

Spyder one‑click:
```bash
python scripts/bootstrap_all.py
```
- Runs unit tests → runs all 5 scenarios → shows output paths.

---

## Docker

```bash
docker build -t multi-agent-chat:latest .
docker run --rm -p 8000:8000 multi-agent-chat:latest
# Compose
docker-compose up --build
```

Env vars (optional LLM):
- `GROQ_API_KEY`

Config:
- `config.yaml` → `use_llm` and `groq_model`.

---

## Repository Hygiene Checklist

- [x] Clear architecture & typed interfaces
- [x] Readable, modular code
- [x] Tests (API, flow, memory)
- [x] Trace logs & scenario outputs
- [x] Dockerfile & docker‑compose
- [x] Detailed README (this file)

---

## How to Publish to GitHub (Steps)

```bash
git init
git add .
git commit -m \"feat: initial release of Simple Multi-Agent Chat System\"
git branch -M main
git remote add origin https://github.com/<your-username>/simple-multi-agent-chat-system.git
git push -u origin main
```
Make the repo **Public**. Paste the URL wherever required.

---

## License

Apache-2.0
