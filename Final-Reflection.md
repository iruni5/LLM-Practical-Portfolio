# Final Reflection – Practical Portfolio (Labs 01–06)

## 1. Overview of Learning Progression

Across Laboratories 01 through 06, my practical work progressed from foundational sequence modeling to complete, tool-augmented language model systems:

1. **Sequence Modeling & Classical NLP (Lab 01):** Built and regularized a Bidirectional LSTM sentiment classifier (`706,113` parameters) on `2,748` reviews (`80.55%` test accuracy, `0.8093` F1-score).
2. **Applied LLM Ideation (Lab 02):** Explored real-world LLM utility through the *PackWise* student assistant concept, identifying how context and scheduling improve everyday usability.
3. **Transformer Mechanics from Scratch (Lab 03):** Implemented a character-level causal Transformer in PyTorch on `TinyStories`, connecting tokenization, positional embeddings, causal masking, perplexity evaluation, and temperature-controlled sampling.
4. **Parameter-Efficient Fine-Tuning (Lab 04):** Adapted `Qwen/Qwen2.5-0.5B-Instruct` using LoRA (`r=8`, `0.8826%` trainable parameters) on a 30-pair domain QA dataset (`Tesla T4` GPU), reducing cross-entropy loss from `2.600` to `0.059` and raising seen-prompt BLEU from `3.44` to `100.00`.
5. **Retrieval-Augmented Generation (Lab 05):** Built an offline RAG pipeline with `qwen3-embedding:0.6b`, `ChromaDB`, and `llama3.2:3b` via Ollama, grounding answers in ingested university handbook PDFs.
6. **Agentic Workflows & Tool Integration (Lab 06):** Implemented an Intelligent University Assistant across two paradigms—a programmatic Python/LangChain agent (combining desktop automation, `SQLite` long-term memory, and `ChromaDB` retrieval) and a visual `n8n` workflow connected to local Ollama models.

---

## 2. Key Technical Insights & Trade-Offs

### Parametric Adaptation (Fine-Tuning) vs. Non-Parametric Grounding (RAG)
- **When Fine-Tuning Works Best (Lab 04):** LoRA proved highly efficient for adapting response tone, formatting, and narrow domain terminology without full-model retraining. However, training on only 30 QA pairs showed that small datasets can overfit phrasing and remain brittle when facts change or queries are paraphrased.
- **Why RAG is Essential for Dynamic Knowledge (Lab 05):** Pairing dense embeddings (`qwen3-embedding:0.6b`) with strict context-only prompting prevented `llama3.2:3b` from fabricating module codes or handbook rules absent from source PDFs, while allowing documents to be updated without retraining weights.

### Model Scale, Local Hardware, and Guardrails
- **Training vs. Inference Constraints (Labs 01, 03, 04):** Small models trained from scratch (Lab 01 Bi-LSTM, Lab 03 character-level Transformer) quickly overfit small datasets—requiring `Dropout` and `EarlyStopping` (restoring Epoch 2 weights in Lab 01)—or produce repetitive/incoherent sequences at scale limits. Pretrained models adapted with `FP16` LoRA on a `14.56 GB` Tesla T4 bridged this gap cleanly.
- **Local Deployment & Routing Reliability (Labs 05 & 06):** Running embedding and generation models (`llama3.2:3b`) locally requires active RAM management and explicit routing guardrails. Compact 3B models can enter repetitive tool-call loops unless protected by clear intent boundaries, trimmed conversation history, and deterministic fallback rules.

### Programmatic Agents (Python) vs. Visual Orchestration (n8n)
- **Python / LangChain (Lab 06 – Method 01):** Offered fine-grained control over custom desktop tools (`PyAutoGUI`, `psutil`), persistent `SQLite` fact storage, and direct `ChromaDB` similarity search, at the cost of manual state and error handling.
- **n8n Workflows (Lab 06 – Method 02):** Accelerated visual wiring of triggers, chat models (`http://host.docker.internal:11434`), and external service nodes, making execution paths transparent while trading off low-level programmatic flexibility.

---

## 3. Impact on System Design & Engineering Practices

- **Hybrid Architecture Over Pure Generation:** Combining deterministic logic and structured storage (`SQLite`, `ChromaDB`, rule-based validation) with LLM explanation ensures factual accuracy while retaining natural-language flexibility.
- **Rigorous Evaluation & Discipline:** Moving from accuracy alone to precision/recall/F1 (Lab 01), perplexity (Lab 03), `sacrebleu` with cleanly disabled adapters (`disable_adapter()`) (Lab 04), and grounded citation checks (Lab 05) reinforced the importance of matching metrics to failure modes.
- **Reproducible Repository Hygiene:** Separating source notebooks/scripts from heavy runtime artifacts (`.venv/`, `rag_env/`, `chroma_db/`, `*.db`) via `.gitignore` and documenting execution evidence systematically ensured clean, reproducible engineering workflows.
