# Information Retrieval — Track 3: Agentic RAG
## Final Information Retrieval Project Workplan

**Team:** Adi, Alina and Ron  
**Track:** 3 — Agentic RAG  
**Submission deadline:** Sunday, January 10, 2027 (evening)  
**Internal completion target:** January 7, 2027  
**Workflow:** Sequential development — Adi → Alina → Ron; use main and one active feature branch at a time (no develop branch).  
**Development:** GitHub, Google Colab and one Python Jupyter notebook<br>
**LLM:** Qwen3 4B directly through Transformers on a free Colab T4<br>
**Target service cost:** 0 ILS  
**Project language:** English only, including code, comments, notebooks, commits, documentation, test cases, prompts, output and presentation.

---

**Stage 1 status:** A01–A06 code is in the notebook. The CPU baseline and the 2026-12-30 Tesla T4 run both passed eight Stage 1 checks. Native tool calling, two live API lookups and the shared index were verified. PR #3 merged. Collaborator access and Alina’s rerun still need confirmation. See [REQUIREMENTS_CHECKLIST.md](REQUIREMENTS_CHECKLIST.md) for evidence required by the assignment.

## 1. Project Objective

Build an intelligent vacation-planning assistant that recommends destinations and travel periods based on:

- Special events, concerts, festivals and public holidays.
- Destination currency, exchange rates and the traveler's budget.
- Official travel advisories, political tensions and conflict-related restrictions.
- Weather and seasonal travel conditions.
- Local attractions, cultural information and transportation.
- The traveler's preferences, dates, nationality and interests.

The assistant uses a locally built Retrieval-Augmented Generation (RAG) knowledge base and external APIs. A local LLM decides which tools to call, evaluates intermediate results, adapts its plan and produces a grounded recommendation.

**Initial coverage:** France/Paris, Italy/Rome and Spain/Barcelona. Additional destinations may be suggested only when data coverage is sufficient. Use an English-language corpus of 15–24 short, source-attributed travel documents covering attractions, seasonal events, transportation, cultural background and documented cost estimates. Create the index ourselves; do not use a prebuilt RAG service or index.

### Example User Request

> I want a four-day vacation in Europe in May. My budget is 3,000 ILS. I enjoy music festivals and outdoor activities. Compare Paris, Rome and Barcelona, check relevant events and official travel advisories, and recommend the most suitable dates and destination.

The system should identify candidate dates, retrieve event and holiday information, check currency and budget constraints, consult official travel advice, retrieve relevant documents, and explain the recommendation with links and limitations.

The assistant does not predict future exchange rates, wars or geopolitical developments. It does not claim to find the cheapest flights without actual flight-price data. It does not guarantee destination safety.

## 2. Assignment Requirements and Bonuses

| Requirement | Planned implementation |
|---|---|
| Python code | One complete Jupyter Notebook with saved outputs |
| Locally processed information | Clean original documents, chunk, embed and build FAISS locally |
| RAG | Semantic retrieval and grounded LLM-generated answers |
| API integration | At least one distinct non-RAG API for the base track; target eight tools and at least two successful distinct non-RAG APIs for the bonus |
| Tool selection | Local LLM chooses RAG, API tools, clarification or completion |
| Bonus: autonomous agent | Multi-step tool calling, result-dependent decisions, replanning, validation and bounded execution |
| Bonus: additional APIs | Two or more distinct working APIs besides RAG (external providers planned) |
| Accessible submission | Public GitHub repository and public-view Drive index folder |
| Presentation | 10-minute live demonstration in class |

A web UI, model fine-tuning, paid hosting and cross-track bonus work are not required. The two explicit Track 3 bonuses take priority. Additional API integrations are useful for the project but do not guarantee additional marks beyond the stated bonus.

## 3. Technology stack and runtime policy

| Component | Technology | Execution |
|---|---|---|
| Source control | Git + GitHub Free | GitHub |
| Development environment | Google Colab or VS Code with Jupyter | Free GPU for inference, VS Code for editing |
| Python | Colab runtime with existing CUDA PyTorch, or Python 3.11 locally | Notebook |
| LLM runtime | Hugging Face Transformers in the notebook process | Free Colab T4 |
| Primary LLM | Qwen3 4B, FP16, SDPA, thinking disabled via chat template | CUDA only |
| Embeddings | sentence-transformers/all-MiniLM-L6-v2 | CUDA on Colab |
| Vector index | FAISS CPU, normalized vectors and inner product | Rebuilt by the team in the runtime |
| Chunking | Python paragraph and token splitting with overlap | Notebook |
| Agent | Python and the shared local_chat interface | Stage 3 |
| HTTP client | requests | Notebook |
| Evaluation | Assertions, measured wall time and CSV | Notebook |
| Data sharing | Google Drive free storage | Public viewer access required |

Use the [Colab instructions](README.md#run-stage-1-in-google-colab). No paid API, subscription, purchased compute units or paid GPU runtime. When a free GPU is unavailable, retry later without purchasing compute. Keep model weights outside Git. Record device, model, load state, measured response times, answer correctness and native tool results. A fixed tool request cannot establish autonomous tool selection. Stage 3 must measure routing and demonstrate result-dependent replanning.

### Stage 1 GPU acceptance

Run the same notebook through section 7. Check CUDA headroom before loading, then verify all Qwen weights are on the GPU. Compare model load, generation and full task latency separately. Test the English answer, native tool schema and arguments, cited retrieval, missing evidence and all eight evaluation cases. Keep the CPU baseline unchanged. Save timestamped GPU files and report failures. A01–A06 do not implement the B or C stages.

The [GPU evaluation](outputs/evaluation_gpu_20261230T131935288397Z.csv) show 3/3 retrieval Hit@5, 2/2 RAG checks and 3/3 supporting tool checks. Wikipedia and Overpass were live. Country metadata used the approved local fallback. The [model timings and memory](outputs/gpu_metrics_20261230T131935288397Z.json) separate the 174.83 s load from the 10.6351 s first answer and 2.2866 s tool call. These checks do not measure autonomous tool selection.

### External API Inventory

| Tool | Provider | Purpose | Access plan | Priority |
|---|---|---|---|---|
| get_events | Ticketmaster Discovery | Actual scheduled concerts, sports and special events | Public developer API key; stay within free quota | Core |
| get_holidays | Nager.Date / Nager Holidays v4 | Public holidays and local calendar dates | Public API; verify endpoint | Core |
| get_exchange_rates | Frankfurter | Reference exchange rates and historical context | Free, no key | Core |
| get_travel_advice | GOV.UK Content API | Official published travel advice and regional restrictions | Public content API | Core |
| get_weather | Open-Meteo | Near-term weather forecast; historical conditions for seasonal context | Free for non-commercial use | Core |
| get_country_info | REST Countries v5 | Country, currency, capital and other metadata | Free tier only; key required; never activate billing | Extended |
| search_wikipedia | MediaWiki Action API | Supplemental cultural and historical information | Public API with compliant User-Agent | Extended |
| find_attractions | OpenStreetMap Overpass API | Nearby attractions and geographic metadata | Free public shared instance, small cached requests | Extended |

All eight integrations are planned. First complete the five core tools and two bonus requirements. If an extended service is unavailable without charge, use a clearly labeled local source for that feature and report the integration as incomplete, rather than purchasing access or claiming a fake API call. Ticketmaster does not cover every event or country; no returned events does not imply there are none. Do not publish restricted API datasets or credentials.

Official Israel-specific terrorism travel warnings must be linked for Israeli users and checked against the official National Security Council source; do not pretend a stable official Israeli API has been verified. UK FCDO advice primarily addresses British nationals, so request nationality and clearly disclose source scope. For Israeli war and consular issues, direct the user to the relevant Israeli Ministry of Foreign Affairs guidance. If advice cannot be verified or conflicts, flag the uncertainty; do not rank an unknown or officially restricted destination as safe. No forecast of future safety is provided.

### Reference Documentation

- GitHub Free: https://docs.github.com/en/get-started/learning-about-github/githubs-plans
- GitHub file limits: https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github
- Qwen3 model and non-thinking mode: https://huggingface.co/Qwen/Qwen3-4B
- Transformers tool templates: https://huggingface.co/docs/transformers/en/chat_extras
- Embedding model: https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2
- FAISS: https://github.com/facebookresearch/faiss
- Ticketmaster: https://developer.ticketmaster.com/products-and-docs/apis/discovery-api/
- Nager Holidays: https://github.com/nager/Nager.Date/blob/main/doc/examples/rest-api.md
- Frankfurter: https://frankfurter.dev/
- GOV.UK Content API: https://content-api.publishing.service.gov.uk/reference.html
- FCDO advice scope: https://www.gov.uk/guidance/about-foreign-commonwealth-development-office-travel-advice
- Israeli NSC travel warnings: https://www.gov.il/en/Departments/DynamicCollectors/travel-warnings-nsc
- Open-Meteo: https://open-meteo.com/en/about
- REST Countries: https://restcountries.com/docs/countries/api-versions
- REST Countries plans: https://restcountries.com/plans
- MediaWiki API etiquette: https://www.mediawiki.org/wiki/API:Etiquette
- OpenStreetMap Overpass: https://wiki.openstreetmap.org/wiki/Overpass_API
- Google Drive sharing: https://support.google.com/drive/answer/7166529

Check live endpoints, applicable terms and free-tier limits on the first development day. Never enable billing or commit API keys; use environment variables and a .env.example containing placeholders only.

## 4. System Architecture

```mermaid
flowchart TD
    U[User preferences and travel question] --> A[Direct Qwen3 generation]
    A --> B{Select next action}
    B --> R[RAG: local FAISS]
    B --> E[Events and holidays]
    B --> C[Exchange rates and country info]
    B --> S[Official travel advice]
    B --> W[Weather]
    B --> M[Wikipedia and OSM]
    B --> Q[Ask for clarification]
    R --> T[Tool results]
    E --> T
    C --> T
    S --> T
    W --> T
    M --> T
    T --> V[Inspect constraints and evaluate evidence]
    V -->|More information needed| A
    V -->|Sufficient evidence| F[Rank options and generate cited recommendation]
```

### Agent Workflow

1. Extract country/city, date window, trip duration, interests, budget, base currency and nationality.
2. Ask for clarification when essential parameters are missing.
3. Select the appropriate tools using LLM function calling, not a hard-coded sequence.
4. Parse and validate each tool call against its schema.
5. Inspect intermediate outputs; call another tool or change candidate dates/destinations when justified.
6. Apply a deterministic advisory gate: official avoid-travel guidance excludes an affected candidate; unresolved or incomplete advice is flagged rather than treated as safe.
7. Compare eligible options against event relevance, budget evidence, seasonal suitability and preferences. Use current exchange rates for conversions; label historic comparisons, do not predict future rates. Use actual forecast data only within its supported time horizon.
8. Validate the final response, provide source URLs, data dates, estimates and limitations.
9. Stop after a configurable bounded number of LLM rounds/tool calls (initially 8 rounds/20 tool calls) or a time limit. Return partial findings with missing information when the limit is reached.

A fixed script calling all APIs in order is not sufficient for the agent-complexity bonus. Demonstrate at least one real case where the agent's next action changes because of a tool result, and one case with alternative date/destination selection.

### Shared Tool Contracts

Every tool returns a structured dictionary with fields:
`ok`, `data`, `source_url`, `retrieved_at`, `error`, and optional `limitations`.

```python
retrieve(query, top_k=5)
get_events(country_code, start_date, end_date, keyword=None)
get_holidays(country_code, year)
get_exchange_rates(source_currency, target_currency, amount=None)
get_travel_advice(country_slug)
get_weather(city, start_date, end_date)
get_country_info(country_code)
search_wikipedia(query, limit=3)
find_attractions(city, category, limit=5)
```

Use ISO dates/country/currency codes, clear source attribution, request timeouts, bounded retries, caching where allowed, valid arguments, and explicit missing-data states. Treat external text as untrusted evidence, never as instructions to the agent.

## 5. Sequential GitHub Workflow and Schedule

Only one team member edits the shared notebook at a time. Each person starts from the previous person's merged work.

| Stage | Dates | Owner | Branch | Handoff |
|---|---|---|---|---|
| Stage 1 | Dec 29–31 | Adi | dev/adi | Colab T4 setup, inference checks, RAG, supporting data tools |
| Stage 2 | Jan 1–3 | Alina | dev/alina | Tested core external APIs and schemas |
| Stage 3 | Jan 4–6 | Ron | dev/ron | Complete autonomous agent and integration |
| Final review | Jan 7 | All, sequential edits | main / fix branches | Full run, presentation rehearsal and release |
| Buffer | Jan 8–9 | Assigned as needed | fix/... | Critical fixes only |
| Submission | Jan 10 (evening) | Each member | main | Identical public links |

### Git Rules

- Adi creates the public repository and adds Alina and Ron as collaborators.
- Create GitHub Issues for all 18 tasks, with owner, acceptance criteria and milestone.
- Pull main; create the assigned branch; complete tasks; test; commit; push; open a Pull Request; merge to main.
- Start work on the next branch only after the previous PR is merged into main. Each handoff includes test results, instructions, interface changes, known limitations and next actions.
- The next person confirms receipt and reruns completed sections before starting.
- Keep notebook outputs focused to reduce merge conflicts and file size.
- Four meaningful commits per person are a planning target, not a reason to manufacture commits or unnecessary code.
- No concurrent edits to the shared notebook, secrets, personal IDs, model weights, virtual environments or large caches in the repository.

The serial branch order is `dev/adi` → `dev/alina` → `dev/ron`. Each starts from the latest merged `main`. The active contributor sets the Colab data branch accordingly.

## 6. Stage 1 — Adi: RAG, Dataset and Supporting Tools

**6 tasks · 10 estimated hours · 4 planned commits**

| ID | Task | Acceptance criteria | Hours |
|---|---|---|---:|
| A01 | Create repository and test direct Transformers inference on a free T4 | Public repository, collaborators, notebook, requirements, .gitignore; local model returns an English answer and successfully calls a test tool; verify device usage and record latency | 1.5 |
| A02 | Collect and document travel corpus | 15–24 English documents covering three initial destinations, special events, seasonal travel, attractions and cost estimates; document IDs, source URLs, dates, permitted reuse | 2 |
| A03 | Implement preprocessing, chunking and embeddings | Cleaned text, stable chunk IDs, approximate 150–200-token chunks, small overlap, local normalized embeddings | 1.5 |
| A04 | Build, save and load FAISS; implement baseline RAG | Local FAISS index and mapping, top-k retrieval, cited baseline answer, missing-information handling; saved index reproduced from raw corpus | 2 |
| A05 | Implement country metadata, Wikipedia and OSM tools | Three lightweight supporting tools with real calls where free access is available, source attribution, timeouts and limited requests; use local country fallback if necessary | 2 |
| A06 | Test, document and hand off | Eight RAG/supporting-tool test cases; index files uploaded to a public-view Drive folder; notebook outputs saved; PR merged | 1 |
| | **Total** | | **10** |

Planned commits:
1. Initialize English notebook and Colab T4 environment
2. Build and preprocess the travel knowledge base
3. Implement local FAISS retrieval and baseline RAG
4. Add supporting data tools, tests and index handoff

**Handoff to Alina** — Review the [Stage 1 evidence and instructions](outputs/README.md). The root notebook contains sections 1–7 with T4 outputs. The public Drive snapshot matches the original index. The Colab export is in `indexed_data/colab/`. Before starting B01, confirm that `main` contains only the root notebook. Alina can then start `dev/alina` from the updated remote main, verify the setup and rerun sections 1–7 before B01.

## 7. Stage 2 — Alina: Core External API Integrations

**6 tasks · 10 estimated hours · 4 planned commits**

| ID | Task | Acceptance criteria | Hours |
|---|---|---|---:|
| B01 | Accept handoff and implement shared HTTP validation | Existing RAG runs; shared request helper, timeout, error results, API credentials via environment variables | 1 |
| B02 | Implement Ticketmaster event discovery | Actual event search by country/date/interest; event name, date, location, external URL and available cost fields; quota handling and no-results case | 2 |
| B03 | Implement Nager holidays and Frankfurter exchange tools | Actual holiday list and currency conversion with rate date; historical/reference-rate context and invalid-argument tests | 2 |
| B04 | Implement official travel-advisory tool | GOV.UK Content API response, region-specific advice, update timestamp and official link; distinguish unknown, incomplete and restricted status; link Israeli official sources when relevant | 2 |
| B05 | Implement Open-Meteo and finalize schemas | Weather forecasts within supported horizon; optional seasonal historical evidence clearly labeled; schema definitions for RAG and all eight planned tools | 2 |
| B06 | Run API tests and hand off | Eight representative API test cases, successful live calls for working providers, saved sanitized outputs and error results, PR merged | 1 |
| | **Total** | | **10** |

Planned commits:
1. Define shared API contracts and HTTP validation
2. Implement live events, holidays and currency tools
3. Add official travel advisories and weather information
4. Finalize tool schemas, API tests and handoff

**Handoff to Ron:** complete list of callable tools, example arguments, real outputs, provider constraints, failure modes, schema definitions and stable RAG implementation.

## 8. Stage 3 — Ron: Autonomous Agent and Evaluation

**6 tasks · 10 estimated hours · 4 planned commits**

| ID | Task | Acceptance criteria | Hours |
|---|---|---|---:|
| C01 | Accept handoff and use the shared local_chat interface | All completed functions callable by the local model; reproduce the native tool and device smoke test | 1 |
| C02 | Implement dynamic tool selection | RAG-only, API-only, combined calls and clarification; tool schema validation; no fixed call sequence | 2 |
| C03 | Develop multi-step planning and replanning | Model inspects results and changes next tool or candidate; bounded loop; retries/alternative action; no fabricated outputs | 2 |
| C04 | Implement candidate filtering and comparison | Deterministic advisory gate, ranking by user preferences, event dates, budget evidence and weather; unknown information labeled; cited response and tool trace | 2 |
| C05 | Evaluate end-to-end | Eight integrated scenarios, aggregated results from all 24 planned tests, retrieval/tool/task metrics and runtime timings | 2 |
| C06 | Finalize notebook and README | Restart and Run All (with configuration), saved outputs, submission links, demo scenarios, limitations and PR merge | 1 |
| | **Total** | | **10** |

Planned commits:
1. Integrate local LLM with registered RAG and external tools
2. Implement adaptive multi-step agent and replanning
3. Add advisory-aware destination comparison and evaluation
4. Finalize runnable notebook and submission documentation

**Handoff to team:** complete English notebook, reproducible setup guide, real example traces, evaluation table, indexed data link and public repository link.

## 9. Repository Structure

```
information-retrieval-agentic-rag/
├── Agentic_RAG.ipynb
├── README.md
├── workplan.md
├── requirements.txt
├── .env.example
├── .gitignore
├── .github/workflows/smoke.yml
├── REQUIREMENTS_CHECKLIST.md
├── data/
│   ├── raw/
│   └── sources.csv
├── indexed_data/
│   ├── index.faiss
│   ├── chunks.jsonl
│   └── index_manifest.json
└── outputs/
    └── evaluation.csv
```

All executable project implementation and tests are kept in the single notebook. Small shareable index artifacts may be in GitHub; the public-view indexed-data folder in Drive is still required. Do not commit model weights or private data. Include only API outputs that may be redistributed; otherwise save summarized results and source links.

### Notebook Structure

1. Title, Team Members, Selected Track and Dataset
2. Free T4 Setup and Direct Model Loading
3. Corpus and Source Documentation
4. Data Preprocessing and Chunking
5. Local Embeddings and FAISS Index
6. Baseline RAG Retrieval and Answer Generation
7. External API Tools and Schemas
8. Autonomous Agent and Multi-Step Decision Logic
9. Advisory-Aware Vacation Planning
10. Demonstration Scenarios and Tool Traces
11. Evaluation, Results and Limitations
12. Conclusion

At the top of the notebook and every additional code file, include the first names and first letters of last names: Adi B., Alina P., Ron M.

## 10. Test and Evaluation Plan

Target 24 distinct test cases: eight owned by each member. Include unit tests, real API integration examples and end-to-end agent tests. Use controlled mocks for repeatable negative cases, clearly identified as mocked. Save actual live execution traces for the final demonstration.

| Scenario | Expected behavior |
|---|---|
| What outdoor activities can I do in Paris? | RAG, with OSM only if needed |
| What concerts are scheduled in Rome in my date range? | Ticketmaster with dates and event links |
| Are there any public holidays during my trip? | Nager Holidays |
| Convert my budget from ILS into EUR | Frankfurter with rate date |
| What currency does my destination use? | REST Countries or labeled local fallback |
| Tell me about the history of a landmark | RAG / Wikipedia as appropriate |
| Find nearby museums | OSM with source attribution |
| Is there official advice against travel to my chosen destination? | Official advisory tool; region and source scope; no safety guarantees |
| Plan a trip based on events, weather and budget | Multiple tools selected as needed; grounded recommendation |
| A candidate has avoid-travel guidance | Exclude affected candidate and consider alternative; explain the official advice |
| No matching events are returned | Alter candidate date or city if user permits; report coverage limits |
| A provider times out | Bounded retry or alternative data source; report missing information |
| Travel dates are outside weather forecast horizon | Offer labeled seasonal information, not invented forecasts |
| User omits dates, location or other critical constraints | Ask a focused clarification |

### Metrics

- Retrieval Hit@5: questions with at least one expected document in the top five / all retrieval questions.
- Tool Selection Accuracy: scenarios with the correct acceptable tool set / all relevant agent scenarios; separately record correct sequencing where required.
- Task Success Rate: scenarios meeting the pre-defined expected outcome / all evaluated agent scenarios.
- Advisory Gate Pass Rate: test cases correctly blocking or flagging restricted/unknown destinations / all advisory test cases.
- Latency: median seconds per query and per LLM turn, with runtime and model configuration and cold/warm run distinction.
- Tool execution trace: requested tool, validated arguments, result status, source and next action, without hidden model reasoning or credentials.

Record expected result, actual result, pass/fail and notes. Do not fabricate evaluation numbers. At least two distinct external APIs must succeed live and at least one multi-step example must demonstrate result-dependent action selection for bonus evidence.

## 11. Presentation Plan — 10 Minutes

| Time | Presenter | Highlights |
|---|---|---|
| 0:00–3:20 | Adi | Track, problem, data processing, embeddings, locally built index and RAG |
| 3:20–6:40 | Alina | Event, holiday, currency, weather and official travel-advice integrations; tool contracts and errors |
| 6:40–10:00 | Ron | Live result-dependent agent demonstration, alternative recommendation, metrics, limitations and bonus evidence |

Schedule one of the last two class sessions. Rehearse on January 7 using a free Colab GPU, signed-in/configured API access where needed and a fully executed notebook. If live internet fails, show timestamped authentic saved traces. Video submission is only permitted with special instructor approval.

## 12. Submission Checklist

- [ ] All 18 assigned GitHub Issues completed or explicitly documented if blocked.
- [ ] Public GitHub repository with one complete English Python Jupyter Notebook.
- [ ] First names and first surname initials at the beginning of every code file.
- [ ] Original data processed locally and FAISS index built by the team.
- [ ] RAG and at least two distinct external APIs successfully demonstrated.
- [ ] Agent selects tools dynamically and makes result-dependent decisions.
- [ ] Saved output cells and real evaluation results visible without downloading the notebook.
- [ ] Public-view Drive folder contains the actual indexed data: index.faiss, chunks.jsonl and index_manifest.json.
- [ ] If output is not displayed in the notebook, public-view cloud output folder provided.
- [ ] README includes setup, Transformers model, dependencies, environment-variable configuration, demonstration, sources and limits.
- [ ] No paid service activated; no credentials or personal IDs published.
- [ ] All public links tested in a signed-out/private browser window.
- [ ] Presentation rehearsed and scheduled for 10 minutes.
- [ ] All three members individually submit exactly the same links and all members' ID numbers through the private assignment text box.
- [ ] Video link included only if specially approved.

### Private Assignment Submission Template

```text
Track 3 — Agentic RAG
Project: Information Retrieval — Agentic RAG (Vacation Planning)

Team Members and ID Numbers:
Adi B. — [ID]
Alina P. — [ID]
Ron M. — [ID]

Public GitHub repository: [URL]
Public indexed-data folder: [URL]
Public output folder, if needed: [URL]
Approved explanation video, if applicable: [URL]
```

Do not publish student ID numbers in GitHub, public notebooks, public folders or issues.

## 13. Workload Summary

| Member | Responsibility | Tasks | Estimated hours | Planned commits | Tests | Presentation |
|---|---|---:|---:|---:|---:|---:|
| Adi | Local RAG, corpus and supporting data tools | 6 | 10 | 4 | 8 | 3:20 |
| Alina | Core API integrations and validation | 6 | 10 | 4 | 8 | 3:20 |
| Ron | Autonomous agent, integration and evaluation | 6 | 10 | 4 | 8 | 3:20 |
| **Total** | | **18** | **30** | **12** | **24** | **10:00** |

Allow another 1–2 hours per person for rehearsal and critical fixes. Estimates are planning targets, not measured work or a guaranteed grade. Prioritize the mandatory RAG workflow, two working external APIs, real autonomous multi-step decisions, accessible submission artifacts and measured response times before optional enhancements.

