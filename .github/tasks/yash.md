# PR #yash — Agentic Local Ollama (RTX 5060) & Interoperability (`@YashKirpalani`)

**Owned Scope:** `backend/agents/`, `backend/bus/`, `backend/adapters/`
**Contract:** `docs/API_CONTRACT.md` & `backend/schemas/`
**GPU Host Setup (RTX 5060 8GB VRAM):**
```powershell
ollama pull qwen2.5:7b
ollama pull nomic-embed-text
$env:OLLAMA_HOST="0.0.0.0:11434"
ollama serve
```

## Checklist
- [ ] **Code-First LLM Client (`backend/agents/llm_client.py`):** Wire `OLLAMA_URL` (default `http://localhost:11434`, configurable for LAN) with `qwen2.5:7b` + JSON schema structured outputs and deterministic fallback if Ollama is unreachable.
- [ ] **WhatsApp / Hinglish Paste-to-Confirm (`POST /api/ai/paste-confirm`):** Parse unstructured Hinglish/English logistics text into `PasteConfirmProposal` chips (`proposed_fields`, `low_confidence_fields`, `requires_human_confirmation=True`) without auto-writing to DB.
- [ ] **Smart Partner Matching (`backend/agents/matching_agent.py`):** Hard compliance filters first (lane, category, cargo, capacity), then `nomic-embed-text` / `qwen2.5:7b` explainable ranking with clear `deterministic_reasons`.
- [ ] **Quote Normalizer & Delay Ripple-Effect:** Flag hidden quote charges (THC, BL fee, detention) and compute downstream cutoff risks when delays occur.
- [ ] **Logi-Sys Adapter & Cost Telemetry:** Cache learned company mappings (`workflow_cache.py`) so `>=70%` of routine events run deterministically at `$0.000`.
