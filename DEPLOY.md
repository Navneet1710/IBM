# 🚀 Streamlit Cloud Deployment Instructions

## 📋 Quick Deploy Guide

### **Option 1: Direct Deploy (Recommended)**

1. **Fork this repository** to your GitHub account
2. **Go to [Streamlit Cloud](https://share.streamlit.io/)**
3. **Click "New app"**
4. **Connect your GitHub** account
5. **Select your forked repository**
6. **Set main file**: `streamlit_study_bot.py`
7. **Add your environment variables** (Settings → Secrets):
   ```
   GROQ_API_KEY=your_groq_api_key_here
   GEMINI_API_KEY=your_gemini_api_key_here
   AZURE_TRANSLATOR_KEY=your_azure_translator_key_here
   AZURE_TRANSLATOR_REGION=your_azure_region_here
   AZURE_TRANSLATOR_ENDPOINT=https://api.cognitive.microsofttranslator.com/
   ```
8. **Click Deploy!**

### **⚙️ Environment Setup**

The app uses three external services:
- 🤖 **Groq** — LLM for summaries, quizzes, and document Q&A (`GROQ_API_KEY`, required)
- 🧬 **Google Gemini** — embeddings for document retrieval/RAG (`GEMINI_API_KEY`, required)
- 🌐 **Azure AI Translator** — translation into regional languages (`AZURE_TRANSLATOR_KEY` / `AZURE_TRANSLATOR_REGION`, optional — if omitted, translation falls back to a basic placeholder instead of failing)

### **🔧 Deployment Configuration**

Files for Streamlit Cloud:
- `requirements.txt` - Python dependencies (lightweight; no local ML models)
- `packages.txt` - System (apt) dependencies
- Secrets - Add API keys via the Streamlit Cloud Secrets manager (do not commit a `.env` file)

### **🛠️ Troubleshooting**

**If deployment fails:**

1. **Check requirements.txt** - Confirm it installed without errors in the build logs
2. **Verify API keys** - `GROQ_API_KEY` and `GEMINI_API_KEY` must both be set, or the app will error on document processing
3. **Review logs** - Check Streamlit Cloud deployment logs
4. **Test locally** - Run `streamlit run streamlit_study_bot.py`

**Common Issues:**
- ❌ **SQLite version errors** - Fixed by `pysqlite3-binary` in requirements.txt and the sqlite3 shim in code
- ❌ **ChromaDB errors** - The app falls back to in-memory document storage automatically
- ❌ **Embedding failures** - Usually means `GEMINI_API_KEY` is missing or invalid
- ❌ **Translation not working** - Usually means the Azure Translator env vars are missing or invalid; the app still runs, translation just falls back to placeholder text

### **🌟 Features Available on Deployment**

✅ Document upload (PDF, DOCX, TXT)
✅ Text extraction and summarization
✅ Quiz generation with Groq LLM
✅ Document Q&A via RAG (Gemini embeddings + ChromaDB)
✅ Translation to Indian languages (Azure AI Translator)
✅ Responsive web interface

### **📱 Usage After Deploy**

1. **Upload** your study document
2. **Process** the document to generate summary, quiz, and embeddings
3. **Ask questions** about the document (RAG-powered Q&A)
4. **Select** a target language and **translate** summary, quiz, or Q&A output
5. **Download** results

---

## 🔗 Deploy Now

[![Deploy to Streamlit](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://share.streamlit.io/)

**Repository**: `https://github.com/YOUR_USERNAME/regional-language-study-bot`
**Main file**: `streamlit_study_bot.py`
