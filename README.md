# Agentic Chatbot

A Streamlit chatbot built with LangGraph that supports conversation history, PDF document uploads, RAG retrieval, web search, weather, stock prices, and calculations.

## Features

- Persistent chat threads through SQLite
- PDF upload and FAISS document indexing
- Context-aware document question answering
- LangGraph tool routing
- Web search and utility tools

## Project Structure

```text
app/
  app_rag.py                    # Streamlit interface
backend/
  agentic_chatbot_rag_backend.py # LangGraph, tools, RAG, and SQLite setup
data/                           # Runtime databases and vector indexes (not committed)
.env                            # Local API keys (not committed)
requirements.txt                # Python dependencies
```

## Setup

1. Create a virtual environment and activate it.

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

2. Install dependencies.

```powershell
python -m pip install -r requirements.txt
```

3. Create a `.env` file in the project root:

```dotenv
GROQ_API_KEY=your_groq_api_key
GOOGLE_API_KEY=your_google_api_key
TAVILY_API_KEY=your_tavily_api_key
OPENWEATHER_API_KEY=your_openweather_api_key
```

## Run

```powershell
python -m streamlit run app/app_rag.py
```

Open `http://localhost:8501` in your browser.

## Usage

- Start a new conversation from the sidebar.
- Select a saved thread to load its history.
- Enter a message in the chat box.
- Attach a PDF to index and ask questions about it.

## Notes

- API keys must be supplied through `.env`; never commit credentials.
- Runtime SQLite and FAISS files are stored in `data/` and excluded from Git.
