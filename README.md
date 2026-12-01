# Agentic AI Assistant with LangGraph, RAG and MCP

[![tests](https://github.com/jcsmei/langgraph-assistant/actions/workflows/tests.yml/badge.svg)](https://github.com/jcsmei/langgraph-assistant/actions/workflows/tests.yml)

A chat assistant that routes each question to the right source
(documents, live APIs, SQL or the web) and always shows the evidence
behind its answer. Built with LangGraph, retrieval-augmented
generation (RAG) and the Model Context Protocol (MCP).

## Try it

**[jcsmei209-claudedemo.streamlit.app](https://jcsmei209-claudedemo.streamlit.app/)**
· password: `demo209`

- If the app is asleep, click the button to wake it; that takes about
  a minute.
- Start with an example question on the page, such as "Who built this
  demo, and what is his background?"
- It runs on free allowances, so on a busy day it may ask you to try
  again later.

## How it's built

Designed and architected by [Jack Mei](https://www.linkedin.com/in/jcsmei209/),
with Claude Code as his AI coding assistant. Every change follows the
same process:

1. **Ideation:** Jack sets the goal and the scope.
2. **Research:** Claude Code researches the options and industry
   practice, and sets out each option's benefit and cost.
3. **Discussion:** we weigh the options together, and Jack decides.
4. **Testing:** the chosen approach is tried and measured before it is
   built in.
5. **Verification:** Jack checks the results.
6. **Implementation:** Claude Code writes the code and its tests.
7. **Review:** Jack reviews every change, with commands to check it
   himself, before anything is committed.
8. **Decision records:** significant decisions are recorded as
   [architecture decision records](docs/adr/).
9. **Tests:** 352 automated tests run on every push.
10. **Documentation:** everything is written down, because an AI tool
    cannot be held accountable; a person can. Every decision has an
    owner and a written reason.

## What it demonstrates

- **Orchestration with LangGraph:** a graph routes each message
  through small talk, an input guardrail and a router to the right
  tool. Governance stays deterministic; an agent loop for data
  analysis is designed next ([ADR-0015](docs/adr/0015-hybrid-workflow-and-agent.md)).
- **RAG:** the project's own documents in a Chroma vector store, with
  measured retrieval quality and answers that cite their passages.
- **Text-to-SQL:** the model writes read-only SQL over DuckDB, and the
  page shows the SQL and its rows.
- **MCP, as server and client:** the assistant's tools are offered to
  MCP clients such as Claude Code, and it calls Tavily's MCP server for
  web search.
- **Guardrails in code:** prompt-injection screening, read-only data
  access, privacy rules and abstention when the sources don't cover a
  question.
- **Planned: a knowledge graph in Neo4j.** A marketing ontology
  (metrics, platforms, creatives and their aliases), queried with
  Cypher, beside the vector RAG for hybrid retrieval.

```mermaid
flowchart LR
    message --> small_talk
    small_talk -.->|small talk| answer
    small_talk -.-> input_guardrail
    input_guardrail -.->|refused| answer
    input_guardrail -.-> router
    router -.-> documents
    documents -.->|not covered| web_search
    web_search --> answer
    router -.-> github
    router -.-> write_sql
    write_sql --> run_sql
    run_sql -.->|failed or empty, once| write_sql
    run_sql -.-> data_answer
    documents --> answer
    github --> answer
    data_answer --> answer
```

Dashed arrows are choices made while answering.

**Stack:** Python 3.12 · LangGraph · Groq (`openai/gpt-oss-20b`, with
`gpt-oss-120b` as fallback) · Chroma · DuckDB · MCP · Tavily ·
Streamlit · pytest · GitHub Actions

## Quick start (Windows, PowerShell)

Requires Python 3.12 and a free API key from
[console.groq.com](https://console.groq.com).

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements-dev.txt
Copy-Item .env.example .env    # then set GROQ_API_KEY and APP_PASSWORD
streamlit run app.py           # the chat page
pytest -q                      # the tests; no API key needed
```

Optional settings, such as web search with a Tavily key, are listed in
[.env.example](.env.example).

## Documentation

| Document | What it covers |
|---|---|
| [ARCHITECTURE.md](ARCHITECTURE.md) | The full specification: orchestration, RAG, tools, MCP, guardrails, privacy, limits and costs, testing |
| [Architecture levels](docs/architecture_levels_sap.md) | The system at three levels, from solution architecture to detailed design |
| [Decision records](docs/adr/) | Why each significant decision was made |
| [Design documents](docs/design/) | Dated snapshots of each design, with risks and build order |
| [Evaluation report](evals/REPORT.md) | How the models were compared and retrieval was measured |
| [Problems and fixes](data/break_fix.md) | Every problem found along the way, and how it was fixed |

## License

Released under the [MIT License](LICENSE). Copyright (c) 2026 Jack Mei.
