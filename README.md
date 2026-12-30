# Information Retrieval — Track 3: Agentic RAG

**Application:** Intelligent vacation planning  
**Team:** Adi B., Alina P., Ron [surname initial to confirm]  
**Submission:** January 10, 2027 (evening)  
**Status:** Starter repository — implementation and live evaluation pending.

## Objective

Develop a Python-based assistant that compares travel destinations and dates using a locally processed knowledge base and live APIs. Given preferences, budget, interests and nationality, a local LLM chooses tools, checks evidence and produces a sourced recommendation. Initial destinations: Paris, Rome and Barcelona.

## Architecture

```mermaid
flowchart TD
  U[Travel question] --> A[Ollama agent]
  A --> T{Select next action}
  T --> R[Local FAISS retrieval]
  T --> X[External APIs]
  T --> Q[Clarification]
  R --> V[Validate evidence and constraints]
  X --> V
  V -->|More evidence needed| A
  V -->|Sufficient evidence| F[Cited recommendation]
```

Planned stack: Python 3.11, Jupyter, Ollama Qwen3 4B (CPU; smaller fallback only if validated), sentence-transformers MiniLM, FAISS CPU, requests and pandas. The agent will use native Ollama tool calling and an explicit bounded decision loop. MCP and LangChain are examples in the assignment, not mandatory frameworks.

## Track 3 requirements and bonus targets

- Build embeddings and a vector index ourselves from source-attributed documents.
- Run RAG with a local answer-generation model.
- Implement logic deciding when to retrieve and when to call another API.
- Bonus 1: demonstrate autonomous multi-step decisions, result-dependent replanning and validation.
- Bonus 2: demonstrate at least two working APIs besides RAG.
- Planned integrations: Ticketmaster, Nager.Date, Frankfurter, GOV.UK Content API, Open-Meteo, REST Countries, MediaWiki and OpenStreetMap Overpass. Free availability and functionality must be verified during implementation.
- See [REQUIREMENTS_CHECKLIST.md](REQUIREMENTS_CHECKLIST.md) for submission evidence and [workplan.md](workplan.md) for the complete 18-task plan.

## Sequential team workflow

| Order | Owner | Dates | Responsibility | Branch |
|---|---|---|---|---|
| 1 | Adi | Dec 29–31 | Environment, corpus, RAG and supporting tools | feature/adi-rag-and-data |
| 2 | Alina | Jan 1–3 | Core APIs and schemas | feature/alina-external-tools |
| 3 | Ron | Jan 4–6 | Agent, integration and evaluation | feature/ron-agent |
| Review | All, sequential | Jan 7 | Run all, review and rehearse | main / fix branches |

Only one person edits the shared notebook at a time. Adi uploads this starter to main, creates her branch and starts implementation. Each contributor opens a PR and merges tested changes into main before the next creates their branch from the updated main. Pull latest main before starting; include test evidence, setup notes and known limitations at handoff. No develop branch is needed.

## Local setup (macOS / Linux)

Install Python 3.11, VS Code with Python and Jupyter extensions, and Ollama. The commands below assume the repository is already cloned and the terminal is in its root:

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
cp .env.example .env
ollama pull qwen3:4b
```

Start Ollama if it is not already running (e.g. launch the Ollama app or run `ollama serve` in a separate terminal). Put your own Ticketmaster developer API key in the local .env file when available. Never commit the .env file. Install no paid service or GPU dependency. The initial requirements list is deliberately not pinned to untested versions; after the first successful environment run, record tested versions.

Open `Agentic_RAG.ipynb` in VS Code and choose the .venv Python kernel. Run the starter setup cells. For the optional live model smoke test, set RUN_OLLAMA_SMOKE = True in the notebook. The remaining sections are TODOs for the assigned contributors, not a finished system.

## Repository structure

```text
Agentic_RAG.ipynb          # Single notebook: implementation, tests, outputs
README.md                  # Overview and run guide
workplan.md                # Tasks, schedule and handoffs
REQUIREMENTS_CHECKLIST.md  # Assignment and bonus evidence
requirements.txt           # Initial Python dependencies
.env.example               # Non-secret configuration template
.gitignore                 # Excludes local environments and secrets
.github/workflows/smoke.yml # Lightweight CI: starter validation
data/raw/                  # Source-attributed travel corpus
data/sources.csv            # Source inventory
indexed_data/              # FAISS artifacts once generated
outputs/evaluation.csv     # Evaluation records once tests are implemented
```

The CI smoke test validates notebook structure and Python syntax only. It does not establish that RAG, Ollama or any provider works; live tests must be run on a configured development computer.

## Submission

Final notebook and saved results must be viewable without download. Publish the actual index artifacts to a public-view cloud folder, and an output folder if outputs are not visible in the notebook. Add both verified links here before submission. Every team member submits the same public links and all team members' ID numbers privately in the assignment text box; never put those IDs in GitHub.

The demonstration must be about 10 minutes, in one of the last two classes. Show the RAG type and information at the start, then code highlights, real output, and evidence of both bonus targets.

## Limitations

The initial scope is three destinations. Event coverage is incomplete, travel advisory scope depends on nationality, forecasts have limited horizons and currency conversions are not predictions. All outputs must cite sources, dates and limitations. No guarantee of safety, availability or cheapest travel is made.
