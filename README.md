Context Chunking (Claude Paper Clone)
====================================

This repo reproduces the core idea from the Claude "context chunking" paper:
each chunk is augmented with a short Claude-generated context before embedding.
The notebook compares baseline retrieval vs contextualized retrieval.

Quick Start
-----------
1) Install deps:
   ```
   pip install --upgrade anthropic voyageai cohere elasticsearch pandas numpy python-dotenv
   ```

2) Create a `.env` in the project root:
   ```
   ANTHROPIC_API_KEY=...
   VOYAGE_API_KEY=...
   COHERE_API_KEY=...  # optional
   ```

3) Launch the notebook:
   ```
   jupyter notebook
   ```
   Open `context_chunking.ipynb`.

What the notebook does
----------------------
- Loads `.env` and initializes Anthropic + VoyageAI clients
- Builds a baseline `VectorDB` from `data/codebase_chunks.json`
- Evaluates retrieval on `data/evaluation_set.jsonl`
- Builds a `ContextualVectorDB` by calling Claude per chunk
- Re-evaluates retrieval with contextualized chunks

Rate limit note
---------------
The contextualization step calls Anthropic for each chunk. If you hit 429s:
- reduce `parallel_threads`
- add small sleep/retry with exponential backoff

Personal notes (Toby)
---------------------
- I keep `parallel_threads` at 1-2 to avoid Anthropic 429s.
- If `.env` changes aren't picked up, restart the notebook kernel.
- I usually run baseline → contextual → hybrid → rerank in order.
- Cached `.pkl` files make reruns fast; delete them to recompute.

Data artifacts
--------------
Cached databases are written under `data/`:
- `data/*/vector_db.pkl`
- `data/*/contextual_vector_db.pkl`

License
-------
MIT
