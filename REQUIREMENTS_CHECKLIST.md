# Assignment requirements and verification

Source: University of Haifa, Information Retrieval final assignment instructions, pages 1–2. Track 3 is selected. Every unchecked entry requires actual evidence before submission.

## Mandatory

| Requirement | Planned evidence | Status |
|---|---|---|
| Team of at most four | Adi, Alina and Ron | Planned |
| Python Jupyter notebook | Agentic_RAG.ipynb with saved outputs | Historical CPU outputs archived, direct GPU run pending |
| First names and surname initials at beginning of each code file | Notebook header with Adi B., Alina P., Ron M. | Verified for current files |
| Locally processed information, embeddings and vector DB | 18 documents, normalized MiniLM vectors and reloaded FAISS index in sections 2–5 | Historical CPU run verified, GPU rerun pending |
| LLM for Q&A | Section 5 shows a cited Qwen3 answer and two missing-information examples | Historical CPU run verified, GPU rerun pending |
| Decide when to use RAG vs another API | Tool-selection scenarios and actual traces | Pending |
| Run tasks with internal/external APIs | Section 6 shows live Wikipedia and Overpass calls | Historical standalone calls verified, integration pending |
| Public code link viewable without download | Verify GitHub notebook while signed out | Pending |
| Public indexed-data cloud folder | Three files uploaded to [Drive](https://drive.google.com/drive/folders/1l35Qb7mG8k1__6THL02No8CIyguCGuYe) | Public access pending verification |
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
- [ ] Complete notebook runs top to bottom on a free Colab GPU. Keep historical CPU results and GPU measurements separate.
- [ ] No secrets, personal IDs, model weights or restricted data published.
- [ ] All links and model/provider limitations documented.

## Stage 1 checks before handoff

- [ ] Run sections 1–7 on a free T4. Verify FP16 CUDA placement, memory before and after loading, peak allocation, thinking disabled, English response and schema-validated tool arguments. Measure load, generation and full request times separately.
- [x] Historical [CPU run](outputs/cpu_baseline.md) on 2026-12-30 passed [eight Stage 1 checks](outputs/evaluation.csv). Retrieval Hit@5 was 3/3.
- [ ] Verify the cited answer, abstention and Hit@5. Review all eight timestamped GPU rows, preserve failures and verify the downloaded index and CSV before updating shared files.
- [ ] Verify public read-only access to all three Drive files while signed out. Confirm collaborators, review the PR and complete the manual handoff.

The serial order is Adi (`dev/adi`), Alina (`dev/alina`), then Ron (`dev/ron`). The section 1 fixture checks native tool calling only. Section 6 provides standalone API evidence. Both bonus targets still need the integrated demonstration.
