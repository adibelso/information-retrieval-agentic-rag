# Historical CPU results for Stage 1

Captured on 2026-12-30 with Ollama Qwen3 4B before the Transformers migration. These are the original saved cell outputs. They do not establish GPU performance. The eight original rows remain in [evaluation.csv](evaluation.csv).

## 1. Free Colab GPU or local CPU (A01)

```text
Local CPU fallback. Use the project environment described in README.md.
```

```text
local CPU
Python 3.11.18 | Ollama model qwen3:4b
```

```text
Input 28 | output 16 | stop stop
The capital of France is Paris. (14.55 s)
Input 161 | output 266 | stop stop
lookup_currency({'country_code': 'FR'}) -> EUR (local fixture, 112.05 s)
local CPU | model 2.84 GiB | VRAM 0 bytes
```

## 2. Corpus and source documentation (A02)

```text
18 travel notes from three Wikivoyage guides | CC BY-SA 4.0
Barcelona: 6 topics
Paris: 6 topics
Rome: 6 topics
Total words including titles: 2085
```

## 3. Text preparation and chunking (A03)

```text
18 documents → 18 chunks | 143–165 input tokens
Long-text test passed with 24 overlapping tokens and repeatable IDs.
```

## 4. Local embeddings (A03)

```text
sentence-transformers/all-MiniLM-L6-v2 on cpu | (18, 384) float32
All vectors finite and unit length | encoding took 1.25 s
```

## 5. Local FAISS retrieval and baseline RAG (A04)

```text
Reloaded FAISS IndexFlatIP | 18 rows × 384 dimensions
Mapping, vectors and top-5 results match before and after loading.
```

```text
0.747  paris-culture-00000
0.488  rome-culture-00000
0.484  paris-landmarks-00000
Which museum in Paris houses the Mona Lisa? (10.55 s)
The Louvre
• Choosing between the Louvre and Musée d’Orsay | paris-culture-00000 | accessed 2026-12-30
https://en.wikivoyage.org/w/index.php?title=Paris&oldid=5473943#Museums_and_galleries
What is the orbital period of Neptune? (0.09 s)
The local travel guides do not provide enough information to answer that question.
What is the phone number of the Louvre museum in Paris? (0.06 s)
The local travel guides do not provide enough information to answer that question.
```

## 6. Supporting data tools (A05)

```text
Local EU snapshot | 2026-12-30T12:23:14+00:00 | OK
No REST Countries key configured. Offline facts checked 2026-12-30.
France Paris ['EUR'] https://european-union.europa.eu/principles-countries-history/eu-countries/france_en

English Wikipedia | 2026-12-30T12:23:14+00:00 | OK
Title matches only. Read the linked articles before making factual claims.
Louvre https://en.wikipedia.org/wiki/Louvre
Louvre Palace https://en.wikipedia.org/wiki/Louvre_Palace
Louvre Abu Dhabi https://en.wikipedia.org/wiki/Louvre_Abu_Dhabi

OpenStreetMap Overpass | 2026-12-30T12:23:15+00:00 | OK
© OpenStreetMap contributors (ODbL) https://www.openstreetmap.org/copyright. Sample within 1.8 km of the city center. Unranked, hours unverified.
Musée des Arts Décoratifs https://www.openstreetmap.org/node/247584452
Musée des Arts et Métiers https://www.openstreetmap.org/node/247618453
Maison de Victor Hugo https://www.openstreetmap.org/node/254033221
```

## 7. Stage 1 evaluation and handoff (A06)

```text
A-T01 PASS 0.0292 s | paris-outdoors, paris-events, paris-season, paris-landmarks, rome-outdoors
A-T02 PASS 0.023 s | rome-landmarks, rome-outdoors, rome-events, rome-season, rome-culture
A-T03 PASS 0.02 s | barcelona-budget, rome-budget, paris-budget, barcelona-season, barcelona-events
A-T04 PASS 8.4276 s | The Louvre
A-T05 PASS 0.0375 s | The local travel guides do not provide enough information to answer that question.
A-T06 PASS 0.0001 s | Local EU snapshot | {'country_code': 'ES', 'name': 'Spain', 'capital': 'Madrid', 'currencies': ['EUR']}
A-T07 PASS 0.8045 s | Colosseum
A-T08 PASS 0.5959 s | Sala Güell | Museu d'Història de Barcelona | Museu de la Moto
Retrieval Hit@5 on three labeled queries: 3/3
Median retrieval seconds: 0.023
Passed: 8 of 8
```
