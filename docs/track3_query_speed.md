# Track 3: Query Speed Profiler & End-to-End Acceleration

## timings_ms in rag_debug_last.json

```json
"timings_ms": {
  "total_ms": 0.0,
  "source_filter_ms": 0.0,
  "vector_search_ms": 0.0,
  "vector_backend": "numpy_f16_matrix | python_fallback",
  "fts_verbatim_ms": 0.0,
  "toc_and_mmr_pack_ms": 0.0,
  "mini_analyzer_ms": 0.0,
  "llm_ttft_ms": 0.0,
  "llm_prefill_ms": 0.0,
  "llm_decode_ms": 0.0,
  "decode_tok_s": 0.0,
  "prompt_cache_hit": true,
  "cached_tokens": 0,
  "prompt_tokens": 0,
  "completion_tokens": 0
}
```

### [RAG-SPEED] Console Line
```
[RAG-SPEED] total=<T>ms | retrieval=<R>ms (<vector_backend>) | ttft=<F>ms | 
prefill=<P>ms (kv_hit=<True/False>) | decode=<S> tok/s
```

### Key Acceleration Features
- `stream_options={"include_usage": True}` on GGUFBridge chat/chat_stream payloads
- `DispatchResult.meta` for timing meta propagation
- `_run_task_complete()` returns 4-tuple `(text, model, ttft_ms, llm_meta)`
- Deterministic system prefix: volatile `q_name`/`q_lang`/`exp_ctx`/`scope_note` moved out of 
  `sys_msg` into user message; `sys_msg` is 100% static across turns
- `FastVectorIndex` "numpy_f16_matrix" backend label + `set_backend()`/`get_backend()` methods
- `TurboVectorStore.append_texts()` for incremental vector row append (no full rebuild per page)
- `id_slot=0 + cache_prompt=true` for all interactive sync/stream Q&A
- Parallel retrieval: `FastVectorIndex` + FTS5 concurrent via `ThreadPoolExecutor`
- Skip secondary HRAG/PPR on fast/high-confidence verbatim queries
- Source-aware `qa_cache`: keyed by `(active_specialist, selected_or_auto_sources, 
  memory_stamp, normalized_query_hash)` → `<20ms` repeat hits
- End-to-End unbuffered SSE streaming:
  `llama-server` (`stream: true`) → `ddMind.py` generator → `bridge.py` NDJSON/SSE → 
  `main.go` `/api/chat/stream` (`http.Flusher` after every token delta) → 
  `ddMind_WebUI/app.js` incremental render (throttled via `requestAnimationFrame` ~30-60fps)
