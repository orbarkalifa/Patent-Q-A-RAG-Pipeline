# Patent Q&A RAG Pipeline

A compact research prototype (single Jupyter notebook) that converts a patent PDF into searchable semantic chunks and answers user questions using a retrieval-augmented generation (RAG) flow with optional image analysis.

Key points
- Purpose: automate extraction and question-answering over patent documents (text + figures).
- Format: implemented as `notebook.ipynb` (end-to-end prototype, step-by-step cells).
- Inputs / outputs: `patent.pdf` (input), `questions.txt` (input), `chunks.json`, `images/`, and `answers.txt` (generated outputs).

How it works (short)
1. Load PDF with `PyMuPDF` (`fitz`); run `easyocr` where pages lack embedded text.
2. Extract embedded figures to `images/` and keep `Brief Description of Drawings` as a special text chunk when found.
3. Split text into overlapping chunks (recursive splitter) and save to `chunks.json`.
4. Compute embeddings (sentence-transformers) and index into a Qdrant collection (in-memory by default).
5. For each question in `questions.txt`: generate diverse search queries, retrieve candidates from Qdrant, re-rank with a CrossEncoder, optionally analyze images with LLaVA, and produce a concise answer via a local LLM (via `ollama`).

Why this repo is useful
- Demonstrates end-to-end data extraction (PDF → structured chunks) and a practical RAG pipeline.
- Shows retrieval engineering: multi-query retrieval + reranking for higher precision.
- Includes an example multimodal flow (image selection + LLaVA analysis) integrated into answer generation.

Requirements (short)
- Python 3.10+ recommended.
- See `requirements.txt` for library names; pin versions with `pip freeze > requirements.txt` for reproducibility.
- Optional system dependency: `ollama` CLI if you want to run the notebook's local LLM/LLaVA calls.

Quick start
1. (Optional) Create and activate a virtualenv:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```
2. Place `patent.pdf` in the repository root.
3. Edit `questions.txt` (one question per line).
4. Open `notebook.ipynb` in Jupyter (or VS Code) and run cells in order.

Outputs you should expect
- `chunks.json` — chunked text and image entries.
- `images/` — saved figure files (if any).
- `answers.txt` — answers produced for each question.

Notes & tips
- The notebook uses an in-memory Qdrant by default (`QdrantClient(":memory:")`) for convenience; for larger datasets use a persistent Qdrant service.
- If you don't have `ollama` or the referenced models, the notebook will still run the extraction and embedding steps; LLM calls will fail unless `ollama` + models are available.
- Add `images/`, `chunks.json`, and large binaries to `.gitignore` before publishing.
