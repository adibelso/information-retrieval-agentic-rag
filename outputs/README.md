# Stage 1 handoff to Alina

Run sections 1–7 in a fresh free T4 session using the [Colab guide](../README.md#run-stage-1-in-google-colab). Verify Qwen3 4B placement on CUDA, load time and native tool arguments before running the rest. Network access is needed for public data, model downloads and live APIs.

The [CPU transcript](cpu_baseline.md) and [CPU CSV](evaluation.csv) preserve previous measurements. Section 7 writes a separate `evaluation_gpu_<timestamp>.csv` and `gpu_metrics_<timestamp>.json`. Export them before the VM disconnects. The [T4 cases](evaluation_gpu_20261230T131935288397Z.csv) and [timings](gpu_metrics_20261230T131935288397Z.json) match the saved notebook on 2026-12-30. The run used Transformers 4.57.6, PyTorch 2.14.1+cu130, FAISS 1.16.1 and Qwen3 4B in FP16. All eight cases passed. The phone-number test returned before model generation because no contact evidence was available.

PR #3 merged into `main`. Create `dev/alina` from the latest merged revision and use the root `Agentic_RAG.ipynb` from the latest remote `main`. Check the setup cell first in a fresh Colab session. It now uses standard Python subprocess calls for installation and GPU detection. The T4 run predates this syntax-only setup change. The saved output shows `dev/adi`. Use `main` for the merged inputs. Before B01, confirm access and report the eight case results and any setup or provider failures to the team.

## Checking the run

Section 5 rebuilds [the FAISS index](../indexed_data/README.md) inside the VM. Verify the reloaded mapping and scores. Check answers against their cited sources and review the CSV before accepting a run. Keep separate IDs for later stages.

| IDs | Evidence | Passing condition |
|---|---|---|
| A-T01 to A-T03 | MiniLM and FAISS queries for Paris, Rome and Barcelona | The expected document appears among the first five results |
| A-T04 | Qwen3 answer | The Louvre is named and the Paris culture passage is cited |
| A-T05 | RAG with missing evidence | No phone number or unsupported citation is returned |
| A-T06 | Spain metadata | Madrid and EUR, with the provider recorded |
| A-T07 | English Wikipedia OpenSearch | An exact Colosseum title |
| A-T08 | OpenStreetMap Overpass | One to three named museums near central Barcelona |

The CSV records UTC completion times and elapsed seconds per case. Retrieval latency excludes encoder loading. The cited answer runs after the demo. A missing-contact check can abstain before generation, so its elapsed time may represent retrieval and validation only. The support cache is cleared before the tool cases. The last two tests use public services. A network failure is a failed case. A labeled local country lookup does not count as an external API. No mock responses are used for these eight cases.

## Shared interfaces

- The [local_chat contract](../README.md#interface-for-alina-and-ron) handles model calls, tool decoding and per-call telemetry.

- `retrieve(query, top_k=5)` returns ranked rows with document and chunk IDs, text, score, URL and source date. Scores are cosine similarities.
- `answer_rag(question)` returns `answer`, `sources` and `status`. A missing answer carries an empty source list. Handle unavailable model errors separately.
- `get_country_info(country_code)`, `search_wikipedia(query, limit=3)` and `find_attractions(city, category, limit=5)` follow the [shared contract](../workplan.md). Check `ok` first and retain `provider`, limitations, URLs and timestamps.
- Start B01 in section 8. Review the existing support request helper before generalizing validation and credential handling. Keep API keys in the local environment. Repeat Adi’s tests after any shared changes and add your own eight cases in section 9.

The corpus covers only three cities. Dates and prices need fresh verification. Search quality here is measured on three labeled queries. Agent selection, sequencing, safety checks and full itinerary quality are outside this test set.
