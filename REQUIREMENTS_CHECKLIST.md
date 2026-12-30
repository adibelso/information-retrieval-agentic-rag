# Assignment requirements and verification

Source: University of Haifa, Information Retrieval final assignment instructions, pages 1–2. Track 3 is selected. Every unchecked entry requires actual evidence before submission.

## Mandatory

| Requirement | Planned evidence | Status |
|---|---|---|
| Team of at most four | Adi, Alina and Ron | Planned |
| Python Jupyter notebook | Agentic_RAG.ipynb with saved outputs | A01–A05 outputs saved |
| First names and surname initials at beginning of each code file | Notebook header with Adi B., Alina P., Ron M. | Verified for current files |
| Locally processed information, embeddings and vector DB | 18 documents, normalized MiniLM vectors and reloaded FAISS index in sections 2–5 | Verified locally |
| LLM for Q&A | Section 5 shows a cited Qwen3 answer and two missing-information examples | Verified locally |
| Decide when to use RAG vs another API | Tool-selection scenarios and actual traces | Pending |
| Run tasks with internal/external APIs | Section 6 shows live Wikipedia and Overpass calls | Verified standalone, agent integration pending |
| Public code link viewable without download | Verify GitHub notebook while signed out | Pending |
| Public indexed-data cloud folder | Actual index.faiss, chunks.jsonl, manifest | Pending |
| Public outputs link if not shown in notebook | Saved outputs or shared cloud folder | Pending |
| All members submit identical links and IDs privately | Verify each member's assignment text box | Pending |
| Deadline January 10 evening | Final submission | Pending |
| 10-minute class presentation | Rehearse and schedule one of last two classes; video only with approval | Pending |
| Present RAG type and specific information at start | Opening presentation section | Pending |

## Track 3 bonuses (both targeted)

- [ ] **Autonomous agent:** LLM-driven tool choice; multi-step call loop; actual trace showing next action changed after a tool result; alternative destination or date; bounded termination and error handling. A hard-coded sequence is insufficient evidence for our bonus target.
- [ ] **Additional APIs:** at least two distinct non-RAG APIs demonstrably work live. Record provider, real sanitized response, source URL, retrieval timestamp and success. Eight are planned, but only functioning APIs count.

## Team quality targets (not extra official requirements)

- [ ] 18 tasks (A01–A06, B01–B06, C01–C06) tracked.
- [ ] 24 test cases with real pass/fail and clearly labeled mocks.
- [ ] 12 meaningful commits as a target, not an artificial quota.
- [ ] Notebook runs top to bottom on a configured CPU environment.
- [ ] No secrets, personal IDs, model weights or restricted data published.
- [ ] All links and model/provider limitations documented.

Section 1 verifies local CPU inference and a native tool request with a fixed test fixture. It provides no evidence of external API integration or autonomous planning.
