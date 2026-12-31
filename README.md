# Information Retrieval — Track 3: Agentic RAG

**Application:** Intelligent vacation planning  
**Team:** Adi B., Alina P., Ron M.<br>
**Submission:** January 10, 2027 (evening)  
**Status:** Sections 1–7 ran on a Colab Tesla T4 on 2026-12-30. All eight Stage 1 cases passed. [PR #3](https://github.com/adibelso/information-retrieval-agentic-rag/pull/3) merged into `main`. See the [handoff checklist](REQUIREMENTS_CHECKLIST.md#stage-1-checks-before-handoff) for remaining checks. Agent integration belongs to Stage 3.

## Stage 1 handoff

Start with the [root notebook](Agentic_RAG.ipynb) and [handoff notes](outputs/README.md). See the [GPU evaluation](outputs/evaluation_gpu_20261230T131935288397Z.csv) and [model timings and memory](outputs/gpu_metrics_20261230T131935288397Z.json) for the exact run. Use the root notebook as the single source of truth.

| Check | Observed result |
|---|---|
| A01 · Model and tool | Qwen3 4B in FP16 on Tesla T4. Paris answered correctly. The validated tool call requested FR and the fixture returned EUR. |
| A02–A03 · Data | 18 English notes, 18 normalized MiniLM vectors with 384 dimensions on CUDA |
| A04 · Retrieval | 3/3 Hit@5. The target was first in each of the three searches. Cited Louvre answer and abstention on missing information. |
| A05 · Providers | Live Wikipedia and OpenStreetMap results. Spain metadata came from the local EU snapshot. |
| A06 · Evaluation | 8/8 passed. Median retrieval time was 6.6 ms. The repeated cited query took 0.8701 s end to end. |

The setup commands were converted from IPython shell syntax to standard Python after export to pass the repository syntax check. Repeated installation and transient Colab widget metadata were removed. Saved measurements are from the original run. Inference, retrieval, API and scoring code stayed unchanged.

## Objective

Develop a Python-based assistant that compares travel destinations and dates using a locally processed knowledge base and live APIs. Given preferences, budget, interests and nationality, a local LLM chooses tools, checks evidence and produces a sourced recommendation. Initial destinations: Paris, Rome and Barcelona.

## Planned architecture

```mermaid
flowchart TD
  U[Travel question] --> A[Qwen3 agent]
  A --> T{Select next action}
  T --> R[Local FAISS retrieval]
  T --> X[External APIs]
  T --> Q[Clarification]
  R --> V[Validate evidence and constraints]
  X --> V
  V -->|More evidence needed| A
  V -->|Sufficient evidence| F[Cited recommendation]
```

[Qwen3 4B](https://huggingface.co/Qwen/Qwen3-4B) runs directly through Hugging Face Transformers in the notebook process. MiniLM computes CUDA embeddings and FAISS CPU searches the small local index. The bounded agent loop and multi-step routing remain Stage 3 work.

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
| 2 | Alina | Jan 1–3 | Core APIs and schemas | dev/alina |
| 3 | Ron | Jan 4–6 | Agent, integration and evaluation | dev/ron |
| Review | All, sequential | Jan 7 | Run all, review and rehearse | main / fix branches |

Only one person edits the shared notebook at a time. Each contributor opens a PR and merges tested changes into main before the next creates their branch from the updated main. Pull latest main before starting; include test evidence, setup notes and known limitations at handoff. No develop branch is needed.

## Run Stage 1 in Google Colab

Edit the single [Agentic_RAG.ipynb](Agentic_RAG.ipynb) in VS Code. Run it in a fresh Colab session. The checked-in code needs no temporary local files, server process, personal key, Drive mount or paid endpoint.

1. [Open the root notebook from main in Colab](https://colab.research.google.com/github/adibelso/information-retrieval-agentic-rag/blob/main/Agentic_RAG.ipynb). To test local changes, upload the root `Agentic_RAG.ipynb` using **File → Upload notebook**. The first section should say **Direct Qwen3 4B inference**.
2. Use **Runtime → Change runtime type → T4 GPU**. Use only the free allocation. If no free GPU is available, retry later. [Colab hardware availability varies](https://research.google.com/colaboratory/faq.html). Do not purchase compute units.
3. Run section 1 first. The notebook installs libraries while preserving the runtime CUDA build of PyTorch. Set `DATA_BRANCH` to `main` for the merged inputs. Use a published feature branch when testing changed inputs. If Colab requests a restart after installation, restart and rerun section 1. Verify the device name, memory headroom, FP16 CUDA placement, a short English answer and the validated `lookup_currency` request for France.
4. Run sections 2–7 in order. Check the 18 English source notes, MiniLM embeddings, FAISS reload, cited Louvre answer, abstention examples and provider results. Review all eight A06 rows including any failures. Stop before section 8.
5. Save the executed version of the same notebook via **File → Download → Download .ipynb**. Inspect `stage1-results-<timestamp>.zip` downloaded by section 7 or retrieve it from `/content/travel-rag`. The archive contains separate GPU measurements and the three rebuilt index artifacts. Review the results before replacing any shared index. The VM and its model cache are temporary.

### T4 memory and latency

The pinned [weight index](https://huggingface.co/Qwen/Qwen3-4B/blob/1cfa9a7208912126459214e8b04321603b3df60c/model.safetensors.index.json) reports 8,044,936,192 bytes. FP16 uses approximately 7.49 GiB for weights. With [36 layers, eight KV heads and head dimension 128](https://huggingface.co/Qwen/Qwen3-4B/blob/1cfa9a7208912126459214e8b04321603b3df60c/config.json), a batch of one at 2,240 total tokens needs about 0.31 GiB of KV cache. A 3 GiB working margin brings the planning threshold to 10.80 GiB free. This is an estimate. Section 1 checks actual available memory before loading and refuses CPU offload. Restart a fresh GPU runtime if it reports insufficient memory.

Qwen uses SDPA, cached generation and `enable_thinking=False`. Inputs are capped at 2,048 tokens including the rendered template, tool schemas and evidence. Responses default to 128 new tokens with a 192-token ceiling. Excessive prompts and incomplete generations fail explicitly. The run records model and tokenizer load time including uncached downloads, generation-only time, end-to-end model call time, token counts and peak PyTorch GPU memory separately. The evaluation CSV measures the entire task including retrieval or network access.

### Interface for Alina and Ron

Use `local_chat(messages, tools=None, *, response_schema=None, max_new_tokens=128)`. Provide either a list of function schemas or a JSON response schema. A response has three fields.

| Field | Use |
|---|---|
| `message` | Append this assistant dictionary to chat history. `content` contains text. Each `tool_calls` entry has `function.name` and a validated `function.arguments` dictionary. |
| `parsed` | Validated JSON when a response schema was requested, otherwise `None`. |
| `metrics` | Token counts, request and generation seconds, and peak allocated and reserved GiB. |

The wrapper uses the model's tool template and parses up to four tool calls. It never executes model text. Reject malformed output, unknown tools, invalid arguments and truncation. Catch `ValueError`, `jsonschema.ValidationError` and `RuntimeError` before any dispatch. Pass tool results back with role `tool` and JSON string content. Stage 1 validates one fixed tool request. It does not measure autonomous selection accuracy.

`retrieve(query, top_k=5)` returns cosine-ranked passages and provenance. The RAG prompt uses up to two passages scoring at least 0.35. A lead above 0.12 narrows this to one. These are heuristics. `answer_rag(question)` returns an answer, status and sources. Verify citations against the text. Missing evidence and malformed generation are distinct outcomes.

### Evidence and compatibility

The original [CPU outputs](outputs/cpu_baseline.md) and [eight CPU rows](outputs/evaluation.csv) are preserved. Their 8/8 pass count and 3/3 Hit@5 predate this migration. On the T4, loading including downloads took 174.83 s. The first answer took 10.6351 s and the tool request took 2.2866 s. Peak allocated GPU memory across calls was 7.662 GiB. These individual model calls do not measure multi-step agent latency. See the [evaluation guide](outputs/README.md). The local dependency list is for a CUDA development environment with compatible PyTorch installed separately. Colab installs its own dependencies. No large model is loaded on the VS Code machine during editing.

## Supporting tools (A05)

Run notebook section 1 for configuration, then section 6. The examples use the shared fields `ok`, `data`, `source_url`, `retrieved_at`, `error`, `limitations` and a provider label. Check the provider before counting live calls. The UTC timestamp on a local result records lookup time.

| Call | Scope | Saved run |
|---|---|---|
| `get_country_info("FR")` | FR, IT or ES. Country, capital and currency codes | Local EU snapshot |
| `search_wikipedia("Louvre", limit=3)` | English article titles and links, up to five matches | Live [MediaWiki OpenSearch](https://www.mediawiki.org/wiki/API:Opensearch) |
| `find_attractions("Paris", "museum", limit=3)` | Paris, Rome or Barcelona. Choose museum, gallery, park or attraction. Up to five unranked features near the center | Live [Overpass](https://wiki.openstreetmap.org/wiki/Overpass_API), © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL |

The country snapshot uses EU profiles for [France](https://european-union.europa.eu/principles-countries-history/eu-countries/france_en), [Italy](https://european-union.europa.eu/principles-countries-history/eu-countries/italy_en) and [Spain](https://european-union.europa.eu/principles-countries-history/eu-countries/spain_en), checked 2026-12-30. To use [REST Countries v5](https://restcountries.com/) with an existing free key, supply `REST_COUNTRIES_API_KEY` through the runtime environment before section 6. Never paste a key into a saved cell. Both measured runs used the fallback. Demo responses, missing credentials and provider failures use the labeled snapshot. The authenticated response parser has only been tested with fixtures.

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
indexed_data/colab/        # Verified Colab export
outputs/evaluation.csv     # Original CPU evaluation
outputs/evaluation_gpu_*.csv # Eight T4 cases
outputs/gpu_metrics_*.json # Model and memory measurements
```

The CI smoke test validates notebook structure and Python syntax only. It does not establish that RAG, GPU inference or any provider works; live tests must be run on a configured development computer.

## Submission

The original Stage 1 index, mapping and manifest are in the [index folder](https://drive.google.com/drive/folders/1l35Qb7mG8k1__6THL02No8CIyguCGuYe). Anyone with the link has viewer access. The three hashes match the root files in `indexed_data/`. The [T4 export](indexed_data/colab/) is preserved separately.

Final notebook and saved results must be viewable without download. Recheck public links after the final merge. Share an additional output folder only if results are missing from the notebook. Every team member submits the same public links and all team members' ID numbers privately in the assignment text box; never put those IDs in GitHub.

The demonstration must be about 10 minutes, in one of the last two classes. Show the RAG type and information at the start, then code highlights, real output, and evidence of both bonus targets.

## Limitations

The initial scope is three destinations. Event coverage is incomplete, travel advisory scope depends on nationality, forecasts have limited horizons and currency conversions are not predictions. All outputs must cite sources, dates and limitations. No guarantee of safety, availability or cheapest travel is made.
