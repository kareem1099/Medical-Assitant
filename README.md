# 🏥 Smart Medical Assistant

An agentic RAG system for medical questions. For each question it decides whether to search **PubMed**, your **uploaded PDFs**, both, or neither, then answers with the sources it used.

> **⚠️ Disclaimer:** for education and information only. It is not medical advice. Always consult a qualified healthcare professional.

## Features

- **Agentic routing** with LangGraph: PubMed, local documents, both, or a direct answer
- **Local RAG** over PDFs, isolated per user and workspace
- **Evidence panel** listing the document pages and PubMed papers behind each answer
- **Two LLM providers:** Cohere (default) or Google Gemini
- **Web app ("Pulse")** in React + TypeScript with live progress, drag & drop upload, Arabic/RTL and dark mode
- **Accounts:** sign up with Google, password reset by email code, signed httpOnly session cookies
- **Saved conversations** per workspace

## How it works

```mermaid
graph TD
    Q[Question] --> A[Agent node]
    A -->|research question| P[PubMed tool]
    A -->|uploaded documents| R[RAG tool]
    A -->|no retrieval needed| F[Final response node]
    P --> F
    R --> F
    F --> ANS[Answer + sources]

    P <--> N[(NCBI Entrez)]
    R <--> V[(Qdrant: vectors)]
    R <--> M[(MongoDB: chunk text)]
```

- Questions that explicitly mention a file, PDF, CV or document (English or Arabic) go straight to the RAG tool. Otherwise the LLM chooses the tools.
- **Ingestion:** PDF → text per page → overlapping chunks → MongoDB (text) + Qdrant (embeddings). Chunks never cross pages, so cited page numbers are exact.

## Tech stack

| Layer | Technology |
|---|---|
| Orchestration | LangGraph + LangChain |
| LLM | Cohere `command-a-03-2025` (default) or Google Gemini |
| Embeddings | `sentence-transformers/all-MiniLM-L6-v2` (runs on CPU) |
| Storage | Qdrant (vectors), MongoDB (users, workspaces, files, chunks, conversations) |
| Research | NCBI PubMed via Biopython |
| Backend | FastAPI |
| Frontend | React 18, TypeScript, Vite |

## Getting started

### Prerequisites

- Python 3.10+ (3.10–3.12 recommended)
- Node.js 18+
- MongoDB and Qdrant (local or cloud)
- A Cohere **or** Gemini API key
- A Google OAuth client ID (required to create accounts)

### 1. Clone and install

```bash
git clone https://github.com/kareem1099/Medical-Assitant.git
cd Medical-Assitant

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Start MongoDB and Qdrant

```bash
docker run -d -p 27017:27017 -v mongo_data:/data/db --name mongo mongo:7
docker run -d -p 6333:6333 -v qdrant_data:/qdrant/storage --name qdrant qdrant/qdrant
```

### 3. Configure

```bash
cp .env.example .env
```

**Cohere (default):**

```env
LLM_PROVIDER=cohere
COHERE_API_KEY=your_key
LLM_MODEL=command-a-03-2025
```

**Gemini:**

```env
LLM_PROVIDER=gemini
GEMINI_API_KEY=your_key
LLM_MODEL=gemini-3.8-flash
```

> `LLM_MODEL` must match the provider. Changing `LLM_PROVIDER` alone keeps the Cohere model name and requests will fail.

**Google sign-in:** in Google Cloud Console → APIs & Services → Credentials, create an OAuth 2.0 Client ID of type *Web application*. Add `http://localhost:7860` (and `http://localhost:5173` for development) to *Authorized JavaScript origins*, then set:

```env
GOOGLE_CLIENT_ID=your_client_id
APP_SECRET=a_long_random_string
```

### 4. Build the frontend and run

```bash
cd web
npm install
npm run build
cd ..
python app.py
```

Open http://localhost:7860.

### Frontend development

With `python app.py` running, start the Vite dev server in a second terminal:

```bash
cd web
npm run dev
```

Open http://localhost:5173.

## Usage

1. Sign in with Google. A first workspace is created for you.
2. Upload PDFs in the **Library** tab. Re-uploading the same file name replaces it.
3. For PubMed search, add your email in **Settings** (or set `NCBI_EMAIL`).
4. Ask a question and check the **Evidence** panel.

| Question type | Example |
|---|---|
| Research | "Recent studies on hypertension treatment" |
| Your documents | "According to the uploaded protocol, what are the discharge criteria?" |
| Both | "How does our uploaded diabetes protocol compare to recent research?" |
| General | "Explain how insulin works" |

## Configuration

| Variable | Default | Description |
|---|---|---|
| `LLM_PROVIDER` | `cohere` | `cohere` or `gemini` |
| `COHERE_API_KEY` / `GEMINI_API_KEY` | empty | Key for the selected provider (required) |
| `LLM_MODEL` | `command-a-03-2025` | Model name |
| `LLM_TEMPERATURE` | `0.1` | 0.0–2.0 |
| `NCBI_EMAIL` / `NCBI_API_KEY` | empty | PubMed email fallback / higher rate limits |
| `MONGO_URI` | `mongodb://localhost:27017` | MongoDB connection |
| `MONGO_DB_NAME` | `medical_assistant` | Database name |
| `QDRANT_URL` / `QDRANT_API_KEY` | `http://localhost:6333` / empty | Qdrant connection |
| `QDRANT_COLLECTION_NAME` | `medical_chunks` | Collection name |
| `QDRANT_TIMEOUT` | `30` | Seconds |
| `EMBEDDING_MODEL` | `sentence-transformers/all-MiniLM-L6-v2` | Embedding model |
| `CHUNK_SIZE` / `CHUNK_OVERLAP` | `1000` / `200` | Characters |
| `TOP_K` | `5` | Passages retrieved (max 20) |
| `SCORE_THRESHOLD` | `0.2` | Minimum relevance (0–1) |
| `APP_HOST` / `APP_PORT` | `127.0.0.1` / `7860` | Server address |
| `APP_SECRET` | random per start | Keeps users signed in across restarts |
| `MAX_UPLOAD_MB` | `25` | Upload limit |
| `GOOGLE_CLIENT_ID` | empty | Empty disables sign-up |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_FROM`, `SMTP_SSL` | port `587` | Password-reset email. With no host, codes are printed to the console and log |
| `LOG_FILE` | `./logs/app.log` | Log path |

## Project structure

```
├── app.py          # Entry point
├── api/            # FastAPI routes and session cookies
├── graph/          # LangGraph state, nodes, workflow
├── tools/          # PubMed, RAG, PDF ingestion, embeddings
├── prompts/        # System and routing prompts
├── src/            # Controllers, services, models, stores
├── db/             # MongoDB and Qdrant clients
├── config/         # Settings and logging
├── web/            # React + TypeScript frontend
├── ui/             # Legacy Gradio UI (not started by app.py)
└── tests/          # Unit, API, UI and integration tests
```

## Testing

No network, Docker or API keys are needed: the databases, embedding model and LLM are replaced with test doubles.

```bash
pip install -r requirements-dev.txt
pytest                                    # full suite
pytest tests/unit                         # unit tests only
pytest -m integration                     # end-to-end journeys
pytest --cov=. --cov-report=term-missing  # coverage
```

On Python 3.13, also run `pip install audioop-lts` (needed by the legacy Gradio tests).

## Limitations and security

- Scanned (image-only) PDFs are not supported (no OCR), and Arabic PDF text may extract in the wrong order.
- Questions, conversation history and retrieved passages are sent to the LLM provider. **Do not upload identifiable patient data.**
- Not production-ready as is: there is no general rate limiting, and the session cookie is not marked `Secure`. Fix both and use HTTPS before exposing it publicly.# 🏥 Smart Medical Assistant

An agentic RAG system for medical questions. For each question it decides whether to search **PubMed**, your **uploaded PDFs**, both, or neither, then answers with the sources it used.

> **⚠️ Disclaimer:** for education and information only. It is not medical advice. Always consult a qualified healthcare professional.

## Features

- **Agentic routing** with LangGraph: PubMed, local documents, both, or a direct answer
- **Local RAG** over PDFs, isolated per user and workspace
- **Evidence panel** listing the document pages and PubMed papers behind each answer
- **Two LLM providers:** Cohere (default) or Google Gemini
- **Web app ("Pulse")** in React + TypeScript with live progress, drag & drop upload, Arabic/RTL and dark mode
- **Accounts:** sign up with Google, password reset by email code, signed httpOnly session cookies
- **Saved conversations** per workspace

## How it works

```mermaid
graph TD
    Q[Question] --> A[Agent node]
    A -->|research question| P[PubMed tool]
    A -->|uploaded documents| R[RAG tool]
    A -->|no retrieval needed| F[Final response node]
    P --> F
    R --> F
    F --> ANS[Answer + sources]

    P <--> N[(NCBI Entrez)]
    R <--> V[(Qdrant: vectors)]
    R <--> M[(MongoDB: chunk text)]
```

- Questions that explicitly mention a file, PDF, CV or document (English or Arabic) go straight to the RAG tool. Otherwise the LLM chooses the tools.
- **Ingestion:** PDF → text per page → overlapping chunks → MongoDB (text) + Qdrant (embeddings). Chunks never cross pages, so cited page numbers are exact.

## Tech stack

| Layer | Technology |
|---|---|
| Orchestration | LangGraph + LangChain |
| LLM | Cohere `command-a-03-2025` (default) or Google Gemini |
| Embeddings | `sentence-transformers/all-MiniLM-L6-v2` (runs on CPU) |
| Storage | Qdrant (vectors), MongoDB (users, workspaces, files, chunks, conversations) |
| Research | NCBI PubMed via Biopython |
| Backend | FastAPI |
| Frontend | React 18, TypeScript, Vite |

## Getting started

### Prerequisites

- Python 3.10+ (3.10–3.12 recommended)
- Node.js 18+
- MongoDB and Qdrant (local or cloud)
- A Cohere **or** Gemini API key
- A Google OAuth client ID (required to create accounts)

### 1. Clone and install

```bash
git clone https://github.com/kareem1099/Medical-Assitant.git
cd Medical-Assitant

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Start MongoDB and Qdrant

```bash
docker run -d -p 27017:27017 -v mongo_data:/data/db --name mongo mongo:7
docker run -d -p 6333:6333 -v qdrant_data:/qdrant/storage --name qdrant qdrant/qdrant
```

### 3. Configure

```bash
cp .env.example .env
```

**Cohere (default):**

```env
LLM_PROVIDER=cohere
COHERE_API_KEY=your_key
LLM_MODEL=command-a-03-2025
```

**Gemini:**

```env
LLM_PROVIDER=gemini
GEMINI_API_KEY=your_key
LLM_MODEL=gemini-3.8-flash
```

> `LLM_MODEL` must match the provider. Changing `LLM_PROVIDER` alone keeps the Cohere model name and requests will fail.

**Google sign-in:** in Google Cloud Console → APIs & Services → Credentials, create an OAuth 2.0 Client ID of type *Web application*. Add `http://localhost:7860` (and `http://localhost:5173` for development) to *Authorized JavaScript origins*, then set:

```env
GOOGLE_CLIENT_ID=your_client_id
APP_SECRET=a_long_random_string
```

### 4. Build the frontend and run

```bash
cd web
npm install
npm run build
cd ..
python app.py
```

Open http://localhost:7860.

### Frontend development

With `python app.py` running, start the Vite dev server in a second terminal:

```bash
cd web
npm run dev
```

Open http://localhost:5173.

## Usage

1. Sign in with Google. A first workspace is created for you.
2. Upload PDFs in the **Library** tab. Re-uploading the same file name replaces it.
3. For PubMed search, add your email in **Settings** (or set `NCBI_EMAIL`).
4. Ask a question and check the **Evidence** panel.

| Question type | Example |
|---|---|
| Research | "Recent studies on hypertension treatment" |
| Your documents | "According to the uploaded protocol, what are the discharge criteria?" |
| Both | "How does our uploaded diabetes protocol compare to recent research?" |
| General | "Explain how insulin works" |

## Configuration

| Variable | Default | Description |
|---|---|---|
| `LLM_PROVIDER` | `cohere` | `cohere` or `gemini` |
| `COHERE_API_KEY` / `GEMINI_API_KEY` | empty | Key for the selected provider (required) |
| `LLM_MODEL` | `command-a-03-2025` | Model name |
| `LLM_TEMPERATURE` | `0.1` | 0.0–2.0 |
| `NCBI_EMAIL` / `NCBI_API_KEY` | empty | PubMed email fallback / higher rate limits |
| `MONGO_URI` | `mongodb://localhost:27017` | MongoDB connection |
| `MONGO_DB_NAME` | `medical_assistant` | Database name |
| `QDRANT_URL` / `QDRANT_API_KEY` | `http://localhost:6333` / empty | Qdrant connection |
| `QDRANT_COLLECTION_NAME` | `medical_chunks` | Collection name |
| `QDRANT_TIMEOUT` | `30` | Seconds |
| `EMBEDDING_MODEL` | `sentence-transformers/all-MiniLM-L6-v2` | Embedding model |
| `CHUNK_SIZE` / `CHUNK_OVERLAP` | `1000` / `200` | Characters |
| `TOP_K` | `5` | Passages retrieved (max 20) |
| `SCORE_THRESHOLD` | `0.2` | Minimum relevance (0–1) |
| `APP_HOST` / `APP_PORT` | `127.0.0.1` / `7860` | Server address |
| `APP_SECRET` | random per start | Keeps users signed in across restarts |
| `MAX_UPLOAD_MB` | `25` | Upload limit |
| `GOOGLE_CLIENT_ID` | empty | Empty disables sign-up |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_FROM`, `SMTP_SSL` | port `587` | Password-reset email. With no host, codes are printed to the console and log |
| `LOG_FILE` | `./logs/app.log` | Log path |

## Project structure

```
├── app.py          # Entry point
├── api/            # FastAPI routes and session cookies
├── graph/          # LangGraph state, nodes, workflow
├── tools/          # PubMed, RAG, PDF ingestion, embeddings
├── prompts/        # System and routing prompts
├── src/            # Controllers, services, models, stores
├── db/             # MongoDB and Qdrant clients
├── config/         # Settings and logging
├── web/            # React + TypeScript frontend
├── ui/             # Legacy Gradio UI (not started by app.py)
└── tests/          # Unit, API, UI and integration tests
```

## Testing

No network, Docker or API keys are needed: the databases, embedding model and LLM are replaced with test doubles.

```bash
pip install -r requirements-dev.txt
pytest                                    # full suite
pytest tests/unit                         # unit tests only
pytest -m integration                     # end-to-end journeys
pytest --cov=. --cov-report=term-missing  # coverage
```

On Python 3.13, also run `pip install audioop-lts` (needed by the legacy Gradio tests).

## Limitations and security

- Scanned (image-only) PDFs are not supported (no OCR), and Arabic PDF text may extract in the wrong order.
- Questions, conversation history and retrieved passages are sent to the LLM provider. **Do not upload identifiable patient data.**
- Not production-ready as is: there is no general rate limiting, and the session cookie is not marked `Secure`. Fix both and use HTTPS before exposing it publicly.
