Context Chunking (Claude Paper Clone)
====================================

This project is a small, reproducible clone of the "context chunking" workflow from the Claude paper. It:
- builds a baseline vector DB from chunk embeddings
- enriches each chunk with a short contextual summary using Claude
- re-embeds those contextualized chunks and evaluates retrieval quality

The main entry point is the notebook: `context_chunking.ipynb`.

Requirements
------------
- Python 3.10+
- Jupyter
- API keys for:
  - Anthropic (Claude)
  - VoyageAI (embeddings)

Setup
-----
1. Create a virtual environment and install deps:
   ```
   pip install --upgrade anthropic voyageai cohere elasticsearch pandas numpy python-dotenv
   ```

2. Add your keys to a `.env` file:
   ```
   ANTHROPIC_API_KEY=...
   VOYAGE_API_KEY=...
   COHERE_API_KEY=...  # optional, only if you use Cohere
   ```

3. Start Jupyter and open the notebook:
   ```
   jupyter notebook
   ```

Notebook flow
-------------
- Loads `.env` and initializes API clients
- Builds a baseline VectorDB from `data/codebase_chunks.json`
- Evaluates retrieval on `data/evaluation_set.jsonl`
- Builds a ContextualVectorDB by calling Claude per chunk
- Re-evaluates retrieval with contextualized chunks

Notes
-----
- The contextualization step can hit Anthropic rate limits. If you see 429s,
  reduce `parallel_threads` or add a short delay/retry.
- Cached `.pkl` databases are written under `data/` to avoid reprocessing.

License
-------
MIT
