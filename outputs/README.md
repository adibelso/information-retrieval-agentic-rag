# Stage 1 handoff to Alina

Start from the merged version of Adi’s work. Use the [environment instructions](../README.md) and run notebook sections 1–7 in order from the repository root. In Colab choose a free GPU, verify nonzero Ollama VRAM and confirm the native tool call. For the local Python 3.11 fallback, start Ollama and verify zero VRAM. Allow up to 600 seconds per local model request on a slow machine. Internet access is required for the two public API tests and uncached model downloads.

## Checking the run

Section 5 rebuilds [the FAISS index](../indexed_data/README.md). Confirm that the vector count matches the mapping and that search results match after reload. Compare the saved answers with the source passages. Section 7 writes [evaluation.csv](evaluation.csv), replacing only Adi’s eight test IDs. Other contributors should use distinct IDs and preserve existing rows.

| IDs | Evidence | Passing condition |
|---|---|---|
| A-T01 to A-T03 | MiniLM and FAISS queries for Paris, Rome and Barcelona | The expected document appears among the first five results |
| A-T04 | Qwen3 answer | The Louvre is named and the Paris culture passage is cited |
| A-T05 | RAG with missing evidence | No phone number or unsupported citation is returned |
| A-T06 | Spain metadata | Madrid and EUR, with the provider recorded |
| A-T07 | English Wikipedia OpenSearch | An exact Colosseum title |
| A-T08 | OpenStreetMap Overpass | One to three named museums near central Barcelona |

The CSV records UTC completion times and elapsed seconds per case. Retrieval latency excludes encoder loading. The two generation checks run after the demo, so timings can benefit from a warm model. The support cache is cleared before the tool cases. The last two tests use public services. A network failure is a failed case. A labeled local country lookup does not count as an external API. No mock responses are used for these eight cases.

## Interfaces for Stage 2

- `retrieve(query, top_k=5)` returns ranked rows with document and chunk IDs, text, score, URL and source date. Scores are cosine similarities.
- `answer_rag(question)` returns `answer`, `sources` and `status`. A missing answer carries an empty source list. Handle unavailable model errors separately.
- `get_country_info(country_code)`, `search_wikipedia(query, limit=3)` and `find_attractions(city, category, limit=5)` follow the [shared contract](../workplan.md). Check `ok` first and retain `provider`, limitations, URLs and timestamps.
- Start B01 in section 8. Review the existing support request helper before generalizing validation and credential handling. Keep API keys in the local environment. Repeat Adi’s tests after any shared changes and add your own eight cases in section 9.

The corpus covers only three cities. Dates and prices need fresh verification. Search quality here is measured on three labeled queries. Agent selection, sequencing, safety checks and full itinerary quality are outside this test set.
