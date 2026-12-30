# Local FAISS index

The original files at this level match the [public Drive folder](https://drive.google.com/drive/folders/1l35Qb7mG8k1__6THL02No8CIyguCGuYe) by SHA-256. The [Colab T4 export](colab/) contains the exact three files from the 2026-12-30 GPU run. Keep each index with its own manifest. The passage mappings match byte for byte. The maximum absolute vector difference was below 0.00000013. Searching both indexes with the 18 T4 passage vectors produced identical top-five IDs for every passage.

Run notebook sections 1–5 to rebuild all three files in the runtime. Section 5 overwrites the generated files under the runtime’s `indexed_data/`. Colab exports them separately in section 7.

| File | Purpose |
|---|---|
| `index.faiss` | Exact inner-product search over 18 normalized 384-dimensional MiniLM vectors |
| `chunks.jsonl` | One passage per line in FAISS row order, with embedding input, ID, source revision, access time and license |
| `index_manifest.json` | Model revision, FAISS version, chunk settings and SHA-256 checksums of the index and mapping |

After running the definitions, call `load_index(INDEX_DIR)` to load the saved pair. Only load trusted FAISS files. Checksums detect accidental mismatches and do not establish provenance. Rebuild all three files together whenever the source notes, preprocessing or encoder change. Floating-point results can vary across environments.

The passages adapt Wikivoyage contributors’ work under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Keep the [attribution details](../data/raw/README.md) and source metadata with redistributed content.
