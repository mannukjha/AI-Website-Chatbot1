# AI Website Chatbot

## Objective
Build an AI chatbot that answers questions strictly from a given website.

## Tech Stack
- Streamlit (UI)
- BeautifulSoup (HTML extraction)
- LangChain (Chunking, Memory, QA)
- SentenceTransformers (Embeddings)
- ChromaDB (Persistent vector storage)
- OpenAI GPT-3.5 Turbo (LLM)

## Features
- URL validation
- Clean content extraction
- Duplicate removal
- Semantic chunking
- Persistent embeddings
- Context-only answers
- Session-based memory
- Exact fallback message for missing answers

## Run Locally
```bash
pip install -r requirements.txt
streamlit run app.py

