# Track 2: Two-Stage Fast-First Resilient Indexing (24/44 → 44/44)

## fast_raw_index_files()

### Zero-LLM Page-Streaming PDF Parsing
- PyMuPDF (fitz) page-by-page streaming with explicit `doc.close()`
- 10s per-page timeout via `threading.Event` cancel_event
- `<40 chars` extractable text across first 5 sampled pages → `skipped_scanned`
  with exact message: `"Image-only / scanned PDF — no embedded text layer"`
- Checkpointed batch writes every ~25 pages to `rag_chunks` + `rag_chunks_fts` (FTS5) + 
  `vector_store` INT8 (`raw_chunk` stratum)
- Per-file fingerprint: `(size_bytes, mtime)` in `file_index_state` for skip-unchanged reruns
- Status flow: `pending → raw_indexed → deep_enriched`
- HRAG node creation so `is_file_ai_rag_learned` accepts `raw_indexed` status
- Issue tracking with exact reasons + per-file `Retry` button

### Fault Isolation
- Every file and every page/sheet extraction wrapped in `try/except`
- Single broken/locked/scanned file NEVER halts the rest of the queue
- Per-file error recording in `Issues` table without stopping batch

### Chat-First Auto-Yield
- Shared `threading.Event` so interactive chat queries pause indexing between batches
- Indexing resumes automatically after reply finishes streaming
