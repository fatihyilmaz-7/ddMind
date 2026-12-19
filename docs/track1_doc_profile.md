# Track 1: Document Type Router (doc_profile)

## classify_doc_profile(filename) -> str

Deterministic, zero-LLM classifier routing files into 5 profiles:

| Profile | Extensions |
|---|---|
| `prose_pdf` | .pdf, .docx, .pptx (default) |
| `code_source` | .py, .js, .ts, .tsx, .jsx, .go, .c, .cpp, .h, .java, .rs, .sh, .sql, .html, .css, .sol |
| `tabular_data` | .xlsx, .xls, .csv, .tsv |
| `structured_config` | .json, .yaml, .yml, .toml, .xml, .ini, .env |
| `plain_notes` | .md, .txt, .rst, .rtf |

### Algorithm
1. Get filename basename, lowercase
2. Get extension via `os.path.splitext()`
3. Check code_exts → return "code_source"
4. Check tabular_exts → return "tabular_data"
5. Check config_exts → return "structured_config"
6. Check notes_exts → return "plain_notes"
7. Check .pdf/.docx/.pptx or no ext → return "prose_pdf"
8. Default → return "prose_pdf"

### Schema Migration
- `rag_chunks`: Added `doc_profile TEXT DEFAULT 'prose_pdf'` and `loc_label TEXT DEFAULT ''`
- `file_index_state`: Added `source_name TEXT DEFAULT ''` and `doc_profile TEXT DEFAULT 'prose_pdf'`
- B-tree indexes: `idx_file_index_status` on `file_index_state(status)`
- `_ensure_fast_index_schema()` called from `Memory.__init__()` for automatic migration
