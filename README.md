

# 🏥 HealthLens AI – Agentic Health Assistant

HealthLens AI is an **agent-based AI system powered by Pydantic AI** that helps users understand medical reports, track health metrics, generate insights, and set reminders — all through a **single intelligent chat interface**.

⚠️ This project is for **educational purposes only** and does NOT provide medical diagnosis.

---

## 🚀 Features

### 🤖 Pydantic AI Agent System
- Powered by **Pydantic AI** (`pydantic_ai.Agent`) using the `gemini-3-flash-preview` model in [`pydantic_agent.py`](pydantic_agent.py)
- Central `agent_router` in [`final_app.py`](final_app.py) executes `agent.run_sync(prompt)` and dynamically invokes registered `@agent.tool_plain` tools based on user intent
- Unified Gradio chat interface (`🤖 Agent`, `ℹ️ Instructions`, and `📈 Graph` tabs)

### 📄 Report Analysis
- Upload medical reports (`.pdf`, `.png`, `.jpg`, `.jpeg`) directly in chat
- Agent invokes `read_report_file` to extract text via OCR/PDF parsing and parse structured lab values (`test_name`, `value`, `unit`, `reference_range`)
- Explains results in simple, non-diagnostic language

### 🧠 Health Q&A (RAG)
- Agent invokes `search_medical_knowledge` to query the **ChromaDB** medical vector store (`rag/vector_store.py`) with `all-MiniLM-L6-v2` embeddings
- Provides safe, educational medical information grounded in retrieved context

### 📊 Health Tracking & 📈 Insights
- Agent invokes `save_health_metric`, `get_health_history`, and `get_health_insights`
- Tracks metrics like blood pressure (`bp`) and blood sugar (`sugar`) in `health_data.json`
- Calculates averages, status indicators (Low / Normal / High), and trends (increasing / decreasing / stable), with Matplotlib plots in the **Graph** tab

### ⏰ Smart Reminders
- Natural language input (e.g., `remind me in 5 minutes`)
- Agent converts relative time to `minutes_from_now` and invokes `set_reminder`, scheduling a background notification via the Pushover API
- Currently configured to send Pushover notifications to a single preconfigured mobile device (`reminder.py`)

### 🛡 Safety Layer
- System-level guardrails in the Pydantic AI `SYSTEM_PROMPT` enforce non-diagnostic, educational responses with a medical disclaimer
- Post-execution `safety_wrapper` in `safety.py` scans user queries for emergency keywords (e.g., chest pain, stroke, difficulty breathing, overdose) and prepends an urgent emergency warning

---

## 🧠 Architecture

```
User Input (Gradio Chat / Uploaded Report)
                ↓
   agent_router (final_app.py)
                ↓
  Pydantic AI Agent (pydantic_agent.py)
  [Model: gemini-3-flash-preview + SYSTEM_PROMPT]
                ↓
┌───────────────────────┬───────────────────────┬──────────────────────┬────────────────────┐
│                       │                       │                      │                    │
search_medical_knowledge  read_report_file       save_health_metric     set_reminder
(ChromaDB RAG)            (OCR + Lab Parser)     get_health_history     (Thread + Pushover)
                                                 get_health_insights
                                                 (JSON DB + Stats)
                ↓
     safety_wrapper (safety.py)
                ↓
        Gradio Chat Response
```

---

## 🧩 Pydantic AI Usage & Registered Tools

In [`pydantic_agent.py`](pydantic_agent.py), the assistant is configured as a `pydantic_ai.Agent` instance:

- **Model**: `'gemini-3-flash-preview'`
- **System Prompt**: `SYSTEM_PROMPT` enforcing educational-only responses, emergency handling, lab report explanation rules, tool-usage guidelines, and a mandatory medical disclaimer
- **Execution**: [`final_app.py`](final_app.py) runs the agent synchronously via `agent.run_sync(prompt)` and reads `result.output`

The agent exposes six tools registered with `@agent.tool_plain`:

| Tool | Parameters | Description |
|------|------------|-------------|
| `save_health_metric` | `metric: str, value: float` | Saves a health metric (e.g., `bp`, `sugar`) to `health_data.json` |
| `get_health_history` | — | Retrieves past logged health metrics and their status as a table |
| `get_health_insights` | — | Computes latest value, average, status, and trend per metric |
| `set_reminder` | `minutes_from_now: int` | Schedules a reminder notification `minutes_from_now` minutes ahead |
| `search_medical_knowledge` | `query: str` | Queries the `healthlens` ChromaDB collection (`top_k=5`) for medical context |
| `read_report_file` | `file_path: str` | Extracts text and structured lab values from `.pdf`, `.png`, `.jpg`, or `.jpeg` reports |

---

## 🛠 Tech Stack

- **Python**
- **Pydantic AI** (`pydantic_ai` agent & `@agent.tool_plain` tool orchestration)
- **Google Gemini** (`gemini-3-flash-preview`)
- **Gradio** (Chat UI, file upload, and graph tab)
- **ChromaDB** + **SentenceTransformers** (`all-MiniLM-L6-v2`) + **NLTK** (RAG ingestion, chunking & vector search)
- **Tesseract OCR** / **OpenCV** / **Pillow** / `pypdf` / `pdf2image` (Image preprocessing & report text extraction)
- **JSON** (`health_data.json` storage)
- **Matplotlib** (Metric trend plots)
- **Pushover API** (Mobile reminder notifications)
- **python-dotenv** (Environment configuration)

---

## 📂 Project Structure

```
HealthLens/
│
├── final_app.py              # Main Gradio UI + agent_router (calls agent.run_sync)
├── pydantic_agent.py         # Pydantic AI Agent definition, SYSTEM_PROMPT & @agent.tool_plain tools
├── generator.py              # Standalone OpenAI-compatible Gemini RAG + safety helper
├── report_processor.py       # OCR + regex-based lab value extraction
├── lab_parser.py             # Line-by-line regex lab value parser utility
├── tracker.py                # Health tracking, insights & Matplotlib plotting
├── reminder.py               # Threaded reminder scheduler & Pushover notifications
├── safety.py                 # Emergency keyword detection & safety_wrapper
├── ocr_utils.py              # OpenCV image preprocessing + Tesseract/pdf2image OCR
├── rag/
│   ├── chunkings.py          # NLTK sentence-based text chunker -> chunks.jsonl
│   ├── embeddings.py         # SentenceTransformer embedding helper
│   └── vector_store.py       # ChromaDB collection builder & local-cache-first search
├── ingestion/
│   ├── schema_converter.py   # Converts medline_clean.jsonl into unified_docs.jsonl
│   └── pdf_extractor.py      # Extracts text from data/*.pdf into unified_docs.jsonl
├── data/                     # Medical PDFs, Medline JSONL, processed chunks & ChromaDB
├── health_data.json          # Stored user health metrics
├── sample_report.png         # Sample image medical report for testing
├── LabReportNew-1.pdf        # Sample PDF medical report for testing
├── requirements.txt
└── README.md
```

---

## 📚 Knowledge Base & RAG Pipeline

Medical Q&A uses a local ChromaDB vector store (`data/chroma_db`, collection `healthlens`) built from NIH Medline topics and medical textbook PDFs:

1. `python ingestion/schema_converter.py` — converts `data/medline_clean.jsonl` to `data/processed/unified_docs.jsonl`
2. `python ingestion/pdf_extractor.py` — extracts text from `data/*.pdf` using `pypdf` and appends to `unified_docs.jsonl`
3. `python rag/chunkings.py` — splits documents into sentence-level chunks (`data/processed/chunks.jsonl`) using NLTK (`punkt`)
4. `python rag/vector_store.py` — encodes chunks with `all-MiniLM-L6-v2` and populates ChromaDB (queried at runtime with `local_files_only=True` cache-first loading)

---

## ⚙️ Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/devsoni0419/HealthLens.git
cd HealthLens
```

---

### 2. Create Virtual Environment

```bash
python -m venv venv
venv\Scripts\activate   # Windows
```

---

### 3. Install Dependencies & System Prerequisites

```bash
pip install -r requirements.txt
pip install pydantic-ai python-dotenv
```

> **OCR Prerequisites:** Report scanning (`ocr_utils.py`) requires **Tesseract OCR** and **Poppler** (for `pdf2image`) installed and available on your system `PATH`.

---

### 4. Setup Environment Variables

Create a `.env` file (loaded by `pydantic_agent.py` via `load_dotenv(override=True)`):

```
GEMINI_API_KEY=your_api_key_here
```

---

### 5. Run the App

```bash
python final_app.py
```

---

## 💬 Example Commands

* Save health data:

  ```
  save bp 120
  track sugar 140
  ```

* View history:

  ```
  show history
  ```

* Get insights:

  ```
  show insights
  ```

* Set reminder:

  ```
  remind me in 5 minutes
  ```

* Upload report:
  → Upload file in chat and send message

---

## 🎯 Impact

HealthLens helps:

* Simplify medical report understanding
* Improve health awareness
* Save time in manual tracking
* Provide unified healthcare interaction

---

## ⚠️ Disclaimer

This system:

* Does NOT provide diagnosis
* Does NOT prescribe medication
* Is NOT a replacement for doctors

Always consult a qualified healthcare professional.

---

## 🔮 Future Improvements

* Voice input/output
* Advanced time parsing (e.g., "tomorrow 9 AM")
* Personalized notifications (currently reminders only send Pushover notifications to a single configured mobile device; future support for per-user notification channels such as individual Pushover keys, email/SMS, or native mobile push notifications)
* Mobile app integration
* Personalized recommendations

---

## 👨‍💻 Author

Dev Soni
B.Tech CSE (AI & ML)
DAV Institute of Engineering & Technology

---

## ⭐ Acknowledgements

* Pydantic AI
* Google Gemini API
* ChromaDB
* SentenceTransformers
* Tesseract OCR
* Gradio
* Pushover

---




