# Local FAISS index

Run notebook sections 1–5 from the repository root to rebuild all three files from the English corpus. Section 5 overwrites the generated files. The small index is included for reproducibility.

| File | Purpose |
|---|---|
| `index.faiss` | Exact inner-product search over 18 normalized 384-dimensional MiniLM vectors |
| `chunks.jsonl` | One passage per line in FAISS row order, with embedding input, ID, source revision, access time and license |
| `index_manifest.json` | Model revision, FAISS version, chunk settings and SHA-256 checksums of the index and mapping |

After running the definitions, call `load_index(INDEX_DIR)` to load the saved pair. Only load trusted FAISS files. Checksums detect accidental mismatches and do not establish provenance. Rebuild all three files together whenever the source notes, preprocessing or encoder change. Floating-point results can vary across environments.

The passages adapt Wikivoyage contributors’ work under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Keep the [attribution details](../data/raw/README.md) and source metadata with redistributed content. Public Drive sharing is pending in A06.
