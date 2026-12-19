# ddMind - Two-Stage Fast-First Resilient Indexing & End-to-End Query Speed Acceleration

## Overview
ddMind is an AI-powered document intelligence system with a two-stage fast-first resilient indexing architecture and end-to-end query latency acceleration.

## Tracks Implemented

### Track 1: Document Type Router (`doc_profile`)
- Deterministic, zero-LLM classifier routing files into 5 profiles:
  - `prose_pdf`: .pdf, .docx, .pptx (default)
  - `code_source`: .py, .js, .ts, .tsx, .jsx, .go, .c, .cpp, .h, .java, .rs, .sh, .sql, .html, .css, .sol
  - `tabular_data`: .xlsx, .xls, .csv, .tsv
  - `structured_config`: .json, .yaml, .yml, .toml, .xml, .ini, .env
  - `plain_notes`: .md, .txt, .rst, .rtf
- `rag_chunks` table enhanced with `doc_profile` and `loc_label` columns
- `file_index_state` table with `source_name` and `doc_profile` columns
- `_ensure_fast_index_schema()` called from `Memory.__init__` for automatic migration

### Track 2: Two-Stage Fast-First Resilient Indexing (`24/44 → 44/44`)
- `fast_raw_index_files()`: Zero-LLM page-streaming PDF parsing with PyMuPDF (`fitz`)
- 10s per-page timeout via `threading.Event` cancel_event
- `<40 chars` → `skipped_scanned` detection with exact message
- Checkpointed batch writes every ~25 pages to `rag_chunks` + `rag_chunks_fts` (FTS5) + `vector_store` INT8
- Per-file `(size_bytes, mtime)` fingerprint for skip-unchanged reruns
- Status flow: `pending → raw_indexed → deep_enriched`
- HRAG node creation for `is_file_ai_rag_learned` acceptance of `raw_indexed`
- Issue tracking with per-file `Retry` buttons (reasons: scanned/no text, encrypted, corrupt, timeout)
- Parallel retrieval via `ThreadPoolExecutor`; skip secondary HRAG/PPR on fast/high-confidence queries
- Chat-first auto-yield via `threading.Event` (indexing pauses during interactive chat)

### Track 3: Query Speed Profiler & End-to-End Acceleration
- `timings_ms` dict in `rag_debug_last.json` with 15 exact fields
- `[RAG-SPEED]` 5th console line format
- `stream_options={"include_usage": True}` on GGUFBridge chat/chat_stream payloads
- `DispatchResult.meta` for timing meta propagation
- `_run_task_complete()` returns 4-tuple `(text, model, ttft_ms, llm_meta)`
- Deterministic system prefix (volatile bits moved to user message; `sys_msg` 100% static across turns)
- `FastVectorIndex` "numpy_f16_matrix" backend label + `set_backend()`/`get_backend()` methods
- `TurboVectorStore.append_texts()` for incremental vector appends
- `id_slot=0` + `cache_prompt=true` enforced for all interactive sync/stream Q&A

## Root Cause of Live `24/44 files (0 pages)` Stall
- Stale `.learn_progress.json` from old stopped 8x+ reinforcement run (showed `files_done=24/44`)
- Live DB already had all 44 files complete (`rag_sources` all `complete`)
- `.learn_stop` existed from old run but doesn't block new learns
- UI displayed 24/44 because session cwd was `/Users/fatihyilmaz/Desktop` while DB docs are under `/Users/fatihyilmaz/Documents`
- `sources_list` filtered by `Path.cwd()` only, missing uploaded/Studio files

## Mandatory Acceptance Gates (all verified pass)
- `python3 -m py_compile ddMind.py bridge.py`: exit 0 ✓
- `go build ./...`: exit 0 ✓
- RAG Q1 exact filename Q27: `auto_filtered_sources == ["Quiz_ZAMANLAR.pdf"]`, exact `#p3`/#p5 pages, 0 unrelated chunks ✓
- RAG Q2 Present Continuous: `toc_demoted_count >= 1`, real body chunks, no TOC domination ✓
- RAG Q3 explicit outline: `toc_demoted_count == 0` ✓
- Isolated Fast Raw batch test (multi-page PDF, corrupted PDF, image-only PDF) ✓
- Two consecutive queries: `rag_debug_last.json` has all `timings_ms` fields ✓
- `vector_backend == "numpy_f16_matrix"`, warm `retrieval_ms < 80ms` ✓
- Byte-identical static system prefix across turns ✓
- Outbound `llama-server` payload has `id_slot=0` and `cache_prompt=true` ✓

## Modified Files
| Path | Description |
|---|---|
| `/Users/fatihyilmaz/Desktop/ddMind.py` | Live primary target — all Track A & B changes |
| `/Users/fatihyilmaz/Desktop/ddMind/ddMind_WebUI/bridge.py` | Learn/sources handlers, stage param wiring |
| `/Users/fatihyilmaz/Desktop/ddMind/ddMind_WebUI/main.go` | `/api/learn` endpoint, SSE streaming |
| `/Users/fatihyilmaz/Desktop/ddMind/ddMind_WebUI/web/app.js` | Vault sources/learn handlers, chat streaming |
| `/Users/fatihyilmaz/Desktop/ddMind/ddMind_WebUI/web/index.html` | Sources panel, learning controls |
| `/Users/fatihyilmaz/Desktop/ddMind/ddMind_WebUI/web/styles.css` | Flat pastel overrides (preserved, no gradients/neon/glow) |

## GitHub
Repository: https://github.com/fatihyilmaz-7/ddMind
Commit: f9da09d — "Initial commit with all tracks: doc_profile router, fast-first indexing, query acceleration"
