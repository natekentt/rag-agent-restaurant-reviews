# Restaurant Review RAG Agent

A local retrieval-augmented generation (RAG) demo that answers questions about a pizza restaurant using a CSV of customer reviews. It embeds review text with Ollama, retrieves the five most relevant reviews from a Chroma vector store, and gives those reviews to a local Llama model as context.

## How it works

1. `vector.py` reads `realistic_restaurant_reviews.csv` and creates one document per review from its title and text. Rating and date are stored as metadata.
2. Ollama's `mxbai-embed-large` model embeds the documents. Chroma persists the collection under `chrome_langchain_db/` and exposes a retriever configured to return the top five matches.
3. `main.py` combines the retrieved reviews with the question and asks Ollama's `llama3.2` model to answer.

The data and models are local; no hosted LLM API key is required.

## Requirements

- Python 3.9 or newer
- [Ollama](https://ollama.com/) installed and running
- The `llama3.2` chat model and `mxbai-embed-large` embedding model

## Setup

From the repository root, create and activate a virtual environment, then install the project dependencies:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

On Windows PowerShell, activate with `\.venv\Scripts\Activate.ps1` instead.

Download both Ollama models:

```bash
ollama pull llama3.2
ollama pull mxbai-embed-large
ollama list
```

Ensure the Ollama service is running. Depending on your installation, it may start automatically; otherwise launch the Ollama application or run `ollama serve` in a separate terminal.

## Run

```bash
python main.py
```

Ask a question at the prompt. Enter `q` to quit. Example questions:

- `What do customers like most about the pizza?`
- `Are there complaints about delivery?`
- `How is the service rated?`

On startup, `vector.py` indexes the CSV if `chrome_langchain_db/` does not exist. Subsequent runs reuse the persisted collection. The CSV must remain in the repository root because the scripts use paths relative to the current working directory.

## Configuration and limitations

- Change `OllamaLLM(model="llama3.2")` in `main.py` to use another locally available Ollama chat model.
- Change `OllamaEmbeddings(model="mxbai-embed-large")` in `vector.py` to use another Ollama-compatible embedding model; pull that model before running.
- Retrieval currently returns five reviews, and the prompt is written for a pizza restaurant. Answers depend on the included synthetic review dataset and may not represent a real restaurant or current customer feedback.
- The persisted Chroma collection is reused when present. If you replace the CSV and want to rebuild the index, remove `chrome_langchain_db/` and restart the program.

## Files

- `main.py` — interactive question-and-answer loop
- `vector.py` — CSV loading, embeddings, Chroma storage, and retrieval
- `realistic_restaurant_reviews.csv` — sample review dataset
- `requirements.txt` — Python dependencies
