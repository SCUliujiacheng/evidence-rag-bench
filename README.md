# Evidence RAG Bench

Retrieval experiments on small English and Chinese document collections.

[Download apps](https://github.com/SCUliujiacheng/evidence-rag-bench/releases) · [Installation guide](docs/downloads.md)

[简体中文](https://github.com/SCUliujiacheng/evidence-rag-bench-zh) · [Results](docs/benchmark-results.md) · [Design notes](docs/decision-log.md) · [CI](https://github.com/SCUliujiacheng/evidence-rag-bench/actions/workflows/ci.yml)

A passage can mention the right topic without containing the detail a question asks for. One case here asks for a search algorithm used by PaddlePaddle: the README describes automatic parallelization, but never names the algorithm. Lexical retrieval finds that passage and still lets the request through.

This repository compares BM25, TF-IDF, and reciprocal-rank fusion on fixed document snapshots, then checks citations and abstention. The viewer shows the retrieved text; the evaluation runner saves rankings and decisions for each case. The default implementation returns source excerpts and runs locally without a generation model, API key, or GPU.

![Retrieval viewer showing source passages](docs/screenshots/evidence-viewer.png)

## Search your own files

On the desktop or local web app choose **Search my files**, select an encoding, then choose one or more files. Search for a phrase such as “stock received” or a part number. Enable **Exact substring only** when punctuation or word order matters. Search reads the original text and displays the filename, physical line number and excerpt offset. **Export page as JSON** saves up to ten matches, the query, mode, encoding and hashes of the files searched. Keep that file private.

**Search just a few files.** Expand **Search scope** and choose **Only this file** next to one filename, then check other files to include them. You can also start from a result using **Only this file**. Type part of a filename, such as `.pdf`, to filter the list. Choose **Use filtered** to search just those files. Typing alone leaves the scope unchanged. Each selection reruns the current query from the first page. **Search all files** returns to the whole library, even after a search with no hits.

BM25 scores, totals and pagination use only the selected files. Each matching line, paragraph or page counts once, with one best excerpt per unit. **Search scope** shows each searched file’s count across all pages, including zero. The JSON page report includes those counts and hashes. It omits files outside the scope. Choosing a scope leaves originals and index limits unchanged.

**Keep a selection while updating.** Replacing a selected file keeps its replacement selected, even after renaming. In a restricted search, newly added files stay outside the selection. Removing the last selected file pauses search until you choose files or return to the whole library. **Replace all** starts a new unrestricted search. **Undo last change** restores the previous files and search scope together.

**Save library** and **Save checkpoint** keep the search scope and **every original, including unselected files**. Use the current English or Chinese edition to resume with the same scope. Older libraries without a selection open with all files included. Older apps may ignore the selection in newer archives.

**Jump to a page and pick up where you left off.** For more than ten results, enter a page number next to the page count and choose **Go** or press Enter. For example, page 8 shows matches 71–80. Save a library or checkpoint before closing. From page 2 onward, the save records the first result on that page, including its filename, SHA-256 and location in the source. Opening the save in either current edition reruns the query and marks that result **Last viewed**. It does not save a scroll offset or expanded context.

After adding, replacing or removing files, including a batch update, the marked excerpt can move within the rankings. Choose **Return to last viewed result** below the count to jump to the marked excerpt at its new rank. If its file changed, was removed or no longer has that match, search starts at the beginning with a notice. **Undo last change** restores the earlier originals and position. A new search, a scope change or a library without a saved position starts on page 1. **Export page as JSON** is a citation report. To resume, use a library or a checkpoint.

**Update a working library.** Choose **Batch update** and select a mixture of edited, existing and new files. The preview lists replacements and additions. Names match after Unicode NFC normalization and lowercasing. Identical bytes keep their prior name. Files you leave out stay in the library. Check the list before applying, especially if two folders use the same filenames. The comparison uses copies of the selected bytes, so later disk edits need another update. All files must index successfully before the change takes effect. A failed import leaves the old collection searchable.

**Undo a mistake.** Expand the file count to replace or remove one item. **Add files** still requires distinct names. These operations and **Batch update** reuse the original text encoding and rerun the current query. **Stop import** cancels a running import without clearing your old collection. **Undo last change** rebuilds the prior collection, query and mode, even after removing its last file or opening another collection. Only one step is kept in memory. Clearing the tab, reloading or switching corpora discards it. No operation edits the source files.

**Continue after a reload.** On a private computer with a stable local address, expand **Browser checkpoints** and confirm **Save checkpoint**. This manually stores **all original files, metadata, query and match mode unencrypted** in IndexedDB. The two latest saves are available through **Open latest** and **Open previous**. Changes are never saved automatically. A stale tab cannot silently replace or delete a newer checkpoint. **Delete checkpoints** removes both saved copies for this address, leaving the open tab and downloaded libraries alone.

Use this option only in a trusted browser profile. Other applications at the same origin (scheme, hostname and port) or people using that profile may read these files. Different addresses cannot share checkpoints. The downloadable desktop launcher can change ports each run. Use **Save library** to carry files between launches or editions. Private browsing, storage limits and site data cleanup can remove checkpoints. Keep an independent backup.

**Verify a result.** A long passage opens around its highlighted match. Choose **Show context** to see the full indexed excerpt with up to 320 additional characters on each side from the same file. Neighboring lines, paragraphs or pages have their own labels. **Copy citation** copies the currently displayed main excerpt, its location and the file SHA-256. The tinted neighboring text stays out of the citation and the JSON report. If clipboard access is unavailable, copy the selected text manually.

Positions count Unicode code points starting at 1, with inclusive ends. The JSON report keeps the full indexed excerpt, even when the viewer shortens it. Each row includes `column` and `endColumn`. Where available, `hit.start` and `hit.end` locate an exact phrase, the first required identifier or a matching term. A partial match can come from just one word or Han character pair. Check the wording before citing it. PDF positions refer to extracted text on the physical page.

**Save library** downloads an unencrypted archive containing **all original files**, embedded metadata, text encoding, current query and match mode. Keep it private. Up to 4 MiB of originals use the existing `.evidence.json` format. Larger sets use `.evidence`, with a small manifest and the original bytes. Use **Open library** in either language edition to rebuild the index from these bytes and repeat the search. A SHA-256 checksum catches accidental changes. It cannot authenticate the sender. Open only trusted libraries. Clearing the tab does not delete downloaded files.

By default, a query containing `REV-8032` skips `REV-80320`, `REV-8032-X` and unrelated orders. The viewer lists the required IDs. They must all occur in the same excerpt. IDs are ASCII alphanumeric words with both a letter and a digit and either a hyphen or underscore between segments or at least three consecutive digits. Use **Exact substring only** to find a fragment within a longer ID.

- Select up to 100 files with distinct names, at most 24 MiB each and 32 MiB overall. The combined limit for plain text (TXT, Markdown, CSV, TSV, JSONL/NDJSON and logs) is 8 MiB. UTF-8 is the default. Choose GB18030 for older Chinese exports or UTF-16LE as needed. A failed replacement leaves the previous index intact.
- The index stays in a browser worker on localhost. Clear it, reload or switch corpora to discard it. No files or queries are uploaded. Only an explicit checkpoint save stores your files in the browser database. The Android edition still searches the bundled corpora.
- Searches use BM25 over Latin words, numbers and adjacent Han character pairs. Full phrases rank first. Exact matching ignores case, works for punctuation and single characters, and searches within one line. Up to 256 characters per query. CSV and JSONL are plain text here, including any formatting or escape sequences. Long lines are searched in overlapping 768-character windows with one best excerpt per line. A batch is limited to 50,000 windows, 750,000 distinct terms and 2 million term/window pairs. The fixed evaluation sets and thresholds do not apply to personal files.
- Run the worker checks locally with `node --test tests/file-search.test.mjs` (Node.js 22). With a local test server, Playwright available to Node and Chromium installed, run `node tests/file-workflow.browser.mjs http://127.0.0.1:8000/ 390`, `node tests/file-scope.browser.mjs http://127.0.0.1:8000/ 390` and `node tests/file-pages.browser.mjs http://127.0.0.1:8000/ 390`. Each opens a fresh test profile and uses synthetic documents. The ordinary test suite covers the Python reports and API.

### Word and PDF search on this computer

Run `uv run python -m distribution.prepare_readers` once to install the pinned zip.js and PDF.js browser components under `build/readers/`. This setup step uses the npm registry and verifies both archives by SHA-512. The search page has no dependency on a CDN. For an offline install, place `zip.js-zip.js-2.28.0.tgz` and `pdfjs-dist-6.5.438.tgz` in a folder, then add `--archives <folder>` to that command. To bundle the same readers and their notices in a desktop build, add `--reader-archives <folder>` to the desktop build command.

Select a plain DOCX and a text PDF together. A search for a shared ID can return both a Word paragraph and a PDF page. In exported JSON, `unit` identifies the locator type. `line` is the one-based line, body paragraph (including blanks), or physical PDF page. `column` is the excerpt start within that unit. Each file's SHA-256 covers the original bytes. Extraction runs in the tab. Results from the previous file set remain available if one input fails.

- For DOCX the reader accepts plain WordprocessingML paragraphs, including formatted runs. Tables, notes, revisions, text boxes, numbered lists and other unsupported content can block import. Review these files and export plain text first. The main document XML is limited to 2 MiB.
- Only extractable PDF text is searched. Check the original for image text, complex columns, forms, font mappings and reading order. An unreadable or empty page, password protection or more than 150 pages can block import. Use OCR if needed. No OCR or PDF scripting is run here.
- Word and PDF text together must fit within 4,194,304 UTF-16 code units including separators. Each PDF has its own extraction budget of 2,097,152 code units including text-item separators. The app stops an import after 45 seconds. Split dense documents or large batches if a limit is reached. A recent desktop Chromium browser on localhost is recommended.

## Experiment setup

| Profile | Documents | Chunking | Dev / test cases |
| --- | --- | --- | ---: |
| `en-v1` | 15 documents from FAISS, scikit-learn, and LangChain | 80 words, overlap 20 | 25 / 25 |
| `zh-v1` | 3 Chinese READMEs from Milvus, PaddlePaddle, and FlagEmbedding | 220 visible Unicode units, overlap 40 | 9 / 9 |

Each profile has its own index, evidence labels, and development threshold. Chinese retrieval uses character bigrams alongside Latin words and numbers. Both corpora are stored in the repository and checked by SHA-256; the Chinese sources also point to exact upstream commits. See [corpus attribution](docs/data-attribution.md) for sources, licenses, and the exclusion of the Milvus contributor-avatar section from indexing.

The English fixed test set gives these results at `k=3`, over its 21 answerable cases:

| Retriever | Recall@3 | MRR@3 | nDCG@3 |
| --- | ---: | ---: | ---: |
| BM25 | 0.90 | 0.66 | 0.72 |
| TF-IDF | 0.86 | 0.62 | 0.68 |
| RRF Hybrid | 0.90 | 0.67 | 0.73 |
| Hybrid + MiniLM reranker | 0.86 | 0.74 | 0.77 |

The reranker improves the first relevant rank but loses some top-three coverage. Hybrid also answers 3 of the 4 English cases labeled as non-answerable, despite valid citation IDs. The Chinese Hybrid run retrieves all labeled chunks in the top three, but answers 2 of its 3 non-answerable cases. These failures are included in the [full results](docs/benchmark-results.md).

## Run locally

The [desktop and Android edition notes](docs/download-editions.md) explain the
offline download behavior, report storage, and the mobile feature limits.

Install Python 3.12 and [uv](https://docs.astral.sh/uv/), then run from the repository root. These commands work in PowerShell and Bash:

```text
uv sync --python 3.12
uv run uvicorn evidence_rag_bench.api.app:create_app --factory --port 8000
```

Open `http://127.0.0.1:8000/`. The English repository starts on `en-v1`; the corpus selector also offers `zh-v1`. Try `How does FAISS support cosine similarity?`

In another terminal:

```text
uv run python -m evidence_rag_bench.evaluation.runner --profile en-v1 --split test --retriever hybrid --k 3
uv run python -m evidence_rag_bench.evaluation.runner --profile en-v1 --split test --retriever hybrid --k 3 --mode grounded
uv run pytest -v
```

The first evaluation measures retrieval; `--mode grounded` adds citation and abstention checks. Change the profile to `zh-v1` for Chinese, or the retriever to `bm25` or `tfidf` for a baseline. Reports go to `artifacts/reports/` with the configuration, corpus hashes, Git revision, and per-case traces.

The optional English reranking experiment needs an extra dependency and a model download:

```text
uv sync --extra semantic --python 3.12
uv run --extra semantic python -m evidence_rag_bench.evaluation.runner --profile en-v1 --split test --retriever semantic-rerank --k 3
```

The MiniLM checkpoint used here was trained on English MS MARCO; `semantic-rerank` rejects `zh-v1`. Details are in the [reranking notes](docs/semantic-reranking.md).

## Locate regressions by question

Generate two reports and compare them from the repository root. Run the first two commands again with `--mode grounded` and use the corresponding `-grounded.json` files to compare abstention and citations.

```text
uv run python -m evidence_rag_bench.evaluation.runner --profile en-v1 --split test --retriever bm25 --k 3
uv run python -m evidence_rag_bench.evaluation.runner --profile en-v1 --split test --retriever hybrid --k 3
uv run python -m evidence_rag_bench.evaluation.compare artifacts/reports/open_source-bm25-test.json artifacts/reports/open_source-hybrid-test.json --output artifacts/reports/ranking-diff.json
```

The CLI prints changed case IDs and candidate-minus-baseline deltas. The optional JSON keeps every question, gold chunks, both traces and their scores. On this English test split, switching from BM25 to Hybrid gains a hit on `os-test-002` and loses one on `os-test-011`. The aggregate Recall@3 hides both changes. Three cases improve, four regress, fourteen keep their scores and four lack gold chunks.

- Retrieval compares Recall, reciprocal rank and nDCG at the same depth. Questions without gold chunks are `unscored`. Equal scores count as `unchanged` even when rankings differ.
- Grounding checks answer versus abstain, counts citations matching gold, and separately tracks citations absent from gold or from retrieved evidence. Lower counts are better for the last two. Timing has no effect on quality.
- `mixed` means one score rose while another worsened. Add `--fail-on-regression` for exit code 1 on any mixed or regressed case. Invalid input or an existing output path gives exit code 2. Choose a fresh JSON path each time.
- Compare reports with the same profile, split, depth, chunking, tokenizer, corpus and labels. Older reports lack the new question and label fingerprint (`cases_sha256`) and need regeneration. Add `--output artifacts/reports/baseline.json` to a runner command to keep a baseline. An explicit destination must be new. Without this option a completed run atomically replaces the default file. Citations absent from the retrieved evidence cannot earn gold credit.

## API

Interactive documentation is at `http://127.0.0.1:8000/docs`. Send this body to `POST /v1/ask`:

```json
{
  "profile": "en-v1",
  "question": "How does FAISS support cosine similarity?",
  "top_k": 3
}
```

The response includes the profile, status, source excerpt, evidence, citations, latency, and trace ID. The existing field name `answer` holds the top-ranked excerpt. `status=answer` means the relevance threshold and citation-ID check passed; it does not establish that the passage supports every part of the question.

## Design notes

- **Keep the baselines inspectable.** All three local retrievers rank the same chunks. Hybrid combines the rankings and retains a separate TF-IDF score for abstention; the RRF rank score is not used as confidence.
- **Calibrate per corpus.** Each profile selects its threshold from its own development cases. Tokenization, chunking, and thresholds do not carry across languages.
- **Keep reranking optional.** MiniLM adds a useful comparison, but it also adds CPU latency and does not verify entailment. Hybrid remains the default.

The [architecture diagram](docs/architecture/evidence-rag-bench-architecture.html) and its [JSON source](docs/architecture/evidence-rag-bench.architecture.json) show how retrieval, threshold selection, and evaluation fit together.

## Limits and open questions

Both test sets were inspected during development. They are fixed regression sets, and the corpora are too small to support broad claims about RAG or Chinese retrieval. The Chinese questions also share terminology with the source documents.

Paraphrases and questions with missing details are useful next cases: they test lexical coverage and evidence sufficiency separately. A semantic-support check would need its own annotations. New model or threshold choices belong on development data; a generalization claim needs a separate, unseen test set.

See the [decision log](docs/decision-log.md), [manual evaluation rubric](docs/evaluation-rubric.md), and [corpus attribution](docs/data-attribution.md). Code is under the [MIT License](LICENSE); source documents retain their upstream licenses.
