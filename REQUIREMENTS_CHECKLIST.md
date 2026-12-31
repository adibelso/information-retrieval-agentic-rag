# Assignment requirements and verification

Source: University of Haifa, Information Retrieval final assignment instructions, pages 1–2. Track 3 is selected. Every unchecked entry requires actual evidence before submission.

## Mandatory

| Requirement | Planned evidence | Status |
|---|---|---|
| Team of at most four | Adi, Alina and Ron | Three members |
| Python Jupyter notebook | Agentic_RAG.ipynb with saved outputs | T4 outputs saved in sections 1–7, CPU baseline archived |
| First names and surname initials at beginning of each code file | Notebook header with Adi B., Alina P., Ron M. | Verified for current files |
| Locally processed information, embeddings and vector DB | 18 documents, normalized MiniLM vectors and reloaded FAISS index in sections 2–5 | Verified in saved CPU and T4 runs |
| LLM for Q&A | Section 5 shows a cited Qwen3 answer and two missing-information examples | Verified in saved CPU and T4 runs |
| Decide when to use RAG vs another API | Tool-selection scenarios and actual traces | Pending |
| Run tasks with internal/external APIs | Section 6 shows live Wikipedia and Overpass calls | Standalone live calls verified on T4, agent integration pending |
| Public code link viewable without download | Verify GitHub notebook while signed out | Pending |
| Public indexed-data cloud folder | Three files uploaded to [Drive](https://drive.google.com/drive/folders/1l35Qb7mG8k1__6THL02No8CIyguCGuYe) | Public viewer permission and all three file hashes verified |
| Public outputs link if not shown in notebook | Stage 1 outputs saved in notebook | Recheck final notebook after merge |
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

- [x] The 2026-12-30 Tesla T4 run used FP16, disabled thinking, answered the English question and requested `lookup_currency(FR)`. See [model timings and memory](outputs/gpu_metrics_20261230T131935288397Z.json).
- [x] Historical [CPU run](outputs/cpu_baseline.md) on 2026-12-30 passed [eight Stage 1 checks](outputs/evaluation.csv). Retrieval Hit@5 was 3/3.
- [x] Reviewed the [GPU evaluation](outputs/evaluation_gpu_20261230T131935288397Z.csv) against the notebook. All eight cases passed, including 3/3 Hit@5, a cited answer and abstention. Verified the T4 index and mapping.
- [x] Confirmed link-based reader access and anonymous visibility of all three filenames in Drive. The files match the original index, mapping and manifest.
- [x] [PR #3](https://github.com/adibelso/information-retrieval-agentic-rag/pull/3) merged into `main`. [GitHub Actions passed](https://github.com/adibelso/information-retrieval-agentic-rag/actions/runs/52913414198) at `491002b`.
- [ ] Confirm that Alina and Ron have write access.
- [ ] Verify that the cleanup passes CI and only the root notebook remains on remote `main`. Revision `491002b` still contains the older Colab copy under `adi/`.
- [ ] Have Alina confirm receipt and rerun sections 1–7 in a fresh T4 session. Compare all eight cases with the [handoff notes](outputs/README.md).

The serial order is Adi (`dev/adi`), Alina (`dev/alina`), then Ron (`dev/ron`). The section 1 fixture checks native tool calling only. Section 6 provides standalone API evidence. Sections 6 and 7 provide evidence for the additional API target. Both bonus targets still need the integrated demonstration.
