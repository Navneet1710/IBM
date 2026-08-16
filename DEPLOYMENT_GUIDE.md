# Streamlit Cloud Deployment Guide

## Files Required for Successful Deployment

### 1. `requirements.txt` (Python dependencies)
Already included in this repo. Key packages:
```
streamlit>=1.60,<2
pysqlite3-binary; sys_platform == "linux"
langchain-groq>=1.1,<2
langchain-core>=1.5,<2
langchain-community>=0.4,<0.5
langchain-text-splitters>=1.0,<2
google-genai==2.14.0
pypdf>=6.14,<7
python-docx>=1.2,<2
docx2txt>=0.8,<1
chromadb>=1.5,<2
requests>=2.32,<3
pydantic>=2.13,<3
python-dotenv>=1.1,<2
typing-extensions>=4.12,<5
```
No local ML models (no `torch`/`transformers`/`sentencepiece`) — LLM calls go through the Groq API, embeddings through the Gemini API, and translation through the Azure AI Translator REST API.

### 2. `packages.txt` (System/apt dependencies)
```
libsqlite3-dev
```

### 3. `.streamlit/config.toml` (App configuration)
Already included in this repo — sets `server.port`, CORS/XSRF, and theme. No changes needed for a standard Streamlit Cloud deploy.

## Environment Variables for Streamlit Cloud

In your Streamlit Cloud app settings (Secrets), add:
- `GROQ_API_KEY` — **required**. Powers summary, quiz, and Q&A generation.
- `GEMINI_API_KEY` — **required**. Powers document embeddings for RAG-based Q&A.
- `AZURE_TRANSLATOR_KEY` — optional. Without it, translation falls back to placeholder text instead of real translation.
- `AZURE_TRANSLATOR_REGION` — optional, required alongside `AZURE_TRANSLATOR_KEY`.
- `AZURE_TRANSLATOR_ENDPOINT` — optional, defaults to `https://api.cognitive.microsofttranslator.com`.

## Deployment Steps

1. **Push to GitHub**: Make sure all files are committed to your repository (do **not** commit `.env` or `chroma_db/`)
2. **Deploy on Streamlit Cloud**:
   - Go to https://share.streamlit.io/
   - Connect your GitHub repository
   - Set main file as `streamlit_study_bot.py`
   - Add the environment variables above under Secrets
3. **Monitor Deployment**: Check logs for any remaining issues

## Common Issues and Solutions

### SQLite Version Error
- **Problem**: `RuntimeError: Your system has an unsupported version of sqlite3`
- **Solution**: `pysqlite3-binary` is already in requirements.txt, and the app swaps it in for `sqlite3` at startup automatically.

### Embedding Failures
- **Problem**: Document upload/processing fails, or Q&A returns errors
- **Solution**: Confirm `GEMINI_API_KEY` is set and valid — this is required for every document upload.

### ChromaDB Persistence Issues
- **Problem**: Database connection errors
- **Solution**: The app automatically falls back to in-memory storage if persistent ChromaDB setup fails. You can also delete the local `chroma_db/` folder and restart to force a clean database.

### Translation Not Working
- **Problem**: Translated output looks like a placeholder instead of real text
- **Solution**: Set `AZURE_TRANSLATOR_KEY` and `AZURE_TRANSLATOR_REGION` — without them the app intentionally degrades to placeholder text rather than failing.

## Testing Locally

```bash
pip install -r requirements.txt
streamlit run streamlit_study_bot.py
```

Make sure a local `.env` file (not committed) has `GROQ_API_KEY`, `GEMINI_API_KEY`, and optionally the Azure variables set.
