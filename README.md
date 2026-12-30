# Information Retrieval — Track 3: Agentic RAG

**Application:** Intelligent vacation planning  
**Team:** Adi B., Alina P., Ron M.<br>
**Submission:** January 10, 2027 (evening)  
**Status:** A01–A05 implemented. Two external services verified live. Country data uses a local fallback.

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
- Planned integrations: Ticketmaster, Nager.Date, Frankfurter, GOV.UK Content API, Open-Meteo, REST Countries, MediaWiki and OpenStreetMap Overpass. See section 6 for tested providers. Core integrations remain pending.
- See [REQUIREMENTS_CHECKLIST.md](REQUIREMENTS_CHECKLIST.md) for submission evidence and [workplan.md](workplan.md) for the complete 18-task plan.

## Sequential team workflow

| Order | Owner | Dates | Responsibility | Branch |
|---|---|---|---|---|
| 1 | Adi | Dec 29–31 | Environment, corpus, RAG and supporting tools | dev/adi |
| 2 | Alina | Jan 1–3 | Core APIs and schemas | feature/alina-external-tools |
| 3 | Ron | Jan 4–6 | Agent, integration and evaluation | feature/ron-agent |
| Review | All, sequential | Jan 7 | Run all, review and rehearse | main / fix branches |

Only one person edits the shared notebook at a time. Each contributor opens a PR and merges tested changes into main before the next creates their branch from the updated main. Pull latest main before starting; include test evidence, setup notes and known limitations at handoff. No develop branch is needed.

## Local setup (macOS / Linux)

Use Python 3.11 and Ollama. Open a terminal at the repository root. On a fresh checkout, create a dedicated environment. With uv, run

```bash
uv venv --python 3.11 .venv/project
uv pip install --python .venv/project/bin/python -r requirements.txt
```

Alternatively use the standard Python environment tools on a fresh checkout.

```bash
python3.11 -m venv .venv/project
.venv/project/bin/python -m pip install -r requirements.txt
```

Start the local server with `ollama serve` unless already running. In a second terminal, run `ollama pull qwen3:4b` once. If using a project-local Ollama installation, replace `ollama` in both commands with `.cache/ollama/ollama`. Keep the server running while executing the notebook. The default configuration uses the loopback address and requires no API keys. For overrides, copy `.env.example` to `.env` and keep secrets local.

Open `Agentic_RAG.ipynb` in VS Code and select **.venv/project/bin/python** as the Jupyter kernel. Run section 1. It requests zero GPU layers, checks the model's reported VRAM usage, times an English answer and validates a native tool request against a local currency fixture. The first call may include model loading. A failed assertion means the smoke test has not passed. Run sections 2–4 in order to validate the [travel notes](data/raw/README.md), prepare passages and compute embeddings on CPU. The first run needs access to Hugging Face for the pinned MiniLM weights. Once cached, you can set `HF_HUB_OFFLINE=1` before launching Jupyter to work offline.

Each short document stays intact. Longer documents use a 200-token input limit with up to 24 tokens of overlap. The embedding input adds location and topic while the original passage and attribution remain available separately. Section 4 keeps `chunks` and `embeddings` in memory in matching order. Rerun sections 1–4 after restarting the kernel. Run section 5 to rebuild and verify the [local FAISS files](indexed_data/README.md), then try the baseline with Ollama running.

```python
hits = retrieve("Which museum in Paris houses the Mona Lisa?", top_k=3)
result = show_answer("Which museum in Paris houses the Mona Lisa?")
```

The retrieval tool returns ranked passages with scores, original URLs and access dates. The generation step sends up to three passages scoring at least 0.35 to Qwen. This cutoff is a heuristic for the small English corpus. Qwen can abstain even with a high score. The code validates source IDs against the supplied excerpts, but a valid reference alone cannot guarantee factual correctness. Check answers against the cited passages. FAISS runs single-threaded to avoid OpenMP conflicts on macOS.

The saved CPU run took 96.02 s for the cited Louvre answer and 81.93 s to decline a missing phone number. The unrelated question took 0.63 s. Allow time for generation during demonstrations. These are individual observations on one machine.

## Supporting tools (A05)

Run notebook section 1 for configuration, then section 6. The examples use the shared fields `ok`, `data`, `source_url`, `retrieved_at`, `error`, `limitations` and a provider label. Check the provider before counting live calls. The UTC timestamp on a local result records lookup time.

| Call | Scope | Saved run |
|---|---|---|
| `get_country_info("FR")` | FR, IT or ES. Country, capital and currency codes | Local EU snapshot |
| `search_wikipedia("Louvre", limit=3)` | English article titles and links, up to five matches | Live [MediaWiki OpenSearch](https://www.mediawiki.org/wiki/API:Opensearch) |
| `find_attractions("Paris", "museum", limit=3)` | Paris, Rome or Barcelona. Choose museum, gallery, park or attraction. Up to five unranked features near the center | Live [Overpass](https://wiki.openstreetmap.org/wiki/Overpass_API), © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL |

The country snapshot uses EU profiles for [France](https://european-union.europa.eu/principles-countries-history/eu-countries/france_en), [Italy](https://european-union.europa.eu/principles-countries-history/eu-countries/italy_en) and [Spain](https://european-union.europa.eu/principles-countries-history/eu-countries/spain_en), checked 2026-12-30. To use [REST Countries v5](https://restcountries.com/) with an existing free key, set `REST_COUNTRIES_API_KEY` in the local `.env` and restart the kernel. No personal key was available for the saved run. Demo responses, missing credentials and provider failures use the labeled snapshot. The authenticated response parser has only been tested with fixtures.

Each uncached lookup makes at most one request with a 5-second connection timeout and 20-second read timeout. Successful network results retain their original timestamps for 15 minutes in a 64-entry memory cache. Requests include the query and a project identifier. Use public travel queries only. Treat external titles and names as untrusted text.

## Repository structure

```text
Agentic_RAG.ipynb          # Single notebook: implementation, tests, outputs
README.md                  # Overview and run guide
workplan.md                # Tasks, schedule and handoffs
REQUIREMENTS_CHECKLIST.md  # Assignment and bonus evidence
requirements.txt           # Python dependencies
.env.example               # Non-secret configuration template
.gitignore                 # Excludes local environments and secrets
.github/workflows/smoke.yml # Lightweight CI: starter validation
data/raw/                  # Source-attributed travel corpus
data/sources.csv            # Source inventory
indexed_data/              # FAISS index, passage mapping and manifest
outputs/evaluation.csv     # Evaluation records once tests are implemented
```

The CI smoke test validates notebook structure and Python syntax only. It does not establish that RAG, Ollama or any provider works; live tests must be run on a configured development computer.

## Submission

Final notebook and saved results must be viewable without download. Publish the actual index artifacts to a public-view cloud folder, and an output folder if outputs are not visible in the notebook. Add both verified links here before submission. Every team member submits the same public links and all team members' ID numbers privately in the assignment text box; never put those IDs in GitHub.

The demonstration must be about 10 minutes, in one of the last two classes. Show the RAG type and information at the start, then code highlights, real output, and evidence of both bonus targets.

## Limitations

The initial scope is three destinations. Event coverage is incomplete, travel advisory scope depends on nationality, forecasts have limited horizons and currency conversions are not predictions. All outputs must cite sources, dates and limitations. No guarantee of safety, availability or cheapest travel is made.
